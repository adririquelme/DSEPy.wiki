# Spatial Clustering and Facet Extraction

Stage 3 separates each classified discontinuity family into spatially coherent point clusters. DSEPy can use either its custom KDTree-based DBSCAN implementation or HDBSCAN from scikit-learn. The selected method changes only the clustering phase: accepted clusters then use the same plane-fitting, orientation, coplanarity, scalar-field and facet workflow.

After inspecting the results, you can return to **Stereonet & Poles** to refine the poles or classification, or continue with **Normal Spacing** and **Persistence**.


---

## 1. From Orientation Families to Spatial Clusters

In Stage 2, points are assigned to the closest reviewed principal pole when their normal is within the maximum angular threshold, $\theta_{\text{threshold}}$. This creates orientation families, but does not distinguish separate physical surfaces that share a similar orientation.

In Stage 3, DSEPy processes each positive Discontinuity Set (DS) family independently, using that family's 3D point coordinates. A spatial cluster represents a dense, spatially connected patch within the family. Because family membership constrains orientation, these patches are often approximately planar, but clustering itself does not impose a plane equation or guarantee perfect planarity.

The resulting clusters are passed to the common plane-fitting pipeline. Small clusters, noise and points not assigned to an accepted cluster remain unclustered.

![Wiki_cluster_01_ventana](https://github.com/user-attachments/assets/bb3851fd-e5f6-4a0d-bdaf-af9a8bdaf750)
<p align="center">
  <img style="max-width: 100%; height: auto;" alt="Wiki_cluster_01_ventana" src="https://github.com/user-attachments/assets/bb3851fd-e5f6-4a0d-bdaf-af9a8bdaf750" />
  <br>
  <sub><strong>Figure 1.</strong> DSEPy Stage 3 user interface panel for spatial clustering parameter configuration, algorithm selection, and plane-fitting summary table.</sub>
</p>

---

## 2. Clustering Methods

![Wiki_cluster_02_explicacionmetodo](https://github.com/user-attachments/assets/e69e1a11-7615-446d-8e02-4b70f0581ad9)
<p align="center">
  <img style="max-width: 100%; height: auto;" alt="Wiki_cluster_02_explicacionmetodo" src="https://github.com/user-attachments/assets/e69e1a11-7615-446d-8e02-4b70f0581ad9" />
  <br>
  <sub><strong>Figure 2.</strong> Methodological comparative evaluation between DBSCAN and HDBSCAN algorithms within DSEPy, detailing density evaluation, parameter roles, and downstream point-cloud classification and discontinuity analyses.</sub>
</p>

### 2.1 DBSCAN

DBSCAN (Density-Based Spatial Clustering of Applications with Noise) groups points according to their density at a single neighbourhood radius, $\epsilon$ [1]. It can find clusters without specifying their number in advance, and identifies points that do not belong to a sufficiently dense region as noise.

DSEPy uses a **custom KDTree-based implementation**, not `sklearn.cluster.DBSCAN`. For each family, it estimates $\epsilon$ from the distances to the K-th nearest neighbour:

1. The KDTree query requests $K+1$ neighbours because the point itself is included at distance zero.
2. DSEPy takes the final distance from each query and forms the set of distinct distances, $U$.
3. It calculates:

`epsilon = mean(U) + k_sigma * std(U)`

The standard deviation is the population standard deviation. If $\epsilon$ is invalid or non-positive, DSEPy uses a small fallback radius.

The distinct-distance calculation and this $\epsilon$ formula are DSEPy's parameter-estimation heuristic; they are not requirements of the DBSCAN algorithm itself. In particular, the multiplier should not be interpreted as a guaranteed confidence interval or as covering a fixed percentage of points.

For the selected $\epsilon$, DBSCAN identifies core points with at least `MinPts` points in their neighbourhood. In DSEPy's implementation, that count includes the point itself. Neighbour-connected core points form clusters; border points can join a neighbouring cluster, and points not assigned to a cluster are noise.

### 2.2 HDBSCAN

HDBSCAN (Hierarchical Density-Based Spatial Clustering of Applications with Noise) evaluates density structure across multiple distance scales instead of relying on one global $\epsilon$. It builds a hierarchy from density-adjusted distances and selects clusters from that hierarchy [2, 3]. This can help when a family contains clusters with different densities, but it entails additional computation compared with single-scale DBSCAN.

DSEPy uses `sklearn.cluster.HDBSCAN` from scikit-learn 1.3.0 or later. It runs separately on each family’s 3D coordinates. HDBSCAN does **not** use DBSCAN's K-th Neighbour or Sigma Multiplier controls.

The scikit-learn implementation can use a KDTree for core-distance calculations when the data and metric support it. DSEPy selects `algorithm="auto"` and requests `n_jobs=-1` for parallel distance work. This may improve throughput, but does not make every stage parallel or guarantee DBSCAN-like runtime. HDBSCAN can still take considerably longer and use more memory on large families.

### 2.3 Noise and Cluster Labels

The algorithms produce cluster labels that are normalized before plane fitting:

- DBSCAN noise and HDBSCAN unassigned labels are mapped to DSEPy's `Cluster id (cl) = 0`.
- Accepted clusters are assigned positive IDs.
- A shared minimum-size check is applied before clusters enter the DSEPy plane pipeline.
- A family with too few points for HDBSCAN's configured minimum values is treated as unclustered.

Scikit-learn HDBSCAN's `min_samples` includes the point itself. This convention differs from the separate `hdbscan` package and should not be assumed to match its parameter values.

Scikit-learn HDBSCAN also defaults to `allow_single_cluster=False`. DSEPy currently leaves this option at its library default, so a hierarchy consisting only of one cluster may be returned as noise rather than as a single accepted cluster.

---

## 3. Step 3 Parameters

The controls in **3. Spatial clustering and plane fitting** depend on the selected clustering method.

### 3.1 DBSCAN Parameters

- **K-th Neighbour ($K$), default `4`:** Neighbour order used for DSEPy's family-specific $\epsilon$ estimate. Increasing it measures spacing at a broader neighbourhood scale.
- **Sigma Multiplier ($k_{\text{sigma}}$), default `2.0`:** Multiplies the standard deviation in DSEPy's $\epsilon$ heuristic. A higher value usually increases the search radius and may join more points; a lower value may split clusters or classify more points as noise.
- **DBSCAN MinPts, default `4`:** Minimum number of points in the $\epsilon$-neighbourhood for a core point. DSEPy counts the point itself.
- **Minimum Cluster Size, default `100`:** Minimum number of points for a cluster to be accepted by DSEPy. Smaller clusters are left with `cl = 0`.

K and `k_sigma` affect DSEPy's estimated $\epsilon$; MinPts controls DBSCAN core-point density. These parameters have different roles.

### 3.2 HDBSCAN Parameters

- **Min Samples, default `4`:** Controls the density conservatism used in HDBSCAN's core distances. Larger values generally make clustering more conservative and can classify more points as noise. This is not mathematically equivalent to DBSCAN MinPts.
- **Minimum Cluster Size, default `100`:** Passed to HDBSCAN as `min_cluster_size`, and also checked by DSEPy before clusters enter the shared pipeline.
- **Cluster Selection:**
  - **EOM:** Excess of Mass selection; favours clusters that persist across a broad range of density levels.
  - **Leaf:** Selects hierarchy leaves, generally producing finer-grained clusters.

HDBSCAN Min Samples does not control the minimum number of points in the final cluster; that role belongs to Minimum Cluster Size.

### 3.3 Shared Plane and Output Parameters

- **Coplanarity Merge (`k_sigmas`):** If greater than zero and **Fix Orientation** is enabled, DSEPy tests whether separated clusters in a family can be merged into one plane.
- **Fix Orientation (use pole normal):** Uses the reviewed family-pole normal for the plane normal. When disabled, DSEPy uses the cluster's PCA/SVD best-fit normal.
- **Sort Clusters by:** Orders the final cluster IDs by size, signed plane offset $D$, or random order.
- **Random Seed:** Controls reproducibility when random cluster ordering is selected.
- **Export one patch per DS family with Cluster ID active:** Creates a family point-cloud copy with the cluster scalar field active.
- **Create separate cluster clouds:** Adds a separate point-cloud child for each final cluster.
- **Facet shape:** Selects the geometry used when creating facet meshes.

The selected clustering method does not change these shared parameters or downstream options.

---

## 4. Plane Fitting and Coplanarity

For each accepted cluster, DSEPy calculates its centroid and fits a plane. With **Fix Orientation** enabled, the family pole supplies the plane's unit normal, $\mathbf{n}=(A,B,C)$. Otherwise, the normal is the least-variance direction from an SVD/PCA fit to the cluster points.

The plane equation is:

$$
Ax + By + Cz + D = 0
$$

For centroid $(x_0,y_0,z_0)$:

$$
D = -(Ax_0 + By_0 + Cz_0)
$$

When orientation is fixed, DSEPy can test whether two clusters lie on the same plane using their signed offsets and residual spreads:

$$
\frac{|D_i-D_j|}{\sigma_i+\sigma_j} \leq k_{\text{sigmas}}
$$

Here $\sigma_i$ and $\sigma_j$ are the clusters' spatial plane-residual spreads. They are **not angular dispersions**. Clusters connected by this test are merged and their plane information is recalculated.

A larger merge threshold allows more separated patches to merge. Because the tolerance scales with the residual spreads, high residual spread can also make over-merging more likely. Inspect the result before using it for spacing analysis.

Coplanarity merging is disabled when its threshold is zero and is skipped when Fix Orientation is disabled. A family containing only one cluster is handled without attempting a multi-cluster merge.

---

## 5. Results and CloudCompare Fields

After clustering, plane fitting and optional coplanarity merging, DSEPy assigns consecutive positive cluster IDs within each family. Noise and rejected points remain `cl = 0`.

DSEPy writes these final scalar fields to the active CloudCompare cloud:

- `Cluster id (cl)`: final cluster ID; zero means unassigned.
- `A`, `B`, `C`, `D`: fitted plane coefficients.
- `sigma`: spatial plane-residual spread.

DSEPy also retains the original cluster and plane fields used for roughness auditing. The selected algorithm changes the initial labels only; the subsequent plane, merge and output pipeline is shared.

---

## 6. Facet Geometry and Export

Facet creation builds planar mesh objects from valid final clusters and adds them to the CloudCompare database tree. It does not automatically export CAD/GIS files.

Available facet shapes are:

1. **Convex:** Convex hull of the cluster projected onto its fitted plane.
2. **Rectangle:** Rectangle aligned with the principal axes of the projected points and sized to enclose them.
3. **Disk:** Circular boundary centred on the projected cluster, with radius reaching its most distant point.
4. **Ellipse:** Elliptical boundary aligned with the projected principal axes and expanded to enclose the cluster.

Use **Create Cluster Facets** after a successful clustering and plane-fitting run. Optional family and individual-cluster point-cloud copies are controlled separately in Facet Export.

![Wiki_cluster_03_facetas](https://github.com/user-attachments/assets/f93700fc-d7a3-4135-b44d-b740cbebee19)
<p align="center">
  <img style="max-width: 100%; height: auto;" alt="Wiki_cluster_03_facetas" src="https://github.com/user-attachments/assets/f93700fc-d7a3-4135-b44d-b740cbebee19" />
  <br>
  <sub><strong>Figure 3.</strong> CloudCompare 3D visualization displaying the original registered point cloud (left) alongside extracted planar 3D facets grouped by discontinuity families (right).</sub>
</p>

---

## 7. Practical Guidance and Performance

- Run clustering on the intended classified cloud and inspect `Cluster id (cl)` in CloudCompare.
- Start with the default values, then adjust only the parameters for the selected method.
- DBSCAN uses DSEPy's custom KDTree implementation and a single estimated $\epsilon$ per family. HDBSCAN constructs a multi-scale hierarchy and can be substantially slower on large families.
- HDBSCAN runs independently per family. Progress reports identify the current family, but scikit-learn's `fit_predict` call cannot be interrupted internally; cancellation is handled after that fit returns.
- `n_jobs=-1` asks scikit-learn to use all available processors for supported distance calculations. It can increase resource contention and does not guarantee a speed-up on every dataset.
- Avoid treating the two methods' parameter values or cluster results as directly equivalent. Compare them using the same family data, inspect noise and cluster boundaries, and record the selected method and parameters.

---

## References

1. Ester, M., Kriegel, H.-P., Sander, J., & Xu, X. (1996). “A Density-Based Algorithm for Discovering Clusters in Large Spatial Databases with Noise.” *Proceedings of the Second International Conference on Knowledge Discovery and Data Mining (KDD-96)*, 226–231.
2. Campello, R. J. G. B., Moulavi, D., & Sander, J. (2013). “Density-Based Clustering Based on Hierarchical Density Estimates.” *Advances in Knowledge Discovery and Data Mining (PAKDD 2013)*, Lecture Notes in Computer Science, 7819, 160–172. https://doi.org/10.1007/978-3-642-37456-2_14
3. Campello, R. J. G. B., Moulavi, D., Zimek, A., & Sander, J. (2015). “Hierarchical Density Estimates for Data Clustering, Visualization, and Outlier Detection.” *ACM Transactions on Knowledge Discovery from Data*, 10(1), Article 5, 1–51. https://doi.org/10.1145/2733381
4. Riquelme, A. J., Abellán, A., Tomás, R., & Jaboyedoff, M. (2014). “A New Approach for Semi-Automatic Rock Mass Joints Recognition from 3D Point Clouds.” *Computers & Geosciences*, 68, 38–52. https://doi.org/10.1016/j.cageo.2014.03.014
5. scikit-learn developers. “`sklearn.cluster.HDBSCAN` API reference.” https://scikit-learn.org/stable/modules/generated/sklearn.cluster.HDBSCAN.html