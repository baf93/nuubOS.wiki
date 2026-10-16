# Storage, SD2 and Backup

## The two card slots

| | |
|---|---|
| ![Settings → System → Storage](images/storage.png) | ![A new card](images/storage_prompt.png) |
| *Settings → System → Storage* | *A new card* |


- **SD1** (first slot) holds nuubOS and everything that is yours: users, settings,
  saves, states, screenshots, BIOS files, covers, and games too if you like.
- **SD2** (second slot) is an optional **games card**: ROMs and media only. Your
  progress never lives there, so removing it never loses anything: its games show
  as *Unavailable* and come back when you insert it again.

SD2 can be exFAT, FAT32 or ext4, and can be the card of another firmware: nuubOS
reads its `roms` folder and the usual folder names as they are.

The first time nuubOS sees a card:

- with games: it adds them to the library;
- readable but without games: it offers **Create Game Folders** or **Don't Use**;
- empty or unreadable: it offers **Format SD2** or **Don't Use**.

nuubOS never formats a card without your explicit, double confirmation. **Don't Use**
leaves the card alone for good (**Settings → System → Storage → Use SD2** changes your
mind). Eject SD2 from **Settings → System → Storage → Removable Media** before
pulling it out while the console is on; if you pull it during a game, nuubOS saves
the game's state and closes it.

## Console backup

| | |
|---|---|
| ![Backup](images/backup.png) | ![Destination](images/backup_dest.png) |
| *Backup* | *Destination* |


One backup of the whole console, kept up to date automatically.

**Settings → System → Troubleshooting → Backup**:

- **Automatic Backup** (on by default): after you play, once a day, and when the
  destination appears. Never during a game.
- **Destination**: SD2 (default when the console has a second slot), a USB drive, or
  SD1 itself (lost together with SD1: use it only if you have nothing else).
- **Backup content**: profiles and settings are always included; saves, save states,
  library data, screenshots and recordings, BIOS files, covers and metadata can each
  be switched off.
- **Back Up Now**.

The backup is incremental (only changes are copied) and keeps the last 3 versions of
changed files. It is stored in `nuubos-backup/<console id>/`. Passwords, Wi-Fi keys,
tokens and SSH keys are never included.

Software updates make a backup first, too.

## Restoring

| | |
|---|---|
| ![Choose a backup](images/restore.png) | ![Restoring](images/restore_running.png) |
| *Choose a backup* | *Restoring* |


- **Settings → System → Troubleshooting → Recovery → Restore from Backup**, or
- the first screen of the setup wizard on a fresh card.

Every backup found on SD2, SD1 and USB drives is listed (this console first). Restore
**Entire Console**, or a single profile (only that user's data is replaced). A restore
is all or nothing: if it fails halfway, nothing is changed.

## Free space

**Settings → System → Storage** shows used and free space of SD1, SD2 and USB drives.
