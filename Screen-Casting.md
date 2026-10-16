# Screen Casting

Show the console's screen, with sound, on a TV or receiver on your Wi-Fi network.

Quick Menu → **Cast Screen** → choose a receiver. Choose **Stop Casting** in the same
place to end it.

| Receiver | Delay | Notes |
|---|---|---|
| Chromecast, Google TV, TVs with Chromecast built in | Low | Uses Google Cast screen mirroring; falls back to a slower mode on receivers that do not support it |
| Windows 10/11 PCs and TVs with "Miracast over Infrastructure" | Low | Needs the free **Miracast Encoder** (below) |
| DLNA TVs and media players | High (seconds) | Fine for showing music or videos, not for playing |

During a game or a stream only low-delay receivers are offered.

| | |
|---|---|
| ![Quick Menu → Cast Screen](images/qm_cast_dropdown.png) | ![Settings → Display & Audio](images/display_audio_cast.png) |
| *Quick Menu → Cast Screen* | *Settings → Display & Audio* |

## Settings

**Settings → Display & Audio → SCREEN CASTING**:

- **Sound on the TV**: on by default. The TV's own volume controls the sound.
- **Casting Latency**: Low (best for playing), Normal, Smooth (copes with a weak
  Wi-Fi).
- **Miracast Encoder**: Miracast needs an H.264 encoder that nuubOS cannot include.
  **Download** gets Cisco's free OpenH264 (about 0.6 MB). *OpenH264 Video Codec
  provided by Cisco Systems, Inc.*

## Notes

- Classic Miracast (Wi-Fi Direct, without a router) is not possible with this Wi-Fi
  chip.
- AirPlay is not supported.
- Casting uses CPU: demanding games may slow down while casting.
