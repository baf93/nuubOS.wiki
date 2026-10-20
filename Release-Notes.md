# Release Notes

What changed in each published build. The console shows the same list under
**Settings → System → Software Update → What's New**. Known problems:
[Known Issues](Known-Issues).

## 1.0.0-rc.1 (first release candidate)

The first **RC**: from here on only bug fixes until 1.0.0. New version numbers: see
[Releases](Releases#version-numbers).

- **Linux 7.3**, the new stable kernel.
- **Covers load much faster** in big libraries: each cover is prepared once at the
  size the screen needs and kept, and several are prepared at once.
- **More games find their metadata**: when the file name finds nothing, nuubOS also
  searches without brand words ("Disney ..."), without a year after the name
  ("G-Force - 2009") and by the main title, also after your own Search Name.
- **Unavailable games are hidden** from the library by default; turn on
  **Settings → Gaming → Show Unavailable Games** to see them.
- **Wrong covers fixed**: a box spine is no longer used as a cover; nuubOS takes
  the libretro cover instead.
- **Delete Game works for unavailable games too**: it removes the game, its cover
  and its details from the library (Game Details and the web page).
- **Steam Link**: the controller no longer shows up twice on the PC, and the stream
  loses far fewer packets with a Bluetooth controller.
- **Rumble in games** on your controllers and on the console's own motor.
- **Wi-Fi** prefers your router's 5 GHz network when it has one.
- **Quick Menu**: Battery Saver is a simple on/off switch.
- Closing a game goes straight to Home, without a flash of the loading screen.
- Long system names on the Home cards ("Nintendo Entertainment System") are no
  longer split in the middle of a word on square screens.
- Lower battery use in menus.

## 0.5 nightly 2 (build 1792346944, 18 October 2026, tag `v0.5-1792346944`)

- **Nintendo DS** runs on melonDS-nuubOS, tuned for the H700: the games we tested
  hold 60 fps.
- **DS screen layouts** (two screens, large top screen, picture in picture, single
  screen) and a **stylus** on the analog stick, from hotkeys (Menu + Select,
  Menu + R2) or the Quick Menu; each game remembers them. See
  [Playing Games](Playing-Games#nintendo-ds).
- **DS Emulation Accuracy** per game: Fast by default, Accurate if a game
  misbehaves.
- **PSP** runs on PPSSPP-nuubOS: heavy games keep their real speed instead of
  slowing down (God of War: Chains of Olympus at its own 30 fps).
- **Nintendo 64**: ParaLLEl N64-nuubOS by default, faster and with an audio fix;
  Mupen64Plus-Next-nuubOS as the alternative.
- **PlayStation** at twice its resolution by default, with the CRT look.
- **TV**: games drawn at 720 lines with whole pixel steps, then scaled to the TV.
- **Lighter bezels**: games that use the graphics chip a lot run up to 50% faster
  with bezels on.
- Closing a game no longer plays stuttering sound.
- Wi-Fi more reliable on the RG35XX Pro; the first game after installing no longer
  fails to start.
- The original emulators stay available under **Get More Emulators**.

## 0.5 nightly 1 (build 1792170322, 16 October 2026, tag `v0.5-1792170322`)

First public nightly: an Alpha build for testers.

- Console Home with Recently Played, systems, collections, tags and Find a Game.
- About 80 systems through RetroArch, save states with rotating slots, hotkeys,
  bezels and CRT look.
- RetroAchievements with Hardcore Mode, cheats, LAN netplay, more emulators to
  download.
- Several users, each with saves, language, Mood and controls.
- Moonlight and Steam Link PC streaming.
- Media player for music and video, Jellyfin, screen off for music.
- Wi-Fi, Bluetooth, web control panel, SSH/SFTP, file sharing, Syncthing.
- Screen casting to Google Cast, Miracast and DLNA receivers.
- HDMI output up to 1080p; works as a TV box without battery and screen.
- Signed A/B updates with automatic rollback.
- 29 languages.
