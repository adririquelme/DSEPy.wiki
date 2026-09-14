# Spatial Clustering & Facet Extraction

The **Spatial Clustering** module in DSEpy partitions the classified point cloud families into individual 3D structural discontinuity planes (facets). While Stage 2 groups points into orientation families based on normal vector proximity, Stage 3 performs spatial segmentation to isolate individual physical joint surfaces exposed on the 3D rock mass.

---

## 1. Theoretical Background

### 1.1 Density-Based Spatial Clustering (DBSCAN)
Point clouds obtained from photogrammetry or LiDAR represent physical rock mass exposures where individual joint surfaces are spatially separated. To group coplanar points belonging to the same orientation family into distinct physical planes, DSEpy uses **DBSCAN** (Density-Based Spatial Clustering of Applications with Noise). 

DBSCAN is ideal for 3D geostructural analysis because:
* It does not require pre-specifying the number of clusters.
* It can discover clusters of arbitrary 3D shape and extent.
* It effectively identifies and isolates spatial noise points.

Although DBSCAN is the default density-based clustering algorithm in DSEpy, the framework can be extended to alternative spatial clustering algorithms (such as HDBSCAN or region growing).

---

### 1.2 3D Plane Equation Fitting
Once points are grouped into a spatial cluster <i>c</i>, a 3D plane equation is fitted to represent the discontinuity surface geometry:

$$Ax + By + Cz + D = 0$$

Where:
* <b>n</b> = (<i>A</i>, <i>B</i>, <i>C</i>) is the unit normal vector of the fitted plane.
* <i>D</i> is the signed orthogonal distance from the origin (0, 0, 0) to the plane:

$$D = -(A \cdot x_0 + B \cdot y_0 + C \cdot z_0)$$

Where (<i>x</i><sub>0</sub>, <i>y</i><sub>0</sub>, <i>z</i><sub>0</sub>) is the centroid of the cluster point set.

---

## 2. Interactive GUI Workflow in DSEpy

Spatial clustering and plane fitting are executed within the **3. Spatial clustering and plane fitting** tab.



<img src="https://github.com/user-attachments/assets/REPLACE_WITH_FIG01_HASH" alt="DSEpy Stage 3 Interface" width="100%" />
*DSEpy Stage 3 Interface: Spatial clustering parameters (left) and Cluster Planes Summary table (right).*

---

### 2.1 DBSCAN Clustering Parameters

* **K-th Neighbor (<i>K</i>) [Recommended: `4`]:** Specifies the <i>k</i>-nearest neighbor used to construct the distance distribution graph for automated neighborhood scale estimation.
* **Sigma Multiplier (<i>k</i><sub>sigma</sub>) [Recommended: `2.0`]:** Multiplier applied to the standard deviation of local point distances to compute the search radius parameter (<i>ε</i>) for DBSCAN. A value of `2.0` covers ~95% of local spatial dispersion.
* **DBSCAN MinPts [Recommended: `4`]:** Minimum number of neighboring points required within radius <i>ε</i> to form a core dense region.
* **Minimum Cluster Size (ppcluster) [Recommended: `100`]:** Minimum threshold of points required for a cluster to be accepted as a valid structural plane. Clusters containing fewer points are discarded as spatial noise or small blast spalls.

---

### 2.2 Plane Calculation & Refinement Options

* **Coplanarity Merge (<i>k</i><sub>sigmas</sub>) [Recommended: `1.5`]:** 
  * **Concept:** In complex rock mass exposures, a single continuous joint plane may be fragmented into separate point clusters due to vegetation, rock fall, or partial occlusions. Coplanarity merge evaluates adjacent clusters within the same family and merges them if their fitted 3D plane equations lie within a spatial tolerance along the normal axis.
  * **Engineering Importance:** Coplanarity merging is **critical for accurate Set Normal Spacing calculations** downstream. If fragmented patches of the same physical joint surface are treated as separate planes, the calculated discontinuity spacing will be artificially underestimated.
* **Fix Orientation (use pole normal):**
  * **Concept:** When enabled, this option forces all fitted cluster planes within Discontinuity Set <i>J</i><sub><i>k</i></sub> to adopt the exact unit normal vector (<i>A</i>, <i>B</i>, <i>C</i>) of the family's mean principal pole.
  * **Engineering Importance:** Fixing the orientation locks the normal direction across all clusters of a family, isolating parameter <i>D</i> as the sole spatial variable representing parallel plane position. This ensures strict parallel alignment between joint facets during structural analysis.

---

### 2.3 Cluster Sorting Options

The **Sort Clusters by** dropdown defines the ordering criterion used to assign integer IDs (1, 2, 3...) to individual clusters within each discontinuity family:

* **Random:** Assigns cluster indices arbitrarily (a custom seed can be specified in *Random Seed* for reproducibility).
* **Size:** Sorts clusters by total point count (Cluster 1 = largest surface area/point count).
* **Position (<i>D</i> parameter):** Sorts clusters sequentially along the family's normal vector direction based on their orthogonal distance <i>D</i> from the origin.

> **Validation Tip:** Cluster sorting determines the color assignment when viewing the `Cluster id` scalar field in CloudCompare. Sorting by **Position (<i>D</i>)** creates a smooth, rainbow gradient along the thickness of the rock mass, making it easy to visually verify parallel joint bedding and spacing.

---

## 3. 3D Cluster Visualisation in CloudCompare

Upon clicking **Classify Point Cloud** / **Run Spatial Clustering**, DSEpy writes a new integer Scalar Field named `Cluster id` (or `cl`) directly to the active CloudCompare entity.

<img src="https://github.com/user-attachments/assets/REPLACE_WITH_FIG02_HASH" alt="CloudCompare Cluster Scalar Field" width="100%" />
*3D Point Cloud in CloudCompare color-coded by the Cluster id scalar field, displaying individual spatial joint facets.*

---

### 3.1 Cluster Export Options

To facilitate detailed manual inspection of individual joint planes:

* **Export one patch per DS family with Cluster id active:** Exports a unified point cloud for each family with the `Cluster id` scalar field pre-activated for quick scalar filtering in CloudCompare.
* **Create separate cluster clouds:** Generates separate, individual point cloud sub-entities for every detected cluster in the CloudCompare database tree (`DBTree`), allowing individual facets to be toggled, isolated, or measured independently.

---

## 4. Facet Fitting & Geometric Shapes

DSEpy can fit synthetic 3D geometric facet polygons to each isolated spatial cluster. These facets simplify point cloud geometry into clean 3D CAD/GIS surfaces suitable for slope stability modeling, block kinematic analysis, or fracture network generation.

<img src="https://github.com/user-attachments/assets/REPLACE_WITH_FIG03_HASH" alt="CloudCompare Facet Shapes Overlay" width="100%" />
*3D Disk facet shapes fitted to individual spatial clusters and exported directly into CloudCompare.*

---

### 4.1 Supported Facet Shapes

Using the **Facet shape** dropdown, users can choose from four geometry fitting models:

1. **Convex Hull:** Generates a 2D convex polygon bounding the outer perimeter points of the cluster projected onto the fitted plane. Preserves true exposed surface boundaries.
2. **Rectangle:** Fits a minimum bounding rectangle aligned with the principal axes of the point cluster.
3. **Disk:** Fits a circular 3D disk centered at the cluster centroid with a radius equal to the maximum extent of the point cluster.
4. **Ellipse:** Fits an equivalent 3D ellipse reflecting the major and minor axis aspect ratios of the cluster spatial distribution.

When executed, DSEpy automatically organizes the generated facets into structured subfolders grouped by discontinuity family (e.g., `DSE_Cluster_facets_disk_123456/J1`, `/J2`, `/J3`), allowing direct export to 3D CAD formats or civil engineering analysis software.

---

## 5. Interface Parameter Reference

| Parameter | Recommended Value | Description |
| :--- | :--- | :--- |
| **K-th Neighbor (<i>K</i>)** | `4` | Neighbor count used to calculate local point distance graphs. |
| **Sigma Multiplier (<i>k</i><sub>sigma</sub>)** | `2.0` | Multiplier for determining DBSCAN spatial search radius <i>ε</i>. |
| **DBSCAN MinPts** | `4` | Minimum points required to establish a dense cluster core. |
| **Minimum Cluster Size** | `100` | Minimum point threshold for a valid cluster facet. |
| **Coplanarity Merge** | `1.5` | Tolerance threshold (in standard deviations) to merge coplanar patches into a single joint plane. |
| **Fix Orientation** | `Checked` | Forces cluster plane normals to equal the principal set pole orientation vector. |
| **Sort Clusters by** | `Position (D)` or `Size` | Ordering logic used for assigning `Cluster id` values and color ramps. |
| **Facet Shape** | `Disk / Convex` | Geometry type used to reconstruct planar 3D facets for exported joint sets. |

---

## 🔗 Next Steps
* Learn about Set Spacing and Persistence analysis in [[Spacing-&-Persistence]].
* Return to Set Classification in [[Set-Classification]].