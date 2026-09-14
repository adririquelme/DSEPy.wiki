# 📏 Normal Set Spacing

The calculation of **normal set spacing** using 3D point clouds is based on determining the orthogonal distance between adjacent planes belonging to the same set of discontinuities, leveraging the three-dimensional geometry of exposed rock patches (*clusters*).

---

## 1. Theoretical and Geometric Foundation

In traditional methods, spacing is measured along a 1D line or borehole (*scanline*). In a 3D point cloud, discontinuities appear as discrete clusters of points scattered in 3D space.

To calculate the normal spacing analytically and objectively, the method establishes the following geometric premises:

1. **Prior Classification**: Each point in the cloud must be previously assigned to a discontinuity set (`DS_id`) and a specific planar cluster (`cluster_id`) using segmentation tools.
2. **Plane Parallelization (Single Normal Vector)**: To prevent distortion caused by local orientation variations or roughness, all planes fitted to clusters of the same set are forced to share the same unit normal vector $(A, B, C)$, corresponding to the mean orientation of that set.
3. **Plane Equation and Position**: The general equation for each plane fitted to a cluster is expressed as:
   $$A \cdot x + B \cdot y + C \cdot z + D = 0$$
   Where $(A, B, C)$ defines the orientation of the set, and the scalar parameter $D$ represents the spatial position of the plane along the normal vector.
4. **Orthogonal Distance Between Planes**: Since all planes in the set are parallel by definition, the perpendicular distance (normal spacing) between two planes with position parameters $D_1$ and $D_2$ is simply:
   $$\text{Normal Spacing} = |D_1 - D_2|$$

---

## 2. 3D Calculation Algorithm

To determine which cluster is physically connected to another in a rock mass (where planes are neither infinite nor continuous), the algorithm evaluates the three-dimensional proximity between the points of each patch:

1. **Cluster Sorting**: All clusters belonging to a set are sorted in ascending order according to their parameter $D$ (creating a sorted list $D_{\text{sorted}}$).
2. **Search Set Definition**: For an active cluster $Q$, a search point set $R$ is created, containing all points of the set except those belonging to $Q$ (and previously processed clusters).
3. **3D Nearest Neighbor Identification**:
   * The 3D Euclidean distance is computed from every point in $Q$ to every point in $R$.
   * The point $p \in R$ with the smallest physical distance to $Q$ is identified.
   * The cluster containing point $p$ ($P_{id}$) is designated as the **connected neighbor cluster**.
4. **Spacing Computation**: The orthogonal normal spacing between cluster $Q$ and its neighbor $P_{id}$ is calculated as $|D_1 - D_2|$.
5. **Iteration**: Cluster $Q$ is removed from the search pool to prevent duplicate or backward links in subsequent steps.
6. **Global Statistics**: Once all clusters in the set are processed, a spacing distribution is generated, determining the mean, mode, range, and Kernel Density Estimation (KDE).

---

## 3. Cluster Adjustment and Alignment

Instrumental noise from 3D scanners or natural surface roughness can cause two exposed patches belonging to the same continuous fracture plane to have slightly different $D$ values ($D_a$ and $D_b$), leading to false parallel spacing.

To prevent this, the method applies an overlap test based on point dispersion relative to the fitted plane:

1. The standard deviation ($\sigma_a$ and $\sigma_b$) of the point-to-plane distances for each cluster is calculated.
2. The co-planarity condition is evaluated:
   $$k \cdot (\sigma_a + \sigma_b) \ge |D_a - D_b|$$
   *(where $k$ is a tolerance parameter, typically $k = 1$)*.
3. If the condition is met, both clusters are treated as part of the same physical discontinuity, redefining $D_b = D_a$, thereby preventing false spacing values.