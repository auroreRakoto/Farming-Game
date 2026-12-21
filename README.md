# Solo Farming Game

A 2D farming game prototype built with **Unity and C#**, combining tilemap-based gameplay with custom editor tooling for procedural pond placement.

The project started as a learning project based on a Udemy course. It has since been extended with personal experiments, most notably a custom **Pond Generator** integrated directly into the Unity Editor.

> **Project status:** prototype / learning project. The repository contains a playable foundation and custom level-design tooling, but not a complete farming simulation.

## Highlights

- **2D tilemap foundation** for building a farm environment.
- **Player movement and animation** driven by Unity's Input System.
- **Camera follow and map clamping** to keep the player within the playable area.
- **Tool selection** for ploughing, watering, planting, and harvesting.
- **Crop-state model** with soil and growth stages.
- **Custom Pond Generator** exposed through a Unity Editor window.
- **Square and circular pond placement** using configurable tilemap tiles.

## Custom editor tool: Pond Generator

One of the main personal extensions is a small level-design tool that creates ponds on a Unity Tilemap.

The tool is accessible from the Unity Editor menu:

`Tools > Pond Generator`

It lets the user assign a `PondGenerator` component, specify pond dimensions and a tilemap offset, then generate a pond directly in the scene.

### Supported shapes

| Shape | Implementation |
|---|---|
| Square | Places center, edge, and outer-corner tiles in a rectangular grid. |
| Circle | Uses a distance-to-center calculation and selects directional edge tiles. |

The generator relies on configurable `TileBase` references for the pond center and its borders. This keeps the generation logic independent from a particular tileset.

**Current scope:** the `Random` value exists in the shape enum, but random-shape generation is not implemented. The editor window and generator are a prototype rather than a finished production tool.

## Farming prototype

The gameplay scripts establish a basic interaction loop:

1. Move the player around the tilemap environment.
2. Select one of the available tools.
3. Plough a barren soil block.
4. Water the soil or plant a crop.
5. Advance crop stages in the current prototype and harvest a ripe crop.

The `GrowBlock` component defines the following stages:

`barren → ploughed → planted → growing1 → growing2 → ripe`

The project includes sprite references for soil and crop states. Crop progression is currently experimental: a test input advances growth in the Unity Editor when the block is watered. A complete time-based crop simulation is not part of the current implementation.

## Architecture

```text
Unity Scene
├── PlayerController
│   ├── Movement through Rigidbody2D
│   ├── Input System actions
│   └── Tool selection and use
├── CameraController
│   └── Follow target with map-bound clamping
├── GrowBlock
│   ├── Soil state and visuals
│   └── Crop state and visuals
├── UIController
│   └── Toolbar selection feedback
└── PondGenerator
    └── Tilemap-based pond placement

Unity Editor
└── PondGeneratorWindow
    └── Configures and invokes PondGenerator
```

### Main scripts

| Script | Responsibility |
|---|---|
| `PlayerController.cs` | Player movement, animation parameters, tool selection, and tool actions. |
| `CameraController.cs` | Camera follow and orthographic map-bound clamping. |
| `GrowBlock.cs` | Soil state, watering, crop stages, and harvesting. |
| `UIController.cs` | Toolbar positioning and selected-tool indicator. |
| `PondGenerator.cs` | Square and circular pond generation on a Tilemap. |
| `PondGeneratorWindow.cs` | Custom Unity Editor window for configuring pond generation. |

## Tech stack

- **Engine:** Unity 6 (Editor version `6000.0.50f1`)
- **Language:** C#
- **Rendering:** Universal Render Pipeline (2D)
- **World representation:** Unity Tilemap
- **Input:** Unity Input System
- **Editor tooling:** Unity Editor scripting / `EditorWindow`

## Getting started

### Requirements

- Unity Hub
- Unity Editor **6000.0.50f1**
- Git

### Open the project

1. Clone the repository:

   ```bash
   git clone https://github.com/auroreRakoto/Farming-Game.git
   ```

2. In Unity Hub, choose **Add project from disk** and select the cloned folder.
3. Open the project with Unity `6000.0.50f1`.
4. Open the main scene at `Assets/Scenes/Main.unity`.
5. Enter Play Mode.

The project uses packages declared in `Packages/manifest.json`; Unity Package Manager resolves them when the project is opened.

### Open the Pond Generator

1. Open the main scene.
2. Make sure a GameObject with a `PondGenerator` component is present and configured with a Tilemap and the required pond tiles.
3. Select **Tools > Pond Generator** from the Unity menu.
4. Set the dimensions and tilemap offset, then choose **Generate Pond**.

## Current limitations

This repository is a work in progress and should be evaluated as a prototype.

- The player tool interaction currently finds the first `GrowBlock` in the scene rather than targeting a block based on player position.
- Crop growth is not driven by an in-game day or time system.
- The pond generator supports square and circular shapes; the declared random option is not implemented.
- The current editor window is functional in concept but still contains prototype UI text.
- A complete planting, inventory, shop, and economy loop is not implemented.
- Perlin-noise water generation, bitmask autotiling, and biome transitions are not present in the current scripts.

## Learning objectives

This project explores practical Unity development topics:

- Building 2D environments with Tilemaps.
- Implementing player movement and animation.
- Structuring simple gameplay interactions with components.
- Creating custom editor tools with `EditorWindow`.
- Generating tilemap layouts procedurally from code.

## Credits

The project uses art and other resources from the **Tiny Wonder Farm / James Doyle** asset collection included in the repository, along with Unity and TextMesh Pro resources. The project originated from a Udemy course and includes personal extensions and experiments.

Please refer to the original asset and course terms when reusing third-party resources.

---

*This README describes the implementation currently present in the repository; planned features are intentionally not presented as completed functionality.*
