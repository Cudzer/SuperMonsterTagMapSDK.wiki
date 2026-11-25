# Playtesting

Play your map in the real game, with bots, as you build it.

## From the SDK

1. On Level Tools' **Map** tab, in the Package section, pick a **mode** and a number of **bots**.
2. Press **Playtest**. It exports the map, then opens the game straight into a match on it.

The first time, set **Game** to the game's `SuperMonsterTag.exe`: press **...** and pick it. To find
it in Steam, right-click Super Monster Tag, then Manage, then Browse local files. The SDK remembers it.

## In the playtest

- **A pill in the top left** names the map, mode and bots, and says how many parts were skipped
  (see below).
- **F5 reloads the map.** Change something in Godot, press **Export Package**, then press F5 in
  the game. The match starts again on the new version, without restarting the game.
- **When a match ends,** another starts. There's no lobby in a playtest.
- **Pause menu → Quit** goes back to the game's main menu.

Steam stays off while playtesting, and nothing counts: no XP, challenges, records or
achievements.

## From the game

**My Maps** on the main menu lists your exported maps. **Play** starts the same kind of match on
one, with three bots, in the mode you last picked in Start Match (or the first mode the map can
host). See [Publishing to the Workshop](Publishing-to-the-Workshop) for setting My Maps up.

## From the command line

```
SuperMonsterTag.exe -- --test-map "C:\path\to\exports\my_map" --test-mode base_tag --test-bots 5
```

- `--test-map`: the package folder (the one with `map.json` in it).
- `--test-mode`: a mode number (0-5) or name: `free_tag`, `elimination`, `team_tag`,
  `base_tag`, `stuck_in_the_mud`, `hivemind`. Free Tag if left out.
- `--test-bots`: 0 to 15. 3 if left out.

## "Skipped" parts

If the game couldn't build part of your map (a setting it doesn't know, a missing file), it builds
the rest, counts what it skipped in the pill, and prints each one to the game's console. Export
again from the SDK and read Export Package's list of problems. It's usually the same thing.

If the map can't be built at all, the game says why on the main menu instead.

## What to try

- Every route, at walking speed and sprinting.
- Every toy, from every way players reach it.
- Each mode the map can host, with 3 bots and with 10 or more.
- Falling off everywhere it's possible: does the wrap drop you somewhere sensible?
- Where bots get stuck. Those are usually places people find awkward too.
