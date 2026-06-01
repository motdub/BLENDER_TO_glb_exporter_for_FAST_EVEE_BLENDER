# BLENDER_TO_glb_exporter_for_FAST_EVEE_BLENDER

A compact Blender add-on for one-click GLB export with safer path handling and deterministic material ordering.

## Blender Add-on Metadata

- Name: `GLB One-Click Exporter (Engine v7.3 Fixed Path Sanitization)`
- Author: `motdub`
- Version: `7.3`
- Blender: `3.6+`
- Category: `Export`

## Features

- Exports `.glb` files from Blender using the built-in glTF exporter
- Normalizes and sanitizes output paths automatically
- Supports Blender relative paths (`//`) safely
- Generates stable material slot ordering for consistent exported results
- Converts exported geometry to triangles for better real-time compatibility
- Writes logs to Blender Text Editor via `GLB_EXPORT_LOG`

## Requirements

- Blender 3.6 or newer
- Python support included with Blender

## Installation

1. Open Blender.
2. Go to `Edit > Preferences > Add-ons`.
3. Click `Install...`.
4. Select `glb_exporter.py` from this folder.
5. Enable the add-on once installation completes.

## Usage

1. Open or create a Blender scene.
2. Save your `.blend` file to resolve relative paths correctly.
3. Run the add-on export operator from the add-on UI or script.
4. The exported file will be written to the normalized output folder with a unique filename.

## FAST_EVEE_BLENDER Integration

This addon is part of the FAST_EVEE_BLENDER ecosystem and is intended for fast export of Blender scenes into compact `.glb` files.

- Integrates with the FAST_EVEE_BLENDER project: https://github.com/motdub/FAST_EVEE_BLENDER#fast_evee_blender
- Works with the FAST EVEE render engine and viewer for faster web/cloud rendering
- Ideal for stylized 2D/NPR content, animations, and lightweight real-time playback
- Designed to produce a self-contained `.glb` that includes animation, textures, cameras, and materials

## Why use this export workflow?

- `.glb` files are a compact way to store an entire scene for real-time viewers
- This addon bakes scene data into one tiny file for faster rendering than Blender's internal renderers
- Supports external HDR/EXR skyboxes and game-engine-style presentation workflows
- Great for content that benefits from fast iteration and export to view-only environments

## Release Description

This repository contains the Blender add-on used by FAST_EVEE_BLENDER to export whole scenes into `.glb` for fast rendering workflows.

The addon is a `.py` file that can be installed in Blender and used to export the entire scene as a single `.glb` file with animation, textures, and camera data.

Use the exported `.glb` with viewers like:
- https://gltf-viewer.donmccurdy.com/
- Godot, Unity, Unreal Engine
- FAST EVEE custom viewers and render engines

## Files

- `glb_exporter.py` — Blender add-on script
- `README.md` — project documentation
- `LICENSE` — copyright and usage restrictions
- `RELEASE.md` — release description for GitHub
- `.gitignore` — repository ignores for Python and Blender artifacts

## License

License Copyright (c) 2026 Automatic Video Cut

All rights reserved.

No part of this software may be copied, modified, distributed, or used commercially without explicit permission from the author.
