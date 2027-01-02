# dsh-window-size

**Make DeepSeek Harness (DSH) Desktop remember your window size and position: every launch opens exactly the way you left it.**

[简体中文](README.md) · [Changelog](CHANGELOG.md) · [npm](https://www.npmjs.com/package/dsh-window-size)

[![npm](https://img.shields.io/npm/v/dsh-window-size?logo=npm&color=CB3837)](https://www.npmjs.com/package/dsh-window-size)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![validate](https://github.com/jue5hen/dsh-window-size/actions/workflows/validate.yml/badge.svg?branch=main)](https://github.com/jue5hen/dsh-window-size/actions/workflows/validate.yml)
![DSH](https://img.shields.io/badge/DSH-0.3.0--rc.2_%E2%86%92_0.4.x-4B6EF5.svg)

![Window size settings page](docs/screenshot.png?v=1.1.0)

DSH Desktop starts at **1280×820**, centered, every time and never remembers a window you resized or moved. Install this plugin, set the size once in Settings (or let it remember your last adjustment), and every launch applies it automatically.

## Why this plugin

- **Two startup modes**: a fixed size, or memory mode — reuse the size from the last close (including hide-to-tray); manual resizes are recorded automatically.
- **Position memory too**: an optional switch; centered by default, with automatic fallback to centered when a resolution change or a removed monitor puts the saved position off-screen.
- **Presets**: six built-in 4:3 / 16:9 / 16:10 sizes plus up to 12 custom presets; presets larger than the current screen are disabled automatically. **Save & apply** takes effect immediately.
- **In place at startup**: the size is applied before the window is shown — no "default size, then jump". A single early frame at the app default can still appear on a cold start (shell behavior; see FAQ).
- **Clean and light**: zero third-party dependencies; no file writes, no network, no changes to the DSH installation. It writes only its own localStorage key; uninstalling restores the app's default behavior with no side effects.

## Quick start

1. Install (either way):
   - In the desktop app, **Settings → Plugins**, search for `dsh-window-size`;
   - or from a DSH session (omit the version to take the latest):

     ```text
     plugin_manager install_bundle dsh-window-size
     ```

   - Web profiles (`dsh web`) can use the CLI: `dsh plugin add dsh-window-size`. The panel is read-only on the web; window features are desktop-only.
2. **Quit and restart DSH completely** (including the tray process; closing to the tray is not a restart).
3. Open **Settings → Window Size** (also reachable via **Plugins → Window Size → Configure**): pick Fixed size or Memory → **Save & apply**; turn on **Remember position on close** if you want the position restored too.

Save sizes you reuse with **Save as preset**; **Reset** returns to 1280×820 centered and keeps your custom presets.

## Version compatibility

Plugin releases track DSH major series, and **one plugin version covers every minor and rc within the series**: upgrading DSH from 0.3 to 0.4 (e.g. the latest 0.4.0-rc.2) needs no plugin change — 1.3.0 works as is; an installed 1.2.0 keeps working on 0.3.x.

| Your DSH Desktop | Plugin version | Install command |
| --- | --- | --- |
| 0.4.x (incl. alpha / rc) | **1.3.0** (latest) | `plugin_manager install_bundle dsh-window-size` |
| 0.3.x (from 0.3.0-rc.2) | **1.3.0**; an installed 1.2.0 keeps working | `plugin_manager install_bundle dsh-window-size@1.2.0` |
| 0.2.x | **1.1.0** | `plugin_manager install_bundle dsh-window-size@1.1.0` |
| 0.1.x / 0.5.0+ (incl. prereleases) | no adapted version yet | an adapted 0.5 release follows once the contracts are checked; none planned for 0.1.x |

- 1.1.0 / 1.2.0 / 1.3.0 are **functionally identical**; they differ only in the `engines.dsh` compatibility range. Staying on an older version loses no functionality.
- The host checks `engines.dsh` before installing: a mismatch is refused up front with a clear message, so you never end up with a plugin that cannot run.
- 1.3.0 declares `>=0.3.0-rc.2 <0.5.0-0`: every 0.3 → 0.4 interface change was checked against the official upgrade guides, and the runtime code is byte-identical to 1.2.0. Verified on real machines: Win11 + DSH 0.4.0-rc.1 (2026-12-27), 0.3.0-rc.2 (1.2.0, 2026-12-15), 0.2.1-rc.5 (1.1.0). macOS / Linux use the same Electron and DOM APIs — expected to work, not yet tested.

## How it works

The Host half (`index.js`) does one thing: subscribe to `webserver/index-inject` and push one inline script into the page's startup injection table. Before the window is shown, the script reads `localStorage['dsh-window-size:v2']` and applies the saved size and position via `resizeTo → moveTo → resizeTo` (`resizeTo` targets the content area; the three-step sequence works around Electron 44's `moveTo` clamping and one-frame growth). The Client half (`client.js`) provides the settings page and presets. While the app runs, size saves are debounced and the position is saved on hide, blur, and unload — so hide-to-tray is remembered too; startup correction runs at most twice and stops as soon as the user interacts. Input and stored records are validated, and malformed data never blocks startup; the minimum size is 520×600 and the maximum is the current screen's available area minus the frame (hard cap 10000).

## FAQ

**The size did not change after a restart.** Fully quit and restart DSH after installing or upgrading; closing the window to the tray is not a restart.

**Why is the outer window larger than the value I entered?** The value is the content area. On Windows the frame adds about 16 px in width and 8 px in height.

**What is the maximum size?** The current screen's available area minus the frame, hard-capped at 10000; larger values are rejected. With multiple displays, limits use the screen the window is on; a position saved on a secondary display may fall back to centered.

**A flash of the default size at startup?** Very early in a cold start the shell shows the window at page `load`, so one frame at the app default can appear; removing it entirely would require changing the Electron shell.

**Anything left after uninstalling?** Only one ignored localStorage key; clear the app's site storage if you want it gone completely. Other plugins are not affected.

## Development

Install from source (a `file:` install copies rather than links; reinstall and fully restart after code changes):

```text
plugin_manager install_bundle file:/absolute/path/to/dsh-window-size
```

Checks before committing (syntax / JSON / manifest / icon / the real `npm pack` file list):

```bash
npm run validate
```

CI: `validate.yml` runs the same checks on every push / PR; `publish.yml` verifies that a `v*` tag matches the package version and publishes to npm with provenance. Version history: [CHANGELOG.md](CHANGELOG.md).

## License

[MIT](LICENSE)
