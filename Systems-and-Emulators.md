# Systems and Emulators

nuubOS plays games through [RetroArch](https://www.retroarch.com/) and libretro emulators ("cores") chosen and tuned for the H700: **84 systems**. Each system has a default emulator; where there are more, pick one per game in **Game Details → Game Settings → Emulator**. **Get More Emulators** in the same place downloads other cores from the libretro servers. Since 1.1 Beacon nightly 4 some systems also have a [standalone emulator](Standalone-Emulators), and you can add your own.

## Browse by kind

| | |
|---|---|
| **[Home Consoles](Systems-Home-Consoles)** | NES, SNES, N64, Mega Drive, Saturn, Dreamcast, PlayStation, PC Engine, Atari... |
| **[Handhelds](Systems-Handhelds)** | Game Boy family, DS, PSP, Game Gear, Neo Geo Pocket, WonderSwan, Lynx... |
| **[Arcade](Systems-Arcade)** | FinalBurn Neo, MAME 2003-Plus, CPS 1-3, Neo Geo, NAOMI, Atomiswave |
| **[Computers](Systems-Computers)** | Commodore, Amiga, MS-DOS, Atari ST, MSX, ZX Spectrum, PC-98, X68000... |
| **[Fantasy Consoles and Engines](Systems-Fantasy-Consoles-and-Engines)** | PICO-8, TIC-80, Lutro, ScummVM |

## Folders

Put games in `roms/<folder>/` on the console (internal storage) or in the `roms` folder of the SD2 card; sub-folders are fine. Each system page lists the folder and the other names nuubOS recognises: upper/lower case, spaces and punctuation do not matter, so `Super Nintendo`, `SNES` and `snes` are the same folder.

Systems marked *Required* in the BIOS column need firmware files: see [BIOS Files](BIOS-Files).

## How well do they run?

The H700 is a modest chip (four Cortex-A53 cores, a small Mali-G31 GPU):

| | |
|---|---|
| **Full speed** | everything up to the 16-bit consoles, the Game Boy family, PlayStation (at twice its resolution), most arcade games, home computers, the Nintendo DS games we tested |
| **Most games** | Nintendo 64, Dreamcast, Saturn: some games are slow |
| **Light games** | PSP: heavy 3D games keep their real speed but draw fewer frames |

Emulators named **-nuubOS** are versions tuned by nuubOS for the H700; the original versions stay available under **Get More Emulators**.

If a game is slow: try the other emulator in Game Settings, turn off Bezels and the CRT Effect for that game, or turn off Battery Saver in the Quick Menu.

## All systems

[Amiga](Systems-Computers) · [Amstrad CPC](Systems-Computers) · [Apple II](Systems-Computers) · [Arcade](Systems-Arcade) · [Atari 2600](Systems-Home-Consoles) · [Atari 5200](Systems-Home-Consoles) · [Atari 7800](Systems-Home-Consoles) · [Atari 800](Systems-Computers) · [Atari Lynx](Systems-Handhelds) · [Atari ST](Systems-Computers) · [Atari XE](Systems-Computers) · [Atomiswave](Systems-Arcade) · [Channel F](Systems-Home-Consoles) · [ColecoVision](Systems-Home-Consoles) · [Commodore 128](Systems-Computers) · [Commodore 64](Systems-Computers) · [Commodore Plus/4](Systems-Computers) · [Commodore VIC-20](Systems-Computers) · [CPS-1](Systems-Arcade) · [CPS-2](Systems-Arcade) · [CPS-3](Systems-Arcade) · [Dragon 32/64](Systems-Computers) · [Dreamcast](Systems-Home-Consoles) · [Famicom Disk System](Systems-Home-Consoles) · [FinalBurn Neo](Systems-Arcade) · [FM Towns](Systems-Computers) · [Gamate](Systems-Handhelds) · [Game Boy](Systems-Handhelds) · [Game Boy Advance](Systems-Handhelds) · [Game Boy Color](Systems-Handhelds) · [Game Gear](Systems-Handhelds) · [Game.com](Systems-Handhelds) · [Intellivision](Systems-Home-Consoles) · [Lutro](Systems-Fantasy-Consoles-and-Engines) · [Macintosh](Systems-Computers) · [MAME](Systems-Arcade) · [Master System](Systems-Home-Consoles) · [Mega Drive / Genesis](Systems-Home-Consoles) · [Mega Duck](Systems-Handhelds) · [Mega-CD / Sega CD](Systems-Home-Consoles) · [MS-DOS](Systems-Computers) · [MSX](Systems-Computers) · [NAOMI](Systems-Arcade) · [Neo Geo](Systems-Arcade) · [Neo Geo (Geolith)](Systems-Arcade) · [Neo Geo CD](Systems-Home-Consoles) · [Neo Geo Pocket](Systems-Handhelds) · [Nintendo 64](Systems-Home-Consoles) · [Nintendo DS](Systems-Handhelds) · [Nintendo Entertainment System](Systems-Home-Consoles) · [Odyssey²](Systems-Home-Consoles) · [Oric](Systems-Computers) · [Palm OS](Systems-Computers) · [PC Engine / TurboGrafx-16](Systems-Home-Consoles) · [PC Engine CD](Systems-Home-Consoles) · [PC-88](Systems-Computers) · [PC-98](Systems-Computers) · [PICO-8](Systems-Fantasy-Consoles-and-Engines) · [PlayStation](Systems-Home-Consoles) · [PlayStation Portable](Systems-Handhelds) · [Pokémon Mini](Systems-Handhelds) · [SAM Coupé](Systems-Computers) · [Satellaview](Systems-Home-Consoles) · [ScummVM](Systems-Fantasy-Consoles-and-Engines) · [Sega 32X](Systems-Home-Consoles) · [Sega Saturn](Systems-Home-Consoles) · [SG-1000](Systems-Home-Consoles) · [Sharp X1](Systems-Computers) · [Sharp X68000](Systems-Computers) · [Sord M5](Systems-Computers) · [Sufami Turbo](Systems-Home-Consoles) · [Super Cassette Vision](Systems-Home-Consoles) · [Super Nintendo](Systems-Home-Consoles) · [Super Vision 8000](Systems-Home-Consoles) · [Supervision](Systems-Handhelds) · [TI-99/4A](Systems-Computers) · [TIC-80](Systems-Fantasy-Consoles-and-Engines) · [TRS-80](Systems-Computers) · [TRS-80 Color Computer](Systems-Computers) · [V.Smile](Systems-Home-Consoles) · [Vectrex](Systems-Home-Consoles) · [Virtual Boy](Systems-Handhelds) · [WonderSwan](Systems-Handhelds) · [ZX Spectrum](Systems-Computers)

## Licenses

Some emulators (FinalBurn Neo, Genesis Plus GX, MAME 2003-Plus, PicoDrive, Snes9x, Mu) are licensed for noncommercial use only. The full list with licenses is in [package/libretro/README.md](https://github.com/baf93/nuubOS/blob/main/package/libretro/README.md).
