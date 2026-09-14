# Stereonet Analysis & Principal Pole Identification

The **Stereonet Analysis & Principal Pole Identification** module in DSEpy provides the mathematical and statistical foundation for structural orientation analysis. It projects 3D unit normal vectors $\mathbf{n} = (N_x, N_y, N_z)$ onto 2D lower-hemisphere stereograms, evaluates continuous pole density via 2D Kernel Density Estimation (KDE), and extracts the principal orientation peaks (Discontinuity Set poles).

---

## 1. Theoretical Background

### 1.1 Conversion from Normal Vectors to Dip and Dip Direction
Each point in a 3D point cloud with calculated surface normals possesses a unit normal vector $\mathbf{n} = (N_x, N_y, N_z)$. In structural geology, planar orientations are conventionally defined by **Dip Direction ($\alpha \in [0^\circ, 360^\circ]$)** and **Dip Angle ($\beta \in [0^\circ, 90^\circ]$)**.

Assuming lower-hemisphere projection convention ($N_z \le 0$):

$$\alpha = \left( \text{atan2}(N_x, N_y) \cdot \frac{180^\circ}{\pi} + 360^\circ \right) \pmod{360^\circ}$$

$$\beta = \arccos(|N_z|) \cdot \frac{180^\circ}{\pi}$$

When $N_z > 0$ (upper-hemisphere vector), the vector is inverted ($\mathbf{n} \to -\mathbf{n}$) prior to polar conversion to maintain lower-hemisphere consistency.

---

### 1.2 Hemispherical Projection Types

DSEpy supports three lower-hemisphere projection methods. The stereogram layout allows geologists to read the exact spatial orientation (Dip Direction and Dip Angle) of poles directly from their relative position on the grid.

1. **Equal-Area Projection:**
   * **Mathematical Formulation:**
     $$R_{\text{Equal-area}} = \sqrt{2} \cdot \sin\left(\frac{\beta}{2}\right)$$
   * **Characteristics:** Preserves area ratios across the projection disk. Essential for statistical density estimation without areal distortion.

2. **Equal-Angle Projection:**
   * **Mathematical Formulation:**
     $$R_{\text{Equal-angle}} = \tan\left(\frac{\beta}{2}\right)$$
   * **Characteristics:** Preserves angular relationships between planes and vectors.

3. **Equal-Proportion Projection:**
   * **Mathematical Formulation:**
     $$R_{\text{Equal-proportion}} = \frac{\beta}{90^\circ}$$
   * **Characteristics:** A direct linear mapping where the radial distance $R \in [0, 1]$ from the stereogram center is linearly proportional to the Dip Angle $\beta$ (or zenith arc length). This preserves equal radial spacing per degree of dip across the entire grid.

<img src="https://github.com/user-attachments/assets/865af367-312a-4532-b4b4-43cc3938e635" alt="fig2_projections_comparison" width="100%" />
*Comparison of orientation projections in DSEpy.*

---

### 1.3 Kernel Density Estimation (KDE) & Grid Resolution

Continuous pole density is calculated using a 2D Kernel Density Estimation algorithm (adapted from `kde2d`). The spatial resolution of the evaluation grid is governed by the **Bins Level ($2^N$)** parameter:

* **Grid Size:** The parameter $N$ defines a grid of $2^N \times 2^N$ evaluation cells across the orientation space.
* **Standard Resolution ($N = 6$):** A default value of $6$ generates a $64 \times 64$ grid ($4096$ bins), balancing computational speed and resolution.
* **Lower Resolution ($N = 5$):** Generates a $32 \times 32$ grid ($1024$ bins). Useful for smoothing noisy datasets or ignoring minor angular variations between closely spaced plane orientations.
* **Higher Resolution ($N = 7 \text{ or } 8$):** Generates $128 \times 128$ ($16384$ bins) or $256 \times 256$ ($65536$ bins) grids. Crucial when high precision is needed to separate two distinct, very close joint set peaks on the stereogram.

---

### 1.4 Automatic Peak Detection & Angular Filtering

Once density is computed across the evaluation grid, principal poles are extracted using a greedy angular exclusion algorithm:

1. **Local Maxima Extraction:** All density peaks (local maxima) across the grid are identified and sorted in descending order of density value.
2. **First Set Peak ($J_1$):** The global peak with the highest density is automatically assigned as the first principal pole ($J_1$).
3. **Iterative Angular Evaluation:** The algorithm evaluates candidate peaks in order of decreasing density:
   * The acute angle $\theta$ between the candidate peak normal vector and **all previously accepted principal poles** ($J_1, J_2, \dots$) is calculated.
   * **Acceptance Condition:** If $\theta \ge \theta_{\text{threshold}}$ (**Min Separ. Angle**, default $20^\circ$–$30^\circ$), the candidate peak is accepted as a new principal pole ($J_k$).
   * **Rejection Condition:** If $\theta < \theta_{\text{threshold}}$, the candidate peak is rejected as belonging to an already identified discontinuity set peak.
4. **Stopping Criterion:** The process continues until no candidates remain or the user-defined **Maximum Poles ($n$)** limit is reached.

---

## 2. Interactive GUI Workflow in DSEpy

Principal pole identification takes place in the **1. Principal poles** tab.

<img src="https://github.com/user-attachments/assets/b645e874-b11c-43dd-b2bd-40239f1396f3" alt="fig1_stereonet_interface" width="100%" />
*DSEpy Stage 1 Interface: Stereonet visualisation with density contours and Principal Poles Summary panel.*

### Step-by-Step Procedure

1. **Configure Projection & Resolution Parameters:**
   * Select the desired projection: **Equal-area**, **Equal-angle**, or **Equal-proportion**.
   * Adjust **Bins Level ($2^N$)** according to point cloud noise and density requirements.
   * Set **Min Separ. Angle (deg)** ($\theta_{\text{threshold}}$) and **Maximum Poles ($n$)**.
2. **Automatic Peak Extraction:**
   * DSEpy automatically evaluates the orientation space and populates the **Principal Poles Summary** table with identified sets ($J_1, J_2, \dots$).
   * The table displays Dip Direction, Dip, relative Density (%), Fisher concentration ($K$), and total assigned points ($N$).
3. **Manual Editing and Refinement:**
   Geologists can refine automatic detections using the lower control buttons:
   * **Add Custom Pole:** Input manual Dip Direction ($\alpha$) and Dip ($\beta$) values to insert field-verified sets.
   * **Delete Pole:** Remove noise or non-systematic peaks.
   * **Reorder Sets:** Rearrange set indices ($J_1, J_2, \dots$).
4. **Pairwise Angle Inspection:**
   Switch to the **Pairwise angles** tab to evaluate inter-set geometry.

---

## 3. Inter-Set Geometry: Pairwise Angles Matrix

The acute angular distance $\theta_{ij} \in [0^\circ, 90^\circ]$ between the mean normal vectors $\mathbf{n}_i$ and $\mathbf{n}_j$ of two principal poles $i$ and $j$ is calculated as:

$$\theta_{ij} = \arccos\left( |\mathbf{n}_i \cdot \mathbf{n}_j| \right) \cdot \frac{180^\circ}{\pi}$$

<img src="https://github.com/user-attachments/assets/666b403f-1b3f-4ec6-9661-a3392e35536a" alt="fig3_pairwise_angles" width="100%" />
*Pairwise Angles Table showing inter-set angular distances ($\theta_{ij}$) in degrees.*

* **Geotechnical Significance:** Identifies orthogonal joint systems ($\theta_{ij} \approx 90^\circ$), conjugate joint sets ($\theta_{ij} \approx 60^\circ$), or redundant sub-parallel sets ($\theta_{ij} < 15^\circ$) that should be merged before classification.

---

## 4. Interface Parameter Reference

| Parameter | Recommended Value | Description |
| :--- | :--- | :--- |
| **Projection** | `Equal-area` | Method used to project 3D normals onto the 2D stereogram (`Equal-area`, `Equal-angle`, or `Equal-proportion`). |
| **Bins Level ($2^N$)** | `6` ($64 \times 64$) | Grid resolution exponent for 2D KDE. Use `5` to smooth noisy data or `7`–`8` to separate very close sets. |
| **Min Separ. Angle (deg)** | `20.0°` – `30.0°` | Minimum angular distance ($\theta_{\text{threshold}}$) required between distinct principal pole peaks. |
| **Maximum Poles (n)** | `5` – `7` | Maximum number of principal poles ($J_k$) extracted automatically. |
| **Density Style** | `Corbes de nivell` | Display mode for continuous density distribution (e.g., Contour lines / Filled contours). |
| **Show stereonet labels** | `Checked` | Toggles orientation degree labels on the stereogram perimeter and grid. |

---

## 🔗 Next Steps
* Learn about point cloud set classification in [[Set-Classification]].
* Learn about spatial cluster analysis and 3D facet extraction in [[Clustering-&-Facets]].