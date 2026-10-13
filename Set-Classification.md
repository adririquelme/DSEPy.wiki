# Point Cloud Discontinuity Set Classification

The **Set Classification** module in DSEpy partitions the 3D point cloud into individual Discontinuity Sets (DS) based on the angular proximity between each point's surface normal vector <b>n</b><sub><i>i</i></sub> and the mean normal vectors of the identified principal poles (<b>p</b><sub>1</sub>, <b>p</b><sub>2</sub>, ..., <b>p</b><sub><i>K</i></sub>).

---

## 1. Theoretical Background

### 1.1 Angular Proximity Distance
For every point <i>i</i> in the point cloud with unit normal vector <b>n</b><sub><i>i</i></sub> = (<i>N<sub>x</sub></i>, <i>N<sub>y</sub></i>, <i>N<sub>z</sub></i>), DSEpy evaluates the acute 3D angle <i>θ</i><sub><i>i,k</i></sub> ∈ [0°, 90°] against each principal set pole <b>p</b><sub><i>k</i></sub> (<i>k</i> = 1, 2, ..., <i>K</i>):

$$\theta_{i,k} = \arccos\left( |\mathbf{n}_i \cdot \mathbf{p}_k| \right) \cdot \frac{180^\circ}{\pi}$$

Where:
- <b>n</b><sub><i>i</i></sub> · <b>p</b><sub><i>k</i></sub> represents the dot product between the point normal vector <b>n</b><sub><i>i</i></sub> and the <i>k</i>-th set mean pole vector <b>p</b><sub><i>k</i></sub>.
- Absolute value |·| accounts for normal vector orientation invariance in planar geometry.

---

### 1.2 Point Assignment Rule & Acceptance Cone Concept
A point <i>i</i> is assigned to the principal pole set <i>k</i><sup>*</sup> that minimizes the angular distance, provided the minimum angle does not exceed the user-defined maximum angular tolerance threshold (<i>θ</i><sub>threshold</sub>):

$$k^* = \arg\min_{k \in \{1, \dots, K\}} \theta_{i,k} \quad \text{subject to} \quad \theta_{i,k^*} \le \theta_{\text{threshold}}$$

#### Classification Outcomes:
- **Assigned Point** (<i>k</i><sup>*</sup> ∈ {1, 2, ..., <i>K</i>}): The point belongs to Discontinuity Set <i>J</i><sub><i>k</i><sup>*</sup></sub>.
- **Unclassified Point** (<i>k</i><sup>*</sup> = 0): If <i>θ</i><sub><i>i,k</i><sup>*</sup></sub> > <i>θ</i><sub>threshold</sub> for all principal poles, the point exceeds the maximum allowable orientation dispersion. It is flagged as unclassified background noise and assigned the scalar value `0`.

#### Geometric Interpretation: The Acceptance Cone
The point assignment mechanism can be conceptualized geometrically using an **acceptance cone** centered on each principal pole vector:

<img width="auto" alt="Acceptance cone threshold interpretation" src="https://github.com/user-attachments/assets/4233467c-2883-49e5-83e0-d14edeacba88" />

*Geometric interpretation of the angular threshold (<i>θ</i><sub>threshold</sub>) as an acceptance cone centered on the principal pole mean vector (axis shown in red). Normal vectors lying within the cone aperture are assigned to the corresponding set family, whereas those falling outside remain unclassified.*

As illustrated in the diagram, an acceptance cone is constructed around the central axis defined by the mean normal vector of the principal pole (shown in red). The cone aperture—defined by the angle between its generator line and central axis—corresponds directly to the angular tolerance threshold (<i>θ</i><sub>threshold</sub>). Any point whose normal vector falls inside this acceptance cone is assigned to that principal pole class. Conversely, normal vectors located outside the acceptance cones of all principal poles remain unclassified.

---

### 1.3 CloudCompare Scalar Field Integration
DSEpy attaches the classification results directly to the active point cloud in **CloudCompare (CC)** as a new integer **Scalar Field (SF)** named `DS_family` (or `Discontinuity_Set`):

$$\text{SF}_i = \begin{cases} 
0 & \text{if unclassified / random orientation} \\
1 & \text{if assigned to Set } J_1 \\
2 & \text{if assigned to Set } J_2 \\
\vdots & \vdots \\
K & \text{if assigned to Set } J_K 
\end{cases}$$

This integration allows real-time visual assessment of family boundaries both in stereographic space and on the 3D outcrop surface.

---

## 2. Interactive GUI Workflow in DSEpy

Classification is executed within the **2. DS classification** tab.

<img width="auto" alt="fig1_ds_classification_tab_v02" src="https://github.com/user-attachments/assets/4004e8cd-b417-4d99-94f3-9b6997214866" />

*DSEpy Stage 2 Interface: Set classification parameters and point cloud family distribution summary.*

### Step-by-Step Procedure

1. **Set Angular Threshold (<i>θ</i><sub>threshold</sub>):**
   * Adjust the maximum allowed angle (<i>θ</i><sub>threshold</sub>, typically between 15° and 30°).
   * A smaller angle produces tighter, highly specific set clusters but leaves more points as unclassified (`0`). A larger angle includes more points but risks assigning noisy or transitional surfaces.
2. **Execute Classification:**
   * Click **Classify Point Cloud**. DSEpy computes the angular distances for all points and transfers the resulting scalar field directly to CloudCompare.
3. **Inspect Set Distribution Summary:**
   * Review the classification summary table in DSEpy showing the percentage and total count of points assigned to each discontinuity set (<i>J</i><sub>1</sub>, <i>J</i><sub>2</sub>, ..., <i>J</i><sub><i>K</i></sub>) as well as unclassified points (`0`).

---

## 3. Visual Validation & Diagnostic Stereonets

### 3.1 Poles by Family Stereonet
In addition to 3D cloud rendering, DSEpy provides a dedicated **Poles by Family** stereogram plot. This visual diagnostic tool renders all point cloud poles color-coded according to their assigned discontinuity set family:

<img width="auto" alt="Figure_4_polesbyfamily_v02" src="https://github.com/user-attachments/assets/c07fd168-d41a-4eaf-8224-960951af735b" />

*Stereogram plot showing point cloud poles color-coded by assigned discontinuity family (J1, J2, J3) with unclassified points in grey and mean principal poles marked in yellow.*

#### Diagnostic Advantages:
- **Cluster Dispersion Verification:** Allows immediate evaluation of orientation spread for each joint set (e.g., <i>J</i><sub>1</sub> in blue, <i>J</i><sub>2</sub> in orange, <i>J</i><sub>3</sub> in green).
- **Unclassified Point Inspection:** Unclassified points (<i>k</i><sup>*</sup> = 0, grey points) are clearly visible outside the set boundaries or scattered randomly across the grid.
- **Overlapping Boundary Identification:** Helps detect if the angular threshold (<i>θ</i><sub>threshold</sub>) is too large, causing adjacent joint family clusters to touch or overlap.
- **Principal Pole Alignment:** Mean principal poles are highlighted as yellow labelled markers (<i>J</i><sub>1</sub>, <i>J</i><sub>2</sub>, <i>J</i><sub>3</sub>) at the centroid of each assigned cluster.

---

### 3.2 3D Point Cloud Validation in CloudCompare

Switch to CloudCompare's 3D window and select the active scalar field `DS_family` to verify family assignments directly on the rock mass geometry.

<img width="auto" alt="fig2_cc_classified_cloud_v02" src="https://github.com/user-attachments/assets/f33a634e-8576-4a70-861a-8e66d680a30e" />

*3D Point Cloud in CloudCompare color-coded by the newly generated Discontinuity Set scalar field.*

---

## 4. Filtering Unclassified Points in CloudCompare

Unclassified points (value `0`) represent non-systematic jointing, blast damage, or curved rock surfaces. To isolate classified joint families for downstream analysis or visual presentation:

1. In CloudCompare, select the active point cloud in the **DBTree**.
2. Go to **Edit** $\rightarrow$ **Scalar Fields** $\rightarrow$ **Filter by Value**.
3. Set parameter ranges:
   * **Min:** `1` (excludes unclassified points with value `0`).
   * **Max:** Set to the highest family index (<i>K</i>).
4. Click **OK**. CloudCompare creates a new child point cloud containing only classified discontinuity sets.

<img src="https://github.com/user-attachments/assets/45278cc1-02af-4a68-98ad-4ced4bd254a6" alt="fig3_cc_filter_by_value" width="60%" />

*Filtering unclassified points (value 0) in CloudCompare using the Filter by Value tool.*

---

## 5. Iterative Classification Refinement

If visual inspection in the **Poles by Family** stereonet or CloudCompare reveals misassigned joint planes or poorly defined set boundaries:

1. **Return to DSEpy:** Adjust the angular threshold (<i>θ</i><sub>threshold</sub>) or switch back to tab **1. Principal poles** to refine, add, or delete principal pole orientations.
2. **Re-run Classification:** Click **Classify Point Cloud** again.
3. **Automatic Overwriting:** DSEpy automatically updates and overwrites the scalar field on the active CloudCompare point cloud without requiring manual deletion of previous results.

---

## 6. Interface Parameter Reference

| Parameter | Recommended Value | Description |
| :--- | :--- | :--- |
| **Angular Threshold (<i>θ</i><sub>threshold</sub>)** | `15.0°` – `30.0°` | Maximum angular tolerance between a point normal vector <b>n</b><sub><i>i</i></sub> and the mean set pole vector <b>p</b><sub><i>k</i></sub>. |
| **Scalar Field Name** | `DS_family` | Name assigned to the newly created scalar field attached to the CloudCompare point cloud entity. |
| **Poles Visualisation** | `Poles by Family` | Stereogram rendering mode where individual poles are color-coded according to assigned discontinuity set ID (<i>J</i><sub>1</sub> ... <i>J</i><sub><i>K</i></sub>). |
| **Color Ramp** | `Banded / Custom` | Discrete color scheme used to visually differentiate joint sets <i>J</i><sub>1</sub> ... <i>J</i><sub><i>K</i></sub>. |

---

## 🔗 Next Steps
- Learn about spatial cluster segmentation and 3D facet extraction in [[Clustering-&-Facets]].
- Return to principal pole extraction in [[Stereonet-&-Poles]].