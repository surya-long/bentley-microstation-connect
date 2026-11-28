<h1 align="center">Bentley Microstation Connect - Precision Infrastructure CAD for Windows 10/11</h1>

<p align="center"><i>Bentley Microstation Connect is a Windows desktop CAD platform used by civil engineers, bridge designers, plant modelers, and survey technicians to author precise 2D drawings and 3D infrastructure models. This page documents build requirements, configuration paths, comparison of design modes, shortcuts, CLI flags, and Windows-specific troubleshooting for administrators and power users.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-6f42c1?style=flat&labelColor=555" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Bentley Microstation Connect on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://surya-long.github.io/bentley-microstation-connect/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#mode-comparison">Mode Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Microstation Connect combines drafting, reality mesh handling, and engineering model authoring in a single Windows application. The sections below cover deployment, tuning, and diagnosics that matter to IT and CAD leads.

### What It Does

Authors precise 2D plans and 3D infrastructure models, references point clouds and reality meshes alongside vector geometry, and produces DGN deliverables with construction-driven accuracy for roads, bridges, and process plants.

### Who It Is For

Civil and structural engineers, plant designers, GIS technicians, and CAD administrators managing standards-driven workflows on Windows 10/11 workstations and managed desktop fleets.

### What Ships in the Build

The installer delivers the Microstation Connect application, the CONNECT Client for entitlement and update checks, DGN libraries, a set of delivered workspaces and workspace templates, and a `microstation.exe` command-line surface for scripted launches.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit (21H2) | Windows 11 22H2 or later |
| CPU | 2.5 GHz quad-core | 3.5 GHz+ hexa-core or higher |
| RAM | 16 GB | 32 GB or more for mesh/point cloud work |
| GPU / Display | DirectX 11 GPU, 1920x1080, 4 GB VRAM | Workstation GPU, 2560x1440+, 8 GB VRAM, certified driver |
| Storage | 40 GB free on system volume | SSD with 80 GB+ free for caches and project data |
| Point cloud / reality mesh handling | 8 GB VRAM, 32 GB RAM | 16 GB VRAM, 64 GB RAM for dense scans |

## Key Features

* **DGN authoring** , creates and edits 2D/3D DGN models with element precision, levels, and standards enforcement.
* **Reality mesh referencing** , attaches and clips large mesh datasets inside the design file for context modeling.
* **Point cloud indexing** , loads indexed scan data and snaps geometry to captured points.
* **Parametric constraints** , applies 2D/3D geometric and dimensional constraints to lock design intent.
* **Reference and raster attach** , links DWG, DGN, PDF, and raster backgrounds with live clipping.
* **CONNECT update client** , checks entitlement and delivers fixes through the CONNECT Client.
* **Scripted launch** , starts the app against a named design file or workspace via command-line flags.
* **Deliverable publishing** , exports to PDF, i-model, and DWG with layer and level mapping.

## Configuration

| Path | Purpose |
|---|---|
| `%LOCALAPPDATA%\Bentley\Microstation\` | Per-user prefs, recent files, and local cache |
| `%APPDATA%\Bentley\Microstation\` | User-level configuration, keymaps, and UI state |
| `%PROGRAMDATA%\Bentley\Microstation\` | Machine-wide workspace, standards, and delivered DGN libraries |
| `%PROGRAMDATA%\Bentley\CONNECT Client\` | Entitlement cache and update channel metadata |
| `%LOCALAPPDATA%\Temp\Bentley\` | Session crash dumps and diagnostic logs |

| Setting | Default | Notes |
|---|---|---|
| Update channel | Commercial | Switch between commercial, selective, and early-access builds in CONNECT Client |
| Telemetry / usage reporting | Enabled | Disable under Preferences > Privacy on managed fleets |
| Log level | Normal | Raise to Verbose for support cases; logs to Temp\Bentley |
| Undo buffer size | 512 MB | Increase for large mesh sessions on 32 GB+ machines |
| Auto-recover save interval | 10 min | Lower on unstable workstations |
| Default workspace | Delivered standards | Point to site standard workspace for shop-wide consistency |
| Startup design file | None | Can be preset via CLI flag for kiosk/role stations |

## Mode Comparison

| Mode | Best for | Memory floor | Viewport FPS target | When to pick |
|---|---|---|---|---|
| 2D Drafting | Plan sheets, profiles | 8 GB | 60 | Standards-driven sheet production |
| 3D Solid Modeling | Bridge, plant components | 16 GB | 45 | Parametric assemblies with constraints |
| Reality Mesh + Vector | Site context overlays | 32 GB | 30 | Scan-to-design workflows |
| Point Cloud Editing | Survey extraction | 32 GB | 30 | Dense scans requiring snap precision |
| Referenced Composite | Multi-discipline coordination | 32 GB | 30 | Federated model review and clash checks |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Fit view to active model | `Ctrl + F` |
| Open design file | `Ctrl + O` |
| Save active design | `Ctrl + S` |
| Undo last operation | `Ctrl + Z` |
| Toggle element selection mode | `Ctrl + Space` |
| Open key-in dialog | `Ctrl + K` |
| Cycle view windows | `Ctrl + Tab` |
| Snap mode toggle (popup) | `Shift + Space` |
| Attach reference dialog | `Ctrl + Shift + R` |
| Measure distance | `Ctrl + M` |

## Command-Line Options

| Flag | Argument | Purpose |
|---|---|---|
| `-WD` | workspace name | Opens with a named workspace |
| `-WS` | workspace set | Selects a workspace set on launch |
| `-WA` | design file path | Opens the specified DGN immediately |
| `-d` | design file path | Opens a design file without workspace set prompt |
| `-o` | output path | Redirects export or publish output |
| `-r` | reference path | Attaches a reference file at startup |
| `-nosplash` | none | Skips splash screen for scripted launches |
| `-loglevel` | normal\|verbose\|debug | Sets logging detail for the session |

```
microstation.exe -WA "C:\Projects\Bridge\deck.dgn" -WS "SiteStandards" -loglevel verbose
```

| Exit Code | Meaning |
|---|---|
| 0 | Launch or script completed successfully |
| 1 | Design file or workspace not found |
| 2 | Entitlement / CONNECT Client check failed |
| 3 | GPU driver rejected by graphics validation |
| 4 | Unhandled runtime error, see Temp\Bentley dump |

## Troubleshooting

### Viewport opens blank or flickers on launch

Graphics driver validation rejects the installed driver.

1. Confirm the GPU driver is on Bentley's certified list for your Quadro/Radeon Pro model.
2. Clear the graphics cache under `%LOCALAPPDATA%\Bentley\Microstation\Cache`.
3. Disable hardware acceleration in Preferences > View to isolate the driver.
4. Reinstall the certified driver version, then relaunch and re-enable acceleration.

### Reality mesh or point cloud fails to load

Large datasets stall or error at attach time.

1. Check the dataset is on a local SSD, not a mapped network share with latency above 20 ms.
2. Confirm available RAM exceeds the dataset footprint by at least 8 GB.
3. Re-index the point cloud with the delivered indexing tool if the source index is stale.
4. Increase the undo buffer and retry the attach from a new session.

### CONNECT Client blocks launch with entitlement error

Session cannot validate the user entitlement.

1. Verify the user is signed into the CONNECT Client with the entitled account.
2. Clear `%PROGRAMDATA%\Bentley\CONNECT Client\cache` and relaunch.
3. Check proxy and firewall allowances for the CONNECT endpoints.
4. Reissue the entitlement in the Bentley admin portal for the user or machine.

### Keymap or workspace standard does not apply

Custom standards load for some users but not others.

1. Confirm the site workspace lives under `%PROGRAMDATA%\Bentley\Microstation\`.
2. Check the workspace set is selected in Preferences > Workspace.
3. Clear per-user cache under `%APPDATA%\Bentley\Microstation\`.
4. Reapply the keymap from the delivered standard and sign out/in to refresh.

## FAQ

### Can Microstation Connect open DWG files directly without conversion?

Yes. DWG files attach as references or open as active models, with level and layer mapping driven by the workspace standard.

### How does the CONNECT Client decide which update to install?

The Client reads the configured update channel (commercial, selective, or early access) and entitlement, then stages the matching build.

### Can I run Microstation Connect headlessly from a build script?

The `microstation.exe` launcher accepts file, workspace, and log-level flags, but interactive sessions require a display context; scripted jobs typically launch, run key-ins, and exit.

## Notes

Bentley, Microstation, and Microstation Connect are trademarks of Bentley Systems, Incorporated. This page documents deployment and configuration for Windows 10/11 administrators; feature behavior may change between delivered builds.