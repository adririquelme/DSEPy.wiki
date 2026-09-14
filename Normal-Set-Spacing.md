# 📏 Normal Set Spacing

The calculation of **normal set spacing** in 3D point clouds determines the orthogonal distance between adjacent discontinuity planes within the same joint set. To address the physical reality of rock exposures, **DSEpy** implements two distinct geometric hypotheses.

![Normal Set Spacing Hypotheses](https://ars.els-cdn.com/content/image/1-s2.0-S0013795215002045-gr1.jpg)

*Figure 1: Conceptual representation of normal set spacing models and 3D cluster projection along the mean normal axis (Source: Riquelme et al.).*

---

## 1. Geometric Hypotheses

### Hypothesis 1: Persistent Planes (Virtual Scanline Approach)
* **Core Assumption**: Clusters belonging to the same set are assumed to be **fully persistent**, extending infinitely across the rock mass until they intersect a virtual scanline oriented parallel to the set's average normal vector.
* **Best Use Case**: Ideal for pervasive, continuous discontinuities such as **bedding planes** (*estratificación*) or regional persistent joints.
* **Coplanar Merging Requirement**: Prior to calculation, coplanar clusters that belong to the same physical plane must be merged. Without coplanar merging, fragmented patches of a single fracture would produce artificially small spacing values ($S \to 0$).
* **Geotechnical Considerations**: 
  * Proper joint set classification is critical. 
  * Natural rock features such as **undulations or waviness** can cause individual clusters to exhibit local orientations slightly different from the set's mean plane. 
  * Automated set classification should always be supervised with sound **geotechnical expert judgment** to prevent misattribution of wavy surfaces.

### Hypothesis 2: Non-Persistent Planes (Nearest-Neighbor Approach)
* **Core Assumption**: Discontinuities are assumed to be **non-persistent** (finite patches with limited spatial extent in 3D space).
* **Core Method**: Instead of assuming infinite extension, the algorithm searches for the **nearest adjacent cluster** in 3D space for each active cluster, calculating the orthogonal distance between them along the set's normal axis.
* **Best Use Case**: Ideal for localized, discontinuous joint sets, stepping joints, or impersistent fracture networks.

---

## 2. Statistical Distribution & Output in DSEpy

**DSEpy** calculates and provides graphical representations for **both hypotheses simultaneously**, reporting the mean spacing value ($\bar{S}$) for each approach:

1. **Dual Representation**: Allows direct comparison between persistent (virtual scanline) and non-persistent (nearest-neighbor) assumptions.
2. **Distribution Trend**: As established in classic rock engineering literature (e.g., Priest, Einstein) and consistently observed in empirical 3D point cloud data, spacing values typically follow a **negative exponential distribution**:
   $$f(S) = \lambda e^{-\lambda S}$$
   where $\lambda = \frac{1}{\bar{S}}$ represents the discontinuity frequency along the normal direction.

---

## 3. Workflow Summary

1. **Pre-processing**: Filter noise and execute coplanar merging to group fragmented facets of the same fracture.
2. **Supervised Classification**: Validate set assignments to account for surface undulations.
3. **Execution**: Compute spacing histograms and Kernel Density Estimations (KDE) under both Persistent and Non-Persistent hypotheses.
4. **Export**: Extract mean spacing values ($\bar{S}$), standard deviations, and probability density curves for rock mass rating (RMR/Q-system) input.