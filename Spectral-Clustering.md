# Spectral Clustering of Discontinuity Sets

**Tools → Spectral Clustering…**

## 1. What it does

The *Spectral Clustering* tool groups the **poles** (unit normal vectors) of a point cloud into **discontinuity sets** (families), without having to draw the sets by hand on the density plot. For every set, it returns:

- the number of poles and the percentage of the total,
- the **mean orientation** (dip direction / dip of the plane, and trend / plunge of its pole),
- a stereonet in which every pole is coloured by its set and the centroid of each set is marked with a star.

It is an **exploratory and objective alternative** to the manual definition of the principal poles in Step 1: it can suggest how many sets exist and where their centres are, and the result can be compared with the density maxima.

<img width="auto" alt="Spatial_Clustering_GUI" src="https://github.com/user-attachments/assets/758edc2b-dc0e-4e54-acb3-5f9c1fff0612" />

*Figure 1. Spectral Clustering window: analysis space, parameters, legend options and results table.*

---

## 2. Scientific background

The tool implements the method proposed by **Jimenez-Rodriguez & Sitar (2006)**:

> Jimenez-Rodriguez, R., Sitar, N. (2006). *A spectral method for clustering of rock discontinuity sets*. International Journal of Rock Mechanics and Mining Sciences, 43(6), 1052–1061.

Conventional clustering (e.g. K-means on the poles) works well for compact, roughly spherical groups, but discontinuity orientations are **axial data** (a plane has two opposite normals) and sets can be elongated or have different densities. The spectral method handles this by working with the *similarity between poles* instead of their raw coordinates.

### 2.1 Algorithm

Let $\mathbf{x}_i$ be the unit pole vectors ($N$ poles).

1. **Distance between orientations.** Poles are axial, so the sign of the vector is irrelevant:

   $$d_{ij}^2 = 1 - (\mathbf{x}_i \cdot \mathbf{x}_j)^2$$

   This is $0$ for identical or opposite normals and $1$ for perpendicular ones.

2. **Affinity matrix.** A Gaussian kernel converts distances into similarities:

   $$A_{ij} = \exp\left( -\frac{d_{ij}^2}{2\sigma^2} \right), \quad A_{ii} = 0$$

3. **Normalisation.** With $D$ being the diagonal matrix of row sums of $A$:

   $$L = D^{-1/2} A D^{-1/2}$$

4. **Eigendecomposition.** The eigenvalues of $L$ are sorted in descending order, and the $K$ leading eigenvectors are stacked as columns in a matrix $\mathbf{U}$. Each row of $\mathbf{U}$ is normalised to unit length.

5. **Number of sets $K$.** If the user does not provide it, it is chosen automatically:
   - **eigengap**: $K$ is the value with the largest jump between consecutive eigenvalues, $\lambda_k - \lambda_{k+1}$.
   - **silhouette**: the clustering is computed for $K = 2, \dots, K_{\max}$ and the $K$ with the best silhouette score is kept.

6. **Clustering in spectral space.** The rows of $\mathbf{U}$ are clustered with $K$-means (10 random restarts). Each pole inherits the label of its row.

7. **Mean orientation of each set.** The mean of a set is the **dominant eigenvector of the orientation tensor**:

   $$T = \sum_i \mathbf{x}_i \mathbf{x}_i^T$$

   of its poles. This is the correct axial mean: it does not depend on the sign of the vectors, and it is not affected by poles pointing to opposite hemispheres.

### 2.2 Why is it useful for discontinuity sets?

- Poles of one set that form an elongated or curved cluster remain connected through the affinity matrix, so they are not split.
- It does not require initial seeds placed by the user.
- The eigenvalue spectrum gives an objective hint about how many sets exist.

---

## 3. How it is applied in DSE

Point clouds contain hundreds of thousands or millions of normals, but the affinity matrix is $N \times N$ (memory and time grow with $N^2$). DSE therefore applies the method in two stages:

1. A subset of at most *Maximum points in spectral step* poles is drawn **at random** (uniformly, without repetition and with a fixed seed, so the result is reproducible). The spectral clustering is applied to this subset.
2. Every remaining pole is assigned to the set whose mean axis is closest, i.e. with the largest $|\mathbf{x} \cdot \mathbf{m}|$.
3. The mean orientation of each set is **recomputed using all the poles**, not only the subset.

If the cloud has fewer poles than the limit, all of them are used and no subsampling takes place.

Before the analysis, DSE:

- reads the normals of the selected cloud and discards invalid or zero-length ones,
- normalises them to unit length,
- flips them to the lower hemisphere (poles are axial).

### 3.1 Original or rotated space

If the **Normal Colour Optimisation** has been run and a rotation matrix exists, the analysis can be done in two spaces, selected in the drop-down list at the top of the window:

| Space | Poles used | Stereonet |
|---|---|---|
| **Original space** | Normals as measured | With compass labels (N, E, S, W) |
| **Rotated space** | Normals multiplied by the optimised rotation matrix | **Without labels**, because the axes no longer correspond to geographic directions |

The *Rotated space* option is only available when a rotation matrix exists.

> **Important:** the orientations of the centroids shown in the table and in the legend are **always reported in the original space**. For an analysis in rotated space, the inverse rotation is applied to the centroid before reading its dip direction / dip, so the values can be compared directly with field data and with the rest of DSE.

---

## 4. Input parameters

| Parameter | Default | Description |
|---|---|---|
| **Analysis space** | Space selected in the main window | *Original space* or *Rotated space* (see 3.1). |
| **Sigma ($\sigma$)** | 0.12 | Scale of the affinity between poles ($\sigma$). |
| **Number of sets $K$** | empty (automatic) | Number of sets to extract. If empty, $K$ is selected automatically. |
| **Automatic $K$ method** | eigengap | `eigengap` or `silhouette`. Only used if $K$ is empty. |
| **Maximum $K$ (automatic)** | 8 | Largest $K$ considered in the automatic selection (minimum 2). |
| **Maximum points in spectral step** | 3000 | Maximum number of poles (randomly selected) used to build the affinity matrix. |
| **Show legend** | on | Shows or hides the legend on the stereonet. |
| **Include centroid orientation in legend** | on | Adds the dip direction / dip of every centroid to the legend. Only available when the legend is shown. |

### 4.1 Recommended values

**Sigma ($\sigma$)**
- The reference paper recommends **0.10 – 0.15**; the default is **0.12**.
- **Smaller $\sigma$** ($\approx 0.10$): similarity decays quickly, so sets are separated more strictly. If it is too small, a single set may be split into two.
- **Larger $\sigma$** ($\approx 0.15$): neighbouring poles are merged more easily. If it is too large, two close sets may be merged.
- Practical rule: *increase* $\sigma$ if one set appears divided; *decrease* it if two sets appear merged.

**Number of sets $K$**
- If you already know the number of sets from the density plot (typically **3–5** in rock slopes), enter it. This is the most robust option.
- If you leave it empty, start with **eigengap**, which is fast. Use **silhouette** when the data are noisy or the eigengap gives a doubtful result; it is slower because it computes the clustering for every $K$.
- The *silhouette* value shown in the status line (close to 1 = well separated sets) helps to compare different runs.

**Maximum $K$**
- 8 is a safe upper bound. Most rock slopes have between 3 and 6 sets. Lower values speed up the *silhouette* method.

**Maximum points in spectral step**
- **2000 – 4000** is usually enough to detect the sets reliably.
- Larger values give a denser sampling but are slower and need much more memory (cost $\propto N^2$). The eigendecomposition of a $3000 \times 3000$ matrix takes a few seconds; $10000 \times 10000$ may take minutes and several GB of RAM.
- If the cloud contains a small set with few poles, a larger value reduces the chance of missing it in the random subset.

**Legend options**
- The legend may cover part of the stereonet. Hide it, or remove the centroid orientation, to save space. The orientations are always available in the table.

---

## 5. Results

When *Calculate* is pressed, a progress window is shown (it can be cancelled), and then:

### 5.1 Status line

Summary of the run: number of sets **$K$**, **$\sigma$**, the **silhouette** score, the number of poles used (and how many in the spectral step) and the analysis space.

### 5.2 Results table

One row per set:

| Column | Meaning |
|---|---|
| **Set** | Set identifier (S1, S2, …) |
| **Count** | Number of poles assigned to the set |
| **%** | Percentage of the total number of poles |
| **Dip direction / Dip** | Mean orientation of the **plane** (original space) |
| **Pole trend / Pole plunge** | Mean orientation of the **pole** (original space) |

The same information is written to the execution log.

### 5.3 Stereonet

A stereonet is opened with:

- the poles coloured by set (poles are drawn with the projection chosen in the main window),
- a **star** and a label (S1, S2, …) at the centroid of each set,
- an optional legend with the set number and the centroid orientation,
- the cursor read-out of dip direction and dip.

The stereonet has compass labels in the original space and no labels in the rotated space.

<img width="auto" alt="Spatial_Clustering_Stereonet" src="https://github.com/user-attachments/assets/7ffd84a0-300b-4d4f-88f1-3c5b493bd60b" />

*Figure 2. Example of poles grouped into discontinuity sets. Stars mark the centroid of every set.*

---

## 6. Tips and limitations

- The result is **a proposal**: compare it with the density plot and with the geological knowledge of the site. If a set is split or two sets are merged, adjust $\sigma$ or fix $K$ manually.
- The clustering is based **only on orientation**, not on spatial position. Parallel discontinuities from different parts of the slope will belong to the same set. For the spatial grouping of facets, use *Step 3: Spatial Clustering*.
- Poles near the boundary between two sets are always assigned to one of them; the percentage of such poles depends on $\sigma$.
- The subsampling uses a fixed seed, so repeating the analysis with the same parameters gives the same result.
- The method requires **scikit-learn**.

---

## 7. Reference

Jimenez-Rodriguez, R., & Sitar, N. (2006). A spectral method for clustering of rock discontinuity sets. *International Journal of Rock Mechanics and Mining Sciences*, 43(6), 1052–1061. https://doi.org/10.1016/j.ijrmms.2006.02.003