# What a Map Can Contain

## Why maps are never code

A Godot scene or `.pck` can carry scripts that run as soon as it loads, so a downloaded one could
do anything on every player's computer. Super Monster Tag maps are **data only**.

When you export, the SDK writes your map as a list of nodes and their settings (see
[Package Format](Package-Format)). Players' games then build the map themselves, from the game's
own scripts. Anything that isn't on the lists below is left out on export, with a line saying
what and why. A map from anyone is safe to play.

## What you can use

### The game's pieces and toys
Everything on Level Tools' Kit and Gameplay tabs, plus the lobby's rides:

- **Kit:** `KitBox`, `KitCylinder`, `KitIsland`, `KitRamp`, `KitStairs`, `KitBarrier`,
  `KitBuilding`, `KitAwning`, `KitBandstand`, `KitBed`, `KitFountain`.
- **Platforms:** `CollapsingPlatform`, `MovingPlatform`, `SpinningTop`.
- **Models:** `LevelModel` (your own models, or the game's).
- **Decoration:** `StringLights`, `TownClock`.
- **Rides:** `Zipline`, `GrindRail`.
- **Lobby attractions:** `BounceZone`, `Carousel`, `FerrisWheel`, `WhackAMonster`, `Strongman`.
- **Toy scenes:** the spring pad, boost pad, swing bar, teleporter, updraft fan and hiding spot.

### Godot's own nodes
| Kind | Nodes |
| --- | --- |
| Structure | `Node3D`, `Marker3D`, `Camera3D`, `Path3D` |
| Geometry | `MeshInstance3D`, `StaticBody3D`, `CollisionShape3D` |
| CSG | `CSGCombiner3D`, `CSGBox3D`, `CSGCylinder3D`, `CSGSphere3D`, `CSGTorus3D`, `CSGPolygon3D`, `CSGMesh3D` |
| Light and sky | `WorldEnvironment`, `DirectionalLight3D`, `OmniLight3D`, `SpotLight3D`, `ReflectionProbe` |
| Effects | `Decal`, `Label3D`, `Sprite3D`, `FogVolume`, `GPUParticles3D`, `CPUParticles3D` |

### Resources
| Kind | Resources |
| --- | --- |
| Meshes | `BoxMesh`, `CylinderMesh`, `SphereMesh`, `CapsuleMesh`, `PlaneMesh`, `QuadMesh`, `PrismMesh`, `TorusMesh`, `TextMesh`, `PointMesh` |
| Materials | `StandardMaterial3D`, `ORMMaterial3D`, `ShaderMaterial` (with the game's shaders), `ParticleProcessMaterial`, `FogMaterial` |
| Collision shapes | `BoxShape3D`, `CylinderShape3D`, `SphereShape3D`, `CapsuleShape3D`, `ConvexPolygonShape3D`, `ConcavePolygonShape3D`, `WorldBoundaryShape3D`, `HeightMapShape3D` |
| Textures and curves | `Gradient`, `GradientTexture1D`, `GradientTexture2D`, `NoiseTexture2D`, `FastNoiseLite`, `Curve`, `CurveTexture`, `Curve3D` |
| Sky | `Environment`, `Sky`, `ProceduralSkyMaterial`, `PhysicalSkyMaterial`, `PanoramaSkyMaterial` |

### Files
- **The game's own files** under `assets/models/level/`, `assets/environments/`, `assets/fonts/`,
  `assets/shaders/` and `assets/textures/`. They're named by path, not copied.
- **Your own models** (`.glb`) and **images** (`.png`, `.jpg`, `.webp`), copied into the package. See
  [Your Own Models](Your-Own-Models).

## What you can't use

| Not allowed | Instead |
| --- | --- |
| Scripts of your own | The kit pieces and toys. |
| Scenes of your own (`.tscn`) inside the map | Build it in the map from kit pieces and models. |
| A model placed as a scene (dragged in from the FileSystem) | Place it from the Models tab, as a `LevelModel`. |
| Shaders of your own | The game's shaders, or `StandardMaterial3D`. |
| Sounds and music | Toys' own sounds, and the map's **Ambience** setting. |
| Fonts of your own | The game's fonts, for `Label3D` and `TextMesh`. |
| Other node types (`Area3D`, `RigidBody3D`, `AnimationPlayer`, `NavigationRegion3D`...) | The toys, which do what most of these would. |
| Node metadata | Nothing: it's never saved. |

Node paths that point outside the map are cleared, so a teleporter's **Partner** must be the other
teleporter in the same map.

## Limits

| | Limit |
| --- | --- |
| Nodes | 30,000 |
| Resources | 30,000 |
| `map.json` | 32 MB |
| Each model or image | 128 MB |
| Thumbnail (for the Workshop) | 1 MB |

Big maps take longer to download and to build. A typical map is well under these.

## Future versions

The lists only grow: a published map keeps working as the game updates. A map that uses something
newer than a player's game (a piece added in a later version, or a newer package format) won't
load for them, and their game tells them to update.
