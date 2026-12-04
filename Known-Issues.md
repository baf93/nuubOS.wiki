# Known Issues

What is known not to work, or not to be tested yet, in **nuubOS 1.0 "Atlas"**. Fixes
come as 1.0.x updates; the [Roadmap](https://github.com/baf93/nuubOS/blob/main/ROADMAP.md)
shows their status and what 1.1 "Beacon" brings. Please report anything else in the
[issue tracker](https://github.com/baf93/nuubOS/issues) or on
[Discord](https://discord.gg/VHfUANfVvX), with a diagnostic report (**Settings → System
→ Troubleshooting → Diagnostics**).

## Devices

- Only the **RG40XX-V** (both screen versions), **RG CubeXX** and **RG35XX Pro** have been tested; the
  **RG SP**, **RG35XX H**, **RG35XX SP** and **RG40XX H** are tested by the community. Every other
  model is expected to work but is untested: lid, rotated screen (RG28XX), 720x480
  screen (RG34XX), sticks and lights may need fixes.
- RG35XX Pro: brightness control (new backlight driver) is untested.
- RG28XX: some units show no picture
  ([#50](https://github.com/baf93/nuubOS/issues/50)).
- RG34XX SP: on some units Wi-Fi does not connect.
- RG35XX SP: once, after a whole night of sleep, the console woke with no sound and a
  frozen game. If it happens to you, create a diagnostic report before restarting.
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
- Nintendo DS: graphics glitches in some games
  ([#34](https://github.com/baf93/nuubOS/issues/34)).
- Arcade: some CPS games show a wrong name in the library.
- Covers and game info: some PlayStation games are not found.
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
- 32-bit ports (many PortMaster ports) do not run yet: they come with 1.1 "Beacon".
  Some 3D scenes of native ports can stop with GPU errors
  ([#44](https://github.com/baf93/nuubOS/issues/44)). The PortMaster file patcher's
  animated background shakes ([#40](https://github.com/baf93/nuubOS/issues/40)).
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

- Web Administration: the Audio page can fail in the first seconds after the console
  starts; open it again a moment later.

- Translations: most of the 29 languages were written by machine and need review by
  native speakers. Corrections are welcome.
- No right-to-left languages yet (Arabic, Hebrew, Persian).
