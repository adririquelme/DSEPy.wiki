# Stereonet Analysis & Principal Pole Identification

The **Stereonet Analysis & Principal Pole Identification** module in DSEpy provides the mathematical and statistical foundation for structural orientation analysis. It projects 3D unit normal vectors $\mathbf{n} = (N_x, N_y, N_z)$ onto 2D lower-hemisphere stereograms, evaluates spherical continuous pole density via Kernel Density Estimation (KDE), and extracts the principal orientation peaks (Discontinuity Set poles).

---

## 1. Theoretical Background

### 1.1 Conversion from Normal Vectors to Dip and Dip Direction
Each point in a 3D point cloud with calculated surface normals possesses a unit normal vector $\mathbf{n} = (N_x, N_y, N_z)$. In structural geology, planar orientations are conventionally defined by **Dip Direction ($\alpha \in [0^\circ, 360^\circ]$)** and **Dip Angle ($\beta \in [0^\circ, 90^\circ]$)**.

Assuming lower-hemisphere projection convention ($N_z \le 0$):

$$\alpha = \left( \text{atan2}(N_x, N_y) \cdot \frac{180^\circ}{\pi} + 360^\circ \right) \pmod{360^\circ}$$

$$\beta = \arccos(|N_z|) \cdot \frac{180^\circ}{\pi}$$

When $N_z > 0$ (upper-hemisphere vector), the vector is inverted ($\mathbf{n} \to -\mathbf{n}$) prior to polar conversion to maintain lower-hemisphere consistency.

---

### 1.2 Spherical Projection Types

DSEpy supports the two standard hemispherical projections used in rock mechanics:

1. **Equal-Area Projection (Lambert / Schmidt Net):**
   * **Mathematical Formulation:**
     $$R_{\text{Schmidt}} = \sqrt{2} \cdot \sin\left(\frac{\beta}{2}\right)$$
   * **Characteristics:** Preserves area ratios across the projection disk. A unit area on the sphere covers the exact same area anywhere on the projection. **Essential for density estimation and statistical clustering.**

2. **Equal-Angle Projection (Stereographic / Wulff Net):**
   * **Mathematical Formulation:**
     $$R_{\text{Wulff}} = \tan\left(\frac{\beta}{2}\right)$$
   * **Characteristics:** Preserves angular relationships and conformal shapes (circles on the sphere project as circles). Ideal for geometric constructions and kinematic slope stability analysis (planar, wedge, and toppling failures).

<img width="2439" height="1321" alt="fig2_projections_comparison" src="https://github.com/user-attachments/assets/865af367-312a-4532-b4b4-43cc3938e635" />
*Comparison between (a) Equal-Area / Schmidt and (b) Equal-Angle / Wulff lower-hemisphere projections in DSEpy.*

---

### 1.3 Spherical Kernel Density Estimation (KDE)

Traditional density counting (e.g., Fisher or Schmidt 1% counting grids) introduces grid orientation bias. DSEpy implements continuous **Spherical Kernel Density Estimation** using a von Mises-Fisher (vMF) kernel directly on the unit sphere $S^2$.

Given a dataset of $N$ unit normal vectors $\{\mathbf{n}_1, \mathbf{n}_2, \dots, \mathbf{n}_N\}$, the probability density $\hat{f}(\mathbf{x})$ at any evaluation unit vector $\mathbf{x} \in S^2$ is defined as:

$$\hat{f}(\mathbf{x}) = \frac{1}{N C(\kappa)} \sum_{i=1}^{N} \exp\left( \kappa \cdot (\mathbf{n}_i \cdot \mathbf{x}) \right)$$

Where:
* $\mathbf{n}_i \cdot \mathbf{x}$ is the cosine of the angular distance between normal vector $i$ and evaluation point $\mathbf{x}$.
* $\kappa \ge 0$ is the **concentration parameter** (inversely proportional to kernel bandwidth $\sigma^2$).
* $C(\kappa)$ is the normalization constant defined as:

$$C(\kappa) = \frac{4\pi \sinh(\kappa)}{\kappa}$$

#### Peak Finding & Local Maxima
Density contours are evaluated over a regular spherical grid. Local maxima are identified by detecting grid nodes whose density $\hat{f}(\mathbf{x})$ exceeds all adjacent nodes within a spherical search radius and surpasses a user-defined minimum threshold ($D_{\text{threshold}}$).

---

## 2. Interactive GUI Workflow in DSEpy

The identification and refinement of principal poles take place in the **1. Principal poles** tab.

<img width="1615" height="1219" alt="fig1_stereonet_interface" src="https://github.com/user-attachments/assets/3ee778b9-794a-4388-9f63-e3e48b7861e1" />
*DSEpy Stage 1 Interface: Stereonet visualisation with spherical KDE contours and Principal Poles Summary panel.*

### Step-by-Step Procedure

1. **Select Projection & Display Options:**
   * Choose between **Equal Area (Schmidt)** or **Equal Angle (Wulff)**.
   * Toggle pole visibility, density contour overlays, or color-coded pole representations.
2. **Compute Spherical Density:**
   * Click **Calculate Density** to execute the spherical vMF KDE across the orientation dataset.
3. **Automatic Pole Identification:**
   * Click **Find Principal Poles** to automatically extract peak density centers. The extracted poles are listed in the **Principal Poles Summary** table.
4. **Manual Editing and Refinement:**
   Geologists can manually refine automatic detections using the summary panel controls:
   * **Add Pole:** Manually enter Dip Direction ($\alpha$) and Dip ($\beta$) for known field sets missed by automated peaks.
   * **Delete Pole:** Remove noise artifacts or secondary peaks.
   * **Reorder / Color Assignment:** Reorder family indices (DS1, DS2, DS3...) and customize visual set colors.
5. **Pairwise Angle Matrix Inspection:**
   Inspect inter-set geometry in the **Pairwise Angles** panel to verify angular independence between sets.

---

## 3. Inter-Set Geometry: Pairwise Angles Matrix

The acute angular distance $\theta_{ij} \in [0^\circ, 90^\circ]$ between the mean normal vectors $\mathbf{n}_i$ and $\mathbf{n}_j$ of two principal poles $i$ and $j$ is calculated as:

$$\theta_{ij} = \arccos\left( |\mathbf{n}_i \cdot \mathbf{n}_j| \right) \cdot \frac{180^\circ}{\pi}$$


<img width="1615" height="1219" alt="fig3_pairwise_angles" src="https://github.com/user-attachments/assets/666b403f-1b3f-4ec6-9661-a3392e35536a" />
*Pairwise Angles Table showing inter-set angular distances ($\theta_{ij}$) in degrees.*

* **Geotechnical Significance:** Helps identify orthogonal joint systems ($\theta_{ij} \approx 90^\circ$), conjugate joint pairs ($\theta_{ij} \approx 60^\circ$), or sub-parallel redundant sets ($\theta_{ij} < 15^\circ$) that should be merged.

---

## 4. Interface Parameter Reference

| Parameter | Recommended Value | Description |
| :--- | :--- | :--- |
| **Projection Type** | `Equal Area (Schmidt)` | Target projection model for stereonet rendering and density calculation. |
| **Grid Resolution** | `1.0°` – `2.0°` | Angular spacing of evaluation grid on $S^2$ for density contours. |
| **KDE Concentration ($\kappa$)** | `20` – `50` | Controls kernel smoothing. Higher $\kappa$ sharpens narrow peaks; lower $\kappa$ merges adjacent peaks. |
| **Density Threshold (%)** | `5%` – `10%` | Minimum relative density required to acknowledge a local peak as a valid principal pole. |
| **Maximum Poles** | `5` – `8` | Upper limit for automatically detected principal discontinuity sets. |

---

## 🔗 Next Steps
* Learn about point cloud set classification in [[Set-Classification]].
* Learn about spatial cluster analysis and 3D facet extraction in [[Clustering-&-Facets]].