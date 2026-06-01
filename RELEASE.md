# Release Description

This Blender addon is designed to work with the FAST_EVEE_BLENDER ecosystem as a fast export path for scene content.

It integrates with # FAST_EVEE_BLENDER:
- Addon and render engine to replace slow Eevee using game engine technology
- Fast remote rendering via https://fast-evee-blender.vercel.app/
- Export Blender scenes into one optimized `.glb` file for faster playback and rendering

Usage flow:
1. Download the Python addon from the `glb-engine/blender-addon` folder of the FAST_EVEE_BLENDER repo.
2. Install it in Blender as a normal addon.
3. Export the entire Blender scene to a single `.glb` file, including animation, textures, camera data, and materials.
4. Load the `.glb` into a viewer or engine for faster rendering than Blender's internal render, especially for stylized 2D/NPR content.

Why this integration matters:
- The `.glb` file is a compact, baked scene representation that game engines and GLTF viewers can process quickly.
- It converts geometry to triangles for better compatibility with real-time renderers.
- It is intended for stylized, animation-heavy work where Blender's render engines are slower than game-engine-like playback.

Supported workflows:
- Use https://gltf-viewer.donmccurdy.com/ for easy preview and screen recording
- Use game engines like Godot, Unity, or Unreal for more advanced playback and rendering
- Use the FAST_EVEE_BLENDER custom viewer when available

Note: This addon is built for quick scene export and does not replace simulation workflows unless the simulation is baked into exported animated geometry.
