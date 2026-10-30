# Game Metadata

nuubOS can fill your library with **cover art and game information**: description,
release year, genre, developer, publisher, number of players and rating. It shows
them on Home, on the system pages and in Game Details, and uses them in Find a Game
(decade, genre, players).

| | |
|---|---|
| ![Settings → Gaming → Library](images/gaming_library.png) | ![Game Details](images/game_details.png) |
| *Settings → Gaming → Library* | *What you get in Game Details* |

Metadata is downloaded **only when you ask for it**. Nothing is fetched in the
background.

## Choose a source

**Settings → Gaming → LIBRARY → Metadata Source**:

| Source | What it gives | Account |
|---|---|---|
| **ScreenScraper** (default) | Covers and full information, in many languages. Recognises games by their file (checksum), so even oddly named files are found | Optional: a free account at [screenscraper.fr](https://www.screenscraper.fr) gives faster, more reliable downloads |
| **TheGamesDB** | Covers and information, matched by name | Optional API key |
| **libretro thumbnails** | Covers only, matched by name | None |

**Cover Region** on the same page picks the box art of one region when there is one
(Automatic, USA, Europe, Japan, World).

Sign in with **ScreenScraper Account** (or set the **TheGamesDB API Key**) on the
same page. The password is stored only on the console, in a protected area.

When ScreenScraper or TheGamesDB does not find a game, nuubOS tries again with a
cleaned-up name, then with TheGamesDB, then with libretro thumbnails for the cover.

## Download for the whole library

On the same page:

- **Get Metadata for All Games**: looks up every game that has no information yet
  (games already found are left alone). The first run takes a while
  (a few seconds per game without an account); it runs in the background and the
  Quick Menu shows its progress, where you can also stop it.
- **Fill Missing Data**: looks up only games that still lack a cover or some
  information, keeping what you already have. You can skip games already tried in
  the last hour, day, week or month.
- **Metadata in Your Language**: downloads descriptions and genres again in the
  language of your profile, where the source has them.

New games found by **Scan for New Games** do not download their metadata by
themselves: run Fill Missing Data after adding games.

## Fix a single game

In **Game Details** (top face button on a game):

- **Update** looks the game up again.
- **Advanced Search** opens the search options of that game, remembered for future
  updates. Change them if the game is not found or the match is wrong:
  - **Search Name**: the name to search with, for games with an unusual file name
    ("tobu_dx_v2.gbc" → "Tobu Tobu Girl Deluxe").
  - **Search System**: the system to search in, for a port of a game from another
    system (a fan port of a console game, for example).
  - **Cover Region**: the box art region of this game only; by default it follows
    **Settings → Gaming → Cover Region**.

## Your own covers and information

Covers and information live on internal storage, shared by every profile:

| What | Where |
|---|---|
| Covers | `library/covers/<system>/<game file name>.png` (or `.jpg`) |
| Information | `library/metadata/<system>/<game file name>.txt` |

You can drop your own cover there (same name as the game file, without the
extension), or put it next to the game in `media/covers/<game file name>.png`.
**Update** on that game replaces your cover with the source's; the other actions keep
it.

## Sync and backup

- The console backup includes covers and metadata (switch it off in **Backup
  content** to save space).
- With [Syncthing](Syncthing), **Covers & Metadata** can be shared with your other
  consoles, so you download them only once.

## Privacy

Only the game's file name (and, for ScreenScraper, its size and checksums) and the
system are sent to the source you chose. See [Privacy](Privacy).
