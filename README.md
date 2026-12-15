# Video Showcase

## Opening the project

Unreal Engine 5.8. Open `GameEnginesUOC.uproject` and accept rebuilding the modules.

### Required content for the R3 levels

`Level_R3_Final` uses the **InfinityGrasslands** pack provided with the course, which is not included in this repository because of its size. Install it as explained in the course material (*Part 4 – Dissenyant nivells*):

1. Copy the `XEnvInfinityGrasslands-main` folder into a `Plugins/` folder at the root of the project (next to `GameEnginesUOC.uproject`).
2. Copy the **contents** of `XEnvInfinityGrasslands-main/Content/` into the project's `Content/` folder.
3. Open the project and load `Content/Maps/Level_R3_Final`.

The Quixel Megascans textures and the Starter Content assets used by the levels are already included in the repository.

### R3 – Level design

[![R3 Video Showcase](https://img.youtube.com/vi/53uyYU_hq44/maxresdefault.jpg)](https://youtu.be/53uyYU_hq44)

[https://youtu.be/53uyYU_hq44](https://youtu.be/53uyYU_hq44)

### R2 – Gameplay mechanics

[![R2 Video Showcase](https://img.youtube.com/vi/osr2hQmkxBk/maxresdefault.jpg)](https://youtu.be/osr2hQmkxBk)

[https://youtu.be/osr2hQmkxBk](https://youtu.be/osr2hQmkxBk)

# Game Engines – Unreal Engine 5 (C++)

Coursework for the *Motores Gráficos* subject of the Master's Degree in Video Game Design and Development (UOC).

## Features

### R1 / R2 – Gameplay

- Third-person character with Enhanced Input, camera and C++ AnimInstance
- Free Mixamo character with its animations
- Interactable door (interface + line trace) and push trigger (overlap)
- Hitscan shooting with line tracing
- Static enemies with health that are destroyed when it runs out
- Animated portal (material) that teleports the player

### R3 – Level design

- **`Level_R3_Blocking`**: greybox of the level built only with BSP geometry (additive and subtractive brushes, stairs), at real scale (1 uu = 1 cm)
- **`Level_R3_Final`**: the same level developed with art
  - Sculpted landscape (sculpt, smooth, flatten, ramp, noise, erosion) painted with a two-layer weight-blended material (`M_Terrain`) using Quixel Megascans textures
  - Environment built with *Infinity Blade: Grass Lands* pieces, foliage painted with the Foliage tool and a lake with the Water plugin
  - Day/night cycle driven from the Level Blueprint by rotating the sun (with a moon light attached to it)
  - Niagara rain (`NG_Rain`), volumetric clouds, exponential height fog with volumetric fog
  - Cave with a campfire: fire and smoke particles, a point light and a fire sound with distance attenuation
  - Player, enemies, door, push trigger and a linked pair of portals (house ↔ cave)

Level flow: open area with cover and enemies → house (door + stairs + platform) → portal to the cave → portal back.

## Controls

| Key | Action |
|---|---|
| WASD | Move |
| Mouse | Camera |
| Space | Jump |
| Left click | Shoot |
| E | Interact |