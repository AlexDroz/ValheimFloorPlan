# Designer to Mod Workflow

This document explains how the Designer web app and the ValheimFloorPlan mod work together.

## 1. Run the Designer

**Players** use the hosted version — nothing to install:

- <https://alexdroz.github.io/ValheimFloorPlan/>

The Designer is **not** included in the Thunderstore package. It is published to GitHub Pages from the `Designer/` folder by `.github/workflows/designer-pages.yml` on every push to `master` that changes `Designer/**` (or run it manually from the Actions tab). Deploys take about a minute; GitHub's CDN may serve the old version for up to 10 minutes.

**Developers** can run it locally:

1. VS Code task: `Run Designer Local Server`
2. Double-click `Designer/StartLocalhost.bat`

Then open:

- `http://localhost:5500/index.html`

The hosted (HTTPS) and localhost versions are secure contexts, so Chrome/Edge get the File System Access API (native Open/Save, overwrite in place). Opening `index.html` via `file:///` works but falls back to upload/download.

## 2. Create and Save a Plan

In the Designer:

1. Create your layout.
2. Save/export as a `.vfp` file.
3. Keep plans in `Designer/Plans/` (recommended) or another folder you prefer.

### Preset bundles (`.vpfset`)

- **Open** accepts a `.vpfset` bundle and loads `level1-3.vfp` into Levels 1–3.
- **Save Bundle** / **Save Bundle As** write the levels back with the bundle's `settings.json` (and any other entries) preserved byte-for-byte. The Designer never edits settings.
- All levels the original bundle contained are always written; a higher level is added if it has pieces.
- Unsaved bundle changes are tracked separately from per-level saves (`*` on the bundle line, tab-close warning, prompt on **Close**).
- Zip handling is in `Designer/vpfset.js` (reads stored/deflate, writes stored entries — readable by the mod's `System.IO.Compression.ZipArchive`).

## 3. Point the Mod to the Plan

Set in BepInEx config:

- `FloorPlanFile=<full path to your .vfp file>`

Config file path:

- `BepInEx/config/com.alexdroz.valheimfloorplan.cfg`

Or load a `.vpfset` bundle in game (`Alt+F8`, or the bundle browser in the `Shift+F8` config panel).

## 4. Build in Game

1. Start Valheim with the mod enabled.
2. Press build hotkey (default F8) to enter preview.
3. Move/rotate preview as needed.
4. Confirm placement (default E).

## 5. Iterate Quickly

Typical loop:

1. Edit plan in Designer.
2. Save `.vfp` (or Save Bundle).
3. Rebuild in game.
4. Use undo hotkey (default F9) if needed.

## Compatibility Notes

- The `.vfp` format is the shared contract between Designer and mod.
- If format fields are changed, update:
  - Designer exporter/parser (`Designer/app.js`)
  - Mod parser (`FloorPlan.cs`)
- The `.vpfset` layout (entry names `level1.vfp`, `level2.vfp`, `level3.vfp`, `settings.json`) is shared with the mod's bundle import/export in `ValheimFloorPlanPlugin.cs`. If it changes, update `Designer/app.js` (`openBundleFile` / `buildBundleBytes`) too.
- Keep sample plans in `Designer/Plans/` for quick validation.
