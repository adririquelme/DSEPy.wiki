# Installation Guide & Execution

DSEpy runs directly from the Python source code within CloudCompare's embedded Python runtime. 

This guide covers system prerequisites, step-by-step installation with precise system paths, dependency setup, script execution inside CloudCompare, and internationalization settings.

---

## 1. Prerequisites & Dependencies

Before setting up DSEpy, ensure your workstation meets the following requirements:

- **Host Application:** [CloudCompare](https://www.cloudcompare.org/) **v2.13.2 (Stable)** or **v2.14.beta (or higher)**. Starting from DSEpy v1.0.2, compatibility has been expanded to support CloudCompare v2.13.2 alongside current and upcoming v2.14+ releases.
- **CloudCompare Python Plugin:** Must be enabled during the installation of CloudCompare (ensure the Python plugin option is checked during the setup wizard).

### Core Dependencies
DSEpy requires the following Python libraries installed directly in CloudCompare's Python environment:
- `numpy`: Vector mathematics and array operations.
- `scipy`: Spatial indexing, KD-Trees, and advanced scientific routines.
- `matplotlib`: Stereonet projection rendering, density contours, and colormaps.
- `Pillow`: Image handling and icon processing for the GUI.
- `scikit-learn>=1.3.0`: Spectral clustering algorithms (K-means, silhouette analysis) and HDBSCAN for orientation and spatial clustering.

### Optional Dependencies
- `colorcet`: Additional perceptually uniform scientific colormaps for orientation visualization.
- `pyvista`: Interactive 3D visualization of normal vectors and orientation spheres.

---

## 2. Setup & Execution Steps

### Step 1: Download or Clone DSEpy
Choose one of the following methods to obtain DSEpy and place it in the recommended directory (`C:\CCPlugins\DSEPy`):

* **Option A: Download ZIP (Recommended for most users - No Git required)**
  1. Go to the [DSEpy GitHub Repository](https://github.com/adririquelme/DSEpy).
  2. Click the green **Code** button and select **Download ZIP**.
  3. Extract the contents of the ZIP file directly into `C:\CCPlugins\DSEPy` (create the `C:\CCPlugins` folder if it does not exist). Ensure that `main_gui.py` is located directly at `C:\CCPlugins\DSEPy\main_gui.py`.

* **Option B: Clone via Git (Automated clean clone)**
  If you do not have Git installed on your system, you can download it from [git-scm.com](https://git-scm.com/).
  
  Open Command Prompt (CMD) or PowerShell and run the following commands (this will automatically clean any previous installation folder before cloning):
  ```cmd
  if exist C:\CCPlugins\DSEPy rmdir /s /q C:\CCPlugins\DSEPy
  if not exist C:\CCPlugins mkdir C:\CCPlugins
  cd C:\CCPlugins
  git clone [https://github.com/adririquelme/DSEpy.git](https://github.com/adririquelme/DSEpy.git) DSEPy
  ```

> 💡 **Note:** While `C:\CCPlugins\DSEPy` is the recommended default path, you can place DSEpy in any custom folder. If you use a custom directory, refer to the custom execution methods in **Step 3**.

---

### Step 2: Install Python Dependencies
Since CloudCompare is typically installed in `C:\Program Files\`, installing Python packages requires elevated administrator privileges and closing CloudCompare to prevent file locks.

1. **Close CloudCompare completely** if it is currently running (to prevent `WinError 5` file-locking errors on DLLs).
2. **Open Command Prompt (CMD) or PowerShell as Administrator:**
   * Press `Win + S`, type `powershell` or `cmd`, right-click, and select **Run as administrator**.
3. **Navigate to your DSEpy directory:**
   ```cmd
   cd C:\CCPlugins\DSEPy
   ```
4. **Run the installation command:**

   * **In PowerShell:**
     ```powershell
     & "C:\Program Files\CloudCompare\plugins\Python\python.exe" -m pip install -r requirements.txt --no-warn-script-location --break-system-packages
     ```

   * **In Command Prompt (CMD):**
     ```cmd
     "C:\Program Files\CloudCompare\plugins\Python\python.exe" -m pip install -r requirements.txt --no-warn-script-location --break-system-packages
     ```

> 💡 **Troubleshooting & Installation Notes:**
> * **Externally Managed Environment Error (PEP 668):** Newer CloudCompare 2.14.beta builds manage their embedded Python with `uv` or PEP 668 restrictions. The `--break-system-packages` flag is mandatory to allow `pip` to install packages.
> * **Permission Error / Access Denied (`WinError 5`):** Ensure your console was opened via **"Run as administrator"** and that **CloudCompare is completely closed** (otherwise DLL files like `scipy`/`numpy` will be locked in memory).
> * **PowerShell Syntax Error (`Unexpected token`):** In PowerShell, always include the `&` operator before quoted executable paths.
> * **Custom CloudCompare Path:** If installed in a custom location, locate the executable inside CloudCompare's Python console using:
>   ```python
>   import sys; print(sys.executable)
>   ```

---

### Step 3: Run DSEpy in CloudCompare

1. Open **CloudCompare**.
2. Load your 3D point cloud and ensure it contains **normal vectors**. Normal vectors are required for DSEpy analysis, but they can be computed or acquired using any preferred method:
   * **Standard CloudCompare computation:** **Edit > Normals > Compute**
   * **Plugin estimation:** Hough Transform plugin, RANSAC, or other normal estimation tools.
   * **Imported normals:** Normal vectors pre-calculated and loaded directly with the point cloud file.

3. Depending on your CloudCompare version, handle normal vectors as follows:
   * **CloudCompare v2.14.beta (and upcoming stable releases):** The Python runtime passes normal vectors natively to DSEpy. No extra steps are required.
   * **CloudCompare v2.13.2 (Stable, DSEpy v1.0.2+):** Due to limitations in how the embedded Python runtime in v2.13.2 transfers vector attributes to Python, normal components must be exported to scalar fields before launching DSEpy:
     1. Ensure normal vectors exist on the point cloud.
     2. Convert normal vectors to scalar fields via **Edit > Scalar fields > Export normals to SF(s)** and select all three components (`Nx`, `Ny`, and `Nz`). DSEpy automatically detects these scalar fields and processes them as point normals.

4. Open the **Python Console / Code Editor** from the main toolbar or menu (**Plugins > Python Console**).
5. Launch DSEpy using one of the following methods depending on your workflow preference:

   * **Option A: Python Code Editor Window (GUI File Picker - Recommended for daily use)**
     1. In the Python Code Editor panel, click the **Open File** icon (folder icon).
     2. Browse to your DSEpy directory and select `main_gui.py` (e.g., `C:\CCPlugins\DSEPy\main_gui.py`).
     3. Click the **Run / Play** button to launch DSEpy.
     4. For future sessions, `main_gui.py` will remain saved under **Recent Files** inside the script editor for quick one-click launching.

   * **Option B: One-Line Console Command (Standard default path `C:\CCPlugins\DSEPy`)**
     Paste and run the following line directly in the Python Console:
     ```python
     exec(open("C:/CCPlugins/DSEPy/main_gui.py").read())
     ```

   * **Option C: Custom Path Console Command (Universal execution via `runpy`)**
     If DSEpy is installed in a custom directory, run the following line in the Python Console:
     ```python
     import runpy; runpy.run_path(r"C:\path\to\your\DSEpy\main_gui.py", run_name="__main__")
     ```

---

## 3. Internationalization (i18n) & Language Support

DSEpy features dynamic multi-language support managed through lightweight JSON translation dictionary files stored in the `locales/` directory. The base translation file is **`en.json`** (English), which serves as the reference template for all interface strings, menu items, tooltips, and dialog messages.

### How i18n Works in DSEpy
At application launch, DSEpy scans the `locales/` folder for available `.json` language files. When a user selects a language in the interface preferences:
1. The corresponding translation dictionary is loaded into memory.
2. The UI framework maps text identifiers (keys) to their localized strings (values).
3. If a specific text key is missing from a translated file, DSEpy automatically falls back to the default English string defined in `en.json`.

### Structure of Translation Files
Translation files use standard nested JSON objects representing GUI modules and components. 

> **Important Rule:** When translating, **only edit the values** on the right side of the colon (`:`). **Do not modify the keys** on the left side, as they are hardcoded into the application logic.

```json
{
  "main_window": {
    "title": "DSEpy - Discontinuity Set Extractor",
    "file_menu": "File",
    "tools_menu": "Tools"
  },
  "spatial_clustering": {
    "tab_title": "3. Spatial clustering and plane fitting",
    "k_neighbor_label": "K-th Neighbor (K):",
    "coplanarity_merge_tooltip": "Tolerance multiplier (k_sigmas) to merge coplanar patches into a single plane."
  }
}
```

### Step-by-Step: Adding a New Language
Users and contributors can easily add support for a new language without compiling code or modifying the core repository structure:

1. **Locate the Base File**: Navigate to the `locales/` folder in the root directory of DSEpy and locate `en.json`.
2. **Duplicate & Rename**: Copy `en.json` and rename the new file using the corresponding **ISO 639-1 language code** (e.g., `es.json` for Spanish, `fr.json` for French, `de.json` for German, `ca.json` for Catalan).
3. **Translate Values**: Open the new `.json` file in a text editor (e.g., VS Code, Notepad++) and translate all string values into the target language.
4. **Save and Restart**: Save the file inside the `locales/` directory and restart DSEpy—the new language will automatically appear in the interface language dropdown menu.

### Translation Guidelines & Best Practices
- **Format Placeholders**: Preserve dynamic variable placeholders (e.g., `{0}`, `{count}`, `%s`) as they appear in the original text.
- **Special Characters & Escaping**: If a double quote (`"`) appears within a string value, escape it with a backslash (`\"`).
- **UTF-8 Encoding**: Always save translation JSON files with **UTF-8 encoding** to ensure correct rendering of special characters, accents, and non-Latin scripts.

---

## 🔗 Next Steps

- Get an overview of the full analysis process in [Workflow Overview](Workflow-Overview).
- Learn how to calculate point normals and set poles in [Stereonet & Poles](Stereonet-%26-Poles).
- Explore orientation grouping in [Set Classification](Set-Classification).