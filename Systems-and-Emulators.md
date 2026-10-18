# Systems and Emulators

nuubOS plays games through [RetroArch](https://www.retroarch.com/) and libretro
emulators ("cores") chosen and tuned for the H700. Each system has one default
emulator; where a second one is listed, you can pick it per game in **Game Details →
Game Settings → Emulator**, and **Get More Emulators** there downloads other cores
from the libretro servers.

## Folders

Put games in `roms/<folder>/` (internal storage) or in the `roms` folder of the SD2
card. The *Also recognised* column shows some other folder names nuubOS accepts;
upper/lower case, spaces and punctuation do not matter, so `Super Nintendo`,
`SNES` and `snes` are the same folder. Games can be in sub-folders.

Systems listed under "Required" in [BIOS Files](BIOS-Files) need firmware files.

| System | Folder | Also recognised | File types | Emulators |
|---|---|---|---|---|
| Nintendo Entertainment System | `nes` | `famicom`, `fc`, `nintendo` | nes, fds, unf, unif, zip | FCEUmm |
| Super Nintendo | `snes` | `superfamicom`, `sfc`, `supernes` | sfc, smc, swc, fig, bs, zip | Snes9x |
| Nintendo 64 | `n64` | `nintendo64` | n64, z64, v64, zip | ParaLLEl N64-nuubOS, Mupen64Plus-Next-nuubOS |
| Game Boy | `gb` | `gameboy` | gb, zip | Gambatte, mGBA |
| Game Boy Color | `gbc` | `gameboycolor` | gbc, zip | Gambatte, mGBA |
| Game Boy Advance | `gba` | `gameboyadvance` | gba, zip | mGBA |
| Nintendo DS | `nds` | `ds`, `nintendods` | nds, zip | melonDS-nuubOS |
| Virtual Boy | `virtualboy` | `vb` | vb, zip | Beetle VB |
| Master System | `mastersystem` | `sms`, `segamastersystem`, `markiii` | sms, zip | Genesis Plus GX, PicoDrive |
| Mega Drive / Genesis | `megadrive` | `genesis`, `md`, `segagenesis` | md, gen, smd, bin, zip | Genesis Plus GX, PicoDrive |
| Mega-CD / Sega CD | `segacd` | `megacd`, `segamegacd` | chd, cue, m3u | Genesis Plus GX, PicoDrive |
| Sega 32X | `sega32x` | `32x` | 32x, zip | PicoDrive |
| Game Gear | `gamegear` | `gg`, `gear`, `segagamegear` | gg, zip | Genesis Plus GX, PicoDrive |
| Sega Saturn | `saturn` | `segasaturn` | chd, cue, m3u | YabaSanshiro |
| Dreamcast | `dreamcast` | `dc`, `segadreamcast` | chd, cdi, gdi, m3u | Flycast |
| PlayStation | `psx` | `ps1`, `ps`, `psone` | chd, cue, m3u, pbp | PCSX ReARMed |
| PlayStation Portable | `psp` | `playstationportable` | iso, cso, chd, pbp | PPSSPP-nuubOS |
| PC Engine / TurboGrafx-16 | `pcengine` | `pce`, `turbografx`, `turbografx16` | pce, chd, cue, m3u, zip | Beetle PCE Fast |
| Neo Geo | `neogeo` | `neogeoaes`, `neogeomvs` | zip, 7z | FinalBurn Neo |
| Arcade | `arcade` | `fba`, `finalburn` | zip, 7z | FinalBurn Neo, MAME 2003-Plus |
| Neo Geo Pocket | `ngp` | `neogeopocket`, `ngpc`, `neogeopocketcolor` | ngp, ngc, zip | Beetle NeoPop |
| WonderSwan | `wonderswan` | `ws`, `wsc`, `wonderswancolor` | ws, wsc, zip | Beetle Cygne |
| Atari Lynx | `lynx` | `atarilynx` | lnx, zip | Handy |
| Atari 2600 | `atari2600` | `2600`, `vcs` | a26, bin, zip | Stella 2014 |
| PICO-8 | `pico8` | `pico` | p8, p8.png | FAKE-08 |
| Commodore 64 | `c64` | `commodore64`, `commodore`, `vice` | d64, d71, d81, t64, tap, prg, p00, crt, g64, m3u, zip | VICE |
| Amiga | `amiga` | `commodoreamiga`, `amiga500`, `amiga1200` | adf, adz, dms, ipf, hdf, hdz, lha, m3u, zip | PUAE |
| ScummVM | `scummvm` | `scumm`, `pointandclick` | scummvm | ScummVM |
| MS-DOS | `dos` | `msdos`, `pc`, `dosbox` | dosz, zip | DOSBox Pure |
| Amstrad CPC | `amstradcpc` | `cpc`, `amstrad` | dsk, sna, tap, cdt, voc, m3u, zip | Caprice32 |
| Atari 5200 | `atari5200` | `5200` | a52, bin, zip | a5200, Atari800 |
| Atari 7800 | `atari7800` | `7800` | a78, bin, zip | ProSystem |
| Atari 800 | `atari800` | `atari8bit`, `a800`, `atari400` | atr, xfd, dcm, atx, xex, cas, car, rom, zip | Atari800 |
| Atari XE | `atarixe` | `xegs`, `atari130xe` | atr, xfd, dcm, atx, xex, cas, car, rom, zip | Atari800 |
| Atari ST | `atarist` | `st`, `ste` | st, msa, stx, dim, ipf, m3u, zip | Hatari |
| Atomiswave | `atomiswave` | `sammyatomiswave` | zip, 7z | Flycast |
| NAOMI | `naomi` | `segnaomi`, `naomi2` | zip, 7z, lst, dat | Flycast |
| Commodore 128 | `c128` | `commodore128` | d64, d71, d81, prg, t64, tap, crt, m3u, zip | VICE |
| Commodore Plus/4 | `plus4` | `commodoreplus4`, `c16` | d64, prg, tap, t64, crt, m3u, zip | VICE |
| Commodore VIC-20 | `vic20` | `vic`, `commodorevic20` | d64, prg, tap, t64, crt, 20, 40, 60, a0, b0, m3u, zip | VICE |
| Channel F | `channelf` | `fairchild`, `fairchildchannelf` | bin, chf, zip | FreeChaF |
| ColecoVision | `coleco` | `colecovision` | col, cv, rom, zip | Gearcoleco, blueMSX |
| CPS-1 | `cps1` | `cpsystem1`, `capcomcps1` | zip, 7z | FinalBurn Neo |
| CPS-2 | `cps2` | `cpsystem2`, `capcomcps2` | zip, 7z | FinalBurn Neo |
| CPS-3 | `cps3` | `cpsystem3`, `capcomcps3` | zip, 7z | FinalBurn Neo |
| FinalBurn Neo | `fbneo` | `finalburnneo` | zip, 7z | FinalBurn Neo |
| MAME | `mame` | `mame2003`, `mame2003plus` | zip | MAME 2003-Plus |
| Famicom Disk System | `fds` | `famicomdisksystem`, `disksystem` | fds, zip | FCEUmm |
| Neo Geo (Geolith) | `geolith` |  | neo, zip | Geolith |
| Intellivision | `intellivision` | `intv`, `mattelintellivision` | int, bin, rom, zip | FreeIntv |
| Lutro | `lutro` |  | lutro, lua | Lutro |
| Macintosh | `macintosh` | `mac`, `applemacintosh` | dsk, img, hvf, cmd, zip | Mini vMac |
| Mega Duck | `megaduck` | `cougarboy`, `welbackmegaduck` | bin, zip | SameDuck |
| MSX | `msx` | `msx1`, `msx2`, `msx2plus` | rom, ri, mx1, mx2, dsk, cas, m3u, zip | blueMSX |
| Neo Geo CD | `neogeocd` | `ngcd` | cue, chd, m3u | NeoCD |
| Odyssey² | `odyssey2` | `videopac`, `magnavoxodyssey2` | bin, zip | O2EM |
| Palm OS | `palm` | `palmpilot`, `palmos` | prc, pqa, img, zip | Mu |
| PC-88 | `pc88` | `pc8801`, `necpc88` | d88, u88, m3u | QUASI88 |
| PC-98 | `pc98` | `pc9801`, `necpc98` | d98, 98d, fdi, fdd, 2hd, tfd, d88, 88d, hdm, xdf, dup, hdi, thd, nhd, hdd, hdn, m3u, zip | Neko Project II kai |
| PC Engine CD | `pcecd` | `pcenginecd`, `turbografxcd`, `tgcd` | cue, chd, ccd, m3u | Beetle PCE Fast |
| Pokémon Mini | `pokemini` | `pokemonmini` | min, zip | PokeMini |
| SAM Coupé | `samcoupe` | `sam` | dsk, mgt, sbt, sad, zip | SimCoupé |
| Satellaview | `satellaview` | `bsx`, `bsxsatellaview` | bs, sfc, smc, zip | Snes9x |
| Sufami Turbo | `sufami` | `sufamiturbo` | st, zip | Snes9x |
| SG-1000 | `sg1000` | `segasg1000` | sg, zip | Genesis Plus GX |
| Supervision | `supervision` | `watarasupervision` | sv, zip | Potator |
| TIC-80 | `tic80` | `tic` | tic | TIC-80 |
| Vectrex | `vectrex` | `gcevectrex` | vec, gam, zip | vecx |
| Sharp X1 | `x1` | `sharpx1` | dx1, 2d, 2hd, tfd, d88, 88d, hdm, xdf, dup, zip | X Millennium |
| Sharp X68000 | `x68000` | `x68k`, `sharpx68000` | dim, img, d88, 88d, hdm, dup, 2hd, xdf, hdf, m3u, zip | PX68K |
| ZX Spectrum | `zxspectrum` | `spectrum`, `zx`, `sinclairzxspectrum` | tzx, tap, z80, rzx, scl, trd, zip | Fuse |
| Apple II | `apple2` | `appleii`, `apple2e` | dsk, do, po, nib, woz, 2mg, zip | MAME |
| TRS-80 Color Computer | `coco` | `trs80coco`, `colorcomputer`, `coco3` | cas, ccc, dsk, zip | MAME |
| Dragon 32/64 | `dragon32` | `dragon`, `dragon64` | cas, vdk, dsk, ccc, zip | MAME |
| Gamate | `gamate` | `bitcorpgamate` | bin, zip | MAME |
| Game.com | `gamecom` | `tigergamecom` | tgc, bin, zip | MAME |
| Sord M5 | `sordm5` | `m5`, `sord` | cas, rom, zip | MAME |
| Super Vision 8000 | `supervision8000` | `sv8000`, `bandaisupervision8000` | bin, zip | MAME |
| TI-99/4A | `ti99` | `ti994a`, `texasinstruments` | rpk, zip | MAME |
| TRS-80 | `trs80` | `trs80model1`, `trs80l2` | cas, cmd, zip | MAME |
| V.Smile | `vtech` | `vsmile` | bin, u1, zip | MAME |
| Super Cassette Vision | `cassettevision` | `scv`, `epoch`, `supercassettevision` | bin, 0, zip | MAME |
| Oric | `oric` | `oric1`, `oricatmos` | tap, zip | MAME |
| FM Towns | `fmtowns` | `fujitsufmtowns`, `towns` | cue, chd, iso, zip | MAME |

## How well do they run?

The H700 is a modest chip (four Cortex-A53 cores, a small Mali-G31 GPU):

- **Full speed**: everything up to the 16-bit consoles, Game Boy family, PlayStation
  (at twice its resolution), most arcade games, home computers, and the Nintendo DS
  games we tested (60 fps, skipping a frame now and then when needed).
- **Most games**: Nintendo 64, Dreamcast, Saturn. Some games are slow.
- **PSP**: light games at full speed. Heavy 3D games keep their real speed but draw
  fewer frames (God of War: Chains of Olympus at its own 30 fps).

Emulators named **-nuubOS** are versions tuned by nuubOS for the H700. The
original versions stay available under **Get More Emulators**.

Per-game tips: if a game is slow, try the other emulator in Game Settings, turn
off Bezels and the CRT Effect for that game, or use the Performance profile in the
Quick Menu.

## MAME computers and consoles

Apple II, TRS-80 Color Computer, Dragon, Gamate, Game.com, Sord M5, Super Vision
8000, TI-99/4A, TRS-80, V.Smile, Super Cassette Vision, Oric and FM Towns use a small
build of current MAME. Each needs its machine's ROM set in
`bios/mame/bios/<machine>.zip`.

## Licenses

Some emulators (FinalBurn Neo, Genesis Plus GX, MAME 2003-Plus, PicoDrive, Snes9x,
Mu) are licensed for noncommercial use only. The full list with licenses is in
[package/libretro/README.md](https://github.com/baf93/nuubOS/blob/main/package/libretro/README.md).
