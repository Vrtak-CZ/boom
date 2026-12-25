# Afterlight

Boom should launch from a clean checkout with no external game data. Ship one
self-contained IWAD, `boom.wad`, at the project root. Keep `-iwad` and
`DOOMWADDIR` overrides. No downloads or image tools should be needed to play.

## Design

An offshore power station under an eclipsed sun. Follow the illuminated exit
signs across eight short maps. A second exit in the third map leads to a
secret ninth map that rejoins the route at the fourth. Use the engine's first
episode slots for progression, locked doors, pickups, combat and the finale.
Make each map playable from a fresh start.

The BOOM title and menus use Blood artwork. Draw the rest from scratch,
including the palette and light tables, walls, floors, sky, salvage suits,
sea creatures, weapons, type, status bar and intermission. Record three
command sequences for the title loop. The episode is silent. Boom looks up audio
names even with `-nosound`, so include empty entries for them.

## Verification

Rebuild the IWAD byte for byte without reading any WAD. Run the title loop,
menus, demos, levels, both routes and finale using the new file alone.
Compare deterministic gameplay and rendered frames with the reference
engine on the same data. The existing scenarios rely on other maps and
cannot detect an absent resource or a blocked exit here.

## Playing and editing

Run `mise run start` from the repository root. The `AFTRLITE` marker in
the IWAD tells Boom to skip the episode chooser. Press Space at
the orange hatches and the illuminated exits. Blue hatches need a key.
The auxiliary switch in Blue Shift leads to Night Ferry.

![The title, menus, combat and station chart in Boom](afterlight.gif)

The checked-in IWAD is ready to play. To change it, edit the layouts in
[maps.blood](../tools/src/afterlight/maps.blood) or the artwork alongside it.
Each walkable tile has a sector and a convex subsector. Shared edges have
two sides. The generator builds the partition tree, blockmap and WAD
directory, so no external map editor or node builder is needed.

From the project root, run the following to rebuild, check
reproducibility and test the episode.

```sh
mise run tools
build/tools afterlight-build
git diff --exit-code -- boom.wad
build/tools afterlight-check
```

The route checks use the built Boom executable
and walk without monsters to isolate navigation, door and exit failures.
The three combat demos then run through [compare.blood](../tools/src/compare.blood),
which needs the same reference executable as the other scenarios. The top
12 rows of the final image are masked for differences in message wording.
No other IWAD is used.

## Blood artwork

[Blood](https://blood-lang.org/) provides the cursor, cropped from the
bass row in [beat.wasm](https://blood-lang.org/beat-still.png), and
the [wordmark](https://github.com/anomalyco/blood/blob/dev/docs/assets/blood.svg).
The generator uses a small RGB crop and a rasterised alpha mask, both kept
with the source. Copyright 2026 Anomaly. The [MIT notice](../LICENSE-blood)
is also stored in the IWAD as `BLOODLIC`.

## Visual direction

Aim for the weight and contrast of early 1990s software-rendered shooters
at 320 by 200. The station should look used and dangerous. Give the
machinery depth with bevels, grime, rust and pools of light. Keep the
weapons distinct in silhouette, the enemies readable in shadow and the
player's expression and health legible in the status bar. Carry the
same materials into the title and menus, keeping BOOM and Blood visible.

At 320 by 200, keep muzzle flashes anchored behind the sights through
recoil. Give the pistol a short flare, the shotgun a wider burst that
breaks up, the chaingun alternating jets and the launcher a plume that
fades. Check each firing sequence in motion at the existing game speed.

Keep the map routes, encounters and timing. Compare the same camera
positions before and after the change, then run the routes and demo
comparisons again. Work from original drawings and the existing Blood
assets. The build must remain independent of other game data.

[Compare the same frames before and after the redraw](afterlight-comparison.png).
The left column shows the first release of Afterlight. The right shows
the new artwork at the same game ticks. Both use the native 320 by 200
framebuffer, before the window stretches it to 4:3.
