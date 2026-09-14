# 📐 Discontinuity Persistence

**Persistence** defines the two-dimensional extent or physical size of a discontinuity within a rock mass. In 3D point cloud analysis, persistence is evaluated based on the spatial dimension of exposed coplanar patches (*facets/clusters*) on the rock face.

---

## 1. Estimating Persistence in 3D Point Clouds

Because discontinuities observed on outcrop surfaces are constrained by the exposed slope geometry, true persistence is approximated by analyzing the exposed area or trace length of each cluster using geometric metrics:

### A. Equivalent Circular Disk Radius / Diameter
Assuming a circular planar disk model (Baecher model):
* **Cluster Area ($A$)**: Surface area of the bounding polygon (*Convex Hull* or *Alpha Shape*) enclosing the cluster points projected onto their mean plane.
* **Equivalent Radius ($R$)**:
  $$R = \sqrt{\frac{A}{\pi}}$$
* **Equivalent Diameter ($D_{eq}$)**:
  $$D_{eq} = 2 \cdot R = 2 \cdot \sqrt{\frac{A}{\pi}}$$

### B. 3D Trace Length (Bounding Box)
An Oriented Bounding Box (OBB) is fitted to the projected points of the cluster to determine its maximum dimensions:
* **$L_{max}$**: Major dimension of the exposed trace (maximum persistence length).
* **$L_{min}$**: Minor dimension of the exposed trace (exposed width).

---

## 2. Merging Coplanar Facets

In jointed rock masses, a single continuous fracture plane may be interrupted by outcrop topography, creating multiple isolated clusters in the point cloud that belong to the exact same physical discontinuity.

The persistence algorithm evaluates 2D spatial overlapping:

1. **Coplanar Filtering**: Identifies clusters belonging to the same discontinuity set that satisfy coplanarity criteria ($|D_a - D_b| \le \text{tolerance}$).
2. **Polygon Fusion**: Projects the Convex Hulls of adjacent clusters onto their shared plane.
3. **Grouped Area Calculation**: If the bounding polygons overlap or lie within a critical proximity threshold, they are merged into a single geometric entity to recalculate the total area and resulting equivalent diameter.

---

## 3. Statistical Output

Upon completing the analysis, the module provides:
* **Persistence Distributions**: Histograms and Kernel Density Estimation (KDE) curves of equivalent diameters and areas per set (`DS_id`).
* **Characteristic Values**: Mean, median, standard deviation, and $P_{80}$ value (the persistence threshold below which 80% of the sample falls).