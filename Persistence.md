Determining discontinuity persistence from 3D point clouds is based on identifying planar patches (clusters) and calculating their bounding dimensions[cite: 2, 3].

## 1. Coplanarity Criterion and Cluster Merging

To determine whether multiple scattered or intermittent clusters belong to the same discontinuity plane, their mathematical coplanarity is evaluated prior to geometric calculation[cite: 3]:

* **Coplanarity Condition**: Two clusters sharing the same orientation (defined by the unit normal vector $(A, B, C)$) are considered coplanar if they satisfy[cite: 3]:
  $$k \times (\sigma_1 + \sigma_2) \ge |D_1 - D_2|$$
  where $D_1$ and $D_2$ represent the orthogonal distances of each plane to the origin, $\sigma_1$ and $\sigma_2$ are the standard deviations of point-to-plane distances for each cluster, and $k$ is a user-defined tolerance factor[cite: 3].
* **Cluster Merging**: When this condition is met, coplanar clusters are merged into a single continuous geometric entity[cite: 2, 3]. Following Mauldon's (1994) approach, assuming that intermittent coplanar discontinuities form a single unified persistent surface is a conservative and safe assumption for rock mass mechanical analysis[cite: 3].

## 2. Coordinate Transformation and Convex Hull

Once coplanar clusters within a set are merged, a rigid rotation is performed using a matrix $R(\beta, \alpha)$ aligned with the dip ($\beta$) and dip direction ($\alpha$) of the discontinuity set[cite: 3]:

* **Local Coordinate System ($O'X'Y'Z'$)**[cite: 2, 3]:
  * $O'X'$ represents the **dip direction**[cite: 2, 3].
  * $O'Y'$ represents the **strike direction**[cite: 2, 3].
  * $O'Z'$ represents the unit normal vector to the discontinuity plane[cite: 2, 3].
* **Convex Hull Construction ($C_h$)**: Points from the merged set are projected onto the $O'X'Y'$ plane to compute the convex bounding polygon (*Convex Hull*) encompassing all coplanar clusters[cite: 2, 3].

## 3. Extracted Persistence Metrics

From the Convex Hull polygon generated for the coplanar clusters, four main quantitative parameters are extracted[cite: 2, 3]:

* **Persistence in Dip Direction ($P_{\text{dip}}$)**: 
  $$P_{\text{dip}} = x'_{\max} - x'_{\min}$$
  Measures the maximum extent in the dip direction[cite: 2, 3].
* **Persistence in Strike Direction ($P_{\text{strike}}$)**: 
  $$P_{\text{strike}} = y'_{\max} - y'_{\min}$$
  Measures the maximum extent in the strike direction[cite: 2, 3].
* **Maximum Chord ($P_{\text{max}}$ / Max Chord)**:
  $$P_{\text{max}} = \max \text{length}(C_h)$$
  Maximum linear distance between any two points on the boundary of the Convex Hull encompassing all coplanar clusters[cite: 2, 3].
* **Persistence Area ($Area_{C_h}$)**: 
  $$Area = \text{Area}(C_h)$$
  Total area enclosed by the coplanar Convex Hull[cite: 3].

## 4. GUI Parameters and Output Results

* **Interface Configuration**: Allows adjusting parameters such as distance tolerance (`D tolerance`), minimum spacing (`Minimum spacing`), and bandwidth (`Bandwidth`) to control clustering and topological relationship searches.
* **Density Comparative Analysis**: The tool generates Kernel Density Estimation (KDE) curves comparing the non-persistent hypothesis (*Non-persistent*) against full persistence (*Full persistent*) for each discontinuity set (DS 1, DS 2, DS 3)[cite: 1, 3].
* **Results Table**: Displays detailed source clusters (*Source clus*) and related clusters (*Related clu*), their corresponding planes, inter-plane spacing, and associated $D$ values[cite: 1].