# CSI ETABS 23 MCP Integration & Structural Automation Guide

> **Document Version:** 1.0  
> **Target Environment:** Windows 11 / x64  
> **Installed ETABS:** Computers and Structures, Inc. (CSI) ETABS 23 (64-bit) — Standalone Desktop Installation  
> **Local MCP Location:** `C:\Users\adhok\etabs-mcp`  
> **Integration Mechanism:** Model Context Protocol (MCP) over CSI Open Application Programming Interface (OAPI / COM)  

---

## 1. Executive Summary

This document details the architecture, engineering setup, code patches, and operational workflow for automating **CSI ETABS 23** via the **Model Context Protocol (MCP)** using AI assistants (such as Google Antigravity, Claude, or Cursor).

CSI ETABS is the industry standard for the structural analysis and earthquake engineering of building systems. By connecting an MCP server to ETABS 23, engineers can create building geometries, define material grades, assign cross-sections and stiffness modifiers, apply lateral/gravity loads, run the finite element solver, and extract design forces and story drifts entirely through natural language prompts.

---

## 2. System Diagnostics & Discovery

During the diagnostic phase, the following system components and registration keys were verified:

| Component | Detected Value / Status | Description |
| :--- | :--- | :--- |
| **ETABS Executable** | `C:\Program Files\Computers and Structures\ETABS 23\ETABS.exe` | CSI ETABS v23 64-bit binary |
| **Active Process** | Detected and responding | Running under user session (`adhok`) |
| **COM Helper Registration** | `ETABSv1.Helper` (CLSID: `{FB5D97C6-0EEB-42A9-B3B9-3BC2FD19E04F}`) | Handles COM lifecycle management |
| **COM Application ProgID** | `CSI.ETABS.API.ETABSObject` (CLSID: `{E4F6D00F-51A5-4D65-A09A-BA00FCBF1F82}`) | Main OAPI application interface |
| **OAPI Binary Engine** | `CSiAPIv1.dll` (1.2 MB) | CSI native API interop library |
| **API Pointers Verified** | `cOAPI` $\longrightarrow$ `cSapModel` | Successfully acquired via Python `comtypes` |

---

## 3. Technical Architecture: How CSI OAPI Operates

### 3.1 The Communication Pipeline

```
[ AI Assistant / Antigravity ]
              │  (stdio JSON-RPC via FastMCP)
              ▼
[ Local ETABS MCP Server ] (C:\Users\adhok\etabs-mcp)
              │
              ▼  (Python comtypes)
[ CSI ETABSv1.Helper ]
              │
              ▼  (Windows COM Marshaling)
[ CSI.ETABS.API.ETABSObject (cOAPI) ]
              │
              ▼
[ cSapModel (Active Structural Modeling Engine) ]
              │
              ▼
    [ CSI ETABS 23 Process ] (GUI Window on Desktop)
```

1. **`cOAPI` (Application Controller)**: Represents the top-level application process. Handles window visibility, file opening/saving, and model initialization.
2. **`cSapModel` (Modeling & Analysis Engine)**: The core object through which all structural data flows:
   * `SapModel.Story`: Story elevations and heights.
   * `SapModel.PropMaterial`: Material definitions (concrete, steel, rebar).
   * `SapModel.PropFrame`: Beam, column, and brace dimensions.
   * `SapModel.FrameObj` / `SapModel.AreaObj`: Element creation and property assignment.
   * `SapModel.Analyze`: Solver execution.
   * `SapModel.Results`: Joint displacements, member forces ($P, V_2, V_3, T, M_2, M_3$), story drifts.
   * `SapModel.DatabaseTables`: Direct read/write access to internal SQL-like tables.

---

### 3.2 Local & Offline Operation on Engineering Workstations

Like Photoshop, the structural finite-element solver and OAPI engine in CSI ETABS operate **100% locally**:
* **Matrix Solvers & Calculations**: Standard, Advanced, and Multi-Threaded Solvers run entirely on your local CPU and RAM.
* **Code Checking**: Design codes (such as IS 456, IS 1893, IS 800, ACI 318, AISC 360, Eurocodes) are evaluated locally by hardcoded rules in the software libraries.
* **No Cloud Phoning**: Local COM automation makes no requests to remote CSI license servers.

---

## 4. Key Engineering Gotchas & Resolutions

### 4.1 ETABS v22 / v23 Architectural Shift
* **Remote API Deprecation**: Starting with ETABS v22 and continued in v23, CSI permanently deprecated remote API networking (`cHelper.GetObjectHost`, `CreateObjectHost`).
* **The Solution**: All communication must target the local machine using `ETABSv1.Helper.GetObject("CSI.ETABS.API.ETABSObject")`.

### 4.2 Windows UIPI & Privilege Isolation
* If ETABS was launched using **"Run as Administrator"**, Windows User Interface Privilege Isolation (UIPI) hides its entry in the Running Object Table (ROT) from standard user processes.
* **Rule**: If you run ETABS as Administrator, your terminal / IDE must also be elevated. If ETABS is launched normally, run the MCP client normally.

### 4.3 Explicit API Instance Registration
Inside the ETABS user interface, ensure the running window is marked as the active COM listener:
$$\text{Tools} \longrightarrow \text{Set Active Instance for API}$$
This registers the active `.edb` model into the Windows ROT so the MCP server hooks directly into your active window.

---

## 5. Local Setup & Upstream Patches (`C:\Users\adhok\etabs-mcp`)

The upstream base repository had two critical issues when running against ETABS 23:
1. **Hardcoded ETABS 22 Ceiling**: Its auto-detection candidate array only scanned paths up to ETABS 22.
2. **MCP SDK Version Incompatibility**: It referenced `from mcp.server.fastmcp import FastMCP`, which was relocated in `mcp 2.x`.

### 5.1 Patches Applied

#### Patch A: Added ETABS 23 Resolution (`src/etabs_mcp/etabs_connection.py`)
```python
# Updated candidate array:
candidates = [
    r"C:\Program Files\Computers and Structures\ETABS 23\ETABS.exe",  # <-- Added ETABS 23
    r"C:\Program Files\Computers and Structures\ETABS 22\ETABS.exe",
    r"C:\Program Files\Computers and Structures\ETABS 21\ETABS.exe",
    r"C:\Program Files\Computers and Structures\ETABS 20\ETABS.exe",
    r"C:\Program Files\Computers and Structures\ETABS 19\ETABS.exe",
]
```

#### Patch B: Modern COM Attachment Logic (`src/etabs_mcp/etabs_connection.py`)
```python
# Strategy 1: Attach via ETABSv1.Helper.GetObject
try:
    helper = comtypes.client.CreateObject("ETABSv1.Helper")
    helper = helper.QueryInterface(comtypes.gen.ETABSv1.cHelper)
    obj = helper.GetObject("CSI.ETABS.API.ETABSObject")
    if obj is not None:
        self.etabs_object = obj
        self.sap_model = self.etabs_object.SapModel
        self.attached = True
        return
except Exception as e:
    logger.debug("Helper.GetObject attempt: %s", e)
```

#### Patch C: Pinned Dependencies (`pyproject.toml`)
```toml
dependencies = [
    "mcp[cli]>=1.0.0,<2.0.0",   # Pinned to retain FastMCP 1.x stability
    "comtypes>=1.4.0",
    "pydantic>=2.0.0",
]
```

#### Patch D: Explicit Configuration (`etabs_mcp_config.json`)
```json
{
  "etabs_executable_path": "C:\\Program Files\\Computers and Structures\\ETABS 23\\ETABS.exe",
  "default_units": "kN_m_C",
  "auto_connect_on_startup": true,
  "logging_level": "INFO"
}
```

---

## 6. Registered Structural Tool Suite (69 Tools)

The local server exposes **69 specialized structural engineering tools** categorized into 14 domains:

| Category | Typical Tools | Capabilities |
| :--- | :--- | :--- |
| **Model Control** | `etabs_new_model`, `etabs_open_model`, `etabs_save_model`, `etabs_get_status` | Model file lifecycle, locking/unlocking, unit conversions. |
| **Stories & Grids** | `etabs_get_stories`, `etabs_set_stories`, `etabs_get_grid_systems`, `etabs_add_grid_system` | Managing building height, story levels, Cartesian/cylindrical grids. |
| **Material Properties** | `etabs_define_material`, `etabs_get_materials`, `etabs_define_rebar` | M20–M60 concrete grades, Fe250–Fe550 steel, custom stress-strain curves. |
| **Section Properties** | `etabs_define_frame_section`, `etabs_define_slab_section`, `etabs_get_sections` | Rectangular/circular concrete columns, I-beams, hollow sections, membrane/plate slabs. |
| **Stiffness Modifiers** | `etabs_set_stiffness_modifiers`, `etabs_apply_cracked_modifiers` | Cracked section property modifiers ($0.7 I_g$ columns, $0.35 I_g$ beams per IS 1893 / ACI 318). |
| **Geometry Creation** | `etabs_add_frame_member`, `etabs_add_area_object`, `etabs_draw_column_by_story` | Automatic structural layout drafting by coordinates or grid intersections. |
| **Loads & Combinations** | `etabs_add_load_pattern`, `etabs_assign_frame_distributed_load`, `etabs_add_load_combination` | Dead, Live, Wind loads, and ULS/SLS factored load combinations. |
| **Seismic Design** | `etabs_define_response_spectrum`, `etabs_define_is1893_seismic` | Indian Standard IS 1893:2016 response spectrum parameters ($Z, I, R, S_a/g$, Soil Type). |
| **Analysis Solver** | `etabs_run_analysis`, `etabs_check_model` | Integrity error checking, finite element solver execution. |
| **Results Extraction** | `etabs_get_joint_displacements`, `etabs_get_frame_forces`, `etabs_get_story_drifts` | Axial loads ($P$), shears ($V_2, V_3$), moments ($M_2, M_3$), inter-story drift ratios. |
| **Database Tables** | `etabs_get_database_table`, `etabs_set_database_table` | Raw export/import of ETABS interactive database tables to tabular JSON. |
| **Generic OAPI** | `etabs_execute_api_method` | Fallback dispatcher to call any of the 1,300+ native OAPI methods directly. |

---

## 7. Registration in Antigravity

The server is registered in your central configuration:  
[`C:\Users\adhok\.gemini\config\mcp_config.json`](file:///C:/Users/adhok/.gemini/config/mcp_config.json)

```json
{
  "mcpServers": {
    "etabs": {
      "command": "C:\\Users\\adhok\\etabs-mcp\\.venv\\Scripts\\python.exe",
      "args": [
        "-m",
        "etabs_mcp.server"
      ],
      "disabled": false
    }
  }
}
```

---

## 8. Practical Structural Prompt Examples

### Example 1: Generate a 4-Story Concrete Framed Building
> *"In ETABS, initialize a new model using kN-m units. Create 4 stories of 3.5m each. Define a 3-bay by 3-bay grid at 5m spacing in X and Y. Define M30 concrete, 450x450mm columns, and 300x500mm beams. Place the columns and beams at all grid intersections, and apply cracked section modifiers (0.7 for columns, 0.35 for beams)."*

### Example 2: Seismic Parameter Assignment (IS 1893)
> *"Define an IS 1893:2016 Response Spectrum function for Seismic Zone V ($Z = 0.36$), Importance Factor $I = 1.2$, Response Reduction Factor $R = 5.0$, and Medium Soil (Type II). Set up the RSA load cases in UX and UY with SRSS directional combination."*

### Example 3: Extract Analysis Results & Drift Verification
> *"Run the structural analysis on the active model. Once solved, extract the maximum inter-story drift ratios under the seismic load case EQX and tell me if any story exceeds the permissible limit of 0.004 h."*

---

## 9. Direct Python Scripting Fallback (No MCP required)

If you ever need to run an ad-hoc calculation without the MCP server, you can execute direct Python scripts using the environment's `comtypes`:

```python
import comtypes.client

# Connect to the running instance
helper = comtypes.client.CreateObject('ETABSv1.Helper')
helper = helper.QueryInterface(comtypes.gen.ETABSv1.cHelper)
etabs = helper.GetObject("CSI.ETABS.API.ETABSObject")
sap = etabs.SapModel

# Set kN-m units (code 6)
sap.SetPresentUnits(6)

# Query current model file
ret, filename = sap.GetModelFilename("")
print(f"Connected to model: {filename}")

# Get number of stories
names = []
ret, num_stories, story_names = sap.Story.GetNameList(0, names)
print(f"Stories in model ({num_stories}): {story_names}")
```

---

## ⚖️ Disclaimer

* **Trademarks:** ETABS, SAPFire, and CSi are registered trademarks of Computers and Structures, Inc. (CSi). All product and company names are trademarks™ or registered® trademarks of their respective holders. Use of them does not imply any affiliation with or endorsement by them.
* **Independent Open-Source Tool:** This project is an independent, community-driven Model Context Protocol (MCP) interface and is neither affiliated with, maintained by, nor officially endorsed by Computers and Structures, Inc.
* **No Proprietary Binaries or Bypass Mechanisms:** This repository contains zero proprietary binaries, cracks, keygens, patched executables, or bypass mechanisms. It functions exclusively as an automation bridge communicating with locally installed software via standard, documented Microsoft Windows COM automation and CSi OAPI.
