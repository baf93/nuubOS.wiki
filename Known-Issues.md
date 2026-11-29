# Known Issues

nuubOS 1.0.0 is a **release candidate**. This page lists what is known not to work or not to be
tested yet. Please report anything else in the
[issue tracker](https://github.com/baf93/nuubOS/issues).

## Devices

- Only the **RG40XX-V** (both screen versions), **RG CubeXX** and **RG35XX Pro** have been tested; the
  **RG SP**, **RG35XX H**, **RG35XX SP** and **RG40XX H** are tested by the community. Every other
  model is expected to work but is untested: lid, rotated screen (RG28XX), 720x480
  screen (RG34XX), sticks and lights may need fixes.
- RG35XX Pro: brightness control (new backlight driver) is untested.
- RG35XX SP: one unit stops at a black screen after the boot logo with
  `DEVICE=rg35xx-sp` (another boots fine). If yours does, please send the
  `nuubos-debug` folder from the NUUBOS_BOOT drive in an issue.

## Stability

- Random freezes or restarts on some consoles (clamshells in particular) went away
  with **Fast Startup** off, the default since RC 3 (**Settings → System → EXPERIMENTAL**).
- Rare whole-console freezes or restarts during long, heavy Wi-Fi transfers or
  heavy games came from a memory voltage set too low on every supported model; fixed
  in RC 4. If you still see one, note what you were doing and report it.
- Restarting the interface while a game runs (for example after a crash) can leave
  the game running invisibly; restart the console.

## Games

- PSP: in some games, RetroArch's Auto Frameskip together with a frameskip value makes
  the game run too fast. If a PSP game runs fast, set **Frameskip** to Off in its
  Game Settings.
- Covers from libretro thumbnails: the libretro thumbnail server is not answering at
  the moment, so the libretro source finds no covers. ScreenScraper and TheGamesDB
  are not affected.

- PSP: heavy 3D games draw fewer frames (they keep full game speed); right after
  loading, a heavy scene can take a few seconds to settle.
- Nintendo 64: some games run below full speed; homebrew built with recent libdragon
  does not boot. If a game shows graphics errors, pick Mupen64Plus-Next-nuubOS in
  its Game Settings.
- Nintendo DS: the Large Top Screen and Picture in Picture layouts show the picture
  one frame later than the others.
- On a TV, Saturn and Dreamcast games are drawn at a lower resolution than the
  other systems (540 and 480 lines), to keep them at full speed.
- Commodore 64/128, Plus/4 and VIC-20 now need their ROM files, which are no longer
  bundled (see [BIOS Files](BIOS-Files)).
- Achievement unlocks show RetroArch's own popup, not a nuubOS notification.
- Closing a game from RetroArch's own menu skips nuubOS's automatic save state.
- Rumble: controllers whose Linux driver has no rumble support (for example some
  8BitDo pads over Bluetooth) do not rumble.
- Netplay works only on the local network.
- Ports made for X11 only do not start yet. With an Xbox-style controller, A and B
  are swapped in ports (they follow the console's labels).
  See [Ports and PortMaster](Ports-and-PortMaster).

## Streaming, media, casting

- Moonlight and Steam Link were tested with test streams; tests with real Sunshine
  hosts and Steam PCs are still in progress.
- Jellyfin: plain `http://` only; not yet tested against many servers.
- Screen casting needs testing with more receivers (Chromecast, Windows Miracast,
  DLNA TVs).

## Other

- Translations: most of the 29 languages were written by machine and need review by
  native speakers. Corrections are welcome.
- No right-to-left languages yet (Arabic, Hebrew, Persian).
