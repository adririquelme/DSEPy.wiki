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
   ```

2. **Create a Virtual Environment**:
   ```bash
   # Using Python venv
   python -m venv dse_env
   source dse_env/bin/activate  # On Windows: dse_env\Scripts\activate

   # Or using Conda
   conda create -n dse_env python=3.10
   conda activate dse_env
   ```

3. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Launch DSEpy**:
   ```bash
   python main.py
   ```

### Option B: Standalone Executable (Windows)

For users without a local Python development environment:
1. Navigate to the **Releases** section of the DSEpy GitHub repository.
2. Download the latest compiled `.zip` package (e.g., `DSEpy_v1.0_x64.zip`).
3. Extract the ZIP archive to a local directory (e.g., `C:\Program Files\DSEpy\`).
4. Execute `DSEpy.exe` directly.

---

## 3. CloudCompare Integration & Path Setup

DSEpy communicates directly with CloudCompare to push colored point clouds, scalar fields, and 3D fitted plane facets.

1. Install CloudCompare on your computer.
2. Open DSEpy and navigate to **Settings** $\rightarrow$ **Paths & Configuration**.
3. Set the **CloudCompare Executable Path** to point to your installed binary (e.g., `C:\Program Files\CloudCompare\CloudCompare.exe`).
4. Click **Test Link** to confirm bidirectionality between DSEpy and CloudCompare.

---

## 4. Internationalization (i18n) & Language Support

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
2. **Duplicate & Rename**: Copy `en.json` and rename the new file using the corresponding **ISO 639-1 language code** (e.g., `es.json` for Spanish, `fr.json` for French, `de.json` for German, `zh.json` for Chinese).
3. **Translate Values**: Open the new `.json` file in a text editor (e.g., VS Code, Notepad++) and translate all string values into the target language.
4. **Save and Restart**: Save the file inside the `locales/` directory. Restart DSEpy or refresh the settings tab—the new language will automatically appear in the interface language dropdown menu.

### Translation Guidelines & Best Practices
* **Format Placeholders**: Preserve dynamic variable placeholders (e.g., `{0}`, `{count}`, `%s`) as they appear in the original text. These are populated dynamically by DSEpy at runtime.
* **Special Characters & Escaping**: Ensure standard JSON syntax rules are followed. If a double quote (`"`) appears within a string value, escape it with a backslash (`\"`).
* **UTF-8 Encoding**: Always save translation JSON files with **UTF-8 encoding** to ensure correct rendering of special characters, accents, and non-Latin scripts.

---

## 🔗 Next Steps

* Get an overview of the full analysis process in [Workflow Overview](Workflow-Overview).
* Learn how to calculate point normals and set poles in [Stereonet & Poles](Stereonet-%26-Poles).
* Explore orientation grouping in [Set Classification](Set-Classification).

---

## References

1. **Riquelme, A. J., Abellán, A., Tomás, R., & Jaboyedoff, M.** (2014). *A new approach for semi-automatic rock mass joints recognition from 3D point clouds*. Computers & Geosciences, 68, 38–52. [https://doi.org/10.1016/j.cageo.2014.03.014](https://doi.org/10.1016/j.cageo.2014.03.014)
2. **Riquelme, A.** (2015). *Desarrollo de métodos para la caracterización del macizo rocoso mediante nubes de puntos 3D* (Doctoral dissertation, Universidad de Alicante). RUA Repository: [https://rua.ua.es/entities/publication/78d254b9-1a7b-49b1-a35a-c0edbdeeb225](https://rua.ua.es/entities/publication/78d254b9-1a7b-49b1-a35a-c0edbdeeb225)