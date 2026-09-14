# Discontinuity Persistence Estimation from 3D Point Clouds

Determining discontinuity persistence from 3D point clouds relies on identifying planar patches (clusters), testing their mathematical coplanarity, and computing bounding geometric envelope metrics [1, 2].

## 1. Coplanarity Criterion and Cluster Merging

To determine whether multiple scattered or intermittent clusters belong to the same discontinuity plane, their coplanarity is evaluated prior to geometric calculations [2]:

* **Coplanarity Condition**: Two clusters sharing a similar orientation (defined by their unit normal vectors) are considered coplanar if they satisfy:

$$k \cdot (\sigma_1 + \sigma_2) \ge |D_1 - D_2|$$

Where:
* $D_1$ and $D_2$ represent the orthogonal distances of each plane to the origin.
* $\sigma_1$ and $\sigma_2$ are the standard deviations of point-to-plane distances for each cluster.
* $k$ is a user-defined tolerance factor.

* **Cluster Merging**: When this condition is met, coplanar clusters are merged into a single continuous geometric entity [1, 2]. Following Mauldon (1994, 1998) [3, 4], assuming that intermittent coplanar discontinuities form a single unified persistent surface is a conservative and safe assumption for rock mass mechanical stability analysis [2].

## 2. Coordinate Transformation and Convex Hull

Once coplanar clusters within a set are merged, a rigid spatial transformation is performed using a rotation matrix $R(\beta, \alpha)$ aligned with the dip ($\beta$) and dip direction ($\alpha$) of the discontinuity set [2].

![Geometric Scheme for Persistence Determination](persistencia_equema_2.pdf)
*Figure 1: Geometric scheme illustrating the global coordinate system $(X, Y, Z)$, local coordinate system $(O'X'Y'Z')$, coplanar cluster projections (Cluster 1, Cluster 2, Cluster 3), and the resulting Convex Hull polygon.*

* **Local Coordinate System ($O'X'Y'Z'$)** [1, 2]:
  * $O'X'$ represents the **dip direction**.
  * $O'Y'$ represents the **strike direction**.
  * $O'Z'$ represents the unit normal vector to the discontinuity plane.
* **Convex Hull Construction ($C_h$)**: Points from all merged coplanar clusters are projected onto the local $O'X'Y'$ plane to compute the convex bounding polygon (*Convex Hull*) encompassing the full spatial extent of the joint plane (Figure 1) [1, 2].

## 3. Extracted Persistence Metrics

From the Convex Hull polygon generated for the coplanar clusters (Figure 1), four main quantitative parameters are extracted [1, 2]:

* **Persistence in Dip Direction ($P_{\text{dip}}$)**:
$$P_{\text{dip}} = x'_{\max} - x'_{\min}$$
Measures the maximum extent along the dip direction [1, 2].

* **Persistence in Strike Direction ($P_{\text{strike}}$)**:
$$P_{\text{strike}} = y'_{\max} - y'_{\min}$$
Measures the maximum extent along the strike direction [1, 2].

* **Maximum Chord ($P_{\text{max}}$)**:
$$P_{\text{max}} = \max \text{length}(C_h)$$
The maximum linear distance between any two vertex points on the boundary of the Convex Hull [1, 2].

* **Persistence Area ($Area_{C_h}$)**:
$$\text{Area} = \text{Area}(C_h)$$
Total surface area enclosed by the coplanar Convex Hull [2].

## 4. Graphical User Interface (GUI) and Output Analysis

The persistence calculation module provides an interactive interface for setting operational parameters and visualizing statistical distributions across joint sets.

![Persistence Module GUI](fig01_4.png)
*Figure 2: Graphical User Interface for the Persistence calculation tool.*

* **GUI Configuration Parameters** (Figure 2):
  * **Family**: Selects specific discontinuity sets (e.g., `DS 1`, `DS 2`) or processes `All` families simultaneously.
  * **D tolerance**: Defines the distance tolerance threshold ($|D_1 - D_2|$) for coplanar merging (e.g., `0.00001`).
  * **Export results to files**: Checkbox to export raw numeric data and topological cluster relationships to external output files.
  * **Calculate**: Triggers the coplanarity evaluation, coordinate rotation, Convex Hull fitting, and parameter extraction routines.

![Persistence Distribution Histograms](fig02_3.png)
*Figure 3: Discontinuity persistence distribution histograms grouped by family.*

* **Statistical Output and Visualization** (Figure 3):
  * Upon computation, the module displays persistence histograms grouped by discontinuity set (e.g., **DS 1**: $n = 33$, $\text{mean} = 1.56\text{ m}$; **DS 2**: $n = 46$, $\text{mean} = 1.45\text{ m}$; **DS 3**: $n = 39$, $\text{mean} = 1.74\text{ m}$).
  * These statistical distributions allow practitioners to analyze persistence variability across structural families and evaluate conservative vs. non-persistent rock mass models [2].

---

## References

1. **Riquelme, A. J., Abellán, A., Tomás, R., & Jaboyedoff, M.** (2014). *A new approach for semi-automatic rock mass discontinuity set identification from 3D point clouds*. Computers & Geosciences, 68, 38-52. [DOI: 10.1016/j.cageo.2014.03.014](https://doi.org/10.1016/j.cageo.2014.03.014)
2. **Discontinuity Characterization Module Documentation** (2024). *3D Discontinuity Persistence Module User & Theoretical Manual*.
3. **Mauldon, A.** (1994). *Relative volume of structural blocks in rock masses*. International Journal of Rock Mechanics and Mining Sciences & Geomechanics Abstracts, 31(2), 127-134. [DOI: 10.1016/0148-9062(94)90466-1](https://doi.org/10.1016/0148-9062(94)90466-1)
4. **Mauldon, A.** (1998). *Estimating mean fracture trace length and circular fracture diameter*. International Journal of Rock Mechanics and Mining Sciences, 35(7), 839-858. [DOI: 10.1016/S0148-9062(98)00007-5](https://doi.org/10.1016/S0148-9062(98)00007-5)