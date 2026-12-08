# Release Notes

What changed in each published build. The console shows the same list under
**Settings → System → Software Update → What's New**. Known problems:
[Known Issues](Known-Issues). Nightly builds have their own page: [Nightly Builds](Nightly-Builds).

## 1.0.0 "Atlas"

**Welcome to your new retro gaming home!** nuubOS 1.0 "Atlas" is here: the first stable
release. Six release candidates and weeks of community testing later, it is ready for
everyone. Small System. Big Adventures.

- **A console home screen**: Recently Played, systems, collections, tags, Find a
  Game and cover art. One press continues where you left off.
- **About 80 systems**, from the 8-bit classics to 3D handhelds and home consoles, tuned for this hardware: save states that never get lost, settings
  and controls per game and per system, bezels and a CRT look.
- **Achievements** with Hardcore Mode, cheats, disc change and netplay on your
  Wi-Fi.
- **Ported PC games and engines**, installed from the console, each in its own sandbox.
- **A profile for everyone**: saves, language, controls and Mood of their own.
- **PC game streaming** from your computer, **screen casting** to your TV.
- **Music and video**, also from network folders and your media server.
- **HDMI** up to 1080p, switching between TV and screen by itself.
- **Web control panel**, file sharing, SSH, save sync between your consoles.
- **Signed updates** with automatic rollback, one-button backups, 29 languages, no
  telemetry.

**New since 1.0.0-rc.6** (consoles on a release candidate update themselves:
**Settings → System → Software Update**):

- **Web Administration** works again.
- **Game scraping** no longer stops when an online source does not answer.
- **Computer and arcade systems** start with the BIOS files you have.
- **Wi-Fi** reconnects more reliably after sleep. Thanks to thiagoa!

**The Atlas challenge:** somewhere in nuubOS 1.0 there is an easter egg. Find it,
take a photo and share it on your favourite social network or with the
[nuubOS community](https://discord.gg/VHfUANfVvX). No spoilers!

Thank you to everyone who tested the release candidates and reported what they
found. What comes next: the
[Roadmap](https://github.com/baf93/nuubOS/blob/main/ROADMAP.md).

## 1.0.0-rc.6 (sixth release candidate)

**The golden image for 1.0.0**: bug fixes only. Unless a critical bug shows up, it
becomes **nuubOS 1.0.0 "Atlas"** about a week later. Consoles on RC 5 update
themselves: **Settings → System → Software Update**. If Wi-Fi does not work on your
console with RC 5, flash the RC 6 image instead.

- **Wi-Fi** works again on the consoles that lost it with RC 5 (for example the
  RG34XX SP) and is steadier while streaming.
- **Clamshells** no longer wake up by themselves right after going to sleep with Open
  Lid to Wake off, which drained the battery overnight. Waking with the power key is
  no longer reported as a lid wake. Thanks to thiagoa!
- **NES**: PAL-only games run at the right speed even when the file name has no
  region.
- **Saturn**: the US/EU BIOS is recognized in BIOS Files.
- **PortMaster**: ports from a Mac package finish installing.
- **Updates** also come from GitHub when the main download host does not answer
  properly.
- **Fast Startup** and **Open Lid to Wake** moved to **Settings → System →
  EXPERIMENTAL**.
- The license and source package of each release is much smaller: the source code is
  shared between releases on SourceForge.

## 1.0.0-rc.5 (fifth release candidate)

**The last release candidate before 1.0.0**: a cleaner Settings layout, fixes for what
you reported on RC 4, and nuubOS is now **free software (GPL-3.0-or-later)**.
Consoles on RC 4 update themselves: **Settings → System → Software Update**.

**Settings**

- **Settings reorganized**: a new **Library** category (scan, covers and info, BIOS
  files, cheats); **Gaming** in sections (picture, saves, extras); Screen Casting in
  Connectivity; Game Hotkeys and Vibration on the Controllers & Input page; Backup
  next to Storage.
- **Game Settings and System Settings** in sections (picture, speed, emulator,
  controls); **Get More Emulators** is in the Emulator list.
- The **top button on a system tile** on Home opens its System Settings.
- First setup: **choose which button confirms** in the menus.

**Games and emulation**

- **Scaling** per game and per system (Smart, Integer, Integer Overscale, Off),
  separate from Aspect Ratio. Thanks to thiagoa!
- **Arcade, FBNeo, MAME, Neo Geo, Atomiswave and NAOMI** show the game's title instead
  of the file name once metadata is downloaded.
- **Steam Link** starts at 15 Mbit/s instead of Automatic, for a steadier picture
  (change it in Steam Link's own settings).

**Console**

- **USB-C audio**: headsets, DACs and microphones. Thanks to DEV1lmig!
- **Clamshells: Open Lid to Wake** (Settings → Power).
- **Wi-Fi**: WPA3 networks, faster transfers, and the console moves to a stronger
  access point when the signal gets weak. **Bluetooth**: the console shows up as
  "nuubOS".
- Updates can now come from more download hosts: they are served from SourceForge.

**Fixes**

- PICO-8 games could close when loading a save state.
- A thin flickering line at the bottom of 720x480 screens (RG34XX family). Thanks to
  thiagoa!
- Some videos (for example 1480x1080) crashed or showed garbage.
- Ports on SD2 did not start after a restart; the Miracast encoder download failed at
  once.
- RG40XX H: black screen after waking at the lowest brightness. Thanks to DEV1lmig!

## 1.0.0-rc.4 (fourth release candidate)

**The biggest update so far**: settings for whole systems, your own button layout per
game, your data on the second card, a faster Nintendo DS and many of your requests.
Consoles on RC 3 update themselves:
**Settings → System → Software Update**.

**Games and emulation**

- **System Settings**: emulator, picture, accuracy, resolution, frameskip and
  controls for every game of a system at once (**Settings → Gaming → System
  Settings**). A game with its own Game Settings keeps them.
- **Controls per game and per system**: choose what each button presses in the game,
  named as on that console. For example, X and Y can work as A and B on two-button
  systems.
- **Resolution per game** for the 3D systems (1x or 2x), and **Frameskip** per game:
  Off, Auto or Auto (up to 3) for heavy scenes.
- **Picture Position**: top, center (now the default) or bottom.
- **Disc change** in the Quick Menu for games on more discs. Separate playlists for
  each disc are joined into one game.
- **PSP games in a folder** (homebrew, ports, downloadable games) start as on a real
  PSP, so they find their files.
- **Offline Achievements**: unlocks without a connection are sent when you are back
  online (casual mode).
- **Cheats now work on PSP and Nintendo DS**, and a cheat you turned off stays off.
- **Nintendo DS runs faster in heavy 3D scenes**; the small screen of picture in
  picture can sit in any corner.
- **Saturn runs faster.**
- **RetroArch** is hidden from the Quick Menu by default (**Settings → Gaming**),
  opens without a game from **Applications**, and **Settings → System → Recovery →
  Reset RetroArch Settings** puts its options back to the defaults.
- **Menu + Start** also closes ports, PortMaster, the Terminal, PC streams and the
  browser.

**Library and storage**

- **Data on SD2**: move saves, save states, BIOS files, screenshots or covers to the
  second card, one kind at a time (**Settings → System → Storage**).
- **Ports on SD2** (PortMaster page).
- **Advanced Search** in Game Details: search name, search system and cover region
  for one game. **Cover Region** for the whole library in **Settings → Gaming**.
- BIOS files copied to the wrong folder are moved to the right one.
- L1/R1 change system or collection in game lists, L2/R2 move a page; Home rows wrap
  around (**Wrap Around Rows**).
- A file inside a system's folder belongs to that system: the data files of a game
  no longer show up as games of another system.
- **Delete Game** on a game kept in its own folder removes the whole folder.

**Console**

- **Short press on Power = Sleep**; hold it for the power menu (**Settings →
  Power**).
- **Terminal** app on Home, with an on-screen keyboard or a real one.
- **Vibration Intensity**: Off, Light or Strong. Light, the default, skips the faint
  vibration some games keep sending.
- **Volume Button Step**: 1, 2, 5 or 10 % per press.
- **Home Music** can be turned off.
- Your name in the top bar.
- **Syncthing** can also sync your game folders.
- The web panel shows the progress of uploads, with Cancel.
- Ports built on **Godot 4, Java and Ren'Py** now start.

**Fixes**

- **Fixed: rare freezes and restarts under heavy load**, caused by a memory voltage
  set too low on every supported model.
- Restart and Power Off no longer show a black screen before the logo.
- Emulators that cannot run on nuubOS are no longer offered.
- The stick dead zone is round: diagonals react like the other directions.
- The `psxonpsp660.bin` PlayStation BIOS is recognised.
- Lower battery use: games that do not need full speed run the processor slower.
- Secure connections updated (OpenSSL 4).

## 1.0.0-rc.3 (third release candidate)

**PortMaster**, a Confirm/Back swap and fixes. Consoles on RC 2 update themselves:
**Settings → System → Software Update**.

- **PortMaster**: download it from **Home → Applications → PortMaster**, install
  ports from it, and play them from your library like any other game, with covers,
  play time and the Quick Menu over them. Every port runs in a **sandbox** that only
  sees the ports folder. See [Ports and PortMaster](Ports-and-PortMaster).
- Ports can get **read-only access to your music and videos**, one port at a time
  (**Game Details → Music & Videos Access**, off by default).
- **Swap Confirm/Back Buttons** in the menus, per user (**Settings → Controllers &
  Input**). Games are not affected. Thanks to
  [@thiagoa](https://github.com/thiagoa) for the contribution!
- On the on-screen keyboard, **START confirms** the text.
- **Fixed: random freezes and restarts** on some consoles. **Fast Startup** is now
  an experimental option, off by default (**Settings → Power**).
- Fixed: a **black screen at start** when `nuubos.cfg` was saved on Windows, or with
  spaces or quotes around the device name.
- Fixed: Nintendo DS games could show a white screen when the console boot screen
  was on and the DS BIOS files were missing.
- **Videos**: smoother 1080p playback, fixed a blue screen with some video sizes,
  and 10-bit H.264 videos play too.
- Fixed: two update downloads running at the same time could damage the update.
- Fixed: the progress of a long cover download could look stuck.
- Fixed: Rumble and RGB Lighting could not be reached in Controllers & Input.
- New system icons for Ports and PICO-8.

**Known issue:** ports built on Godot 4, Java or Ren'Py do not start yet.

## 1.0.0-rc.2 (second release candidate)

Fixes and polish on the way to 1.0.0. Consoles on RC 1 update themselves:
**Settings → System → Software Update**.

- **No more ghost input**: a released button or D-pad direction could stay pressed
  until you pressed it again. Fixed at the root, together with a D-pad direction
  that could stop responding.
- **Lower input lag**: buttons react sooner, and games of the lighter systems show
  your input a frame earlier.
- **HyperSleep**: sleep now uses almost no battery. Wake the console with the power
  key (**Settings → Power → HyperSleep**; turn it off to wake with START or the lid
  again, using more battery).
- **Faster Boot Time.**
- **Dreamcast runs much smoother**, close to full speed. **Saturn runs much
  faster.** **PICO-8** runs faster and its save states keep the whole game.
- **CRT look on the TV** for Saturn and Dreamcast too, with the same light
  scanlines as the other systems.
- Systems with square pictures fill the square screen; no overscan crop by default.
- **Rumble on Xbox Wireless Controllers** over Bluetooth.
- **Notifications and the volume indicator follow your Mood.**
- **Tailscale** (**Settings → Connectivity**, downloaded on request): reach your
  console from your own devices, anywhere. New: feedback welcome.
- **Diagnostic mode** (**Settings → System → Diagnostics**): keeps logs for the next
  starts and saves a report at each restart or power off, to attach to a bug report.
- **Updates**: checked shortly after the start; an interrupted download resumes
  safely; updates now also bring the console's startup software. An update starts
  with the battery above 30 %; without a battery, keep the power cable connected
  until it is complete.
- Fixed: the Wi-Fi icon could stay on "connecting" after sleep or at start.
- Fixed: a screenshot right before quitting no longer loses the quit save.
- More robust memory card access: a stalled card is recovered instead of freezing
  the console.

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
