# Publishing to the Workshop

You publish from the **game**, not from the SDK: the game has Steam, and it checks your map the way
players' games will.

## 1. Export

In the SDK, open the map and press **Export Package** (Level Tools' Map tab). It writes the
package to the SDK's `exports/<id>/` folder and lists anything it had to leave out, against the
node it's about. Fix those first: whatever is left out is missing for players too.

## 2. Show the game where your exports are (once)

1. Start Super Monster Tag and open **My Maps** on the main menu.
2. Press **Add Folder...** and pick the SDK's `exports` folder.

Every map you export there is listed from then on. My Maps also lists packages in the game's own
maps folder (**Open Maps Folder**).

## 3. Publish

1. Find your map in My Maps and press **Publish**.
2. Check the form:
   - **Title:** filled in from your map's name.
   - **Description:** filled in from its description. Say what's special about it, and which
     modes it suits.
   - **Who can see it:**
     - **Public:** everyone.
     - **Friends only.**
     - **Unlisted:** anyone with the link.
     - **Private:** only you, for testing.
3. Press **Publish**. The bar shows the upload.

The map's thumbnail becomes its Workshop picture.

Before uploading, the game builds your map, the same check players' games make. A map that can't
be built, or has no thumbnail, can't be published, and the form says why.

## 4. Accept the Workshop agreement (the first time)

If you've never published to the Steam Workshop before, the game says so when the upload finishes.
Press **Open Its Page** and accept the agreement there. Until you do, **nobody else can see your
map**.

By publishing, you agree to the
[Steam Workshop terms of service](https://steamcommunity.com/sharedfiles/workshoplegalagreement).

## Updating it

Export again from the SDK, then press **Update** on the map in My Maps. Add a **Change note**
saying what's new. The map keeps its Workshop page, ratings and subscribers. Players get the new
version the next time Steam updates their subscriptions, usually when Steam starts.

The game remembers which Workshop item a package was published as, by its folder. Keep exporting
to the same folder (the same map id) to keep updating the same item.

## How players get it

- **Subscribers** find it in the **Community** section of the Start Match panel when they host.
  You're subscribed to your own maps as you publish them.
- **Everyone else in the lobby** downloads it automatically when the host picks it, so they don't
  need to subscribe. The match waits for them.
- **Players joining a match** that's on your map download it before they join.
- **Players who've turned off Community Maps** (Options, Gameplay) can't play it, and are told
  why.

Every player must have the same version as the host. If someone's copy is older, the game
downloads the host's version first.

## Good Workshop pages

- A thumbnail that shows the map's best view, in daylight.
- A description that says what it is in the first line.
- The modes it's built for.
- Credit for anyone who helped.
