# Standalone Emulators

*Since 1.1 Beacon nightly 4 ([Nightly Builds](Nightly-Builds)).*

Most systems run on RetroArch cores. Some systems also have a **standalone
emulator**, the emulator's own program, which can be faster or more accurate
for some games. You can also **add your own emulator**.

## Built-in standalone emulators

| System | Emulator id | |
|---|---|---|
| PSP | `ppsspp_standalone` | PPSSPP's own program, same version as the core. **The default for PSP** |

It is picked like a core: open a game's **Settings → Emulator** (for one
game), or the system's settings (for every game of that system), and choose
the PPSSPP core if you prefer RetroArch. A game that needs RetroArch
(netplay, RetroAchievements on) starts with the core by itself.

PPSSPP renders with Vulkan by default. Its settings start from nuubOS's
tested defaults; anything you change in its own menu (**Emulator Menu**)
is kept. To go back to the defaults: **Settings → System → Reset Emulator
Settings** (your saves and save states stay).

What works the same as with a core: save states and slots, resume, the Quick
Menu (pause, save, load, reset, screenshot, fast forward), the bezel, the
performance overlay and Picture Position. Your PSP game saves are shared
with the core.

Not available with a standalone emulator: netplay, RetroAchievements and
cheats. **Emulator Menu** in the Quick Menu opens the emulator's own menu,
for its own settings.

## Adding your own emulator

An emulator you add is a **Linux program for 64-bit ARM (aarch64)**, or a
shell script that starts one. Android apps (.apk) and PC programs (.exe, x86)
do not run.

Put one folder on the internal storage (the `nuubOS` folder you see over
[File Sharing, SFTP](Remote-Access) or a USB cable):

```
nuubOS/
└── emulators/
    └── <id>/
        ├── emulator.conf
        └── ... the emulator's files
```

`<id>` is a short name you choose: lowercase letters, digits, `-` and `_`, no
spaces. For example `my-emu`. Create the `emulators` folder if it is not
there yet.

### emulator.conf

```
NAME=My Emulator
SYSTEMS=psp
EXEC=run.sh
```

| Key | What |
|---|---|
| `NAME` | The emulator's name |
| `SYSTEMS` | The systems it plays, by their folder names in `roms` (for example `psp`, `n64`, `psx`), separated by spaces or commas |
| `EXEC` | What to start, a path inside the emulator's folder (no `/` at the start, no `..`). A `.sh` file runs with bash |

After that, `user_<id>` (for example `user_my-emu`) appears in the
**Emulator** setting of every game of those systems.

### What the emulator gets

nuubOS starts `EXEC` with the game file as its only argument, for example
`run.sh "/game/My Game.iso"`. It runs full screen, with your controller,
and the **Menu button** opens the [Quick Menu](Quick-Menu) to pause or quit.
Recently Played and play time work as for any game.

The emulator runs in a sandbox and sees only these folders:

| Folder | What | |
|---|---|---|
| `/app` | Its own folder (`emulators/<id>`) | writable |
| `/game` | The folder of the game being played | read only |
| `/saves` | Your saves for this system | writable |
| `/states` | Your save states for this system | writable |
| `/config` | Its settings, one per profile (also `HOME`) | writable |
| `/bios` | The BIOS files | read only |

Environment variables: `NUUBOS_SYSTEM`, `NUUBOS_SAVES`, `NUUBOS_STATES`,
`NUUBOS_BIOS`, `NUUBOS_CONFIG`, `NUUBOS_PROFILE`, `NUUBOS_EMULATOR`, and
`SDL_GAMECONTROLLERCONFIG` with the controller mapping (SDL programs get the
right buttons without setup).

The Quick Menu offers **Resume** and **Quit** for it. Save states, the bezel,
the overlay and Picture Position are up to the emulator: use its own menu and
settings.

### Example: run.sh

```sh
#!/bin/sh
# Settings in /config, saves in /saves
exec ./bin/myemu --fullscreen --config /config --savedir /saves "$1"
```
