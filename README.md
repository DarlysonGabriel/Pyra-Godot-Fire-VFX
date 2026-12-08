# Fire VFX — Godot Fire Particle Template

<p align="center">
  <strong>A small 3D fire VFX prototype for Godot, built with GPU particles and editable material resources.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Engine-Godot%204.7-478cbf?logo=godot-engine&logoColor=white" alt="Godot 4.7">
  <img src="https://img.shields.io/badge/Renderer-GL%20Compatibility-478cbf" alt="GL Compatibility renderer">
  <img src="https://img.shields.io/badge/Type-3D%20VFX-orange" alt="3D visual effects">
  <img src="https://img.shields.io/badge/Status-Prototype-orange" alt="Prototype">
</p>

## Overview

This repository contains a **3D fire particle effect prototype** made with Godot 4.7. The project explores a semi-realistic fire effect using GPUParticles3D, a billboarded quad, a particle process material, and a separate visual material.

The current branch contains one fire configuration intended as a starting point for further visual experiments. It is not yet a complete collection of reusable fire presets.

## Project direction

The project aims to grow into a small, reusable fire VFX template:

- **Flame appearance:** improve the texture, silhouette, brightness, and color distribution.
- **Reusable variants:** provide different fire sizes and behaviors, such as a candle, torch, campfire, and larger fire.
- **Layered effects:** add secondary particles such as sparks, embers, and smoke.
- **Easy customization:** keep particle settings and visual materials editable through Godot resources.

These are development goals. They should not be considered implemented features yet.

## Current prototype

The repository currently includes:

- A GPUParticles3D node with 50 particles.
- Spherical particle emission with a radius of 0.2.
- Upward particle movement, initial velocity variation, and radial velocity.
- A ParticleProcessMaterial with color, scale, and alpha curves.
- A billboarded QuadMesh for rendering the particles.
- A StandardMaterial3D that uses the fire texture and particle vertex colors.
- A single 512 × 512 texture at ASSETS/Textures/fire_T.png.

There are currently no custom GDScript scripts in the project. The effect is configured through Godot scenes and .tres resources.

## Technology

| Component | Current setup |
|---|---|
| Engine | Godot 4.7 |
| Project type | 3D visual effect |
| Particle system | GPUParticles3D |
| Particle material | ParticleProcessMaterial |
| Visual material | StandardMaterial3D |
| Rendering | GL Compatibility |
| Main texture | 512 × 512 PNG |

A matching Godot 4.7 installation is recommended when opening the project.

## Getting started

1. Install [Godot 4.7](https://godotengine.org/download/).
2. Clone or download this repository.
3. Open Godot's Project Manager.
4. Select **Import** and choose the repository's project.godot file.
5. Open the imported project.

### Running the current scene

The current particle scene is located at res://SRC/Scenes/word.tscn.

1. Open word.tscn from the FileSystem panel.
2. Run the current scene with **F6**.

The project does not currently define run/main_scene in project.godot. A default entry scene still needs to be configured before **F5 (Run Project)** can be used as the normal launch workflow.

## Customization

The current effect can be adjusted directly through the existing scene and resources:

| File | Purpose |
|---|---|
| SRC/Scenes/word.tscn | Particle node, particle count, and draw mesh |
| SRC/Data/fire part.tres | Emission, velocity, direction, color ramp, scale, and alpha behavior |
| SRC/Data/fire material.tres | Texture, transparency, billboard mode, and surface rendering |
| ASSETS/Textures/fire_T.png | Texture used by the fire material |

Changes to the particle process material affect the behavior of the particles. Changes to the visual material and texture affect how each particle is rendered.

## Repository structure

```text
.
├── ASSETS/
│   ├── Textures/
│   │   ├── fire_T.png
│   │   └── fire_T.png.import
│   └── icon.svg
├── SRC/
│   ├── Data/
│   │   ├── fire material.tres
│   │   └── fire part.tres
│   └── Scenes/
│       └── word.tscn
├── .editorconfig
├── .gitattributes
├── .gitignore
├── README.md
└── project.godot
```

- ASSETS/Textures/ stores the texture used by the current effect.
- SRC/Data/ contains the particle process and visual material resources.
- SRC/Scenes/ contains the scene that holds the GPUParticles3D node.
- project.godot stores the project and rendering configuration.

The current scene uses the name word.tscn and its root node is named Word. The naming should be corrected to World as part of a future cleanup, while preserving resource references.

## Development notes

This project is an early visual prototype. The texture, particle settings, scene organization, and available presets may change as the effect develops.

The current texture has a cloudy, energy-like appearance. A more flame-shaped texture and additional particle layers would help the effect read more clearly as fire. The project also needs a default main scene and additional fire configurations.

When changing files or directories, preserve Godot's resource references. Renaming imported assets or moving scenes and resources may require updating their paths and re-importing resources in the editor.

Bug reports and focused improvement proposals can be submitted through the [GitHub Issues](https://github.com/DarlysonGabriel/Fire-Godot-Tamplete/issues) page.

## Assets and licensing

The repository does not currently include a license file or a complete asset-credit document. The origin and reuse terms of the included fire texture should be verified and documented before redistribution. Do not assume that third-party assets are free to reuse just because they are present in the repository.

---

<p align="center">
  <sub>Fire VFX prototype by <a href="https://github.com/DarlysonGabriel">DarlysonGabriel</a>.</sub>
</p>
