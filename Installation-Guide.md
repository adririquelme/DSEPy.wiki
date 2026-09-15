# Installation Guide & Configuration

DSEpy can be installed as a standalone Python package, run directly from source code, or executed via pre-compiled binary releases. This guide covers system prerequisites, step-by-step setup options, CloudCompare integration, and internationalization settings.

---

## 1. System Requirements & Dependencies

Before installing DSEpy, ensure your workstation meets the following hardware and software requirements:

* **Operating System:** Windows 10/11 (64-bit), macOS 12+, or Linux (Ubuntu 20.04+ recommended).
* **Python Environment:** Python 3.9, 3.10, or 3.11 (64-bit).
* **External Software:** [CloudCompare](https://www.cloudcompare.org/) (v2.12 or newer recommended) for interactive 3D point cloud visualization, scalar field inspection, and manual editing.

### Core Python Libraries
DSEpy relies on standard scientific computing libraries:
* `numpy` & `scipy`: Vector mathematics, spatial indexing, and matrix transformations.
* `matplotlib`: 2D stereonet projection rendering, density contours, and color maps.
* `PyQt5` / `PyQt6`: Graphical User Interface execution.
* `open3d` / `laspy` / `plyfile`: 3D point cloud file import and export handling.

---

## 2. Installation Methods

### Option A: Running from Source (Recommended for Developers)

1. **Clone the Repository**:
   ```bash
   git clone [https://github.com/ArIquelme/DSEpy.git](https://github.com/ArIquelme/DSEpy.git)
   cd DSEpy