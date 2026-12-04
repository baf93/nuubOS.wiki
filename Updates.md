# Updates

nuubOS updates itself over Wi-Fi from **Settings → System → Software Update**. You
do not need to reflash the card.

## Channels

**Stable** for everyone, **RC** (release candidates, bug fixes only) and **Nightly**
(testers). Choose it in **Update Channel**; a console flashed with an image follows
that image's channel. Moving to a channel whose newest version is older than yours
installs nothing until a newer one is published there. A console on RC or Nightly
also gets a Stable release when it is newer than what it runs: consoles on a 1.0
release candidate are offered 1.0.0 by themselves. Versions and channels are
explained in [Releases](Releases).

## How it works

| | |
|---|---|
| ![What's New](images/notes_view.png) | ![Installing](images/update_screen.png) |
| *What's New* | *Installing* |


1. **Check** (or wait: with **Check Automatically** on, the console checks once a day
   and shows a notification when a version is available; it never installs by
   itself).
2. **What's New** shows the release notes.
3. **Download**.
4. **Install and Restart**: a backup is made first, then the new version is written
   next to the current one. The console stays usable until it restarts. Needs more
   than 30 % battery.

Your games, saves and settings are kept.

## If something goes wrong

nuubOS keeps the previous version. If the new one does not start properly three
times in a row, the console goes back to the previous version by itself, restores
the settings it had before the update, and tells you "The previous version was
restored".

Every update is signed by the nuubOS maintainer: the console refuses anything else.

## Manual installation

You can always flash a newer image from the
[download page](https://sourceforge.net/projects/nuubos/files/) as in
[Installation](Installation). This erases the card: make a
[backup](Storage-SD2-and-Backup#console-backup) to SD2 or a USB drive first, and
restore it from the setup wizard.
