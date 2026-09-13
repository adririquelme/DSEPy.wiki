# Normal Vector Colour Optimisation

The **Normal Vector Colour Optimisation** tool in DSE allows users to resolve visual colour discontinuities on subvertical planar structures (dip $\beta \approx 90^\circ$). By applying a temporary 3D rigid rotation to the normal vectors prior to mapping them into a cylindrical colour space (e.g., HSV or CIELCH), this module eliminates boundary artefacts in stereographic projections and 3D point cloud visualisations without altering the geographical reference of the structural data[cite: 1].

---

## 1. Accessing the Tool

The colour optimisation dialog can be accessed from the main interface in two ways:

1. **Main Menu**: Navigate to `Tools` $\rightarrow$ `Normal Colour Optimisation` (or `Herramientas` $\rightarrow$ `Optimización de color`).
2. **Control Panel**: In the **1. Principal poles** tab, under the **Codificar 3DPC por color** section, click the **Colour Wheel** button.

<img width="1162" height="792" alt="dse-main-interface" src="https://github.com/user-attachments/assets/53fe6cf2-13d3-434a-a891-01f9586de62b" />
DSE Main Interface - Accessing Colour Optimisation

---

## 2. Interface and Parameter Reference

The optimisation dialog allows configuring the Genetic Algorithm (GA) parameters, reviewing the stereographic colour space preview in real-time, and applying the calculated Euler rotation angles.

<img width="777" height="742" alt="dse-optimisation-dialog" src="https://github.com/user-attachments/assets/077d20f9-b65a-4dbc-9b09-459ca374d9b0" />
Normal Colour Optimisation Dialog Window

### Optimisation Parameters

| Parameter | Description | Recommended Value |
| :--- | :--- | :--- |
| **Degrees of freedom** | Number of Euler angles $(\theta_1, \theta_2, \theta_3)$ used for the 3D rigid rotation matrix $R$. Select **3** for complete spatial rotation[cite: 1]. | `3`[cite: 1] |
| **Objective function** | Mathematical criterion used by the Genetic Algorithm to penalize poles located near the stereonet boundary ($\beta = 90^\circ$)[cite: 1]. | `rational_vertical_asymptote`[cite: 1] |
| **Subsample (%)** | Percentage of normal vectors sampled from the point cloud to evaluate the objective function[cite: 1]. Lower values speed up calculation significantly[cite: 1]. | `10` – `25`[cite: 1] |
| **Maximum generations** | Convergence limit for the Genetic Algorithm[cite: 1]. | `50` – `80`[cite: 1] |
| **Population multiplier** | Multiplier defining total GA population size per generation relative to the problem dimension. | `12` |
| **Random seed** | Integer seed for pseudorandom number generation. Leave blank for stochastic runs or specify an integer for reproducible results. | *Blank* |
| **Colour space** | Target color space for vector projection (`HSV` or `CIELCH`)[cite: 1]. | `HSV`[cite: 1] |
| **Value / lightness (0-100)** | Constant intensity or lightness value assigned to generated colors[cite: 1]. | `80`[cite: 1] |

---

## 3. Mathematical Background

When mapping normal vectors to colour spaces based on dip direction and dip angle, subvertical discontinuities often split across opposite edges of the projection circle due to noise and surface roughness[cite: 1]. This produces artificial, high-contrast colour jumps across continuous planar faces[cite: 1].

### Objective Functions

The tool optimizes Euler rotation angles to minimize one of the following penalty formulations:

1. **Rational Function with Asymptote at 91° (Recommended):**
   Imposes an asymptotic penalty as pole dips approach $90^\circ$, shifting the mathematical singularity to $91^\circ$ for numerical stability[cite: 1]:
   
   $$OF = \sum_{i=1}^{N} \left[ \frac{1}{91^\circ - \beta_i} - \frac{1}{91^\circ} \right]$$[cite: 1]

2. **Potential Functions (Linear / Quadratic):**
   Penalizes steep dips based on power laws weighted by pole density $d_i$[cite: 1]:
   
   $$OF = \frac{\sum_{i=1}^{N} (\beta_i^k \cdot d_i)}{\sum_{i=1}^{N} d_i} \quad \text{where } k=1 \text{ (Linear) or } k=2 \text{ (Quadratic)}$$[cite: 1]

### Equivalent Dip Angle ($\beta_{eq}$)
To evaluate performance across different functions, objective values are converted into an equivalent average dip angle $\beta_{eq}$[cite: 1]:

$$\beta_{eq} = 91^\circ - \frac{1}{\overline{OF} + \frac{1}{91^\circ}}$$[cite: 1]

---

## 4. Workflow Step-by-Step

1. **Launch the Tool**: Open `Normal Colour Optimisation` via `Tools` or the main window palette button.
2. **Configure Parameters**:
   * Set **Degrees of freedom** to `3`[cite: 1].
   * Select **Objective function** as `rational_vertical_asymptote`[cite: 1].
   * Set **Subsample (%)** to `25%` (or lower for massive datasets)[cite: 1].
3. **Execute Optimisation**: Click the **Run/Compute** icon ($\text{\rlap{$\rightarrow$}\raisebox{2pt}{$\rightarrow$}}$ at the bottom-left).
4. **Apply Transformation**:
   * Inspect the calculated rotation angles ($\theta_1, \theta_2, \theta_3$) and final objective value under **Optimisation result**.
   * Click **Apply angles** to re-colour the point cloud and stereonet.
   * *(Optional)* Angles can be manually edited before clicking **Apply angles**.

---

## 5. References

* Riquelme, A. J., et al. *Optimisation of 3D point cloud colour mapping based on normal vector orientations*. [doi:10.1016/j.jrmge.2025.12.059](https://doi.org/10.1016/j.jrmge.2025.12.059)[cite: 1]
* DSE Official Documentation: [https://personal.ua.es/en/ariquelme/dse-wiki/dse-wiki.html](https://personal.ua.es/en/ariquelme/dse-wiki/dse-wiki.html)