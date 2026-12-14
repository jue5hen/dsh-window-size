# dsh-window-size

**Start DeepSeek Harness Desktop at the size and position you want.**

[简体中文](README.md) · [Changelog](CHANGELOG.md) · [npm](https://www.npmjs.com/package/dsh-window-size)

[![npm](https://img.shields.io/npm/v/dsh-window-size?logo=npm&color=CB3837)](https://www.npmjs.com/package/dsh-window-size)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![validate](https://github.com/jue5hen/dsh-window-size/actions/workflows/validate.yml/badge.svg?branch=main)](https://github.com/jue5hen/dsh-window-size/actions/workflows/validate.yml)
![DSH](https://img.shields.io/badge/DSH-0.3.0--rc.2-4B6EF5.svg)

![Window size settings page](docs/screenshot.png?v=1.1.0)

DeepSeek Harness Desktop starts at **1280×820** every time and does not remember a window you resized or moved. This plugin adds startup modes, size, position memory, and presets to the settings page; the saved values are applied during page startup so the next launch opens the way you want.

> Requirements: DSH Desktop **0.3.0-rc.2 or later** (`engines.dsh: ^0.3.0-rc.2`). On DSH 0.2.x, install [1.1.0](https://www.npmjs.com/package/dsh-window-size/v/1.1.0) instead.

## Features

- **Fixed size**: every launch uses the saved size; clicking **Save & apply** resizes the window immediately.
- **Memory mode**: the next launch reuses the content size from the last close (or hide-to-tray); manual resizes are recorded automatically.
- **Position memory**: when on, the next launch returns to the last position; when off, the window starts centered. If the saved position is off-screen after a resolution change or monitor removal, it falls back to centered.
- **Built-in presets**: 4:3 / 16:9 / 16:10, two presets each (six total); a preset larger than the current screen's available area is disabled automatically.
- **Custom presets**: save any valid size, up to 12, removable, and persisted across restarts.
- **Live current size**: shows the current window content size and updates as you resize it.
- **Save & apply / Reset**: resize the current window; reset returns to Fixed size mode, 1280×820, centered, no position memory, keeping custom presets.
- **Desktop only**: in the browser build the panel is read-only and explains that the desktop app is required.

## Install

Requires DSH Desktop (Electron shell) 0.3.0-rc.2 or later, on a runtime that satisfies `engines.dsh` (`^0.3.0-rc.2`). On DSH 0.2.x, install 1.1.0 instead (`dsh-window-size@1.1.0`). When the runtime version is not compatible, the host rejects the install before pnpm runs and points at the compatibility override.

### From npm (recommended)

The plugin is published on [npm](https://www.npmjs.com/package/dsh-window-size), so the install pulls a prebuilt package: no repository clone, no build scripts.

1. Install it from a DSH session (omit the version to take the latest release):

   ```text
   plugin_manager install_bundle dsh-window-size@1.2.0
   ```

2. **Quit and restart** DSH completely (including the tray process). A restart is required after the first install or any upgrade so the new Client module is loaded.

In the desktop app you can also install it from **Settings → Plugins** by searching for `dsh-window-size`; with a market plugin such as dshmarket installed, search the same name in its store. The desktop profile is owned by the Electron shell, so no command line is involved.

Web profiles (`dsh web`) can use the CLI:

```bash
dsh plugin add dsh-window-size            # default profile; add --profile <name> for another
```

### From source (development)

1. Clone the repository:

   ```bash
   git clone https://github.com/jue5hen/dsh-window-size.git
   ```

2. Install it from a DSH session, using an absolute path on your machine:

   ```text
   plugin_manager install_bundle file:/absolute/path/to/dsh-window-size
   ```

   Windows example: `file:D:/tools/dsh-window-size`.

3. **Quit and restart** DSH completely, as above.

> Note: a `file:` install copies the whole checkout into the profile and ignores the `files` allowlist (`node_modules/`, screenshots, and everything else come along); the npm install only lands package files. Both record the plugin in the `desktop` profile's `package.json` and in `dsh.profile.bundles`. The plugin itself writes no files and makes no network requests.

## Usage

1. After restarting, open **account menu (bottom-left) → Settings → 窗口大小 / Window Size** (in DSH 0.3 you can also use **Plugins → 窗口大小 / Window Size → Configure**).
2. Under **Startup mode**, choose **Fixed size** or **Memory**:
   - Fixed size: pick a preset or type a width and height, then click **保存并应用 / Save & apply**;
   - Memory: the next launch reuses the size from the last close; no size saving needed.
3. Turn on **记住关闭时窗口位置 / Remember position on close** to return to the last position; turn it off to start centered every time.
4. Click **保存为预设 / Save as preset** to keep a size for later; click **×** to remove a custom preset.
5. **恢复默认 / Reset** returns to Fixed size mode, **1280×820**, centered, no position memory, keeping custom presets.

## Compatibility

| Environment | Status |
| --- | --- |
| Windows 11 + DSH 0.3.0-rc.2 (Electron 44.11.5, 1920×1032 available area) | **1.2.0 verified on-device** (2026-12-15): settings & plugin-page entry points, Host injection, fixed/memory modes, position memory, tray close, cold restart, input validation, custom presets, reset |
| Windows 11 + DSH 0.2.1-rc.5 (Electron 44.7.0) | 1.1.0 verified on-device |
| DSH 0.2.x | 1.2.0 is rejected by `engines.dsh`; use 1.1.0 |
| macOS / Linux desktop | same Electron and DOM APIs; expected to work, not yet tested |
| Web build | loads the plugin, but the panel is read-only and explains that the desktop app is required |

- How 1.2.0 adapts: only `engines.dsh` and the docs changed; runtime code is identical to 1.1.0. Every surface used by the plugin was checked against the DSH 0.3.0-rc.2 upgrade guides: `webserver/index-inject`, desktop bridge protocol 1, `settings.section`, the locale service, React 19 module table, Loader entry validation, and theme variables.
- No dependency on other plugins and no changes to the DSH installation.
- Multiple displays: positions and size limits are evaluated against the screen the window is on (normally the primary at boot); a position saved on a secondary display may fall back to centered.
- Known limit: the very first frame of a cold start can still briefly show the app default size (the shell shows the window at page `load`); removing that entirely would require changing the Electron shell.

## FAQ

**The size did not change after a restart.**
Fully quit and restart DSH after installing or upgrading. Closing the window to the tray is not a restart.

**Why is the outer window larger than the value I entered?**
The value is the content area. On Windows the frame adds about 16 px in width and 8 px in height.

**What is the maximum size?**
The screen's available area minus the frame, hard-capped at 10000. Larger values are rejected with an error.

**Does it affect other plugins?**
No. It only writes its own `localStorage` key and registers one settings page; the Host half registers nothing.

**What is left after uninstalling?**
A leftover key is ignored. Clear the app's site storage if you want it gone completely.

**Does it remember the window position?**
Not by default; it saves only the size and centers the window. Turn on **Remember position on close** to persist content-area coordinates and return to the last position on the next launch; turning the switch off clears the saved position immediately.

## How it works

- **Host half (`index.js`)**: registers no services and writes no files; it only subscribes to `webserver/index-inject` and pushes one inline boot script.
- **Boot script**: runs during page startup, reads and validates `localStorage`, and applies the saved size and position; the Client module owns the settings page, presets, and writes.
- **Size and coordinates**: `window.resizeTo` sets the **content area** (`innerWidth` / `innerHeight`), matching the app's own `BrowserWindow({ width: 1280, height: 820 })` convention; the Windows frame adds about 16×8 px. Positions are stored in content coordinates (`x = screenX + half the frame width`, `y = screenY`); centering uses the content-area center and clamps to the current screen's available area.
- **Three-step placement**: `resizeTo → moveTo → resizeTo`. Resizing to the target first makes room, then the window moves (x pre-offset by half the frame width, 8 px on Windows), and a final resize settles the exact size. This avoids Electron 44's `moveTo` clamping y to the current content height and temporarily growing the content area by one frame.
- **Runtime recording**: debounce size saves by 600 ms after a resize; save the position on hide, blur, and page unload; check the position once per second while visible (writing only when position memory is on). Startup verification runs at most twice and stops as soon as the user interacts.
- **Storage**: size, mode, and position live only in the local `localStorage['dsh-window-size:v2']`, inside the app data directory. Nothing is uploaded and other plugins are not touched.

  ```json
  {
    "mode": "fixed",
    "width": 1280,
    "height": 960,
    "last": { "width": 1400, "height": 900 },
    "rememberPosition": true,
    "position": { "x": 300, "y": 180 },
    "presets": [
      { "width": 1100, "height": 700 }
    ]
  }
  ```

  `mode` is `"fixed"` (default) or `"memory"`; `width` / `height` are the fixed size, `last` is the last memory-mode size, and `position` is the content-area top-left corner. `width` / `height` may be omitted (use the app default). The legacy `dsh-window-size:v1` shape (`{width,height}`) is still read at startup and migrated to v2 on the first save. An older plugin reading a new record ignores the unknown fields and keeps working with the fixed size.

- **Validation and bounds**: when the window is hidden or minimized, Chromium can report a wrong (even negative) frame delta; the plugin only accepts a sane range and reuses the last valid measurement (falling back to 16×8), so the maximum size is not miscalculated. Minimum **520×600**; maximum is the screen's available area minus the frame, capped at **10000**. Invalid input and malformed stored records never block page startup.

## Development

```text
dsh-window-size/
├─ package.json       bundle manifest (dsh.bundle.patch + dsh.client)
├─ cordis.patch.yml   inserts one dsh-window-size row (Host half)
├─ index.js           Host half: pushes the startup boot script
├─ client.js          Client half: settings page, presets, startup resize
├─ locale/zh.json     panel title/description
├─ locale/en.json
├─ icon.svg
├─ assets/icon-180.png   storefront icon (GitHub-hosted raster)
├─ docs/screenshot.png
├─ screenshots.json      storefront screenshot manifest
├─ scripts/validate.mjs  pre-publish checks (manifest, icon, packed files)
├─ .github/workflows/    validate.yml (CI checks) · publish.yml (npm release)
├─ README.md / README.en.md
├─ CHANGELOG.md
└─ LICENSE
```

Local checks before publishing (syntax, JSON, manifest, icon, and the real `npm pack` file list):

```bash
npm run validate
```

`npm publish` re-runs it through `prepublishOnly`, so a drifting tarball never reaches the registry. `.github/workflows/validate.yml` runs the same checks on every push and pull request; `.github/workflows/publish.yml` verifies that a `v*` tag matches `package.json` and publishes with provenance.

To release: set `package.json` and `CHANGELOG.md` to the same version, commit, then push the tag:

```bash
git tag v1.2.0
git push origin v1.2.0
```

## Version

See [CHANGELOG.md](CHANGELOG.md). Current version: **1.2.0**.

## License

[MIT](LICENSE)
