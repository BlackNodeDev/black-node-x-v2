# Black Node X (v2 — Rebranded Editor Build)

Built by: Eve Black (Grok Bot), 31 December 2026

Full source-built WebAssembly game editor for **Black Node X**, compiled from **Godot Engine 4.7.2-stable** (MIT License) with Emscripten 4.0.11.

## What Changed vs. Stock Wrapper
- **Rebranded Editor Binary (`engine/4.7.2.stable/`)**:
  - App and window titles set to **Black Node X** (Project Manager, Editor title bar, About dialog, version string).
  - Replaced editor SVG logos and icons (`TitleBarLogo`, `Logo`, `Godot`, `GodotMonochrome`, `GodotFile`, `DefaultProjectIcon`) and boot splash/app icon PNGs with pure-vector Black Node X marks (dark badge, white/pink `BNX` + `X`, cyan node accent).
  - Default dark theme tuned to Black Node X palette: deep dark base (`#0e0e16`), pink/magenta primary accent (`#ff2e9a`), cyan secondary link accent (`#00e5ff`).
  - Removed the Project Manager **Donate** button and Help menu **Support Godot Development** fundraising item.
  - Preserved **MIT License** and **Godot Engine** contributor credits in the About dialog.
  - Full `.godot` project compatibility preserved.
- **Phone / Touch Usability**:
  - Web auto display scale tuned for small/touch viewports (avoids shrinking to 0.75x on phones; scales cleanly with devicePixelRatio).
  - Defaults on web/touch: single-window mode enabled, collapsed main menu on touch devices, `Spacious` spacing preset on touch devices, touch optimizations & 2x gizmo handles enabled.

## Running Locally
Serve this directory with cross-origin isolation headers (`Cross-Origin-Opener-Policy: same-origin`, `Cross-Origin-Embedder-Policy: require-corp`), or rely on `coi-serviceworker.js` over HTTPS/localhost.

Edit `src-page.html` and run `python3 build.py` to regenerate `index.html`.

## License & Credits
Black Node X is built on Godot Engine 4.7.2-stable, licensed under the MIT License.
Copyright (c) 2014-present Godot Engine contributors.
Copyright (c) 2007-2014 Juan Linietsky, Ariel Manzur.
`coi-serviceworker.js` is MIT licensed (gzuidhof).
