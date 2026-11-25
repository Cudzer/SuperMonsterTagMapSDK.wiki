# Your Own Models

Maps can use your own 3D models and images. They travel inside your map's package, so everyone who
plays the map gets them.

## Adding a model

1. Export it from your 3D app as **glTF binary (`.glb`)**.
2. Put it in a folder of your own under `assets/models/level/`, such as
   `assets/models/level/my_map/crate.glb`. Use your own folder name, not one of the game's.
3. Godot imports it. It appears on Level Tools' **Models** tab, under a heading named after your
   folder.
4. Place it like any other item. It's placed as a `LevelModel` node.

On export, the SDK knows which files are the game's and which are yours. Your models are copied
into the package under `files/`, and the game's are named by path.

## Modelling for the game

- **Origin:** put it at the centre of the model's base, like kit pieces, so it sits where you
  click.
- **Scale:** 1 unit is 1 metre. A player is 1.8 m tall and 0.8 m wide.
- **Materials:** the model keeps its own materials. **Embed its textures in the GLB** (Blender's
  glTF Binary export does this by default). The game loads the GLB file by itself, so textures
  kept as separate files beside it would be missing.
- **Size:** each file can be up to 128 MB, but players download your map before they play it, so
  keep models lean.
- **No animation:** models are static. For motion, put a model on a moving platform (see
  [Toys](Toys)).

## Collision

A placed model's **Collision** setting decides what players bump into:

| Collision | Use it for |
| --- | --- |
| **MESH** (the default) | The exact shape. Best for most things. |
| **HULL** | A shrink-wrapped convex shape. Cheaper; fine for rocks and blobs. |
| **BOX** | Its bounding box. Cheapest; good for crates. |
| **SLOPE** | A smooth slope from the bottom to the top step. Use it for **stairs**, which players can't climb step by step. Files with "stair" in the name get it automatically. |
| **NONE** | Decoration players pass through, or a model that brings its own collision. |

**Model Scale** scales the model and its collision together. Use it instead of scaling the node.

## Images

`.png`, `.jpg` and `.webp` files in your folder can be used as textures on materials in the map, such
as a `StandardMaterial3D`'s Albedo texture on a CSG box or a decal. They're packaged the same way as
models.

## What can't come in

Scenes (`.tscn`), scripts, shaders, sounds and fonts of your own can't be in a map. See
[What a Map Can Contain](What-a-Map-Can-Contain) for why, and what you can use instead.
