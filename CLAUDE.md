# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Status

This is a freshly created Godot 4.7 project ("Tracking_App") containing only project configuration and the default icon. There are no scenes, scripts, main scene, autoloads, input actions, export presets, or test framework yet. Update this file with the architecture as it takes shape.

## Commands

Godot is not assumed to be on PATH; the engine binaries (4.7.2 stable, standard non-.NET build, so GDScript rather than C#) sit in the parent directory. Use the `_console` executable from a terminal so that output and errors are visible. Run from the project root (PowerShell):

```powershell
$godot = "..\Godot_v4.7.2-stable_win64_console.exe"

& $godot --path . --editor                                    # open the editor
& $godot --path .                                             # run (requires a main scene to be set first)
& $godot --path . --scene res://path/to/scene.tscn            # run a specific scene
& $godot --path . --headless --import                         # import new assets, refresh the class_name cache
& $godot --path . --headless --check-only --script res://path/to/script.gd   # parse-check one script
```

Run `--import` after adding assets or `class_name` scripts outside the editor; otherwise they may not resolve in command-line runs.

## Project configuration

- Stretch mode is `canvas_items` with aspect `expand`: the visible area grows with the window's aspect ratio, so lay out UI with anchors and containers rather than fixed positions.
- Renderer is Forward Plus, using the D3D12 driver on Windows. 3D physics uses Jolt.
- Text files are UTF-8 with LF line endings (`.editorconfig`, `.gitattributes`).
- `.godot/` is a generated cache and is gitignored. `*.import` files (and the `*.uid` files Godot creates beside scripts) belong in version control.

# Engine
Godot 4.7, GDScript. Use Godot 4 syntax only: @export, @onready, await,
signal.connect(callable). Never Godot 3's export/onready/yield.
Use static typing. Never edit files in .godot/ (editor cache).

# Checking work
Godot: C:\Godot_v4.7\Godot_v4.7.2-stable_win64.exe
- Parse-check a script:  <godot> --headless --path . --check-only --script res://path/file.gd
- Re-import after adding assets:  <godot> --headless --path . --import
- Smoke-test the game:  <godot> --headless --path . --quit-after 300
