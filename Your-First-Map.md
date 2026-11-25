# Your First Map

This walks you through a small map: two islands joined by a bridge, a spring pad, some coins, a
button, and two bases so it can host every mode. It takes about half an hour, and it covers every
step from an empty folder to a match with bots.

You'll need the SDK open in Godot 4.5.1 (see [Installing the SDK](Installing-the-SDK)).

**The finished map is in the SDK:** `maps/twin_peaks/`. It goes a little further than this
tutorial, with two more islands, a zipline, a grind rail, teleporters and an updraft fan. Open it to
compare with yours, or to see how a whole small map fits together. Yours is called My Peaks
below, since every map needs its own name.

## 1. Make the map

1. In the **Level Tools** dock (below the Inspector), open the **Map** tab.
2. Type a name, such as `My Peaks`, and press **New Map...**.

The SDK creates `maps/my_peaks/` and opens its scene. The folder name is the map's id. It holds:

- `my_peaks.tscn`, the map. Its root is a `GameMap`.
- `my_peaks.tres`, the map's listing (name, description, thumbnail, author).

The scene starts with a sky (`WorldEnvironment`), a `Sun`, a `SpectatorCamera`, a `PlayerSpawn`,
one island under `Geometry`, and empty groups for coin, button and base spots.

## 2. Add a second island and a bridge

1. Open the **Kit** tab and press **Island**. A see-through island follows the mouse.
2. Click about 30 m from the first island to drop it. Press **E** a few times before clicking to
   raise it: each press is one height step (set by **Height** in the dock).
3. Press **Esc** to stop placing.
4. Select the new island. In the Inspector, set **Radius** to `8` and turn on **Propeller**.
5. Press **Bridge**, aim it so it runs from one island toward the other (it runs away from the
   camera; **R** turns it 45°), and click to place it on the first island's edge. In the
   Inspector, set its **Size** so it reaches the other island.

Kit sizes snap to 0.5 m. If the second island is higher, tilt the bridge up to it (rotate it round
its X axis in the Inspector; keep it under 45°), use a **Ramp** (a solid wedge), or leave a gap and
let players jump it. The finished Twin Peaks uses tilted bridges. [Movement Numbers](Movement-Numbers) has how far they
can go.

## 3. Add a spring pad

1. Open the **Gameplay** tab and press **Spring Pad**. Click to place it on the first island.
2. Select the pad. A sunburst arc shows where it throws players, and a handle sits where they
   land.
3. Drag the handle onto the second island. The pad turns itself to hit that spot. The arc goes
   coral if a player would hit something on the way.

## 4. Add spots

Still on the Gameplay tab:

- **Coin Spot**: place eight or more, spread over both islands. Coins appear on them during a
  match, and players spend coins on items.
- **Button Spot**: place two or three. The slap button moves between them.
- **Base Spot**: place one on each island, on flat open ground (each base needs 3 m all round).
  Base Tag needs at least two.

Players start in a ring round the `PlayerSpawn` (4 m in radius by default, set by the map root's
**Spawn Radius**). To move it, select
**Player Spawn** and click where you want it.

## 5. Check it

On the Map tab, press **Validate Map**. It lists every problem with the node it's about. Click one
to select that node. Fix them until it says **No problems found**. It also runs each time you save.

[Validation](Validation) explains each check.

## 6. Name it and take its picture

1. Open `maps/my_peaks/my_peaks.tres` in the Inspector. Fill in **Display Name**,
   **Description** and **Author**.
2. In the 3D view, frame a view that shows off the map.
3. Press **Thumbnail** on the Map tab. It saves the view as `thumbnail.png` (640×360) and sets it on
   the listing. It's the map's picture in Start Match, on the loading screen and on the Workshop.

## 7. Play it

1. On the Map tab, pick a mode and a number of bots in the Package section.
2. Press **Playtest**. The first time, it asks where the game is: press **...** and pick
   `SuperMonsterTag.exe`. To find it in Steam, right-click the game, then Manage, then Browse local
   files.
3. The game opens straight into a match on your map.

While it's open, change something in Godot and press **Export Package** (or Playtest again), then
press **F5** in the game. The map reloads with your change. See [Playtesting](Playtesting).

## 8. Share it

**Export Package** writes the map to `exports/my_peaks/`. To publish it, follow
[Publishing to the Workshop](Publishing-to-the-Workshop).

## Next

- [Toys](Toys) for everything that moves players: swing bars, ziplines, teleporters and more.
- [Design Tips](Design-Tips) for what makes a good tag map.
- The finished Twin Peaks is in `maps/twin_peaks/`. Open it to see how things are done.
