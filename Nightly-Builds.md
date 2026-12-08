# Nightly Builds

Nightlies are the newest work on the next nuubOS version, published as soon as it is
ready. They are for curious testers: new features arrive here first, and so do new
bugs. If you want things calm and stable, stay on the
[current stable release](Releases).

Right now the nightlies lead to **nuubOS 1.1 "Beacon"**.

## Join the nightlies

- **On a console that already runs nuubOS**: **Settings → System → Software Update
  → Update Channel → Nightly**, then **Check**. Your games, saves and settings are
  kept, and a backup is made before every update.
- **On a new card**: on the
  [download page on SourceForge](https://sourceforge.net/projects/nuubos/files/)
  open the newest `v1.1.0-nightly.<date>` folder, download the file ending in
  `-anbernic-h700.img.xz` and follow [Installation](Installation).

A console on the nightly channel also gets the next stable release when it is newer
than what it runs.

## Going back to stable

Switching the channel back to **Stable** installs nothing until a stable version
newer than your nightly is out (1.1.0 for the Beacon nightlies). To go back to
1.0 right away, make a backup and flash the stable image again: see
[Storage, SD2 and Backup](Storage-SD2-and-Backup) and [Installation](Installation).

## Found a bug?

Tell me on the [Discord community](https://discord.gg/VHfUANfVvX) (#bug-reports) or
in [GitHub Issues](https://github.com/baf93/nuubOS/issues). Write the version from
**Settings → System → Software Update** (for example `1.1.0-nightly.20261208`), your
device, and what you did. Every report helps.

## What's in each nightly

The nightlies of 1.1 "Beacon", the newest first. The console shows the same text
under **What's New** before you install. When 1.1.0 comes out, its
[Release Notes](Release-Notes) sum them all up, and this list starts again with the
nightlies of the version after.

### 1.1.0 nightly 1 (8 December 2026)

The first nightly of nuubOS 1.1 "Beacon".

- **Games feel snappier**: what you press reaches the screen about a frame sooner
  on every console, and the big 3D systems react faster too.
- **Many more ported PC games now just work**: they find the sound and system pieces
  they expect, and even games made for a desktop window or for desktop graphics
  start. Ported games go straight to the screen, so they look smoother and answer
  quicker.
- **Older 32-bit ported games**: one small download adds support for them, and it
  now covers far more games than before.
- **Saves and states your way**: group them by system or by emulator (**Settings →
  Gaming → Saves**). Thanks, ka-zuu!
- **No surprises with save slots**: lowering the number of save state slots now
  asks you first. Thanks, thiagoa!
- **Preemptive Frames** no longer zooms into the picture, and **Wi-Fi** stays
  disconnected after sleep if you disconnected it yourself. Thanks, thiagoa!
- A new option for handheld 3D games that read back what they draw.
- **Get More Emulators** works from System Settings too, and X switches upper and
  lower case in the first setup.
- **Fresher under the hood**: kernel, bootloader, graphics, audio and emulators, for
  steadier 3D and lots of small fixes.

**Heads-up**: after its update, one of the 3D home console emulators is slower in a
few demanding games. The next nightly brings it back to full speed.

What comes next: the
[Roadmap](https://github.com/baf93/nuubOS/blob/main/ROADMAP.md).
