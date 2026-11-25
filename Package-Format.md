# Package Format

You never need to edit a package by hand. Export Package writes it, and the game reads it. This
page is for the curious, and for anyone writing tools.

## The folder

```
exports/my_peaks/
├── map.json          the map
├── thumbnail.png     its picture (640×360)
└── files/            your own models and images, by their path in the SDK
    └── assets/models/level/my_map/crate.glb
```

The folder is what goes to the Workshop. Only `map.json`, `thumbnail.png` and the model and image
files under `files/` are uploaded. Anything else in the folder is left behind.

## `map.json`

```json
{
  "format": 1,
  "game_version": "0.1.0",
  "info": { "name": "My Peaks", "description": "...", "author": "You",
            "excluded_modes": [], "ambience": "none", "sort_order": 10 },
  "resources": [ ... ],
  "nodes": [ ... ]
}
```

- **`format`:** the package format's version. A game that only knows an older format refuses the
  map and says to update.
- **`game_version`:** the SDK version that wrote it (for information).
- **`info`:** the listing from the map's `.tres`. `excluded_modes` are mode numbers: 0 Free Tag,
  1 Elimination, 2 Team Tag, 3 Base Tag, 4 Stuck in the Mud, 5 Hivemind.

### Nodes

The map's node tree, parents before children. The first node is the `GameMap` root.

```json
{"class": "GameMap", "name": "MyPeaks", "parent": -1, "props": {"spawn_radius": "f:6.0"}}
{"class": "WorldEnvironment", "name": "WorldEnvironment", "parent": 0, "props": {"environment": {"res": 0}}}
{"class": "KitIsland", "name": "StartIsland", "parent": 2, "props": {"radius": "f:10.0"}}
```

- **`class`:** an engine class or one of the game's classes from the lists in
  [What a Map Can Contain](What-a-Map-Can-Contain). Never a script or scene path.
- **`parent`:** the index of the parent node.
- **`props`:** only the properties that differ from a new node of that class.

### Resources

Resources the nodes use, referred to by index (`{"res": 0}`, or `{"res_array": [1, 2]}` for a
list). Each is one of:

```json
{"base": "res://assets/environments/sky.tres"}
{"file": "files/assets/models/level/my_map/crate.glb"}
{"class": "BoxMesh", "props": {"size": {"type": "Vector3", "args": [2.0, 1.0, 2.0]}}}
```

- **`base`:** one of the game's own files, by path.
- **`file`:** one of the package's own files.
- **`class`:** a resource built from its properties.

### Values

Values are Godot's JSON encoding of native types (`JSON.from_native`), so floats and ints keep
their type:

- `"f:1.5"` is a float.
- `"i:3"` is an int.
- `{"type": "Vector3", "args": [...]}` is a vector, colour, transform and so on.

Objects can't be encoded this way, which is part of what keeps packages free of code.

## How the game builds it

The game reads `map.json` and creates each node from its own class list. It then sets each
property, checking it exists and has the right type, and loads resources (game files by path,
package files as plain data). A setting it doesn't understand is skipped and reported; a class it
doesn't know stops the build with a message to update the game. Node paths that lead outside the
map are cleared.

## The package's fingerprint

Players in a lobby must all have the same version of a map. The game fingerprints a package (a
SHA-256 over `map.json` and everything under `files/`, not the thumbnail) and compares it with the
host's. Any change you export makes a new version.
