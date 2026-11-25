# Map Settings

A map has two files in `maps/<id>/`:

- `<id>.tscn`, the map scene, whose root is a `GameMap`.
- `<id>.tres`, its listing (a `MapInfo`).

The folder name is the map's id. Pick it once: it's how players' games remember the map.

## The listing (`<id>.tres`)

Open it in the Inspector.

| Setting | What it's for |
| --- | --- |
| **Display Name** | The name in Start Match, on the loading screen and on the Workshop (up to 48 characters). |
| **Description** | A line or two about the map (up to 400 characters). It's also the Workshop description to start with. |
| **Thumbnail** | Its picture, 16:9. Make it with the Map tab's **Thumbnail** button, which saves 640×360. It's the Workshop preview too, so it must be under 1 MB. |
| **Excluded Modes** | Modes this map shouldn't host, even if it has what they need. |
| **Author** | Your name, shown as "by …" in Start Match and My Maps. |
| **Ambience** | Background sound: `none`, or `islands` (wind and birds). |

**Scene** points at the map scene. New Map sets it, so leave it alone.

## The map root (`GameMap`)

Select the scene's root node.

| Setting | Default | What it's for |
| --- | --- | --- |
| **Spawn Radius** | 4 | The ring players start in round `PlayerSpawn`. Every place in it needs ground. |
| **Fall Distance** | 25 | How far below the map's lowest geometry a falling player drops before wrapping. |
| **Wrap Clearance** | 15 | How far above the map's highest geometry they reappear. |

### Falling wraps around

There's no death or respawn. A player who falls off the map drops on through the sky and comes
back in from above it, keeping their speed and position across the map. So a miss costs time,
not the match. Players more than 15 m outside the map's footprint are pulled back to its edge.

On maps with solid ground all round, players never fall far enough for this to matter.

## Sky and lighting

The map's `WorldEnvironment` sets the sky, ambient light, fog and glow. Its `Sun` (a
`DirectionalLight3D`) lights the map and casts its shadows.

The quickest way to a good look is one of the game's environments in `assets/environments/`:

| Environment | Look |
| --- | --- |
| `sky.tres` | Blue daytime sky with cartoon clouds (the floating islands; New Map uses it). |
| `sky_sunset.tres` | Purple-to-orange sunset, a big low sun, orange fog (Rooftop Town). |
| `night.tres` | Night sky with stars and a small moon (the lobby). |
| `playroom.tres` | Indoors: no sky, a warm background, soft shadows in corners (the Giant's Playroom). |

You can also build your own `Environment` with a `ProceduralSkyMaterial` or
`PhysicalSkyMaterial`, or a `PanoramaSkyMaterial` with your own sky image.

**Turn the Sun** to match the sky. A low sun gives long shadows. Keep the sun's shadow distance
modest (the starter map uses 160 m), or shadows get blurry.

More lights (`OmniLight3D`, `SpotLight3D`) are fine. Every light that casts shadows costs
everyone frame rate, so use shadows on a few only.

## The spectator view

`SpectatorCamera` is what eliminated players see before their ghost arrives, and what players
joining mid-match see. Point it at the heart of the map. Without one, the game adds a camera
looking down from above the spawn.

## Sound

Maps can't bring their own sounds (see [What a Map Can Contain](What-a-Map-Can-Contain)). Toys
make their own noises (pads, teleporters, fountains, ziplines), and **Ambience** can borrow the
islands' wind and birds.
