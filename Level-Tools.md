# Level Tools

**Level Tools** is the dock below the Inspector. It places kit pieces, models and toys, checks
your map, and exports and playtests it.

## Placing things

The **Kit**, **Models** and **Gameplay** tabs each hold buttons. Press one to arm that item. A
see-through preview then follows the mouse in the 3D view.

| Key | What it does |
| --- | --- |
| Click | Drop the item onto the surface under the mouse. Stay armed to place another. |
| R | Turn the preview 45°. |
| Q / E | Lower / raise the preview one height step. A sunburst stem shows how far above the surface it is. |
| Esc | Stop placing. |

Items face away from the camera, in 90° steps, so ramps, bridges and walls run the way you're
looking.

### Grid, height and colour

- **Grid** snaps placement horizontally: Off, 0.5, 1, 2 (the default) or 4 m.
- **Height** is how far Q / E, Page Up / Page Down and the Up / Down buttons move things: 0.25,
  0.5, 1 or 2 m.
- **Colour** (Kit tab): **Preset** gives each piece its own colour (berry bridges and ramps, teal
  walls and so on). A swatch paints every piece you place in that colour.

### Moving the selection

With nothing armed:

| Key | What it does |
| --- | --- |
| Page Up / Page Down | Raise / lower the selected nodes one height step. Repeats merge into one undo. |
| End | Drop the selection onto the surface below it. |

The dock's **Up**, **Down** and **Drop** buttons do the same.

### Where things go

- **Kit pieces and toys** go under the map's `Geometry` node.
- **Spots** go into their group: `CoinSpawnPoints`, `ButtonSpawnPoints` or `BaseSpawnPoints`.
- **Player Spawn** moves the map's one spawn rather than adding another.

Missing parents are created for you. Each placement is one undo.

## The tabs

- **Kit:** platforms, islands, ramps, stairs, bridges, walls, pillars, buildings, fountains, the
  bandstand, beds, barriers, and the ice, mud and finish pieces. See [Kit Pieces](Kit-Pieces).
- **Models:** every GLB under `assets/models/level/`, grouped by folder, with thumbnails. Your own
  models appear here too. See [Your Own Models](Your-Own-Models).
- **Gameplay:** the spawn, the spots and every toy. See [Toys](Toys) and
  [Spots and Modes](Spots-and-Modes).
- **Map:**
  - **Validate Map** lists problems (see [Validation](Validation)). It reruns on every save, and the
    tab's title shows how many there are.
  - **New Map...** creates a map folder and a starter island.
  - **Thumbnail** saves the current 3D view as the map's picture.
  - **Package:**
    - **Export Package** writes `exports/<id>/`.
    - **Playtest** exports, then opens the game on the map, in the mode and with the bots you pick.
    - **Game** is where the game's `SuperMonsterTag.exe` is.

## Editor helpers

- **Selecting kit pieces:** click them like any node. Their meshes are generated, so the dock adds
  click shapes and draws a sunburst box round a selected piece.
- **Spring pads:** a selected pad shows its flight arc and a landing handle. Drag the handle onto a
  surface to aim the pad (see [Toys](Toys)).
- **Ziplines, grind rails, string lights and moving platforms:** a selected one has a handle on
  its far end. Drag it into place.
- **Spots:** each kind shows a coloured ring, post and label. The spawn's ring is the spawn
  circle, and a base spot's ring is the base's 3 m.

None of these show in the game or in thumbnails.
