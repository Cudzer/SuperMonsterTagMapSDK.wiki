# Movement Numbers

Monsters are fast and bouncy. These are the numbers to build to. They're worked out from the game's
own settings (gravity 15.7 m/s², jump speed 7.5 m/s), rounded down a little so a jump that should
work does. Always check by [playtesting](Playtesting).

## The body

| | |
| --- | --- |
| Height | 1.8 m standing, 1 m crouched (the monster shrinks) |
| Width | 0.8 m |
| Headroom a spot needs | 1.9 m |
| Steepest slope players can walk | 45° (bots keep to 42°) |

## Speeds

| Move | Speed |
| --- | --- |
| Crouched | 4.5 m/s |
| Walk | 8 m/s |
| Sprint (costs stamina) | 13 m/s |
| Slide | starts at about 14 m/s, faster downhill (slopes over about 15°), up to 28 |
| Dash (on the ground or once per jump) | 26 m/s for 0.16 s: about 4 m |
| Boost pad | 1.5× for 3 s |
| Zipline and grind rail | up to 24 m/s |
| Fastest fall | 40 m/s |

## Going up

| Move | Height |
| --- | --- |
| Step up, no jump | 0.4 m (lips under this are just walked onto) |
| Vault, no jump (walk into a ledge) | 1.3 m |
| Jump | 1.8 m |
| Jump, then vault onto a ledge | about 3.5 m |
| Double jump | about 3.5 m |
| Double jump, then vault | about 5 m |
| Spring pad (Launch Speed 18) | about 10 m |
| Bed (Bounce Speed 17) | about 9 m |
| Awning (Bounce Speed 11) | about 4.5 m roof; 14.5 reaches 8 m |

**Vaulting is automatic.** Players who run or fall into a ledge within reach climb onto it, or
over it if it's a thin wall. There's no button. A ledge needs more than 1 m of tread behind its
edge to stand on. Steps whose risers are a metre apart or less can't be climbed one by one, so use
1.5 m. The edge's face can lean back (the end of a tilted slab used as a ramp): anything too steep
to walk up counts, so a sloping slab that ends a little above the floor it meets is stepped or
vaulted onto rather than blocking the way.

## Going across

Gaps from edge to edge on level ground, with some margin:

| Move | Gap |
| --- | --- |
| Walking jump | 6 m |
| Sprinting jump | 10 m |
| Sprinting jump, then double jump | 15 m |
| Add a dash | about 4 m more |
| Swing bar throw | 20 to 28 m past the bar |

Jumping down a level stretches these. Jumping up shortens them.

## Walls

- **Wall run:** sprint along a wall and keep pushing into it. Players need 7 m/s or more, and stay
  on for up to 1.5 s with very little gravity: about 10 to 15 m of wall.
- **Wall jump:** jump while wall-running to kick off at 8 m/s, upward at 7.5.
- Walls must be close to vertical to wall-run on.

## Landing

- **Hard landing:** falling faster than 12.5 m/s (a drop of about 5 m) slows players to a walk for
  a moment. Crouching just before landing rolls through it. Spring pads, beds, fans and awnings
  never cause one.
- **Falling off the map** wraps round. Players come back in from above (see
  [Map Settings](Map-Settings)).

## Crouching

Holding crouch shrinks the monster to 1 m tall, at 4.5 m/s. Gaps 1.2 m high are crawl spaces. Make
them dead ends or shortcuts that only crouching runners can use, and taggers have to crouch too.
