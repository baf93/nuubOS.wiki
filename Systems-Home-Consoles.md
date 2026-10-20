# Home Consoles

<sub>[Systems](Systems-and-Emulators) › Home Consoles</sub>

The consoles that plugged into a TV, from the Atari 2600 to the Dreamcast.

**Bold** = the emulator a game uses unless you choose another in **Game Details → Game Settings → Emulator**. Put the games in `roms/<folder>/` on the console or in the `roms` folder of SD2.

| System | Folder | Emulators | File types | BIOS |
|---|---|---|---|---|
| Nintendo Entertainment System | `nes`<br><sub>also famicom, fc, nintendo</sub> | **FCEUmm** | nes, fds, unf, unif, zip | — |
| Famicom Disk System | `fds`<br><sub>also famicomdisksystem, disksystem</sub> | **FCEUmm** | fds, zip | [Required](BIOS-Files#required) |
| Super Nintendo | `snes`<br><sub>also superfamicom, sfc, supernes</sub> | **Snes9x** | sfc, smc, swc, fig, bs, zip | — |
| Satellaview | `satellaview`<br><sub>also bsx, bsxsatellaview</sub> | **Snes9x** | bs, sfc, smc, zip | [Required](BIOS-Files#required) |
| Sufami Turbo | `sufami`<br><sub>also sufamiturbo</sub> | **Snes9x** | st, zip | [Required](BIOS-Files#required) |
| Nintendo 64 | `n64`<br><sub>also nintendo64</sub> | **ParaLLEl N64-nuubOS** · Mupen64Plus-Next-nuubOS | n64, z64, v64, zip | — |
| Master System | `mastersystem`<br><sub>also sms, segamastersystem, markiii</sub> | **Genesis Plus GX** · PicoDrive | sms, zip | [Optional](BIOS-Files#optional) |
| SG-1000 | `sg1000`<br><sub>also segasg1000</sub> | **Genesis Plus GX** | sg, zip | — |
| Mega Drive / Genesis | `megadrive`<br><sub>also genesis, md, segagenesis</sub> | **Genesis Plus GX** · PicoDrive | md, gen, smd, bin, zip | — |
| Mega-CD / Sega CD | `segacd`<br><sub>also megacd, segamegacd</sub> | **Genesis Plus GX** · PicoDrive | chd, cue, m3u | [Required](BIOS-Files#required) |
| Sega 32X | `sega32x`<br><sub>also 32x</sub> | **PicoDrive** | 32x, zip | — |
| Sega Saturn | `saturn`<br><sub>also segasaturn</sub> | **YabaSanshiro** | chd, cue, m3u | [Required](BIOS-Files#required) |
| Dreamcast | `dreamcast`<br><sub>also dc, segadreamcast</sub> | **Flycast** | chd, cdi, gdi, m3u | [Optional](BIOS-Files#optional) |
| PlayStation | `psx`<br><sub>also ps1, ps, psone</sub> | **PCSX ReARMed** | chd, cue, m3u, pbp | [Optional](BIOS-Files#optional) |
| PC Engine / TurboGrafx-16 | `pcengine`<br><sub>also pce, turbografx, turbografx16</sub> | **Beetle PCE Fast** | pce, chd, cue, m3u, zip | — |
| PC Engine CD | `pcecd`<br><sub>also pcenginecd, turbografxcd, tgcd</sub> | **Beetle PCE Fast** | cue, chd, ccd, m3u | [Required](BIOS-Files#required) |
| Neo Geo CD | `neogeocd`<br><sub>also ngcd</sub> | **NeoCD** | cue, chd, m3u | [Required](BIOS-Files#required) |
| Atari 2600 | `atari2600`<br><sub>also 2600, vcs</sub> | **Stella 2014** | a26, bin, zip | — |
| Atari 5200 | `atari5200`<br><sub>also 5200</sub> | **a5200** · Atari800 | a52, bin, zip | [Required](BIOS-Files#required) |
| Atari 7800 | `atari7800`<br><sub>also 7800</sub> | **ProSystem** | a78, bin, zip | [Optional](BIOS-Files#optional) |
| Channel F | `channelf`<br><sub>also fairchild, fairchildchannelf</sub> | **FreeChaF** | bin, chf, zip | [Required](BIOS-Files#required) |
| ColecoVision | `coleco`<br><sub>also colecovision</sub> | **Gearcoleco** · blueMSX | col, cv, rom, zip | [Required](BIOS-Files#required) |
| Intellivision | `intellivision`<br><sub>also intv, mattelintellivision</sub> | **FreeIntv** | int, bin, rom, zip | [Required](BIOS-Files#required) |
| Odyssey² | `odyssey2`<br><sub>also videopac, magnavoxodyssey2</sub> | **O2EM** | bin, zip | [Required](BIOS-Files#required) |
| Vectrex | `vectrex`<br><sub>also gcevectrex</sub> | **vecx** | vec, gam, zip | — |
| Super Cassette Vision | `cassettevision`<br><sub>also scv, epoch, supercassettevision</sub> | **MAME** | bin, 0, zip | Machine ROM set |
| Super Vision 8000 | `supervision8000`<br><sub>also sv8000, bandaisupervision8000</sub> | **MAME** | bin, zip | Machine ROM set |
| V.Smile | `vtech`<br><sub>also vsmile</sub> | **MAME** | bin, u1, zip | Machine ROM set |

## Good to know

- Everything up to the 16-bit consoles runs at full speed. PlayStation runs at twice its resolution with the CRT look.
- Nintendo 64, Saturn and Dreamcast: most games run well, some are slow. If one is, try the other emulator in **Game Settings → Emulator**, or turn off Bezels and the CRT Effect for that game.
- Disc games: `.chd` is the smallest; `.cue` + `.bin` work too. Several discs: an `.m3u` list, one disc per line (see [Adding Games](Adding-Games)).

---

Other systems: [Home Consoles](Systems-Home-Consoles) · [Handhelds](Systems-Handhelds) · [Arcade](Systems-Arcade) · [Computers](Systems-Computers) · [Fantasy Consoles and Engines](Systems-Fantasy-Consoles-and-Engines)
