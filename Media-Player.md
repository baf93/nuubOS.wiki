# Media Player

Home → Applications → **Media** plays music and video from:

- folders called `Music` and `Videos` (also `Musica`, `Movies`, `Films`...) on
  internal storage, the SD2 card and USB drives;
- network folders you connected in Files (PC, NAS), see
  [Remote Access](Remote-Access#network-folders);
- a [Jellyfin](https://jellyfin.org) server;
- your own recordings.

Switch between **Music**, **Video** and **Settings** with L2/R2.

## Music

| | |
|---|---|
| ![Music](images/media_home_music.png) | ![An album](images/media_album.png) |
| *Music* | *An album* |
| ![Now Playing](images/media_np.png) | ![Control it from the Quick Menu](images/qm_music_game.png) |
| *Now Playing* | *Control it from the Quick Menu* |


- **Albums** (folders of audio files, `Music/Artist/Album` works well; covers from a
  `cover.jpg`/`folder.jpg` or from the files), **Shuffle All**, **Playlists** (make
  your own: left face button → Add to Playlist), your Jellyfin music libraries and a
  folder browser.
- Formats: MP3, FLAC (up to 24-bit/192 kHz), AAC, ALAC, Opus, Vorbis, WAV and more.
- **Now Playing**: seek, previous/next, shuffle, repeat, the queue. The top face
  button opens it from anywhere in the app.
- Music keeps playing when you leave the app, even during a game: control it from
  the [Quick Menu](Quick-Menu) (MUSIC section). Its volume is separate from the
  game volume.
- Inside the app, press L1 twice or R1 twice quickly for the previous or next track.

### Screen off

Now Playing → left face button → **Screen Off** turns the screen off while the music
plays, to save battery. Press **Start** or **Power** to turn it back on; every other
button is ignored, so the console can sit in a pocket.

## Video

| | |
|---|---|
| ![Video](images/media_home.png) | ![A video folder](images/media_grid.png) |
| *Video* | *A video folder* |


- **Continue Watching** (local and Jellyfin), **Videos**, **Recordings**, Jellyfin
  video libraries, folder browser.
- H.264, HEVC, MPEG-2, VP8 and VP9 use the hardware decoder; other formats are
  decoded in software (fine for small resolutions). H.264 **10-bit** (common in
  anime releases) is one of them: the hardware decodes only 8-bit H.264, so 1080p
  10-bit H.264 may drop frames; HEVC 10-bit uses the hardware decoder.
- Controls while playing (any button first shows the controls):

| Button | Action |
|---|---|
| Confirm | Pause / play |
| Left / Right | Back / forward 1 s (hold to rewind or fast-forward faster) |
| Up / Down | Forward / back 10 s (hold for more) |
| Top face button | Subtitles |
| Left face button | Audio track |
| Back | Stop |

Videos remember where you stopped.

## Jellyfin

Media → Browse → Jellyfin → sign in with your server address, user and password.
Only plain `http://` addresses work at the moment (no HTTPS).

## Settings tab

| | |
|---|---|
| ![Settings tab](images/media_settings.png) |   |
| *Settings tab* |   |


On consoles with RGB lights: **Show track progress** turns the rings into a progress
bar of the current song, and **Keep lit with the screen off** keeps them on when the
screen is off.
