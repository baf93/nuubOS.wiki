# Releases

Every nuubOS image is on the
[download page on SourceForge](https://sourceforge.net/projects/nuubos/files/); stable releases are also on the
[GitHub Releases page](https://github.com/baf93/nuubOS/releases). Installed consoles
update themselves over Wi-Fi: see [Updates](Updates).

## Current release

| | |
|---|---|
| **Stable** | **1.0.0 "Atlas"**: the first stable release. [What's new](Release-Notes#100-atlas) |
| **Release candidate** | Release candidates of the next version, when there is one |
| **Nightly** | `1.1.0-nightly.<date>`: the newest work towards 1.1 "Beacon", for testers. [Nightly Builds](Nightly-Builds) |

Download the file ending in `-anbernic-h700.img.xz` and follow
[Installation](Installation). One image works on every
[supported device](Supported-Devices).

What comes next, and the known bugs of the current release: the
[Roadmap](https://github.com/baf93/nuubOS/blob/main/ROADMAP.md).

## Channels

| Channel | Who it is for | What changes |
|---|---|---|
| **Stable** | Everyone | Tested on every supported device |
| **RC** | Players who want the next version early | Release candidates: mostly bug fixes |
| **Nightly** | Testers | New work as soon as it is ready; may have bugs |

A console follows the channel of the image it was flashed with. Change it in
**Settings → System → Software Update → Update Channel**.

## Version numbers

nuubOS versions are `MAJOR.MINOR.PATCH`, the way most software counts:

| Example | What it means |
|---|---|
| `1.0.0` | A stable release; every `MAJOR.MINOR` also has a codename (1.0 "Atlas", 1.1 "Beacon") |
| `1.0.1` | Bug fixes for 1.0.0 |
| `1.1.0` | New features |
| `2.0.0` | A big change, for example one that needs a fresh installation |
| `1.0.0-rc.3` | Release candidate 3 of 1.0.0: what 1.0.0 will be, unless a bug turns up |
| `1.0.0-nightly.20261020` | A nightly build on the way to 1.0.0, made on 20 October 2026 |

The version is in **Settings → System → Software Update** and **System
Information**, followed by the build (the exact source it was made from). Report it
with any bug.

## Archive

| Version | Date | Channel | Notes |
|---|---|---|---|
| 1.0.0-rc.1 … 1.0.0-rc.6 | 20 October – 29 November 2026 | RC | [Release Notes](Release-Notes) |
| 0.5 nightly 2 (`v0.5-1792346944`) | 18 October 2026 | Nightly | [Release Notes](Release-Notes#05-nightly-2-build-1792346944-18-october-2026-tag-v05-1792346944) |
| 0.5 nightly 1 (`v0.5-1792170322`) | 16 October 2026 | Nightly | [Release Notes](Release-Notes#05-nightly-1-build-1792170322-16-october-2026-tag-v05-1792170322) |

Before 1.0.0-rc.1 every build was called 0.5; the number after it is the build.

Each release also has its licence material (`legal-info`, the sources of every
component) and `SHA256SUMS` to check the download.
