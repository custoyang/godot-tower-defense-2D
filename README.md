# Godot Tower Defense 2D

A small Godot 4.5 prototype for a top-down 2D tower defense game. The project currently includes a playable starter scene with a handcrafted tilemap, blocked build areas, and three turret variants that rotate to track the mouse cursor.

## Current State

This repository is an early foundation for a tower defense game rather than a full gameplay loop. Right now the project focuses on scene composition, assets, and basic turret behavior.

Implemented so far:

- A Godot 4.5 project configured for `GL Compatibility`
- A main scene loader in `SceneHandler.tscn`
- One map scene with terrain, props, and tower exclusion tiles
- Three turret scenes:
  - `GunT1`
  - `GunT2`
  - `MissileT1`
- Simple aiming logic in GDScript so each turret rotates toward the mouse position

Not implemented yet:

- Enemy spawning and pathing
- Projectile firing
- Damage, health, and wave management
- Tower placement UI
- Economy, upgrades, and win/lose states

## Project Structure

```text
.
├── Assets/
│   ├── Environment/
│   └── Towers/
├── SceneHandler.tscn
├── Scenes/
│   ├── Map/
│   │   └── map_1.tscn
│   └── Turrets/
│       ├── gunT1.gd
│       ├── gunT1.tscn
│       ├── gunT2.gd
│       ├── gunT2.tscn
│       ├── missile_t_1.gd
│       └── MissileT1.tscn
└── project.godot
```

## How It Works

- `project.godot` points the game to `SceneHandler.tscn` as the main scene.
- `SceneHandler.tscn` instantiates `Scenes/Map/map_1.tscn`.
- `map_1.tscn` contains:
  - A ground `TileMap`
  - A `TowerExclusion` `TileMap` for blocked/occupied spaces
  - Three pre-placed turret instances for testing
- Each turret script calls `look_at(get_global_mouse_position())` during physics updates so the turret head follows the cursor.

## Running The Project

### Requirements

- Godot Engine 4.5 or newer

### Open In Godot

1. Launch Godot.
2. Import this folder as a project.
3. Open the project and run the main scene.

### What To Expect

When the scene starts, you will see a top-down map with three towers already placed. Moving the mouse around the window will cause the turret heads to rotate and follow the cursor.

## Assets

The repository includes imported art assets under `Assets/` for environment tiles, props, and tower sprites. A source asset zip is also included in the repository root for reference.

## Suggested Next Steps

- Add enemy pathing using a defined route across the map
- Spawn projectiles from the turret muzzle markers
- Build a tower placement and validation system using the exclusion tilemap
- Add combat stats such as range, fire rate, and damage per tower
- Create wave and resource systems to turn the prototype into a playable loop
