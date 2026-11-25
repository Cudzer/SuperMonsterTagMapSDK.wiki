# Spots and Modes

Spots are `Marker3D` nodes that tell a match where things happen. Place them from the
**Gameplay** tab. Each goes into its group under the map's root.

| Spot | Group | What happens there |
| --- | --- | --- |
| **Player Spawn** | `PlayerSpawn` (one, on the root) | Players start in a ring round it, of the map's **Spawn Radius** (4 m by default). Up to 16 players. |
| **Coin Spot** | `CoinSpawnPoints` | Coins appear on these: 10 at the start, up to 12 at once, a new one every 4 s. Players spend coins on items (a ping that shows where the taggers are, banana peels, smoke, springy shoes). |
| **Button Spot** | `ButtonSpawnPoints` | The slap button sits on one at a time and moves to another after each press. A runner who slaps it stuns the taggers; a tagger stuns every runner. It faces the way the spot faces. |
| **Base Spot** | `BaseSpawnPoints` | Base Tag picks two of these, far apart, and puts a base on each. |

The spots' coloured rings in the editor show their footprint: the spawn's ring is the spawn
circle, and a base spot's is the base's 3 m.

## Placing them well

- **On ground:** every spot needs ground within 0.6 m below it and 1.9 m of headroom.
- **Bases** need 3 m of flat, open ground all round. Taggers can't enter a base, so put them where
  runners can reach them from more than one side.
- **Clear of pads:** keep spots 2 m from spring pads, boost pads and other launchers, and 1.5 m
  from each other.
- **The spawn ring** needs ground under all 16 places in it. On a small island, lower Spawn
  Radius.
- **Coins:** eight to fifteen spots, spread over the whole map, some on high or awkward ground,
  give people a reason to go everywhere.
- **Buttons:** two or three spots, in open places, so neither side can camp it.

[Validation](Validation) checks all of this.

## The modes

| Mode | What it needs from a map |
| --- | --- |
| **Free Tag:** classic tag, no time limit. | Nothing extra. |
| **Elimination:** whoever is it when the timer runs out is out. | Nothing extra. |
| **Team Tag:** two teams tag each other for points. | Nothing extra. |
| **Base Tag:** run between the two bases to score. Taggers can't enter the bases. | **At least 2 base spots.** |
| **Stuck in the Mud:** tagged runners are stuck until a teammate slides into them. | Nothing extra, but room to slide helps. |
| **Hivemind:** everyone tagged joins the taggers. | Nothing extra. |

Start Match greys out the modes a map can't host, and says why.

### Leaving a mode out

If a mode doesn't suit your map (Base Tag on a map with one route, say), list it in the map's
**Excluded Modes** in its `.tres` listing. See [Map Settings](Map-Settings).
