# Methodological Workflow Overview

**DSEpy** provides a complete semi-automatic workflow for rock mass discontinuity analysis on 3D point clouds. It transitions from raw spatial coordinates $(X, Y, Z)$ to structural geomechanical characterisation.

---

## 🔄 Complete Pipeline Diagram

```text
 ┌────────────────────────────────────────────────────────┐
 │            3D Point Cloud + Normals (CC)               │
 └───────────────────────────┬────────────────────────────┘
                             │
                             ▼
 ┌────────────────────────────────────────────────────────┐
 │ Stage 1: Colour Optimisation                           │
 │ • Map normals (Nx, Ny, Nz) to 3D color spaces          │
 │ • Visual orientation mapping (HSV, CIELAB, OKLCH...)   │
 └───────────────────────────┬────────────────────────────┘
                             │
                             ▼
 ┌────────────────────────────────────────────────────────┐
 │ Stage 2: Stereonet Analysis & Pole Identification      │
 │ • Spherical kernel density estimation (KDE)            │
 │ • Locate principal discontinuity set (DS) poles        │
 └───────────────────────────┬────────────────────────────┘
                             │
                             ▼
 ┌────────────────────────────────────────────────────────┐
 │ Stage 3: Discontinuity Set Classification             │
 │ • Angular proximity thresholding (theta)              │
 │ • Scalar field assignment per DS                       │
 └───────────────────────────┬────────────────────────────┘
                             │
                             ▼
 ┌────────────────────────────────────────────────────────┐
 │ Stage 4: Spatial Clustering & Geomechanical Metrics    │
 │ • Normal spacing calculation                           │
 │ • Discontinuity persistence estimation                 │
 │ • Fisher orientation statistics (K parameter)          │
 │ • 3D Facet Mesh extraction in CloudCompare             │
 └────────────────────────────────────────────────────────┘
```

---

## 📋 Detailed Stage Breakdown

### Stage 1: Colour Optimisation
Before statistical classification, DSEpy converts calculated point normal vectors into high-contrast chromatic representations. This allows structural geologists to inspect structural domains, joint sets, and fault planes visually directly on the 3D point cloud model.

### Stage 2: Stereonet Analysis & Pole Extraction
Point cloud normal orientations are projected onto an equal-area (Lambert) lower-hemisphere stereonet. DSEpy applies spherical Kernel Density Estimation (KDE) to automatically highlight concentration peaks, identifying the principal dip and dip direction of each discontinuity set.

### Stage 3: Point Cloud Classification
Each point in the cloud is assigned to a specific Discontinuity Set (DS) based on the angle between its normal vector and the mean set pole. Points exceeding the selected angular tolerance ($\theta_{\text{threshold}}$) are flagged as unclassified/random.

### Stage 4: Spatial Clustering & Facet Extraction
Points belonging to the same orientation set are grouped spatially using distance-based clustering algorithms. DSEpy computes:
* **Normal Spacing ($S$):** Perpendicular distance between individual parallel planes.
* **Persistence & Extent:** Surface area estimation via convex/concave boundary hulls.
* **Facet Meshes:** Individual 3D planar facets exported as mesh objects within CloudCompare.

---

## 📊 Input Data Requirements

| Parameter | Requirement / Value | Notes |
| :--- | :--- | :--- |
| **Entity Format** | CloudCompare Point Cloud (`ccPointCloud`) | Standard point cloud object |
| **Normal Vectors** | $N_x, N_y, N_z$ present | Compute via `Edit > Normals > Compute` |
| **Coordinate System** | Metric scale (meters recommended) | Essential for correct spacing and area values |
| **Point Density** | Uniform density preferred | Subsample large clouds if density varies drastically |

---

## 🔗 Next Steps
* Learn about color mapping algorithms in the [[Color-Optimization]] page.
* See how poles are identified in [[Stereonet-&-Poles]].