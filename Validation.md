# Validation

**Validate Map** (Level Tools' Map tab) checks the open map and lists what's wrong, each with the
node it's about. Click a line to select that node. It reruns every time you save a map, and the
Map tab's title shows how many problems there are.

Errors are things that break the map in a match. Warnings are things you may have meant, but
probably didn't. Fix the errors before publishing.

## What it checks

### The map itself
- **The root is a `GameMap`.** Maps made with New Map always are.
- **A listing points at it.** Without a `MapInfo` (`<id>.tres`), it isn't a map the SDK can export.
- **There's a `PlayerSpawn`.** Without one, players start at the map's origin.
- **There's a `SpectatorCamera`.** Without one, spectators get a view from above the spawn.

### Spots
- **On ground:** every spot has ground within 0.6 m below it, and 1.9 m of headroom.
- **Bases:** each base spot has 3 m of flat, open ground round it.
- **Spacing:** spots are at least 2 m from any pad, and at least 1.5 m from spots of the same kind
  (coins and buttons count as one kind).
- **The spawn ring:** each of the 16 start places has ground.
- **Coins and buttons:** a map with no coin spots has no coins (so no items or pings), and one with
  no button spots has no button. These are warnings.

### Toys
- **Resting on something:** spring pads, boost pads, teleporters, updraft fans and hiding spots
  have no collision of their own, so each must sit on a surface. Tilted pads may sit up to 1 m above
  one.
- **Pad arcs:** a pad's flight is clear of walls and ceilings, and an aimed pad can reach its
  target.
- **Teleporters:** each has a partner, the partner is a teleporter, and the two point at each other
  (not at a third).
- **Swing bars:** only rotated round Y, and not scaled.
- **Ramps and stairs:** 45° or less, or players slide off.

### Modes
The summary lists which modes the map can host, and why it can't host the others (Base Tag needs
two base spots).

## When it's clean

**No problems found** means the map will load and play. It doesn't mean it plays well:
[playtest](Playtesting) it, with bots.
