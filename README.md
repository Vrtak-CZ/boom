# Boom

Boom is a rewrite of [DOOM](https://en.wikipedia.org/wiki/Doom_(1993_video_game)) v1.9 in [Blood](https://github.com/anomalyco/blood). It aims to play the same as the original, with its bugs and limits, and scenarios check it against a reference engine tic by tic. DOOM and DOOM II play through to their endings. [docs/known-gaps.md](docs/known-gaps.md) lists what differs or remains untested.

![Title screen, menus, combat, and intermission chart in Boom running Afterlight](docs/afterlight.gif)

Boom ships with [Afterlight](docs/afterlight.md), an original nine-level episode set on an offshore power station. It has eight main levels, a secret ninth level, and original maps and graphics, and it plays silently with no external game data.

## Quick start

Boom runs on Linux on x86-64 and arm64, and on macOS on Apple silicon. Building requires SDL2, Clang 16 or newer, `lld` on Linux, and [Mise](https://mise.jdx.dev) 2026.12.6 or newer, which installs the Blood compiler.

### Debian and Ubuntu

```sh
sudo apt-get install --no-install-recommends clang lld libsdl2-dev
```

### macOS

```sh
brew install sdl2-compat
```

### Build and play

```sh
mise trust
mise install
mise run start
```

`mise run start` builds `build/boom` and launches Afterlight. Choose **New Game**, pick a difficulty, and press Enter. Press Space to open orange hatches and activate exit panels. You can pass options after `start`, for example `mise run start -warp 1 3` to jump to the third map.

To build without launching the game, run:

```sh
mise exec -- blood build -o build/boom
```

## Playing other WADs

Pass `-iwad` to play DOOM, DOOM II, or [Freedoom](https://freedoom.github.io). On Debian and Ubuntu, install the `freedoom` package.

```sh
build/boom -iwad /usr/share/games/doom/freedoom1.wad
```

Without `-iwad`, Boom searches these directories in order: the path in `DOOMWADDIR`, the current directory, and `/usr/share/games/doom`. In each directory, it loads the first match from `boom.wad`, `doom2.wad`, `doom.wad`, `doom1.wad`, `freedoom2.wad`, and `freedoom1.wad`.

## Controls

| Key | Action |
|---|---|
| Arrow keys | Walk and turn |
| `Shift` | Run |
| `Alt` with Left or Right, `,`, `.` | Strafe |
| `Ctrl` | Shoot |
| `Space` | Open doors and press switches |
| `1` to `7` | Switch weapon |
| `Tab` | Toggle the automap |
| `-`, `=` | Shrink or enlarge the view |
| `Pause` | Pause |
| `Esc` | Menu |
| `F1`, `F4` | Help, volume |
| `F2`, `F3` | Save, load |
| `F6`, `F9` | Quick save and quick load in the slot chosen on the first `F6` |
| `F5`, `F8`, `F11` | Detail, messages, brightness |
| `F7`, `F10` | End game, quit |

On the automap, `-` and `=` zoom, `0` fits the whole map, `f` toggles follow mode, `g` draws a grid, `m` places a mark, and `c` clears all marks.

The mouse turns and moves forward or back. The left button shoots, the right button strafes, and the middle button walks. You can change the arrow keys, `Shift`, `Alt`, `,`, `.`, `Ctrl`, `Space`, and the mouse buttons in `default.cfg`, which uses the original settings format.

## Command-line options

Run `build/boom -help` for the full list, or expand the table below.

<details>
<summary>All command-line options</summary>

| Option | Description |
|---|---|
| `-iwad FILE` | Load a specific game WAD file. |
| `-file FILE...` | Load extra WAD files whose data overrides the game. One-episode IWADs, including Afterlight, reject them. |
| `-warp E M` | Start on map M of episode E. For DOOM II, pass only the map number: `-warp M`. |
| `-episode N` | Start on the first map of episode N. |
| `-skill N` | Difficulty from 1, the easiest, to 5. Defaults to 3. At 0, levels are empty. |
| `-loadgame N` | Load save slot N, from 0 to 5. Boom stores saves as `boomsav0.dsg` to `boomsav5.dsg` in the current directory. |
| `-nomonsters`, `-fast`, `-respawn` | Remove monsters, make them faster, or respawn dead ones. |
| `-deathmatch`, `-altdeath` | Play under deathmatch rules, even solo. With `-altdeath`, items respawn. |
| `-timer N`, `-avg` | End each deathmatch level after N minutes, or after 20 with `-avg`. |
| `-turbo N` | Scale movement key speed in percent, from 10 to 400. |
| `-playdemo NAME` | Play `NAME.lmp` or the built-in demo `NAME`, then exit. |
| `-record NAME` | Record gameplay to `NAME.lmp` until you press `q`. |
| `-maxdemo N` | Stop recording after N KiB at most. Defaults to 128. |
| `-config FILE` | Store settings in `FILE` instead of `default.cfg` in the current directory. |
| `-nosound`, `-nowipe` | Disable audio, or skip screen melt transitions. |
| `@FILE` | Read options from a file. |
| `-help` | Print all options. |

</details>

## Development

[Mise](https://mise.jdx.dev) runs the build and verification tasks. The verification tools are written in Blood too.

| Command | Purpose |
|---|---|
| `mise run start` | Build Boom and start Afterlight |
| `mise run check` | Type-check, lint, and run unit tests for Boom and its tools |
| `mise run scenarios` | Compare Boom against the reference engine on external game data |
| `mise run tools` | Build the verification tools into `build/tools` |

## Licence

- Boom uses the [MIT](LICENSE) licence.
- Blood artwork in Afterlight is [MIT](LICENSE-blood), by Anomaly.
- Derived game logic from [DOOM for the 3DO](https://github.com/Olde-Skuul/doom3do) is [MIT](LICENSE-doom3do).
- OPL sound synthesis from [ymfm](https://github.com/aaronsgiles/ymfm) is [BSD 3-Clause](LICENSE-ymfm).
