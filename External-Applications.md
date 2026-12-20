# External Applications

Besides the built-in apps, you can add your own programs to Home → **Applications**:
a save-sync client, a tool, a game launcher. They start like a port: full screen,
with your controller, and the **Menu button** opens the [Quick Menu](Quick-Menu) to
pause or quit.

An external application is a **Linux program for 64-bit ARM (aarch64)**, or a shell
script. Android apps (.apk) and PC programs (.exe, x86) do not run.

## What you need

Two things on the internal storage (the `nuubOS` folder you see over
[File Sharing, SFTP](Remote-Access) or a USB cable):

| | Where | What |
|---|---|---|
| **The app folder** | `apps/<id>/` | Everything the app needs: its program, libraries, icon, settings |
| **The app file** | `applications/<id>.app` | A small text file: the name on Home and what to start |

`<id>` is a short name you choose for the app, the same in both places: lowercase
letters, digits, `-` and `_`, no spaces. For example `romm-sync`.

Create the `apps` and `applications` folders if they are not there yet.

## Example

For an app called *RomM Sync* with the id `romm-sync`:

```
nuubOS/
├── applications/
│   └── romm-sync.app
└── apps/
    └── romm-sync/
        ├── run.sh
        ├── icon.png
        └── bin/
            └── romm-sync
```

`applications/romm-sync.app` (copy it and change the values):

```
ID=romm-sync
NAME=RomM Sync
ICON=/userdata/apps/romm-sync/icon.png
EXEC=run.sh
ACCESS=roms saves
```

Then go to **Settings → Library → Scan for New Games** (or restart the console): the app
appears at the end of the **Applications** row.

## The app file, line by line

| Line | Needed | Meaning |
|---|---|---|
| `ID=` | yes | The id, the same as the folder name under `apps/` |
| `NAME=` | yes | The name on the Home card |
| `EXEC=` | yes | What to start, inside the app folder: `run.sh`, `bin/mytool`. No `/` at the start, no `..` |
| `ICON=` | no | A PNG or SVG. Write the full path: `/userdata/apps/<id>/icon.png`. Without it the card shows a gamepad |
| `ORDER=` | no | Position in the row. Built-in apps use 10–20; yours default to 100 (after them, by name) |
| `ACCESS=` | no | What else the app may see, see below. Without it the app sees only its own folder |

A program that ends in `.sh` runs with bash. Any other program must be executable.

## What the app sees

The app runs in a sandbox. It sees the system (read only), the screen, sound, the
controllers and the network, and:

| | Path inside the app | Given with |
|---|---|---|
| Its own folder (read and write) | `/app` (also its home and working folder) | always |
| Your games (read only) | `/roms` | `ACCESS=roms` |
| Your games (read and write) | `/roms` | `ACCESS=roms-rw` |
| Saves and save states of the active profile | `/saves`, `/states` | `ACCESS=saves` |
| Music and Videos (read only) | `/music`, `/videos` | `ACCESS=media` |

Write several words on one line: `ACCESS=roms saves`. A word nuubOS does not know
stops the app from starting.

It never sees the other profiles, your passwords or the rest of the storage.

The app also finds these variables: `NUUBOS_APP` (its id) and, with the matching
access, `NUUBOS_ROMS`, `NUUBOS_SAVES`, `NUUBOS_STATES`, `NUUBOS_PROFILE` (the active
profile's id).

## If it does not start

"The application could not be started" on Home means the app file has a problem:

- `EXEC` points to a file that is not in `apps/<id>/`, or the folder name and `ID`
  differ.
- `ACCESS` has a word that is not in the table above.
- `ACCESS=saves` with no profile active.

For the exact reason, turn on [SSH](Remote-Access) and read `/run/nuubos/portsd.log`.

If you sync saves with an app *and* with [Syncthing](Syncthing), use only one of
them for the same folder.
