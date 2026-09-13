# Normal Vector Colour Optimisation

The **Normal Vector Colour Optimisation** tool in DSE allows users to resolve visual colour discontinuities on subvertical planar structures (dip $\beta \approx 90^\circ$). By applying a temporary 3D rigid rotation to the normal vectors prior to mapping them into a cylindrical colour space (e.g., HSV or CIELCH), this module eliminates boundary artefacts in stereographic projections and 3D point cloud visualisations without altering the geographical reference of the structural data.

---

## 1. Accessing the Tool

The colour optimisation dialog can be accessed from the main interface in two ways:

1. **Main Menu**: Navigate to `Tools` $\rightarrow$ `Normal Colour Optimisation` (or `Herramientas` $\rightarrow$ `Optimización de color`).
2. **Control Panel**: In the **1. Principal poles** tab, under the **Codificar 3DPC por color** section, click the **Colour Wheel** button.

![dse-main-interface](https://github.com/user-attachments/assets/53fe6cf2-13d3-434a-a891-01f9586de62b)
*DSE Main Interface - Accessing Colour Optimisation*

---

## 2. Interface and Parameter Reference

The optimisation dialog is divided into configuration parameters, a real-time colour map preview, a manual/calculated results panel, and a dedicated bottom action toolbar.

![dse-optimisation-dialog](https://github.com/user-attachments/assets/077d20f9-b65a-4dbc-9b09-459ca374d9b0)
*Normal Colour Optimisation Dialog Window*

### Optimisation Parameters

| Parameter | Description | Recommended Value |
| :--- | :--- | :--- |
| **Degrees of freedom** | Number of Euler angles $(\theta_1, \theta_2, \theta_3)$ used for the 3D rigid rotation matrix $R$. Select **3** for complete spatial rotation. | `3` |
| **Objective function** | Mathematical criterion used by the Genetic Algorithm to penalize poles located near the stereonet boundary ($\beta = 90^\circ$). | `rational_vertical_asymptote` |
| **Subsample (%)** | Percentage of normal vectors sampled from the point cloud to evaluate the objective function. Lower values speed up calculation significantly. | `10` – `25` |
| **Maximum generations** | Convergence limit for the Genetic Algorithm. | `50` – `80` |
| **Population multiplier** | Multiplier defining total GA population size per generation relative to the problem dimension. | `12` |
| **Random seed** | Integer seed for pseudorandom number generation. Leave blank for stochastic runs or specify an integer for reproducible results. | *Blank* |
| **Colour space** | Target color space for vector projection (`HSV`, `CIELCH`, or `CIELCHMod`). | `HSV` / `CIELCHMod` |
| **Value / lightness (0-100)** | Constant intensity or lightness value assigned to generated colors. | `80` |

> **Note on CIELCHMod:** `CIELCHMod` (Modified CIELCH) is a modified variant of the CIELCH cylindrical colour space tailored for DSE. It adjusts lightness and chroma scaling to enhance perceptual uniformity and visual contrast across varying dip and dip directions, reducing colour compression near low-dip angles.

### Colour Space Preview & Optimisation Results

* **Colour Space Figure (Top Right):** Displays a live stereographic preview of the selected colour map (e.g., HSV wheel or CIELCH map). This allows the user to visually inspect how orientations translate into specific RGB colours before applying the transformation.
* **Optimisation Result Panel (Bottom Right):** Displays the calculated Euler rotation angles (**Rotation angle 1**, **Rotation angle 2**, **Rotation angle 3**) in degrees ($^\circ$) and the resulting **Objective value**.
  * **Manual Editing:** These numerical input fields are fully editable. Users can manually type or tweak rotation angles and press **Apply angles** to evaluate custom rotation matrices without re-running the Genetic Algorithm.

### Action Toolbar (Bottom Buttons)

The toolbar at the bottom left provides four primary operational controls:

| Button Icon | Action | Description |
| :---: | :--- | :--- |
| **1. Compute / Optimize** | **Run Optimisation** | Executes the Genetic Algorithm to find the optimal Euler rotation angles based on the selected objective function and parameters. |
| **2. Rotated Colored Poles** | **Plot Rotated Poles** | Displays a stereonet of the rotated normal vector poles rendered with their corresponding mapped colours. *(Note: These rotated stereograms omit geographical coordinate values on the axes because they represent relative geometric distributions rather than absolute geographical directions).* |
| **3. Rotated Density** | **Plot Rotated Density** | Displays a stereonet with contour lines showing the density distribution of the rotated poles. *(Like the colored poles stereogram, no geographical orientation labels are shown).* |
| **4. Export / Apply** | **Export Coloured Cloud to CC** | Applies the generated colour mapping to the 3D point cloud and exports/updates the coloured point cloud directly into CloudCompare. |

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

1. **Launch the Tool**: Open `Normal Colour Optimisation` via `Tools` $\rightarrow$ `Normal Colour Optimisation` or click the Colour Wheel icon in the main panel.
2. **Configure Parameters**:
   * Set **Degrees of freedom** to `3`.
   * Select **Objective function** (e.g., `rational_vertical_asymptote`).
   * Select the target **Colour space** (`HSV`, `CIELCH`, or `CIELCHMod`).
   * Adjust **Subsample (%)** to `25%` (or lower for massive point clouds).
3. **Execute Optimisation**: Click the **Run/Compute** button (axes icon at the bottom-left).
4. **Inspect & Adjust**:
   * Review the live **Colour space** preview wheel.
   * Inspect the calculated **Rotation angles (1, 2, 3)** and **Objective value** in the results panel.
   * *(Optional)* Manually edit any rotation angle in the input fields and click **Apply angles**.
5. **Visualize Rotated Stereograms**:
   * Click **Rotated Colored Poles** to view the rotated pole distribution with mapped colours.
   * Click **Rotated Density** to view the density contours of the rotated poles.
6. **Export to CloudCompare**: Click the **Export** button (fourth toolbar icon) to apply the optimized colour mapping to the 3D point cloud in CloudCompare.

---

## 5. References

* Riquelme, A. J., et al. *Optimisation of 3D point cloud colour mapping based on normal vector orientations*. [doi:10.1016/j.jrmge.2025.12.059](https://doi.org/10.1016/j.jrmge.2025.12.059)
* DSE Official Documentation: [https://personal.ua.es/en/ariquelme/dse-wiki/dse-wiki.html](https://personal.ua.es/en/ariquelme/dse-wiki/dse-wiki.html)