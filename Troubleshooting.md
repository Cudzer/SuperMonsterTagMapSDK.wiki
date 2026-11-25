# Troubleshooting

## In the SDK

**The Level Tools dock isn't there.**
Turn it on in Project → Project Settings → Plugins. Then look below the Inspector.

**Errors when the SDK first opens.**
The first open imports every model, and scenes can load before their models are ready. Let the
import finish, then close and reopen the project.

**Clicking a kit piece doesn't select it.**
Click its visible surface, not empty space inside it. If a piece was just resized, click elsewhere
and back. Box selection works too.

**My model isn't on the Models tab.**
It must be a `.glb` under `assets/models/level/` (in a folder of your own), and Godot must have
imported it. Check the FileSystem dock for import errors.

**Placed items float, or sink into the floor.**
Placement drops onto the surface under the mouse. Use **End** (or Drop) to drop a selection onto
the surface below it, and **Q / E** while placing to set a height on purpose.

**Export Package lists things it left out.**
Each line names the node and what to change. The usual ones:
- **"Scripts of your own can't be in a map"**: use a kit piece or toy instead.
- **"A model placed as a scene isn't saved"**: delete it and place it from the Models tab.
- **"A … can't be in a map"**: that node type isn't allowed. See
  [What a Map Can Contain](What-a-Map-Can-Contain).

**Playtest says it can't find the game.**
Set **Game** on the Map tab to `SuperMonsterTag.exe`. In Steam: right-click the game, Manage,
Browse local files.

## In the game

**The map won't load ("can't be played").**
The message says why. A map that uses something newer than the game needs the game updated; a
damaged package needs exporting again.

**Parts of my map are missing in the game.**
They were skipped: the playtest pill says how many, and the game's console lists them. Export again
and read the export's list of problems.

**Players fall through a model.**
Set its **Collision** to MESH (or HULL or BOX), not NONE.

**Players can't walk up my stairs model.**
Set its **Collision** to SLOPE.

**A pad throws players into a wall.**
Select it in the SDK. If its arc is coral, move the pad or its target until the arc is sunburst.

**Bots don't use part of my map.**
Bots can't climb above 3.5 m with a jump, walk slopes over 42°, or use toys that land somewhere they
can't walk on from. Add a ramp or steps, or move the toy's landing. See [Design Tips](Design-Tips).

## Publishing

**Publish is greyed out.**
The Workshop needs Steam. Start the game from Steam.

**"The package has no thumbnail."**
In the SDK, frame a view, press **Thumbnail** on the Map tab, then export again.

**Nobody else can see my map.**
Accept the Steam Workshop agreement on the map's Workshop page (**Open Its Page**), and check its
visibility isn't Private.

**I want to start a fresh Workshop item instead of updating.**
Export the map under a new map id (a new map folder). The game links Workshop items to package
folders.

**My friend can't join my match on my map.**
They may have Community Maps turned off (Options, Gameplay), or their download failed. They're
told which on their screen.
