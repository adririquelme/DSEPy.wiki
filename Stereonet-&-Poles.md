# Stereonet Analysis & Principal Pole Identification

The **Stereonet Analysis & Principal Pole Identification** module in DSEpy provides the mathematical and statistical foundation for structural orientation analysis. It projects 3D unit normal vectors $\mathbf{n} = (N_x, N_y, N_z)$ onto 2D lower-hemisphere stereograms, evaluates continuous pole density via 2D Kernel Density Estimation (KDE), and extracts the principal orientation peaks (Discontinuity Set poles).

---

## 1. Theoretical Background

### 1.1 Conversion from Normal Vectors to Dip and Dip Direction
Each point in a 3D point cloud with calculated surface normals possesses a unit normal vector $\mathbf{n} = (N_x, N_y, N_z)$. In structural geology, planar orientations are conventionally defined by **Dip Direction ($\alpha \in [0^\circ, 360^\circ]$)** and **Dip Angle ($\beta \in [0^\circ, 90^\circ]$)**.

Assuming lower-hemisphere projection convention ($N_z \le 0$):

$$\alpha = \left( \text{atan2}(N_x, N_y) \cdot \frac{180^\circ}{\pi} + 360^\circ \right) \pmod{360^\circ}$$

$$\beta = \arccos(\vert{}N_z\vert{}) \cdot \frac{180^\circ}{\pi}$$

When $N_z > 0$ (upper-hemisphere vector), the vector is inverted ($\mathbf{n} \to -\mathbf{n}$) prior to polar conversion to maintain lower-hemisphere consistency.

---

### 1.2 Hemispherical Projection Types & Stereonet Layout

DSEpy supports three lower-hemisphere projection methods. The custom stereonet grid (*falsilla*) is specifically designed to allow structural geologists to read planar orientations (Dip Direction and Dip Angle) directly from the visual position of each pole on the plot.

1. **Equal-Area Projection (Schmidt Net):**
   * **Mathematical Formulation:**

     $$r_{\text{Equal-area}} = \sqrt{2}\sin\left(\frac{\beta}{2}\right)$$

   * **Characteristics:** Preserves area ratios throughout the stereogram. This property makes it the preferred projection for density estimation, contour generation and statistical orientation analysis.

2. **Equal-Angle Projection (Wulff Net):**
   * **Mathematical Formulation:**

     $$r_{\text{Equal-angle}} = \tan\left(\frac{\beta}{2}\right)$$

   * **Characteristics:** Preserves angular relationships between lines and planes. It is particularly useful for analysing geometrical relationships such as plane intersections and fold geometries.

3. **Equal-Proportion Projection (DSEpy):**
   * **Mathematical Formulation:**

     $$r_{\text{Equal-proportion}} = \frac{\beta}{90^\circ}$$

   * **Characteristics:** Implements a direct linear relationship between Dip Angle and stereogram radius. Each degree of dip corresponds to a constant radial increment, making stereonet interpretation particularly intuitive for engineering applications, teaching and rapid visual assessment.

<img src="https://github.com/user-attachments/assets/865af367-312a-4532-b4b4-43cc3938e635" alt="fig2_projections_comparison" width="100%" />

*Comparison of orientation projections in DSEpy using Equal-Area, Equal-Angle and Equal-Proportion stereographic representations.*

#### Geometrical Interpretation of the Projection Equations

The previous figure illustrates the final appearance of each stereographic projection. The following figures show the geometrical construction used to obtain the stereographic radius $r$ from a pole located on the lower reference hemisphere.

##### Example 1: Pole with Dip Angle $\beta = 45^\circ$

For a pole corresponding to a dip angle of $45^\circ$, each projection method produces a different radial distance from the stereogram centre while representing exactly the same orientation.

<img width="100%" alt="fig2_projection_geometry_beta45" src="https://github.com/user-attachments/assets/47314902-8dbf-4548-9889-33b15cf677fc" />

*Geometrical comparison of Equal-Angle, Equal-Area and Equal-Proportion projections for a pole with* $\beta = 45^\circ$.

For this example:

$$r_{\text{Equal-angle}} = \tan(22.5^\circ) \approx 0.414$$

$$r_{\text{Equal-proportion}} = \frac{45^\circ}{90^\circ} = 0.500$$

$$r_{\text{Equal-area}} = \sqrt{2}\sin(22.5^\circ) \approx 0.541$$

Therefore:

$$r_{\text{Equal-angle}} < r_{\text{Equal-proportion}} < r_{\text{Equal-area}}$$

showing the different radial scaling behaviour of the three projection systems implemented in DSEpy.

##### Example 2: Limiting Case ($\beta = 90^\circ$)

When a pole reaches the maximum possible dip angle, all projection methods place the pole on the stereogram perimeter. This demonstrates that the Equal-Proportion projection remains fully compatible with conventional stereonet geometry while introducing a linear angular-to-radial relationship.

<img src="https://github.com/user-attachments/assets/ce506a3a-96b8-497b-97ee-8710530059b4"
     alt="fig3_projection_geometry_beta90"
     width="100%" />

*Geometrical comparison for* $\beta = 90^\circ$. *All projection methods place the pole on the stereogram boundary.*

For $\beta = 90^\circ$:

$$r_{\text{Equal-angle}} = \tan(45^\circ) = 1$$

$$r_{\text{Equal-area}} = \sqrt{2}\sin(45^\circ) = 1$$

$$r_{\text{Equal-proportion}} = \frac{90^\circ}{90^\circ} = 1$$

Thus, all three projections converge at the stereogram perimeter while maintaining different radial distributions within the interior of the stereogram.

A key characteristic of the Equal-Proportion projection is that equal increments in Dip Angle correspond to equal increments in stereogram radius. Consequently, radial distances can be interpreted directly in angular terms, simplifying the visual estimation of discontinuity orientations while preserving compatibility with conventional lower-hemisphere stereographic representations.

---

### 1.3 Kernel Density Estimation (KDE) & Bin Resolution

Continuous orientation density is calculated using a fast 2D Kernel Density Estimation algorithm (adapted from the bivariate `kde2d` method). The spatial resolution of the evaluation density grid is defined by the **Bins Level ($2^N$)** parameter:

- **Grid Size:** The parameter $N$ sets an evaluation grid of $2^N \times 2^N$ bins across the orientation space.
- **Standard Resolution ($N = 6$):** Generates a $64 \times 64$ grid ($4096$ bins). This is the default setting, offering an optimal balance between computation speed and peak precision.
- **Lower Resolution ($N = 5$):** Generates a $32 \times 32$ grid ($1024$ bins). Useful for smoothing out noisy point cloud datasets or ignoring minor angular variations between closely parallel joint planes.
- **Higher Resolution ($N = 7 \text{ or } 8$):** Generates $128 \times 128$ ($16384$ bins) or $256 \times 256$ ($65536$ bins) grids. Recommended when high precision is required to distinguish two very close orientation peaks on the stereogram.

<img width="auto" alt="Densidad" src="https://github.com/user-attachments/assets/f07444a1-0df6-4bcf-937c-e5a4eb985090" />

<div align="center">
  <p><em>Comparison of spherical pole density estimations across different smoothing parameters (n = 6, 7, and 8). Lower values (e.g., n = 6) apply stronger spatial smoothing, offering higher robustness against point cloud noise, local surface roughness, and orientation scattering. Conversely, higher values (e.g., n = 8) increase angular resolution but become significantly more sensitive to surface roughness and measurement noise, resulting in fragmented density contours.</em></p>
</div>

---

### 1.4 Peak Extraction & Minimum Angular Separation Algorithm

DSEpy extracts principal poles automatically using an iterative angular exclusion strategy:

1. **Extraction of Local Maxima:** The algorithm scans the 2D KDE grid and extracts all local density peaks, sorting them in descending order of relative density.
2. **First Principal Pole ($J_1$):** The global peak with the highest density value is automatically designated as the first Discontinuity Set pole ($J_1$).
3. **Iterative Angular Evaluation:** The algorithm evaluates each remaining peak candidate in order of decreasing density:
   * It calculates the acute 3D angle $\theta$ between the candidate peak's normal vector and the normal vectors of **all previously accepted principal poles** ($J_1, J_2, \dots$).
   * **Acceptance:** If $\theta \ge \theta_{\text{threshold}}$ (**Min Separ. Angle**, typically set to $30^\circ$, or adjusted down to $15^\circ - 20^\circ$ for sub-parallel sets), the candidate peak is accepted as a new principal pole ($J_k$).
   * **Rejection:** If $\theta < \theta_{\text{threshold}}$ with respect to *any* already assigned pole, the candidate peak is rejected as part of an existing set cluster.
4. **Stopping Criterion:** The process repeats until all candidate peaks are evaluated or the user-specified **Maximum Poles ($n$)** limit is reached.

---

### 1.5 Experimental Pole Detection: Spectral Clustering

In addition to the standard KDE-based density peak extraction described above, DSEpy incorporates an experimental pole identification module accessible via **Tools > Spectral Clustering**.

This tool serves as an auxiliary testing framework to explore alternative manifold-learning and graph-based clustering techniques for identifying principal orientation poles. Rather than relying purely on continuous grid density estimation, spectral clustering constructs an orientation affinity matrix from point cloud unit normals to isolate distinct directional groupings.

> 💡 **Note on Usage:** Spectral Clustering is designed as an experimental research feature to complement and support—not replace—the classic KDE density estimation workflow of DSE. For detailed theoretical foundations, parameter tuning, and step-by-step application of this tool, refer to the dedicated wiki page: [[Spectral Clustering|Spectral-Clustering]].

---

## 2. Interactive GUI Workflow in DSEpy

Principal pole identification and editing take place in the **1. Principal poles** tab.

<img src="https://github.com/user-attachments/assets/cb067099-29ee-484d-a035-91d188b8c0ce" alt="fig1_stereonet_interface" width="100%" />

*DSEpy Stage 1 Interface: Stereonet visualisation with continuous density contours and Principal Poles Summary panel.*

### Step-by-Step Procedure

1. **Configure Projection & Algorithm Parameters:**
   * **Pole calculation space:** Choose between `Original cloud` or an optimized rotation space.
   * **Projection:** Select `Equal-area`, `Equal-angle`, or `Equal-proportion`.
   * **Bins Level ($2^N$):** Set grid resolution ($N = 6$ recommended).
   * **Min Separ. Angle (deg):** Define the minimum angular distance threshold $\theta_{\text{threshold}}$ (e.g., $20^\circ - 30^\circ$).
   * **Maximum Poles (n):** Set the maximum number of principal poles to detect automatically.
2. **Review Automatic Detections:**
   * DSEpy automatically computes the density distribution and extracts principal poles, populating the **Principal Poles Summary** table.
   * The table displays Set ID ($J_1, J_2, \dots$), Dip Direction ($^\circ$), Dip ($^\circ$), relative Density (%), Fisher concentration ($K$), and assigned point count ($N$).
   * *(Optional)* Alternatively, you can test automatic pole identification using the experimental Spectral Clustering tool via **Tools > Spectral Clustering**.
3. **Manual Editing and Refinement:**
   Geologists can manually refine automatic detections using the lower control buttons:
   * **Add Custom Pole:** Enter manual Dip Direction and Dip values to insert known field sets.
   * **Delete Pole:** Remove noise or secondary non-systematic peaks.
   * **Reorder Sets:** Move sets up or down to adjust family indexing.
4. **Inspect Inter-Set Geometry:**
   Switch to the **Pairwise angles** tab to evaluate inter-set angular relationships.

---

## 3. Inter-Set Geometry: Pairwise Angles Matrix

The acute angular distance $\theta_{ij} \in [0^\circ, 90^\circ]$ between the mean normal vectors $\mathbf{n}_i$ and $\mathbf{n}_j$ of two principal poles $i$ and $j$ is calculated as:

$$\theta_{ij} = \arccos\left( \vert{}\mathbf{n}_i \cdot \mathbf{n}_j\vert{} \right) \cdot \frac{180^\circ}{\pi}$$

<img src="https://github.com/user-attachments/assets/666b403f-1b3f-4ec6-9661-a3392e35536a" alt="fig3_pairwise_angles" width="100%" />

*Pairwise Angles Table showing inter-set angular distances* ($\theta_{ij}$) *in degrees.*

- **Geotechnical Significance:** Helps identify orthogonal joint systems ($\theta_{ij} \approx 90^\circ$), conjugate joint pairs ($\theta_{ij} \approx 60^\circ$), or redundant sub-parallel sets ($\theta_{ij} < 15^\circ$) that should be merged before classification.

---

## 4. Interface Parameter Reference

| Parameter | Options / Recommended | Description |
| :--- | :--- | :--- |
| **Pole calculation space** | `Original cloud` / `Optimised` | Coordinate system used for pole calculation (geographic vs. rotated). |
| **Colour space** | `HSV`, `CIELAB`, `OKLCH`... | Color space used for mapping 3D normals onto the point cloud model. |
| **Value / lightness** | `0` – `100` (Default: `80`) | Lightness/value intensity parameter for 3D point cloud color mapping. |
| **Projection** | `Equal-area` / `Equal-angle` / `Equal-proportion` | Mathematical projection method used for rendering stereonets and density grids. |
| **Bins Level ($2^N$)** | `6` ($64 \times 64$ grid) | Grid resolution exponent for 2D KDE. Use `5` ($32 \times 32$) to smooth noise, or `7`–`8` ($128 \times 128$ / $256 \times 256$) for fine detail. |
| **Min Separ. Angle (deg)** | `20.0°` – `30.0°` | Minimum angular distance ($\theta_{\text{threshold}}$) required between distinct principal pole peaks. |
| **Maximum Poles (n)** | `5` – `7` | Maximum number of discontinuity set poles ($J_k$) to automatically extract. |
| **Density Style** | `Contour lines` | Visual style for rendering density contours on the stereogram. |
| **Show stereonet labels** | `Checked` | Toggles orientation degree labels on the stereogram perimeter and grid. |

---

## 📚 References

- **ISRM** (1978). Suggested methods for the quantitative description of discontinuities in rock masses. *International Journal of Rock Mechanics and Mining Sciences & Geomechanics Abstracts*, 15(6), 319–368. https://doi.org/10.1016/0148-9062(78)91472-9
- **Lisle, R. J., & Leyshon, P. R.** (2004). *Stereographic projection techniques for geologists and civil engineers* (2nd ed.). Cambridge University Press.
- **Priest, S. D.** (1985). *Hemispherical projection methods in rock mechanics*. George Allen & Unwin. ISBN: `0-04-622007-0`.

<details>
<summary>📋 View full bibliographic entries and BibTeX</summary>

### 1. ISRM (1978)

| Field | Details |
| :--- | :--- |
| **Author** | ISRM Commission on Standardization of Laboratory and Field Tests |
| **Title** | Suggested methods for the quantitative description of discontinuities in rock masses |
| **Journal** | International Journal of Rock Mechanics and Mining Sciences \& Geomechanics Abstracts |
| **Volume / Pages** | Vol. 15, pp. 319–368 |
| **Publication Year** | 1978 |
| **Publisher** | Pergamon Press Ltd |
| **DOI** | 10.1016/0148-9062(78)91472-9 |

```bibtex
@article{ISRM1978,
  author    = {{ISRM}},
  title     = {Suggested methods for the quantitative description of discontinuities in rock masses},
  journal   = {International Journal of Rock Mechanics and Mining Sciences \& Geomechanics Abstracts},
  volume    = {15},
  number    = {6},
  pages     = {319--368},
  year      = {1978},
  publisher = {Pergamon Press},
  doi       = {10.1016/0148-9062(78)91472-9}
}
```

---

### 2. Lisle & Leyshon (2004)

| Field | Details |
| :--- | :--- |
| **Authors** | Richard J. Lisle, Peter R. Leyshon |
| **Title** | Stereographic projection techniques for geologists and civil engineers |
| **Edition** | 2nd Edition |
| **Publication Year** | 2004 |
| **Publisher** | Cambridge University Press |
| **ISBN-13** | 978-0-521-53582-3 |

```bibtex
@book{Lisle2004,
  author    = {Lisle, Richard J. and Leyshon, Peter R.},
  title     = {Stereographic projection techniques for geologists and civil engineers},
  edition   = {2nd},
  publisher = {Cambridge University Press},
  year      = {2004},
  isbn      = {978-0-521-53582-3}
}
```

---

### 3. Priest (1985)

| Field | Details |
| :--- | :--- |
| **Author** | Stephen Donald Priest |
| **Title** | Hemispherical projection methods in rock mechanics |
| **Publication Year** | 1985 |
| **Publisher** | George Allen \& Unwin |
| **ISBN-10** | 0-04-622007-0 |
| **LCCN** | 84-11182 |
| **LCC Call Number** | TA706 .P74 1985 |

```bibtex
@book{Priest1985,
  author    = {Priest, Stephen Donald},
  title     = {Hemispherical projection methods in rock mechanics},
  publisher = {George Allen \& Unwin},
  year      = {1985},
  isbn      = {0-04-622007-0}
}
```

</details>

---

## 🔗 Next Steps
- Explore the experimental pole detection alternative in [[Spectral Clustering|Spectral-Clustering]].
- Learn about point cloud set classification in [[Set-Classification]].
- Learn about spatial cluster analysis and 3D facet extraction in [[Clustering-&-Facets]].