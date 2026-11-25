# Toys

Toys are the things on the **Gameplay** tab that move, launch, carry or hide players. They work
the same in your map as in the game's own, for every player and for bots. You don't need to
network or script anything.

Toys marked **no collision** are triggers only, so they must sit on a surface. [Validation](Validation)
checks this.

## Launchers

### Spring Pad *(no collision)*
Throws players along its own up axis.

- **Launch Speed** 18 is about 10 m straight up.
- **Keep Momentum** keeps the speed players run onto it with.
- Tilt the pad to aim it roughly.

**Aiming at a spot:** select the pad, then drag the handle at the end of its arc onto a surface.
The pad turns itself and works out the speed to land there. **Launch Angle** (15-85°, 55° by
default) sets how high the arc goes.

The arc is sunburst when the flight is clean, and coral if a player's body would hit a wall or
ceiling, or miss the target. In the game an aimed pad works the throw out again from where the
player actually touched it, so landings stay within about 0.1 m of the target.

### Boost Pad *(no collision)*
A burst of speed: **Speed Multiplier** 1.5 for **Boost Duration** 3 s.

### Updraft Fan *(no collision)*
Blows players up its column (**Height**, **Radius**) toward **Lift Speed**. Tilt it to blow
sideways. Falling out of a tall column never counts as a hard landing.

### Bed
A giant bed that's also a trampoline. Landing on the mattress bounces players back up at
**Bounce Speed** (17 is about 9 m), keeping **Keep Speed** of their run. Holding crouch lands
instead.

There's a crawl space underneath (**Under Height**). Add a hiding spot there to make a hiding
place (see below).

### Awning
A striped shop awning sticking out of a wall. Dropping onto it throws players up and back over
the wall it hangs on: **Bounce Speed** 11 reaches a 4.5 m roof, and 14.5 an 8 m one. Place it
against a wall, facing out. Walking under it does nothing.

### Bounce Zone
A trampoline area (**Size**, **Bounce Speed**). It isn't on the dock: add it with Godot's **Add
Child Node** dialog (search `BounceZone`) under `Geometry`, and put something under it to land
on.

## Rides

### Swing Bar *(no collision)*
A bar players grab automatically from the air. They swing round it, then jump to let go the way
they're facing. It's placed 4 m above where you click.

- Set **Length** for a longer bar. Never scale it, and only rotate it round Y: bars must stay
  level.
- Swing throws are long: 20 m or more past the bar. Leave room to land.

### Zipline
A cable between two posts. Players grab it from the air, hang 2 m below it and ride, faster
downhill (up to 24 m/s). Jump leaps off, crouch lets go, and the ends let go too.

- **Building one:** the node is the first post's base. Select it and drag the far handle to where
  the second post goes (**End Point**). **Cable Height** is how high the cable runs above the
  posts' bases.
- **Placing one:** riders leave at full speed, so end it over somewhere big enough to land on, or
  against a wall to stop them. Keep the cable 2 m clear of the ground and of anything riders pass,
  or their bodies catch on it.

### Grind Rail
A rail players land on from above and slide along: at least 7 m/s, faster downhill, up to 24.
Jump leaps off, crouch steps off. Drag its far handle into place (**End Point**). **Rail
Height** is how high it runs. Riders leave at full speed, so end it over ground.

### Teleporter *(no collision)*
Teleporters come in pairs. Place two, and the second pairs with the first by itself; or set
**Partner** on either one. Standing in one for **Charge Seconds** (2) sends the player to the
other. Staying there another 2 s sends them back.

### Moving Platform
A platform that carries whoever stands on it, turning included.

- **Motion MOVE** travels to **End Point** and back (drag its handle) over **Travel Seconds**,
  pausing **Pause Seconds** at each end.
- **Motion SPIN** (the dock's Spinning Platform) turns at **Spin Speed** degrees a second.
- **Phase** (0-1) offsets one platform from another.
- **Model:** set it to a level model to move that model instead of the box. It then collides with
  the model's exact shape.

Every player sees it in the same place, because it moves by the shared match clock.

### Spinning Top
A giant spinning top to jump on and ride. Set **Radius** and **Spin Speed**.

### Collapsing Platform
A box that shakes for **Shake Seconds** (1) once someone stands on it, then drops away. It comes
back after **Respawn Seconds** (5), once nobody is in its way.

## Hiding

### Bush and Haystack *(no collision)*
Anyone inside is hidden from other players: not drawn, and no name tag. Taggers can hide too.

- **Hidden isn't safe:** a hidden player is still solid and can be slapped and tagged.
- **Fellow hiders:** people hiding in the same spot can see each other.
- **Rustling:** going in or out rustles the spot.

### Invisible hiding spots
Set a bush's **Style** to **NONE** for a hiding spot that draws nothing. It hides anyone inside
**Hide Box** (standing on its origin). Use it where the level itself is the cover: under a bed,
inside a toy box, in a dark alcove.

## Decoration

- **String Lights:** party lights strung between two points (drag the far end). Set **Sag** and
  **Spacing**.
- **Town Clock:** a clock face facing away from its wall. Its hands show the same time for
  everyone.
- **Midway rides:** `Carousel`, `FerrisWheel`, `WhackAMonster` and `Strongman` from the game's
  lobby. Add them with **Add Child Node** (search the name). The carousel carries riders, and
  the game stalls can be slapped.

## Bots and toys

Bots use spring pads, teleporters, ziplines and rails (downhill), swing bars, moving platforms,
fans, beds and awnings by themselves. They also jump gaps, climb ledges and drop off edges.
Nothing needs setting up. They work out the routes when a match starts. A toy whose flight is
blocked, or that throws players somewhere they can't walk on from, is one they'll skip. Clean arcs
make better bots.

Bots ride a fan to the top and glide off it to anything in reach, including into the next fan, so
a row of fans on stepping stones is a route they take (with a double jump at the top if a glide
falls short). A fan lifts anyone standing in its column, so bots never start a jump from inside
one: to have them jump off a stepping stone, give it room outside its fan.
