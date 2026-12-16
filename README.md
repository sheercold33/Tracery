# Tracery

**Version 0.3.0** — A fast, interactive desktop bitmap-to-vector studio built in Rust (`eframe` / `egui`).

Tracery turns raster artwork, logos, illustrations, and scans into clean, smooth, layered vector graphics while keeping pixel-level segmentation and Bézier node control directly accessible in one unified workspace.

---

## Key Features

- **Tabbed Studio Workspace**
  - Dedicated mode tabs for **Original** (`1`), **Color Map** (`2`), **Paths** (`3`), and **Vector Preview** (`4`), plus `Tab` cycling and a **Compare** split-view mode in the left toolbar.
  - Blank drag-and-drop launch canvas with hover highlight feedback and one-click / `Ctrl+W` **Close Project**.
- **Automatic & Presets-Driven Tracing**
  - Automatically analyzes image category, recommended palette count, detail level, and anti-aliasing characteristics.
  - One-click **Patch All Holes** in the **Result** panel repairs broken contours, patches enclosed cutout holes with safe z-ordering, seals pinholes, and preserves transparent background windows.
  - Direct **Advanced...** access from the **Result** panel with automatic palette count enabled by default (`Use fixed palette count` off) and an intuitive `1` (Sharpest) -> `12` (Smoothest) **Smoothness** scale.
  - Resolution / DPI density presets (**Standard 1x**, **Detailed 1.5x**, **High 2x**, **Ultra 3x**) for crisp tracing of intricate artwork alongside tunable color tolerances and indexing quality sliders.
- **Interactive Color Map & Universal Painting**
  - Square pixel-aligned **Brush** (`B`), **Eraser** (`E`), **Fill** (`G`), **Zap** (`X`), and **Eyedropper** (`F`) tools work directly in **any view** (**Original**, **Color Map**, **Paths**, **Vector Preview**, or **Compare**) with throttled live vector updates and a unified segmentation/path undo timeline.
  - Multi-select swatches in **Edit Palette** with diagonal hatch overlay highlighting in the canvas, swatch **Edit Color**, and **Merge Colors** (last selected color wins).
  - Direct **Save Indexed Image (PNG)** export for crisp pixel-art / segmented outputs.
- **Direct Vector Paths & Curve Editing**
  - Topological multi-color boundary graph preserving shared T-junctions and 4+ way color cross-sections cleanly without gaps or slivers.
  - Interactive path editing with the **Pick** tool: double-click a node to delete (smoothly interpolating adjacent handles), double-click a segment to insert a node, right-click a node to toggle **Smooth / Corner**, right-click a segment to create/balance smooth handles, and drag a segment directly to sculpt handles.
  - **15° Handle Angle Lock** (`Shift + Click/Drag` on a handle), **Break Smooth Handle** (`Ctrl + Handle Drag`), **Node Slide Along Path** (`Ctrl + Node Drag` with analytic 0°/45°/90°/135° tangency spot snaps and neighbor merge), and **All Handles (`0`)** visibility toggle.
  - Local **Smooth** brush (`Shift+S`) with adjustable brush radius and sensitivity, plus **Auto-Smooth** clamped to smooth nodes so sharp corners stay crisp.
  - Preserves manual **Paths** edits automatically when returning from **Color Map** edits.
  - Customizable wireframe path color, path opacity, and background bitmap opacity sliders.
- **Diagnostics, Help & Open-Source Licensing**
  - Built-in **About** menu with an in-app **README** viewer, editable **Keyboard Shortcuts** (`shortcuts.cfg`), and **App Version** dialog.
  - Per-session logs and bitmap-tagged crash dumps/minidumps accessible from **File → Open Logs & Crash Dumps Folder...**.
  - Native compressed `.tpr` project format (Deflate compression) preserving bitmap, segmentation, edits, custom palette, and vector paths, with optional Windows 11 `.tpr` file association installer under **Edit**.
  - Export **SVG 1.1**, **EPS**, **Illustrator-compatible EPS**, high-resolution **PNG**, and **Indexed PNG**, plus batch processing and per-session diagnostics logs & crash dumps.

---

## How It Works

Tracery runs a five-stage bitmap-to-vector pipeline designed to balance automatic smoothness with deterministic manual control:

1. **Image Ingestion & Classification (`engine.rs`, `model.rs`)**
   - Decodes PNG, JPEG, BMP, GIF, TIFF, and WebP images into premultiplied/normalized RGBA buffers.
   - Evaluates color distribution, edge gradients, noise, and anti-aliasing characteristics to pick sensible starting defaults without requiring manual tuning.
   - Optional DPI density upsampling (`1x`–`3x`) refines grid granularity for dense linework or small text before segmentation.

2. **Color Quantization & Edge-Aware Segmentation (`engine.rs`)**
   - Computes 4-neighbor gradient magnitude and perceptual color distances across the pixel grid to distinguish flat color fills from anti-aliased transition fringes.
   - Clusters dominant colors (or snaps to a user-defined custom palette) and runs iterative spatial regularization plus connected-component cleanup so speckles and fringe halos collapse cleanly into neighboring regions.
   - Stores the result as an editable indexed segmentation map (**Color Map**) where every pixel maps to a palette entry or background transparency.

3. **Multi-Color Boundary Graph & Subpixel Placement (`engine.rs`)**
   - Extracts boundary contours directly along region interfaces while indexing shared junction nodes — including 3-way T-junctions and 4+ color intersections — so adjacent vector shapes meet cleanly along a single shared border.
   - Refines contour vertices against the source image's local anti-aliased intensities for smoother subpixel curves and sharper corners where the raster edge changes abruptly.

4. **Cubic Bézier Fitting & Path Editing (`engine.rs`, `ui.rs`)**
   - Detects genuine geometric corners vs. smooth curves, splits cornerless closed loops cleanly at cardinal extrema, and fits compact cubic Bézier segments.
   - Applies handle clamping, micro-artifact filtering, and curvature/corner-preserving smoothing without introducing loops or self-intersections.
   - Edits made directly in the **Paths** tab are tracked on top of the segmentation state and carried forward if indexed colors are refined later.

5. **Rendering, Project Serialization & Export (`ui.rs`, `project.rs`, `export.rs`)**
   - Adaptive Bézier tessellation renders interactive overlays, split-compare views, and live wireframe handles smoothly at any zoom level.
   - Serializes the full workspace into binary `.tpr` archives (zlib/Deflate compressed) and exports standards-compliant SVG 1.1, PostScript EPS/AI, and PNG files.

---

## Repository Layout

```text
.
├── app/
│   ├── assets/
│   │   ├── icon.png          # Application & .tpr icon source
│   │   └── icon.svg          # Vector source for app icon
│   ├── src/
│   │   ├── main.rs           # Application entry point & window setup
│   │   ├── ui.rs             # eframe/egui desktop UI, tools, tabs & canvas interaction
│   │   ├── engine.rs         # Segmentation, T-junction graph, Bezier fitting & smoothing
│   │   ├── model.rs          # Shared state, presets, palette & vector data structures
│   │   ├── project.rs        # .tpr binary project serialization & Windows file association
│   │   ├── export.rs         # SVG, EPS/AI & raster/indexed image exporters
│   │   └── diag.rs           # Per-session diagnostics logging & crash report/minidump handler
│   ├── build.rs              # Windows icon (.ico/.rc/.res) resource compiler integration
│   └── Cargo.toml            # Crate configuration (v0.3.0)
├── README.md
├── changes.md
└── .gitignore
```

---

## Building from Source

### Prerequisites

- **Rust toolchain** (stable, edition 2021+)
- **Windows builds**: Microsoft Visual Studio / C++ Build Tools with `rc.exe` available on `PATH` (e.g. from the **x64 Native Tools Command Prompt** or after running `vcvars64.bat`), as `app/build.rs` compiles and embeds the multi-resolution application icon resource.

### Build & Run (Release)

```powershell
cargo build --release --manifest-path app/Cargo.toml
.\app\target\release\tracery.exe
```

### Run Tests

```powershell
cargo test --release --manifest-path app/Cargo.toml
```

### Build Windows Installer

Requires **Inno Setup 6** (`ISCC.exe`) alongside the MSVC x64 build tools:

```powershell
.\installer\build-installer.ps1
```

This builds the release binary and compiles `installer/tracery.iss` into `dist\Tracery-0.3.0-x64-Setup.exe` (with optional desktop shortcut and `.tpr` file association).

---

## Keyboard & Mouse Shortcuts

All keyboard shortcuts below can be viewed and customized in-app via **About → Keyboard Shortcuts...** (custom bindings persist automatically in `shortcuts.cfg`).

| Shortcut | Action |
|---|---|
| `1` / `2` / `3` / `4` | Switch to **Original** / **Color Map** / **Paths** / **Vector Preview** tab |
| `0` | Toggle **All Handles** visibility & direct handle editing in **Paths** |
| `Tab` | Cycle through workspace tabs |
| `Ctrl+S` / `Ctrl+Shift+S` | Save Project / Save Project As (`.tpr`) |
| `Ctrl+W` | Close active project |
| `Ctrl+Z` / `Ctrl+Y` / `Ctrl+R` | Undo / Redo / Reset |
| `V` | **Pick** tool (select controls, drag Compare divider, edit vector nodes & handles) |
| `Shift + Handle Drag` | Lock Bézier handle angle to **15°** steps |
| `Ctrl + Node Drag` | **Slide** anchor node along adjacent path (with 0°/45°/90°/135° tangency snaps & neighbor merge) |
| `Ctrl + Handle Drag` | Break smooth handle symmetry into a sharp corner |
| `H` / hold `Space` | **Pan** canvas |
| `Z` | **Zoom** tool (left-click in, right-click out, drag horizontally to scrub zoom) |
| `Mouse Wheel` | Cursor-centered zoom in / out |
| `B` | **Brush** tool (paints directly in the active view — Original, Color Map, Paths, or Vector Preview — with live vector updates) |
| `E` / `G` / `X` / `F` | **Eraser** / **Fill** / **Zap** / **Eyedropper** in any view (hold `Alt` while painting for temporary Eyedropper) |
| `Shift+S` | Switch to **Paths** tab and activate **Smooth** brush tool |
| `[` / `]` or `Alt+Wheel` | Decrease / increase **Brush** nib size (`1 px`) or **Smooth** brush radius |

---

## Diagnostics & Logs

Runtime session logs, crash reports, and customized keyboard shortcuts (`shortcuts.cfg`) are stored locally under `%LOCALAPPDATA%\tracery` on Windows (or `~/.tracery` on Unix-like systems) and can be opened directly via **File → Open Logs & Crash Dumps Folder...**.

---

## License

**Tracery** is free software released under the **GNU General Public License v3.0 (GPLv3)**.  
Copyright (C) 2026 Dave (`Sheercold33`). See [LICENSE](LICENSE) for full terms.
