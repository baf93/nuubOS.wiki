# Privacy

nuubOS is a local console. Booting, the game library, emulation, saves, settings,
files and every hardware function work without Internet and without any account.
**nuubOS collects no analytics or telemetry.**

The console uses the network only for features you turn on or start:

| Feature | When | What leaves the console |
|---|---|---|
| Automatic Time | Automatic Time on, Wi-Fi connected | Time requests (NTP) |
| Software Update | When you check or download; with Check Automatically on, also one check a day | Requests to SourceForge (GitHub Releases only if SourceForge cannot provide it) for your channel's update information and the update file |
| Game metadata and covers | Only when you ask | Game file name (and, for ScreenScraper, size and checksums) to the source you chose |
| RetroAchievements | After you sign in, during games | Your user name, token, game and unlocks |
| Moonlight / Steam Link | While you use them | The stream with your PC |
| Downloads you start | Steam Link, more emulators, cheat collection, Miracast encoder | The request for the file |
| Screen Casting, Netplay | While you use them | Local network only |
| Remote services (SSH, SMB, Web) | Off by default; local network only | What you transfer |
| Jellyfin, network folders | After you sign in or connect | Requests to your own server |
| Syncthing | Only if you enable it; local network by default | Your chosen folders, only to your own devices |

Passwords are never stored for RetroAchievements (only a token). Credentials are
kept in a protected area of the system, never in the console backup or in diagnostic
reports.

The complete table, with every detail:
[docs/privacy.md](https://github.com/baf93/nuubOS/blob/main/docs/privacy.md).
