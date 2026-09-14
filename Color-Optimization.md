# Normal Vector Colour Optimisation

The **Normal Vector Colour Optimisation** tool in DSE allows users to resolve visual colour discontinuities on subvertical planar structures (dip $\beta \approx 90^\circ$). By applying a temporary 3D rigid rotation matrix $R$ to the normal vectors prior to mapping them into a cylindrical colour space (e.g., HSV, CIELCH, or CIELCHMod), this module eliminates boundary artefacts in stereographic projections and 3D point cloud visualisations without altering the geographic reference of the original structural data.

---

## 1. Accessing the Tool vs. Quick Export

It is important to distinguish between calculating the rotation matrix and applying/exporting the colour coding:

1. **Optimisation Module (`Tools` $\rightarrow$ `Normal Colour Optimisation`)**:
   * Opens the dedicated optimisation window.
   * Computes the optimal rigid rotation matrix $R$ via Genetic Algorithm.
   * Allows manual rotation angle adjustments, interactive plot generation (rotated colored poles and density stereograms), colour map previewing, and point cloud export to CloudCompare.

2. **Quick Export Button (Main GUI - Step 1)**:
   * Located in the **1. Principal poles** tab, under **Codificar 3DPC por color** (Colour Wheel button).
   * **Purpose**: Performs a direct export/re-colouring of the point cloud into CloudCompare using the current colour space and rotation matrix (if previously calculated). It **does not** compute an optimized rotation matrix or open the configuration dialog.

![dse-main-interface](https://github.com/user-attachments/assets/53fe6cf2-13d3-434a-a891-01f9586de62b)
*DSE Main Interface - Accessing Optimisation vs. Quick Export*

---

## 2. Interface and Parameter Reference

The optimisation dialog is structured into parameter setup controls, a real-time colour map preview, a manual/calculated results panel, and an action toolbar.

![dse-optimisation-dialog](https://github.com/user-attachments/assets/077d20f9-b65a-4dbc-9b09-459ca374d9b0)
*Normal Colour Optimisation Dialog Window*

### Optimisation Parameters

| Parameter | Description | Recommended Value |
| :--- | :--- | :--- |
| **Degrees of freedom** | Number of Euler angles $(\theta_1, \theta_2, \theta_3)$ used for the 3D rigid rotation matrix $R$. Select **3** for full spatial rotation. | `3` |
| **Objective function** | Mathematical criterion used by the Genetic Algorithm to penalize poles located near the stereonet boundary ($\beta = 90^\circ$). | `rational_vertical_asymptote` |
| **Subsample (%)** | Percentage of normal vectors sampled from the point cloud to evaluate the objective function. Lower values speed up calculation. | `10` – `25` |
| **Maximum generations** | Convergence limit for the Genetic Algorithm. | `50` – `80` |
| **Population multiplier** | Multiplier defining total GA population size per generation relative to the problem dimension. | `12` |
| **Random seed** | Integer seed for pseudorandom number generation. Leave blank for stochastic runs or specify an integer for reproducible results. | *Blank* |
| **Colour space** | Target color space for vector projection (`HSV`, `CIELCH`, or `CIELCHMod`). | `HSV` / `CIELCHMod` |
| **Value / lightness (0-100)** | Radial saturation limit percentage ($P$) for `CIELCHMod` or global intensity for `HSV`. | `80` |

### Available Colour Spaces

![color-maps-comparison](color-maps-comparison.png)
*Comparison of available cylindrical colour spaces projected onto stereographic space*

* **HSV:** Simple cylindrical projection mapping dip direction $\alpha$ to Hue $H$ and dip angle $\beta$ to Saturation $S$.
* **CIELCH:** Perceptually uniform colour space mapping dip direction to Hue angle $h^\circ$ and dip angle to Chroma $C^*$.
* **CIELCHMod (Modified CIELCH):** A modified CIELCH formulation tailored for structural geology. It introduces a radial saturation threshold $r_{sat} = P / 100$ based on the **Value / lightness** parameter:
  * For normalized dip radii $r \le r_{sat}$, Chroma increases linearly from $0$ to maximum chroma $C_{max}$.
  * For $r > r_{sat}$, Chroma saturates at $C_{max}$.
  * **Advantage:** Concentrates full chromatic variation within a target dip range, maximizing visual discrimination on gentle-to-moderate dips while avoiding gamut clipping at high dip angles.

### Optimisation Results & Manual Angle Editing

* **Calculated Angles Panel:** Displays the Euler rotation angles $(\theta_1, \theta_2, \theta_3)$ in degrees ($^\circ$) and the resulting **Objective value**.
* **Manual Editing:** Users can directly type or edit custom rotation angles into the input fields and click **Apply angles** to evaluate specific rotations without running the Genetic Algorithm.

### Action Toolbar (Bottom Controls)

| Icon / Button | Action | Description |
| :---: | :--- | :--- |
| **1. Compute** | **Run Optimisation** | Executes the Genetic Algorithm to search for optimal Euler rotation angles. |
| **2. Rotated Colored Poles** | **Plot Rotated Poles** | Displays a stereonet of rotated poles rendered with their mapped colours. *(Note: Axes labels are omitted because rotated stereograms represent relative geometry rather than absolute geographic orientations).* |
| **3. Rotated Density** | **Plot Rotated Density** | Displays density contours of the rotated poles on a stereonet without geographic coordinate labels. |
| **4. Export** | **Export Coloured Cloud to CC** | Applies the current colour mapping and exports/updates the coloured point cloud in CloudCompare. |

---

## 3. Mathematical Background

When mapping normal vectors to colour spaces based on dip direction and dip angle, subvertical discontinuities often split across opposite edges of the projection circle due to noise and surface roughness. This produces artificial, high-contrast colour jumps across continuous planar faces.

### Objective Functions

The tool optimizes Euler rotation angles to minimize one of the following penalty formulations:

1. **Rational Function with Asymptote at 91° (Recommended):**
   Imposes an asymptotic penalty as pole dips approach $90^\circ$, shifting the mathematical singularity to $91^\circ$ for numerical stability:
   
   $$OF = \sum_{i=1}^{N} \left[ \frac{1}{91^\circ - \beta_i} - \frac{1}{91^\circ} \right]$$

2. **Potential Functions (Linear / Quadratic):**
   Penalizes steep dips based on power laws weighted by pole density $d_i$:
   
   $$OF = \frac{\sum_{i=1}^{N} (\beta_i^k \cdot d_i)}{\sum_{i=1}^{N} d_i} \quad \text{where } k=1 \text{ (Linear) or } k=2 \text{ (Quadratic)}$$

### Equivalent Dip Angle ($\beta_{eq}$)
To evaluate performance across different functions, objective values are converted into an equivalent average dip angle $\beta_{eq}$:

$$\beta_{eq} = 91^\circ - \frac{1}{\overline{OF} + \frac{1}{91^\circ}}$$

---

## 4. Workflow Step-by-Step

1. **Open the Optimiser**: Navigate to `Tools` $\rightarrow$ `Normal Colour Optimisation`.
2. **Configure Parameters**:
   * Set **Degrees of freedom** to `3`.
   * Choose an **Objective function** (`rational_vertical_asymptote`).
   * Select the target **Colour space** (`HSV`, `CIELCH`, or `CIELCHMod`).
   * Adjust **Subsample (%)** (`10%` to `25%`).
3. **Run Optimization or Set Manual Angles**:
   * Click **Compute** (first toolbar button) to find optimal rotation angles via Genetic Algorithm.
   * *Alternatively:* Manually type known rotation angles into the numerical input fields.
4. **Inspect Results**:
   * Review the real-time **Colour space** preview map.
   * Click **Rotated Colored Poles** or **Rotated Density** to inspect the rotated stereograms.
5. **Export to CloudCompare**: Click the **Export** button (fourth toolbar icon) to transfer the coloured point cloud directly to CloudCompare.

---

## 5. References

* Riquelme, A. J., et al. *Optimisation of 3D point cloud colour mapping based on normal vector orientations*. [doi:10.1016/j.jrmge.2025.12.059](https://doi.org/10.1016/j.jrmge.2025.12.059)
* DSE Official Documentation: [https://personal.ua.es/en/ariquelme/dse-wiki/dse-wiki.html](https://personal.ua.es/en/ariquelme/dse-wiki/dse-wiki.html)