# BIOS Files

Some systems need the original console's firmware ("BIOS") to run. nuubOS never
includes these files, because they are copyrighted. You have to provide them,
ideally dumped from hardware you own.

## Where to put them

| | |
|---|---|
| ![Settings → Library → BIOS Files](images/bios.png) |   |
| *Settings → Library → BIOS Files* |   |


Copy them into the `bios` folder on internal storage (USERDATA), with the **exact
file names** listed below (names are case-sensitive). The
[Web Control Panel](Web-Control-Panel) has a **BIOS Files** page where you can drop
them; it shows which files are missing.

If you copy a file that belongs in a sub-folder (for example `naomi.zip`, which goes
in `dc/`) straight into `bios/`, nuubOS moves it into the right sub-folder by itself,
after checking it when its checksum is known.

On the console, **Settings → Library → BIOS Files** lists your systems first, then
the others, and checks each file: *ready*, *missing*, or *invalid* (a known file
whose checksum does not match). *Not verifiable* means the file is there but has no
single correct checksum to compare it with, like the Nintendo DS `firmware.bin`:
every DS has its own. That is normal and not an error.

## Required

Without these files the system does not start.

| System | Files (in `bios/`) |
|---|---|
| Commodore 64 | `vice/C64/kernal-901227-03.bin`, `vice/C64/basic-901226-01.bin`, `vice/C64/chargen-901225-01.bin`, `vice/DRIVES/dos1541ii-251968-03.bin` |
| Commodore 128 | `vice/C128/kernal-318020-05.bin`, `basiclo-318018-04.bin`, `basichi-318019-04.bin`, `chargen-390059-01.bin`, `kernal-901227-03.bin`, `basic-901226-01.bin` (all in `vice/C128/`), `vice/DRIVES/dos1571-310654-05.bin` |
| Commodore Plus/4 | `vice/PLUS4/kernal-318004-05.bin`, `vice/PLUS4/basic-318006-01.bin`, `vice/DRIVES/dos1541ii-251968-03.bin` |
| Commodore VIC-20 | `vice/VIC20/kernal.901486-07.bin`, `vice/VIC20/basic-901486-01.bin`, `vice/VIC20/chargen-901460-03.bin`, `vice/DRIVES/dos1541ii-251968-03.bin` |
| Famicom Disk System | `disksys.rom` |
| Satellaview | `BS-X.bin` |
| Sufami Turbo | `STBIOS.bin` |
| Mega-CD / Sega CD | one of `bios_CD_E.bin`, `bios_CD_U.bin`, `bios_CD_J.bin` |
| Sega Saturn | `saturn_bios.bin` |
| PC Engine CD | one of `syscard3.pce`, `syscard2.pce`, `syscard1.pce` |
| Neo Geo (FinalBurn Neo) | `fbneo/neogeo.zip` |
| Neo Geo (Geolith) | one of `neogeo.zip`, `aes.zip` |
| Neo Geo CD | one of `neocd/neocd_z.rom`, `neocd/neocd.bin`, `neocd/top-sp1.bin`, `neocd/front-sp1.bin` |
| NAOMI, Atomiswave | `dc/naomi.zip`, `dc/awbios.zip` |
| Atari 5200 | `5200.rom` |
| ColecoVision | `colecovision.rom` |
| Channel F | `sl31253.bin`, `sl31254.bin` |
| Intellivision | `exec.bin`, `grom.bin` |
| Odyssey² | `o2rom.bin` |
| Palm OS | one of `palmos40-en-m500.rom`, `palmos41-en-m515.rom`, `palmos52-en-t3.rom`, `palmos60-en-t3.rom` |
| Macintosh | `MacII.ROM` |
| PC-88 | `quasi88/n88.rom`, `n88_0.rom`, `n88_1.rom`, `n88_2.rom`, `n88_3.rom`, `n88n.rom`, `disk.rom` (all in `quasi88/`) |
| PC-98 | `np2kai/bios.rom`, `FONT.ROM`, `itf.rom`, `sound.rom` (all in `np2kai/`) |
| Sharp X68000 | `keropi/iplrom.dat`, `keropi/cgrom.dat` |

The Commodore files are the ROMs that VICE used to include. Their copyright owner
does not allow them to be redistributed, so nuubOS leaves them out.

## Optional

These systems run without firmware, but some games work better with it (more
accurate boot, fewer compatibility problems):

| System | Files |
|---|---|
| PlayStation | `scph5501.bin` (USA), `scph5500.bin` (Japan), `scph5502.bin` (Europe), or `psxonpsp660.bin` |
| Game Boy / Color / Advance | `gb_bios.bin`, `gbc_bios.bin`, `gba_bios.bin` |
| Nintendo DS | `bios7.bin`, `bios9.bin`, `firmware.bin` |
| Master System, Game Gear | `bios_E.sms` / `bios_U.sms` / `bios_J.sms`, `bios.gg` |
| Dreamcast | `dc/dc_boot.bin` |
| Atari 7800 | `7800 BIOS (U).rom` |
| Atari 800 / XE | `ATARIXL.ROM`, `ATARIOSB.ROM`, `ATARIBAS.ROM`, `XEGAME.ROM` |
| Atari ST | `tos.img` (EmuTOS is included and used otherwise) |
| Lynx | `lynxboot.img` |
| Pokémon Mini | `bios.min` |
| Amiga | `kick34005.A500`, `kick37175.A500`, `kick40068.A1200` (most floppy games need a real Kickstart) |

The exact list for every system is in **Settings → Library → BIOS Files**: it is
always up to date with the emulators of your nuubOS version.

## Console boot screens

With BIOS files present, you can choose whether games show the console's original
boot logo: **Settings → Gaming → Console Boot Screens** (off by default).

### Nintendo DS games don't start (white screen)

The DS runs fine **without** any BIOS file. With all three files (`bios7.bin`,
`bios9.bin`, `firmware.bin`) present and **Console Boot Screens** on, the emulator
boots the real DS menu first. A firmware dumped from a DSi or 3DS, or a bad dump,
hangs there on a white screen, for every game. To fix it:

1. Turn **Settings → Gaming → Console Boot Screens** off, or remove `firmware.bin`
   from the `bios` folder (or replace it with one dumped from a DS / DS Lite).
2. If you quit a game while it was stuck, it may have saved its state on that white
   screen: start the game fresh (Game Details → **Start from the Beginning**)
   instead of continuing.
