# Known Issues

nuubOS is in **Alpha**. This page lists what is known not to work or not to be
tested yet. Please report anything else in the
[issue tracker](https://github.com/baf93/nuubOS/issues).

## Devices

- Only the **RG40XX-V** (both screen versions), **RG CubeXX** and **RG35XX Pro** have been tested. Every other
  model is expected to work but is untested: lid, rotated screen (RG28XX), 720x480
  screen (RG34XX), sticks and lights may need fixes.
- RG35XX Pro: brightness control (new backlight driver) is untested.

## Stability

- Rare whole-console freezes or restarts have been seen during long, heavy Wi-Fi
  transfers (copying hundreds of MB over the network), and once under heavy load on
  battery. Under investigation. If it happens to you, note what you were doing and
  report it.
- Restarting the interface while a game runs (for example after a crash) can leave
  the game running invisibly; restart the console.

## Games

- PSP: heavy 3D games draw fewer frames (they keep full game speed).
- Nintendo 64: some games run below full speed; homebrew built with recent libdragon
  does not boot.
- Commodore 64/128, Plus/4 and VIC-20 now need their ROM files, which are no longer
  bundled (see [BIOS Files](BIOS-Files)).
- Achievement unlocks show RetroArch's own popup, not a nuubOS notification.
- Closing a game from RetroArch's own menu skips nuubOS's automatic save state.
- Rumble does not reach games yet.
- Netplay works only on the local network.

## Streaming, media, casting

- Moonlight and Steam Link were tested with test streams; tests with real Sunshine
  hosts and Steam PCs are still in progress.
- Steam Link's own interface is cut on the right on the 720x720 screen (RG CubeXX).
- After the TV switches off and on during a Steam Link stream, Steam Link closes and
  has to be opened again.
- Jellyfin: plain `http://` only; not yet tested against many servers.
- Screen casting needs testing with more receivers (Chromecast, Windows Miracast,
  DLNA TVs).

## Other

- Translations: most of the 29 languages were written by machine and need review by
  native speakers. Corrections are welcome.
- Launching applications other than the built-in ones from Home is not available yet.
- No right-to-left languages yet (Arabic, Hebrew, Persian).
