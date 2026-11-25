# Kit Pieces

Kit pieces are the building blocks on the **Kit** tab. Each is a node whose settings are a few
exports in the Inspector (size, colour, surface). The piece builds its own mesh and collision from
them every time it loads, so a map saves only those settings.

## Rules for every piece

- **Sizes snap to 0.5 m.** A size of 1.2 becomes 1.0. Plan steps and gaps on the half-metre grid.
- **The origin is the centre of the footprint, on its base.** A piece placed at y = 3 with a height
  of 1 has its top at y = 4.
- **Ramps and stairs rise toward −Z** (away from the camera when placed).
- **Don't scale pieces.** Change their size exports instead. Scaled collision behaves badly.
- **A piece's generated parts aren't yours.** They're rebuilt every load and never saved, and
  anything you add inside them is left out on export (the export says so).

## Common settings

Every kit piece has:

- **Color:** one of the game's swatches: Teal, Seafoam, Mint, Lagoon, Deep Teal, Abyss, Coral,
  Sunburst, Berry, Sand, Moss, Lilac, Frost, Sky, Brick, Asphalt and Cream.
- **Surface:** how it plays to stand on.
  - **Normal.**
  - **Ice:** players keep their momentum and turn slowly, and slides run long.
  - **Mud:** running is about half speed, jumps are lower, and slides stop short.
- **Finish:** how its top looks. It doesn't change how it plays.
  - **Plain.**
  - **Asphalt:** road grit, patches, cracks and manholes.
  - **Grass:** mowing stripes, clumps and flowers.
  - **Paving:** flagstones with a stone border.
  - **Sidewalk:** concrete slabs with a kerb.
  - **Dirt:** earth with damp patches and pebbles.
  - **Wood:** floorboards.
  - **Rug:** fringed ends, a border and a medallion.
  - **Wallpaper:** papers the sides instead of the top, lined up from height 0.

Ice and Mud win over a Finish.

## The pieces

| Piece | What it's for | Key settings |
| --- | --- | --- |
| **Platform**, **Block**, **Bridge**, **Wall** | Boxes to stand on, hide behind, cross or wall-run along. All are the same piece (`KitBox`) with different starting sizes. | Size |
| **Pillar** | A round column. | Radius, Height, Sides |
| **Island** | A round floating island: a top slab, a rock cone below and optional decoration. Its top is Thickness above where you click. | Radius, Thickness, Rock Depth, Rock Color, Propeller, decor options |
| **Stepping Stone** | A small island, for hops. A single jump climbs about 1.4 m between stones. | as Island |
| **Ramp** | A solid slope: a wedge down to its base. Keep it at 45° or less, or players slide off. For a lighter look across a gap, tilt a Bridge instead (rotate it round X), as Twin Peaks does. | Size |
| **Stairs** | Steps that walk like a ramp, because players can't step up tall lips. | Size, Steps |
| **Building** | A town building with painted windows, a storefront, a parapet and roof props. Players can wall-run its walls and climb its props. | Size, Trim Color, Storefront, Parapet, Roof Props, Water Tower |
| **Fountain** | A tiered fountain with running water and a babbling sound. Solid: players walk round it, and can't stand in it. | Radius, Tiers, Spouts, colours |
| **Bandstand** | An octagonal stage with steps front and back, railings and a canopy. | Radius, Column Height, colours, Instruments |
| **Bed** | A giant bed and a trampoline. See [Toys](Toys). | Size, Under Height, Bounce Speed |
| **Barrier** | An invisible wall that stops players only. See below. | Size |
| **Ice Floor**, **Mud Patch** | Platforms set to Ice or Mud. | as Platform |
| **Grass Patch**, **Paving**, **Sidewalk**, **Asphalt**, **Dirt Patch**, **Floorboards**, **Rug**, **Wallpaper Wall** | Platforms with a Finish set. | as Platform |

### Island decoration

Islands decorate themselves unless you turn off **Decor**:

- **Grass, flowers, pebbles and mushrooms** on top (**Flora** sets how many; **Mushrooms** needs a
  radius of 4 or more).
- **Vines and roots** hanging off the edge.
- **Extras:**
  - **Waterfall**, at **Waterfall Angle**, in degrees clockwise from north.
  - **Crystals** under the rock, in **Crystal Color**.
  - **Debris:** rocks circling under the island.

Decoration has no collision, never covers your spots or other pieces on the island, and is the
same for every player (set **Decor Seed** to try another arrangement).

## Barriers: keeping players in

A **Barrier** is invisible in the game and a see-through coral box in the editor. It stops player
bodies only: nobody can wall-run, vault or stand on it, and slaps pass through it.

Use barriers to ring a map that has walls or buildings players could otherwise climb out over.
Stand each barrier a little in front of the wall it guards. A barrier flush with a roof's edge can
catch a player's feet. Open maps (floating islands) don't need any: falling off wraps round (see
[Map Settings](Map-Settings)).

## Avoiding flicker

Two faces in the same plane, facing the same way and overlapping, flicker (z-fighting). So:

- Make pieces that meet butt up exactly. Don't overlap them.
- Lift anything resting on a surface a couple of centimetres above it: a rug 2 cm over a floor, for
  example.
- Don't let a piece end flush with another piece's face.

## Freeform geometry

Godot's own CSG nodes (`CSGBox3D`, `CSGCylinder3D`, `CSGPolygon3D` and friends) and plain
`MeshInstance3D` plus `StaticBody3D` collision also work in maps. Use them for shapes the kit
doesn't have. See [What a Map Can Contain](What-a-Map-Can-Contain).
