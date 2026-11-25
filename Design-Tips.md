# Design Tips

What makes a good Super Monster Tag map, learned from building the game's own.

## Layout

- **Loops, not dead ends.** A runner needs a way out. Every area should have at least two exits,
  and the map should have circuits a chase can go round. Dead ends are fine as gambles (a hiding
  spot, a coin) if they're small.
- **Height is a getaway.** Ledges, pads, ziplines and swing bars let runners break line and gain
  distance. Taggers use the same routes, so give each route a way back down that's quicker than
  the way up.
- **Fast ways down.** Slides down slopes, drops onto beds, ziplines and rails make coming down a
  thrill instead of a chore.
- **A clear hub.** Spawn in a central, readable area with routes leading out. Players learn a map
  from its middle.
- **Landmarks.** A tall tower, a big island, a colour per area. People should know where they are
  in a glance. The floating islands give each island top its own colour.
- **Size for 16.** About 80 to 120 m across suits a full lobby. Much bigger and chases fizzle out;
  much smaller and taggers never stop.

## Cover and hiding

- Mix open ground (where speed wins) with cover (where cleverness wins): walls, buildings, blocks
  and pillars.
- Put **bushes and haystacks** near routes, not in corners, so hiding is a choice made mid-chase.
- Hiding spots are only safe until someone finds them. A few is plenty.

## Toys

- **Aim every pad** at a real landing spot, and check its arc is sunburst.
- **End ziplines and rails** over something big to land on, or against a wall.
- **Swing bars throw far.** Leave a wide landing area 20 m or more beyond them.
- **Teleporters** are best as long links between areas, not shortcuts within one.
- **Don't stack toys.** A pad whose arc passes a zipline or swing bar catches players on it.

## Spots

- Spread **coins** everywhere, including hard-to-reach places: coins reward exploring.
- Put **bases** for Base Tag far apart, with more than one route between them.
- Keep the **button** in the open, away from the spawn.

## Bots

Bots learn your map when a match starts. They walk the ground and work out jumps, climbs, drops
and toy routes. They play best when:

- Floors are flat or gently sloped (42° or less).
- Ledges to climb are 1.3 m or less, or 3.5 m or less with a jump.
- Toys land on ground they can walk on from.
- Hollow shapes (a cylinder with mesh collision, a hollow model) have tops, so the inside isn't
  mistaken for floor.

Playtest with bots to see where they get stuck, and add a ramp or a step there.

## Performance

16 players, each with their own frame rate, should all have a good time.

- **Shadows:** a few shadow-casting lights at most. The Sun is enough for most maps.
- **Particles and glowing things:** fine in moderation.
- **Models:** reuse a few models many times rather than many different heavy ones. Copies of the
  same model share their collision.
- **Draw distance:** fog (from the environment) hides the far edge of a big map nicely.

## Before you publish

- [Validate](Validation) until it's clean.
- Playtest every mode it can host, with bots.
- Take a thumbnail that shows what's special about it.
