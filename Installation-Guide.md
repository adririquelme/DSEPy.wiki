# Installation & Setup Guide

This guide provides step-by-step instructions for installing and setting up **DSEpy** within **CloudCompare**.

---

## ⚠️ Important Notice: Embedded Python Environment

DSEpy runs directly inside **CloudCompare's embedded Python interpreter**. Running standard terminal commands like `pip install` in Windows installs packages into system Python, **not into CloudCompare's Python environment**.

To ensure DSEpy functions correctly, all required packages must be installed specifically for CloudCompare's Python distribution.

---

## 📋 Prerequisites

1. **CloudCompare** (v2.12 or higher recommended).
2. **CloudCompare Python Plugin** enabled.

---

## 🛠️ Step-by-Step Installation

### Step 1: Identify CloudCompare's Python Executable

1. Launch **CloudCompare**.
2. Open the **Python Console** (or launch the Python plugin).
3. Execute the following code to find the exact file path of CloudCompare's Python executable:

```python
import sys
print("CloudCompare Python Executable Path:")
print(sys.executable)
```

> **Example Output:**  
> `C:\Program Files\CloudCompare\python\python.exe`

---

### Step 2: Install Required Dependencies

Choose **one** of the following two installation methods:

#### Method A: Via Windows Terminal (CMD / PowerShell) — *Recommended*
1. Open Windows Command Prompt (`cmd`) or PowerShell.
2. Run `pip` using the exact executable path obtained in Step 1:

```cmd
"C:\Program Files\CloudCompare\python\python.exe" -m pip install numpy scipy matplotlib Pillow
```

*Optional packages for enhanced performance and visualisations:*
```cmd
"C:\Program Files\CloudCompare\python\python.exe" -m pip install colorcet pyvista
```

#### Method B: Directly Inside CloudCompare's Python Console
Copy and paste the following snippet into CloudCompare's Python console:

```python
import subprocess
import sys

packages = ["numpy", "scipy", "matplotlib", "Pillow"]

print("Installing DSEpy dependencies into CloudCompare...")
subprocess.check_call([sys.executable, "-m", "pip", "install"] + packages)
print("Installation completed successfully!")
```

---

### Step 3: Local Directory Setup

1. Download the latest release from the [GitHub Releases page](https://github.com/adririquelme/DSEpy/releases) or clone the repository:
   ```bash
   git clone [https://github.com/adririquelme/DSEpy.git](https://github.com/adririquelme/DSEpy.git)
   ```
2. Verify that the root folder structure is preserved:

```text
DSEpy/
├── main_gui_v100.py          # Main GUI launcher
├── colour_optimisation.py   # Color mapping algorithms
├── stereonet.py             # Stereonet projection module
├── i18n.py                  # Language translation engine
├── requirements.txt         # Package list
├── icons/                   # UI button icons (.png)
├── locales/                 # i18n translation dictionaries (.json)
└── docs/                    # Offline documentation
```

---

### Step 4: Launching DSEpy in CloudCompare

1. Open **CloudCompare** and load your 3D point cloud entity.
2. Ensure normal vectors ($N_x, N_y, N_z$) are computed (`Edit > Normals > Compute`).
3. Open the **Python Console** in CloudCompare.
4. Execute `main_gui_v100.py`:

```python
import os
script_path = r"C:\Path\To\DSEpy\main_gui_v100.py"
exec(open(script_path, encoding='utf-8').read())
```

---

## 🔍 Verification & Troubleshooting

Upon launch, DSEpy creates a log file named `DSE_execution_log.txt` in your working directory. If you encounter any issues during launch or execution, check this log file or consult the [[Troubleshooting]] page in this Wiki.