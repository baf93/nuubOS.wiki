# Computers

<sub>[Systems](Systems-and-Emulators) › Computers</sub>

Home computers of the 1980s and 1990s, and MS-DOS.

**Bold** = the emulator a game uses unless you choose another in **Game Details → Game Settings → Emulator**. Put the games in `roms/<folder>/` on the console or in the `roms` folder of SD2.

| System | Folder | Emulators | File types | BIOS |
|---|---|---|---|---|
| Commodore 64 | `c64`<br><sub>also commodore64, commodore, vice</sub> | **VICE** | d64, d71, d81, t64, tap, prg, p00, crt, g64, m3u, zip | [Required](BIOS-Files#required) |
| Commodore 128 | `c128`<br><sub>also commodore128</sub> | **VICE** | d64, d71, d81, prg, t64, tap, crt, m3u, zip | [Required](BIOS-Files#required) |
| Commodore Plus/4 | `plus4`<br><sub>also commodoreplus4, c16</sub> | **VICE** | d64, prg, tap, t64, crt, m3u, zip | [Required](BIOS-Files#required) |
| Commodore VIC-20 | `vic20`<br><sub>also vic, commodorevic20</sub> | **VICE** | d64, prg, tap, t64, crt, 20, 40, 60, a0, b0, m3u, zip | [Required](BIOS-Files#required) |
| Amiga | `amiga`<br><sub>also commodoreamiga, amiga500, amiga1200</sub> | **PUAE** | adf, adz, dms, ipf, hdf, hdz, lha, m3u, zip | [Optional](BIOS-Files#optional) |
| MS-DOS | `dos`<br><sub>also msdos, pc, dosbox</sub> | **DOSBox Pure** | dosz, zip | — |
| Amstrad CPC | `amstradcpc`<br><sub>also cpc, amstrad</sub> | **Caprice32** | dsk, sna, tap, cdt, voc, m3u, zip | — |
| Atari 800 | `atari800`<br><sub>also atari8bit, a800, atari400</sub> | **Atari800** | atr, xfd, dcm, atx, xex, cas, car, rom, zip | [Optional](BIOS-Files#optional) |
| Atari XE | `atarixe`<br><sub>also xegs, atari130xe</sub> | **Atari800** | atr, xfd, dcm, atx, xex, cas, car, rom, zip | [Optional](BIOS-Files#optional) |
| Atari ST | `atarist`<br><sub>also st, ste</sub> | **Hatari** | st, msa, stx, dim, ipf, m3u, zip | [Optional](BIOS-Files#optional) |
| Macintosh | `macintosh`<br><sub>also mac, applemacintosh</sub> | **Mini vMac** | dsk, img, hvf, cmd, zip | [Required](BIOS-Files#required) |
| MSX | `msx`<br><sub>also msx1, msx2, msx2plus</sub> | **blueMSX** | rom, ri, mx1, mx2, dsk, cas, m3u, zip | — |
| PC-88 | `pc88`<br><sub>also pc8801, necpc88</sub> | **QUASI88** | d88, u88, m3u | [Required](BIOS-Files#required) |
| PC-98 | `pc98`<br><sub>also pc9801, necpc98</sub> | **Neko Project II kai** | d98, 98d, fdi, fdd, 2hd, tfd, d88, 88d, hdm, xdf, dup, hdi, thd, nhd, hdd, hdn, m3u, zip | [Required](BIOS-Files#required) |
| SAM Coupé | `samcoupe`<br><sub>also sam</sub> | **SimCoupé** | dsk, mgt, sbt, sad, zip | — |
| Sharp X1 | `x1`<br><sub>also sharpx1</sub> | **X Millennium** | dx1, 2d, 2hd, tfd, d88, 88d, hdm, xdf, dup, zip | — |
| Sharp X68000 | `x68000`<br><sub>also x68k, sharpx68000</sub> | **PX68K** | dim, img, d88, 88d, hdm, dup, 2hd, xdf, hdf, m3u, zip | [Required](BIOS-Files#required) |
| ZX Spectrum | `zxspectrum`<br><sub>also spectrum, zx, sinclairzxspectrum</sub> | **Fuse** | tzx, tap, z80, rzx, scl, trd, zip | — |
| Apple II | `apple2`<br><sub>also appleii, apple2e</sub> | **MAME** | dsk, do, po, nib, woz, 2mg, zip | Machine ROM set |
| TRS-80 Color Computer | `coco`<br><sub>also trs80coco, colorcomputer, coco3</sub> | **MAME** | cas, ccc, dsk, zip | Machine ROM set |
| Dragon 32/64 | `dragon32`<br><sub>also dragon, dragon64</sub> | **MAME** | cas, vdk, dsk, ccc, zip | Machine ROM set |
| Sord M5 | `sordm5`<br><sub>also m5, sord</sub> | **MAME** | cas, rom, zip | Machine ROM set |
| TI-99/4A | `ti99`<br><sub>also ti994a, texasinstruments</sub> | **MAME** | rpk, zip | Machine ROM set |
| TRS-80 | `trs80`<br><sub>also trs80model1, trs80l2</sub> | **MAME** | cas, cmd, zip | Machine ROM set |
| Oric | `oric`<br><sub>also oric1, oricatmos</sub> | **MAME** | tap, zip | Machine ROM set |
| FM Towns | `fmtowns`<br><sub>also fujitsufmtowns, towns</sub> | **MAME** | cue, chd, iso, zip | Machine ROM set |
| Palm OS | `palm`<br><sub>also palmpilot, palmos</sub> | **Mu** | prc, pqa, img, zip | [Required](BIOS-Files#required) |

## Good to know

- Most computers want a keyboard: use the on-screen keyboard from the Quick Menu, or plug in a USB or Bluetooth keyboard.
- The MAME machines (Apple II to FM Towns in this list) use a small build of current MAME and need the machine's ROM set in `bios/mame/bios/<machine>.zip`.
- MS-DOS games: a `.zip` or `.dosz` of the game folder; DOSBox Pure lets you pick the program to start.

---

Other systems: [Home Consoles](Systems-Home-Consoles) · [Handhelds](Systems-Handhelds) · [Arcade](Systems-Arcade) · [Computers](Systems-Computers) · [Fantasy Consoles and Engines](Systems-Fantasy-Consoles-and-Engines)
