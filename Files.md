# Files

**Files** is the console's file manager. Use it to copy games from a USB drive or
from a folder on your PC or NAS, tidy up your cards, and see what takes up space.
Open it from Home → **Applications** → **Files**.

<img src="images/files_actions.png" width="480" alt="Files">

## The two panels

Files shows **two panels side by side**, like a classic file manager: you copy and
move from one panel to the other.

- **Left / Right**: choose the panel you work in (it is highlighted).
- **Up / Down**: move in the list. **Bottom button**: open a folder or a place.
- **Right button**: go up one folder; at the top, back to Places.
- **Top button**: mark a file or folder (marked items get a tick). Mark several to
  work on all of them at once.
- **Left button**: the **Actions** menu.
- **Select**: change the sort order (name, size, date).

## Places

Each panel starts on **Places**, the list of everything Files can open:

| Place | What it is |
|---|---|
| **SD1** | The console's own storage: `roms`, `bios`, `music`, `videos`, your users' saves |
| **SD2** | The second card, when it is in |
| **USB drives** | A USB stick or disk plugged in (with an OTG adapter or hub) |
| **Network locations** | Shared folders on your PC or NAS that you added |
| **Add Network Location** | Add a new one (see below) |

Each storage shows a bar with the space used and free.

## Actions

Press the **left button** to open Actions. It works on the marked items, or on the
one under the cursor when nothing is marked.

| Action | What it does |
|---|---|
| **Add to Library** | Copies games into your library, each into the right system folder. Multi-disc games and playlists stay together. nuubOS asks only when a file could belong to several systems |
| **Copy to Other Panel** | Copies into the folder open in the other panel. Nothing is ever overwritten: a file with the same name gets " (2)" |
| **Move to Other Panel** | The same, but the original goes away |
| **Rename** | With the on-screen keyboard |
| **Delete** | Asks you to confirm |
| **Details** | Size of a file, or of a folder with everything inside |
| **New Folder** | In the current folder |
| **Select All** / **Clear Selection** | Mark everything, or nothing |
| **Same Folder in Other Panel** | Opens the current folder in the other panel too |

On a place: **Eject** a USB drive before you pull it out, **Connect** or
**Disconnect** a network location, or **Remove** it from the list.

Copies run in the background with their progress at the bottom; you can keep using
the console.

## Add a folder from your PC or NAS

1. Share a folder on your computer or NAS (Windows: right-click the folder →
   Properties → Sharing).
2. In Files, choose **Add Network Location**.
3. Type the **server**: its address (`192.168.1.10`) or name (`nas.local`). You can
   also paste a full path like `\\server\folder` or `smb://server/folder`.
4. Type the **shared folder** name.
5. Type the **user name** of that computer, or leave it empty for guest access, then
   the **password**.

The location appears in Places and in the [Media Player](Media-Player). Its password
is kept on the console only.

## Good to know

- A game copied with **Add to Library** shows up on Home at once. A game copied with
  plain Copy shows up after **Settings → Library → Scan for New Games** (or the next
  start).
- Hidden system folders and files are not shown, so you cannot break the console
  from Files.
- Plenty of space? See **Settings → System → Storage**.
- From a computer, the [Web Control Panel](Web-Control-Panel) does the same in the
  browser, with drag and drop.
