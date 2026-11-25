# Installing the SDK

## What you need

- **Godot 4.5.1**, the standard build (not .NET), from the
  [Godot archive](https://godotengine.org/download/archive/4.5.1-stable/). Other versions may open
  the project but aren't supported. Maps made in them can break.
- **Super Monster Tag**, to playtest and publish. Each SDK release is made for one version of the
  game. Its README says which.
- **The SDK zip**, from the [Releases page](https://github.com/Cudzer/SuperMonsterTagMapSDK/releases/latest) of the SDK's GitHub repository.

## Opening it

1. Unzip the SDK somewhere you'll keep it, such as `Documents\SuperMonsterTagMapSDK`.
2. Start Godot 4.5.1, press **Import**, and pick the SDK's `project.godot`.
3. The first open imports every model and texture, which takes a minute or two. Wait for the
   progress bar to finish before opening a map.

The **Level Tools** dock appears below the Inspector. If it doesn't, turn it on in **Project →
Project Settings → Plugins**.

## What's in the folder

| Folder | What it is |
| --- | --- |
| `maps/` | Your maps, one folder each. The example map is here too: Twin Peaks, the finished [Your First Map](Your-First-Map). |
| `assets/models/level/` | The game's level models. Put your own models in a folder of your own here. |
| `assets/environments/` | The game's skies and lighting setups. |
| `exports/` | Where Export Package writes your map packages. |
| `addons/level_tools/` | The Level Tools dock. |
| `scripts/`, `scenes/` | The game's kit pieces and toys. |
| `sdk/` | Stand-ins for game code the toys refer to, so the project opens without the game. |

**Don't change** `addons/`, `assets/` (apart from your own models), `scenes/`, `scripts/` or
`sdk/`. They're the game's files. The game always uses its own copies, so changes there never reach
players, and each SDK update replaces them.

## Updating to a new SDK

When the game updates, a new SDK comes with it:

1. Unzip the new SDK into a new folder.
2. Copy across your own `maps/<id>/` folders and your model folders under `assets/models/level/`.
3. Open the new SDK and let it import. Then open each map, **Validate Map** and export it again.
4. In the game's **My Maps**, add the new SDK's `exports` folder and remove the old one.
