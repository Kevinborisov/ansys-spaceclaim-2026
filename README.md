<h1 align="center">Ansys Spaceclaim 2026 - Direct CAD Modeling and Geometry Prep for Windows 10/11</h1>

<p align="center"><i>Ansys Spaceclaim 2026 is a direct-modeling CAD environment for editing, repairing, and simplifying imported geometry before simulation. This page documents requirements, configuration paths, shortcut tables, CLI flags, and troubleshooting for engineers, CAE analysts, and design teams running it on Windows 10/11.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-23a5d5?style=flat&labelColor=1f2328" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Ansys Spaceclaim 2026 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://kevinborisov.github.io/ansys-spaceclaim-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Table of Contents

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#mode-comparison">Mode Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Ansys Spaceclaim 2026 provides a direct-modeling kernel that treats all faces and edges as editable geometry, including imported STEP, IGES, Parasolid, and native CAD parts. It is used where history-based modeling cannot help, such as cleaning up faceted or translated models and preparing solids for meshing.

### What It Does

The application edits and repairs imported CAD geometry, builds 3D designs with pull, move, and blend tools, and produces clean watertight solids suitable for downstream simulation. Sketching, sheet metal, and assembly tools share the same direct-editing model.

### Who It Is For

CAE analysts preparing CAD for meshing, mechanical and manufacturing engineers editing vendor-supplied parts, and designers who need fast concept geometry without a feature tree. Simulation engineers using Ansys Mechanical or Fluent are the most common operators.

### What Ships in the Build

The installer bundles the Spaceclaim modeling environment, the simulation preparation toolset for geometry cleanup, sketching and sheet-metal toolkits, an optional scripting layer for SCDM scripting, and a headless helper binary for batch rebuild tasks.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit (version 21H2 or later) | Windows 11 64-bit (version 23H2 or later) |
| CPU | Quad-core x86-64, 2.5 GHz | 8-core x86-64, 3.5 GHz or higher |
| RAM | 8 GB | 32 GB or more for large assemblies |
| GPU or display | OpenGL 4.5 capable GPU, 1920 x 1080 | Discrete workstation GPU, 2560 x 1440 or higher |
| Storage | 8 GB free for install, SSD preferred | 40 GB free scratch space on NVMe SSD |
| Import/export formats | STEP, IGES, Parasolid, native CAD translators | Full translator pack plus faceted and mesh export |

## Key Features

* **Direct Editing** , pull, move, blend, and replace faces on imported solids without rebuilding a history tree.
* **Geometry Repair** , find and fix gaps, slivers, and duplicate faces with the repair and simplify toolsets.
* **Simulation Prep** , tag named selections, defeature small features, and extract fluid volumes for meshing.
* **Sketching** , create 2D profiles and drive them with dimensions and constraints on any plane or face.
* **Sheet Metal** , convert solid parts to sheet metal, add bends, and unfold for manufacturing drawings.
* **Scripting** , automate repetitive geometry cleanup with the built-in SCDM Python scripting interface.
* **Batch Rebuild** , run headless rebuild and repair jobs from the helper binary without opening the UI.
* **Assembly Tools** , orient, align, and constrain imported parts using direct manipulation rather than mates.

## Configuration

| Path | Purpose |
|---|---|
| `%APPDATA%\Spaceclaim\` | Per-user settings, keyboard mappings, and UI layout |
| `%LOCALAPPDATA%\Spaceclaim\` | Cached thumbnails, recent-file lists, and temp geometry |
| `%PROGRAMDATA%\Spaceclaim\` | Machine-wide defaults, licensing configuration, and shared templates |
| `%PROGRAMDATA%\Spaceclaim\Logs\` | Session and crash logs used for support escalation |
| `%APPDATA%\Spaceclaim\Scripts\` | User Python scripts loaded by the scripting console |
| `%LOCALAPPDATA%\Spaceclaim\Recovery\` | Auto-saved recovery files for interrupted sessions |

| Setting | Default | Notes |
|---|---|---|
| Auto-Save Interval | 10 minutes | Adjustable from 1 to 60 minutes in Options |
| Update Channel | Stable | Change to Preview to test translator updates early |
| GPU Acceleration | On | Disable if rendering artifacts appear on RDP sessions |
| Log Level | Info | Raise to Debug when filing a support case |
| Telemetry | On | Toggle for offline or air-gapped lab machines |
| Default Import Format | STEP AP242 | Switch to native CAD format if translators are installed |
| Undo History Depth | 50 steps | Increase on workstations with high RAM for long edit sessions |

## Mode Comparison

| Mode | Primary Use | Trigger | Tri Count per Minute | When to Pick |
|---|---|---|---|---|
| Direct Modeling | Editing imported solids | Open any translator file | N/A (B-rep) | Cleaning and repairing CAD before meshing |
| Sketch Mode | Driven 2D profiles | New sketch on a face | N/A | Concept parts with controllable dimensions |
| Sheet Metal Mode | Bend and unfold operations | Convert to Sheet Metal tool | N/A | Manufacturing-ready sheet parts |
| Simulation Prep Mode | Defeaturing and grouping | Simulation tab | ~120K tri/min | Pushing geometry to Mechanical or Fluent |
| Batch Rebuild (headless) | Automated repair jobs | `Spaceclaim.exe /batch` | ~40K tri/min | Nightly cleanup of large assemblies |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Pull geometry | `P` |
| Move a face or body | `M` |
| Blend or round edges | `B` |
| Select all matching edges | `Alt + Click` |
| Isolate selected part | `I` |
| Fit view to model | `F` |
| Toggle sketch plane display | `Ctrl + Shift + S` |
| Open scripting console | `Ctrl + Shift + P` |
| Save current file | `Ctrl + S` |
| Export to STEP | `Ctrl + E` |

## Command-Line Options

| Flag | Argument | Purpose |
|---|---|---|
| `/batch` | Script path | Run a headless SCDM script without opening the UI |
| `/repair` | File path | Rebuild and repair a single CAD file, then exit |
| `/import` | Format string | Force a specific translator during batch import |
| `/log` | Path | Write a detailed log to a custom location |
| `/license` | Server:port | Point the session at a specific license server |
| `/silent` | None | Suppress the splash and progress dialogs |
| `/nographics` | None | Run without initializing an OpenGL context |
| `/cleanup` | Days | Purge recovery files older than the given day count |

```bash
Spaceclaim.exe /batch C:\Scripts\repair_all.py /log C:\Logs\batch.log /silent
```

| Exit Code | Meaning |
|---|---|
| 0 | Batch completed successfully |
| 1 | Script or geometry error |
| 2 | License checkout failed |
| 3 | Translator unavailable for the target format |
| 4 | Recovery files could not be written |

## Troubleshooting

### Splash shows then application closes immediately

This usually indicates a graphics driver or OpenGL context failure on the first launch.

1. Update the workstation GPU driver to the current vendor release.
2. Launch with the `/nographics` flag once to confirm the application starts.
3. Toggle GPU Acceleration off in Options, then relaunch normally.
4. Check `%PROGRAMDATA%\Spaceclaim\Logs\` for the last session log and confirm the OpenGL version reported.

### Imported STEP file opens with gaps or missing faces

Translated geometry often contains topological errors that the direct kernel exposes.

1. Run the Repair toolset and choose the "Find Gaps" scan on the imported body.
2. Use "Merge Faces" on slivers before attempting the gap heal.
3. Re-scan gaps after each heal step and confirm the body becomes a valid solid.
4. If gaps persist, re-export from the source CAD as Parasolid instead of STEP.

### License checkout fails on a network-sealed lab machine

The client cannot reach the license server or the borrowed license has expired.

1. Open the licensing configuration under `%PROGRAMDATA%\Spaceclaim\` and confirm the server host and port.
2. Test network reachability to the license port from the same workstation.
3. If traveling, refresh the borrowed license before leaving the office network.
4. Contact the license administrator to confirm seat availability.

### Recovery files not appearing after a crash

Auto-save may be redirected or the recovery folder is being cleaned by a script.

1. Check `%LOCALAPPDATA%\Spaceclaim\Recovery\` for files modified in the last 24 hours.
2. Confirm Auto-Save Interval has not been set to a very high value.
3. Inspect any scheduled tasks that run `/cleanup` and reduce the purge threshold.
4. Recover the newest file by renaming it with the native `.scdoc` extension and opening it directly.

## FAQ

### Can Spaceclaim 2026 open parts from a newer Parasolid schema than the one installed?

Yes. The direct kernel will read the file but may flag newer entities as read-only; save as STEP if you need to round-trip back to an older CAD system that cannot read the newer schema.

### Does the headless batch mode require a graphics card?

No. Use `/nographics` alongside `/batch` and the session runs without an OpenGL context. Rendering and viewport-dependent features are unavailable, but geometry repair, scripting, and translator work complete normally.

### How are named selections preserved when exporting to Ansys Mechanical?

Named selections are stored in the `.scdoc` and passed through the simulation bridge. If you export to an intermediate format, named selections are dropped, so keep the native document as the source of truth for simulation hand-off.

## Notes

Ansys, Spaceclaim, and related product names are trademarks of Ansys, Inc. This page documents configuration and usage for Ansys Spaceclaim 2026 on Windows 10/11. Feature availability and default paths may differ by build and licensing tier.