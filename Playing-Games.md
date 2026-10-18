# Playing Games

## Save states

| | |
|---|---|
| ![Start from any save](images/start_game.png) | ![Slots with their times](images/qm_game_slot_dropdown.png) |
| *Start from any save* | *Slots with their times* |


A save state stores the exact moment of the game. Your in-game saves (battery saves,
memory cards) are kept too, separately.

- **Save**: Menu + R1, or Quick Menu → Save State.
- **Load**: Menu + L1, or Quick Menu → Load State.
- **Slot**: Menu + Up/Down, or Quick Menu → State Slot (shows when each slot was
  saved).

With **Rotate Save Slots** on (default), every save goes to the next free slot, so
an older save is never overwritten by mistake; when all slots are used, the oldest
is replaced. The number of slots is set in **Settings → Gaming → Save State Slots**
(10 by default).

When you quit a game, sleep, restart or switch off, nuubOS saves the state
automatically. The next time you press confirm on the game, it continues from the
newest state. To start fresh, hold confirm on the game → **Start from the
Beginning**.

Saves and states belong to the user who plays: every user has their own.

## Game settings

| | |
|---|---|
| ![Game Settings](images/game_settings.png) | ![Settings → Gaming](images/gaming.png) |
| *Game Settings* | *Settings → Gaming* |
| ![Game Hotkeys](images/game_hotkeys.png) | ![Performance Overlay](images/perf_overlay.png) |
| *Game Hotkeys* | *Performance Overlay* |


Game Details → **Game Settings** changes one game only:

- **Emulator**: another core for this system, or **Get More Emulators** to download
  one.
- **Aspect Ratio**: as the game, 4:3, 16:9, full screen, or integer scaling.
- **Video Filter**: sharp, smooth or pixel; CRT systems default to the CRT Effect
  when it is on.
- **Emulation Accuracy** (Nintendo DS): Fast, the default, or Accurate if a game
  misbehaves.
- **Reset**: back to your general settings.

General options, for each user, in **Settings → Gaming**:

| Option | What it does |
|---|---|
| Console Boot Screens | Show the console's original boot logo (needs its BIOS) |
| Save State Slots, Rotate Save Slots | See above |
| Game Hotkeys | Change the hotkeys ([Controls](Controls#in-games-hotkeys)) |
| Performance Overlay | Show frame rate, CPU, RAM, temperature, battery, clock on top of games; choose the items |
| Bezels | Fill the black borders around the picture with a frame in the colour of the console. The picture size never changes |
| CRT Effect | A soft TV-screen look for consoles that were played on a TV |

## Picture

By default the game fills as much of the screen height as possible with whole
pixel steps, aligned to the top. Small pictures (Game Boy Advance, PSP, DS) are
scaled to fit. On square screens (RG CubeXX), 4:3 TV games fill the height and lose a
few columns on each side.

## Nintendo DS

The two screens can be arranged four ways: **two screens** one above the other, a
**large top screen** with the bottom one below it, **picture in picture** (the top
screen fills the picture, the bottom one sits see-through in the corner) and a
**single screen**. Change it with **Menu + Select** or from the Quick Menu
(**Screen Layout**); R2 in the game swaps the two screens.

The touch screen works with the **stylus**: turn it on with **Menu + R2** or the
Quick Menu (**Stylus**). It moves with the right stick, or the left stick or D-pad on
consoles without one, and **L2** touches. Each game remembers its layout and
whether the stylus was on.

## RetroAchievements

| | |
|---|---|
| ![RetroAchievements](images/achievements.png) | ![Hardcore Mode: no save states](images/start_game_hardcore.png) |
| *RetroAchievements* | *Hardcore Mode: no save states* |


[RetroAchievements](https://retroachievements.org) adds achievements to classic
games. Sign in with your account in **Settings → Gaming → RetroAchievements**. Only
a sign-in token is stored, not your password.

**Hardcore Mode** gives full credit for achievements, but turns off save states,
loading states, fast forward and cheats; games always start from the beginning.

## Cheats

| | |
|---|---|
| ![Cheats in the Quick Menu](images/qm_game_cheats.png) |   |
| *Cheats in the Quick Menu* |   |


Quick Menu → **Cheats** during a game. nuubOS finds cheat files for the game in:

- `cheats/<system>/<game name>.cht` on internal storage (your own files), and
- the libretro cheat collection: download it once in **Settings → Gaming → Cheat
  Collection** (about 37 MB).

Choose a list, then switch the cheats on or off. Your choice is remembered for that
game. Cheats are not available in Hardcore Mode or during netplay.

## Netplay (local network)

| | |
|---|---|
| ![Host a game](images/qm_game_netplay.png) | ![Join from Home → Netplay](images/netplay.png) |
| *Host a game* | *Join from Home → Netplay* |


Play together on two consoles on the same Wi-Fi network:

1. On the first console, start the game, open the Quick Menu → **Netplay** → **Host
   Game**.
2. On the second console, open **Netplay** from Home → Applications. It lists the
   hosted games on the network; choose one and **Join**.

Both consoles need the same game file (nuubOS matches it by file name) and the same
emulator. Netplay over the Internet is not supported yet.

## RetroArch's own menu

Quick Menu → **RetroArch** opens RetroArch's menu for options nuubOS does not cover
(core options, shaders, input latency...). Changes are kept for your user.

## Screenshots

Menu + L2, or Quick Menu → Screenshot. They are saved in your user's `screenshots`
folder.
