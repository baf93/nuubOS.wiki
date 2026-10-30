# Adding Games

nuubOS does not include games. Use only games you own or that are free to share
(homebrew).

## Where games go

- **Internal storage** (the USERDATA partition on SD1): `roms/<system folder>/`.
  nuubOS creates a folder for every system the first time it scans.
- **SD2 games card** (optional, second slot): a `roms` folder (or `ROMS`, `Roms`) at
  the root of the card. Cards prepared by stock Anbernic firmware, Onion, Knulli,
  Batocera, ROCKNIX, muOS or ArkOS are recognised as they are, including their
  folder names. See [Storage, SD2 and Backup](Storage-SD2-and-Backup).

Folder names are flexible: `snes`, `SNES`, `Super Nintendo`, `Super Famicom` all
mean the same system. Games can sit in sub-folders. A file inside a system's folder
always belongs to that system (or to none): the data files of a game never show up
as games of another system. The full list of systems and
folders: [Systems and Emulators](Systems-and-Emulators).

## How to copy them

| | |
|---|---|
| ![Files → Actions → Add to Library](images/files_actions.png) | ![nuubOS asks only when unsure](images/files_import_ask.png) |
| *Files → Actions → Add to Library* | *nuubOS asks only when unsure* |


Pick whichever is easiest:

1. **From your computer, with the Web Control Panel.** Turn on **Settings →
   Connectivity → Web Administration**, open the address shown there in a browser,
   go to **Library** and drop files or whole folders on **Add Games**. nuubOS puts
   each game in the right system folder by itself and asks only when a file could
   belong to several systems. See [Web Control Panel](Web-Control-Panel).
2. **With the Files app.** Copy from a USB drive or a network folder (PC, NAS):
   select the files or folders, open **Actions** (left face button) → **Add to
   Library**. Multi-disc sets and playlists are kept together.
3. **Over the network as a shared folder.** Turn on **File Sharing (SMB)** and open
   `\\<console address>\nuubOS` from your computer (user `root`, the password shown
   in Settings). Or use SFTP. See [Remote Access](Remote-Access).
4. **Card in your computer.** Copy into `roms/<system>/` on the USERDATA partition
   (exFAT, readable on Windows, macOS and Linux), or onto the SD2 card.

After copying with methods 3 or 4, run **Settings → Gaming → Scan for New Games**
(methods 1 and 2 scan by themselves; the console also scans at every start).

## Files that need care

- **Disc games** (PlayStation, Saturn, Mega-CD, PC Engine CD, Dreamcast): use `.chd`
  when you can (one file per disc, smaller). With `.cue` + `.bin`, keep them in the
  same folder; nuubOS shows the `.cue` only. For several discs, write an `.m3u` file
  listing them, one per line, and you get one game with disc switching (Quick Menu →
  **Disc**). If each disc has its own one-line `.m3u`, nuubOS joins them into one
  game by itself.
- **PSP games in a folder** (homebrew, ports and downloadable games): keep the whole
  folder, with the `EBOOT.PBP` and its data next to it, in `roms/psp/`. The game is
  listed under the folder's name and starts as on a real PSP, so games that look for
  their files next to the `EBOOT.PBP` find them. Games that need your own data files
  tell you where to put them.
- **Arcade**: put `.zip` sets in the folder of the emulator they are made for
  (`fbneo`, `mame` for MAME 2003-Plus 0.78 sets, `neogeo`, `cps1`/`cps2`/`cps3`).
  A set made for another MAME version may not start.
- **`.zip` files loose in `roms/`** are ignored: nuubOS cannot tell which system they
  belong to. Put them in a system folder.

## Cover art and game information

Full guide: [Game Metadata](Game-Metadata).

| | |
|---|---|
| ![Settings → Gaming → Library](images/gaming_library.png) |   |
| *Settings → Gaming → Library* |   |


nuubOS can download covers, descriptions, release years and genres:
**Settings → Gaming → Get Metadata for All Games** (or **Fill Missing Data**).
Choose the source in **Metadata Source**:

- **ScreenScraper** (the most complete; a free account at screenscraper.fr gives
  faster downloads),
- **TheGamesDB**,
- **libretro thumbnails** (covers only, no account).

For one game: open its details (top face button) → **Update**, or open **Advanced
Search** to set a better name, the system to search in or the cover region if it was
not found. You can also put your own covers in
`library/covers/<system>/<rom name>.png`.

## Removing games

Game Details → **Delete Game** removes the file (and the files of its disc set). For
a game kept in its own folder, such as a PSP game in a folder, it removes the whole
folder with everything in it. Saves and play history are kept.
