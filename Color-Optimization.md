# Normal Vector Colour Optimisation

The **Normal Vector Colour Optimisation** tool in DSE allows users to resolve visual colour discontinuities on subvertical planar structures (dip $\beta \approx 90^\circ$). By applying a temporary 3D rigid rotation matrix $R$ to the normal vectors prior to mapping them into a cylindrical colour space, this module eliminates boundary artefacts in stereographic projections and 3D point cloud visualisations without altering the geographic reference of the original structural data.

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
| **Colour space** | Target color space for vector projection (`HSV`, `CIELAB`, `CIELCH`, `CIELCHMod`, `OKLCH`, or `HSLuv`). | `CIELCHMod` / `OKLCH` |
| **Value / lightness (0-100)** | Radial saturation limit percentage ($P$) for `CIELCHMod` or global lightness/value for `HSV`/`CIELCH`. | `80` |

---

## 3. Detailed Description of Available Colour Spaces

DSE projects normal vectors onto a lower-hemisphere stereographic projection where:
* **Dip Direction ($\alpha \in [0^\circ, 360^\circ]$):** Maps directly to the azimuthal angle $\theta$ (polar coordinate).
* **Dip Angle ($\beta \in [0^\circ, 90^\circ]$):** Maps to the dimensionless radial coordinate $R \in [0, 1]$, defined as $R = \beta / 90^\circ$.

![color-maps-comparison](color-maps-comparison.png)
*Comparison of available cylindrical colour spaces projected onto stereographic space: (a) HSV, (b) CIELAB, (c) CIELCH, (d) CIELCHmod, (e) OKLCH, and (f) HSLuv.*

### (a) HSV (Hue, Saturation, Value)
* **Overview:** Standard cylindrical coordinate transformation of the sRGB space.
* **Mapping:** Dip direction $\alpha$ controls Hue $H \in [0, 1]$, normalized dip radius $R$ controls Saturation $S \in [0, 1]$, and Value $V$ is constant ($0.85$).
* **Characteristics:** Extremely fast to compute, but **perceptually non-uniform**. Human vision perceives yellow and green hues as significantly brighter than blues, introducing non-geological brightness highlights.

### (b) CIELAB (CIE $L^*a^*b^*$)
* **Overview:** A perceptually uniform color space established by the CIE in 1976.
* **Mapping:** Uses Cartesian chromaticity coordinates $(a^*, b^*)$ proportional to $R \cdot \cos(\theta)$ and $R \cdot \sin(\theta)$ with constant Lightness ($L^* = 70.0$).
* **Characteristics:** Eliminates brightness bias by enforcing uniform Euclidean color distances.

### (c) CIELCH (CIE $L^*C^*h^\circ$)
* **Overview:** The polar/cylindrical form of CIELAB.
* **Mapping:** Holds Lightness constant ($L^* = 70.0$), maps dip direction directly to Hue Angle ($h^\circ = \alpha$), and maps dip angle to Chroma ($C^* = R \cdot C_{max}$).
* **Characteristics:** Highly intuitive for stereonets as direction and inclination are decoupled into Hue and Chroma.

### (d) CIELCHmod (Modified CIELCH)
* **Overview:** A custom color space developed specifically for structural geology applications in DSE to resolve subvertical joint sets ($\beta > 70^\circ$).

#### Mathematical Formulation
CIELCHmod introduces a radial saturation threshold $r_{sat} = P / 100 \in (0, 1]$, configured via the **Value / lightness** parameter:

1. **Lightness ($L^*$):** $L^* = 70.0$
2. **Hue Angle ($h^\circ$):** $h^\circ = \alpha$
3. **Modified Chroma ($C^*_{mod}$):**
   $$C^*_{mod}(R) = C_{max} \cdot \min\left( \frac{R}{r_{sat}}, 1.0 \right)$$

* **Operational Effect:** For $R \le r_{sat}$, Chroma increases linearly. For $R > r_{sat}$, Chroma saturates at $C_{max}$ (e.g., $80.0$). This concentrates chromatic variation on gentle-to-moderate dips while maintaining maximum visual contrast across steep discontinuities.

### (e) OKLCH
* **Overview:** Polar representation of the Oklab color model (Ottosson, 2020).
* **Mapping:** Maps dip to Chroma ($C = R \cdot 0.22$) and direction to Hue ($h$).
* **Characteristics:** Delivers state-of-the-art perceptual uniformity. Unlike CIELAB, it completely eliminates hue-shift artifacts (such as blue shifting toward purple as chroma increases), making it ideal for publication figures.

### (f) HSLuv
* **Overview:** A human-friendly adaptation of CIELUV with a normalized sRGB display boundary.
* **Mapping:** Scales saturation relative to the displayable color gamut at lightness $L^* = 70.0$.
* **Characteristics:** Prevents gamut clipping and ensures uniform contrast across all hue directions on standard monitors.

---

### Summary Comparison Table

| Map | Label | Perceptual Uniformity | Outer Border Chroma Behavior | Primary Application in DSE |
| :--- | :---: | :--- | :--- | :--- |
| **HSV** | (a) | Low | Linear ($0 \to 100\%$) | Fast rendering / legacy support |
| **CIELAB** | (b) | High | Linear | Cartesian orientation analysis |
| **CIELCH** | (c) | High | Linear ($0 \to C_{max}$) | Standard polar projection |
| **CIELCHmod** | (d) | High | **Saturates early at $R \ge r_{sat}$** | **Default choice for steep joint sets** |
| **OKLCH** | (e) | **Excellent** | Linear | High-precision scientific graphics |
| **HSLuv** | (f) | High | Gamut-normalized | Screen-consistent cross-platform display |

---

## 4. Optimisation Results & Manual Angle Editing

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

## 5. Mathematical Background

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

## 6. Workflow Step-by-Step

1. **Open the Optimiser**: Navigate to `Tools` $\rightarrow$ `Normal Colour Optimisation`.
2. **Configure Parameters**:
   * Set **Degrees of freedom** to `3`.
   * Choose an **Objective function** (`rational_vertical_asymptote`).
   * Select the target **Colour space** (`CIELCHMod` or `OKLCH`).
   * Adjust **Subsample (%)** (`10%` to `25%`).
3. **Run Optimization or Set Manual Angles**:
   * Click **Compute** (first toolbar button) to find optimal rotation angles via Genetic Algorithm.
   * *Alternatively:* Manually type known rotation angles into the numerical input fields.
4. **Inspect Results**:
   * Review the real-time **Colour space** preview map.
   * Click **Rotated Colored Poles** or **Rotated Density** to inspect the rotated stereograms.
5. **Export to CloudCompare**: Click the **Export** button (fourth toolbar icon) to transfer the coloured point cloud directly to CloudCompare.

---

## 7. References

* Riquelme, A. J., et al. *Optimisation of 3D point cloud colour mapping based on normal vector orientations*. [doi:10.1016/j.jrmge.2025.12.059](https://doi.org/10.1016/j.jrmge.2025.12.059)
* DSE Official Documentation: [Personal UA DSE Wiki](https://personal.ua.es/en/ariquelme/dse-wiki/dse-wiki.html)