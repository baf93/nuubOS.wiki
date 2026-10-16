# PC Streaming

Play the games of your PC on the console, over your home Wi-Fi. A 5 GHz network and
a PC connected by cable give the best results.

## Moonlight (Sunshine, GeForce Experience)

| | |
|---|---|
| ![Your PCs](images/moonlight_pcs.png) | ![Pairing PIN](images/moonlight_pin.png) |
| *Your PCs* | *Pairing PIN* |
| ![Stream Settings](images/moonlight_settings.png) | ![Quick Menu during a stream](images/qm_stream.png) |
| *Stream Settings* | *Quick Menu during a stream* |


[Sunshine](https://github.com/LizardByte/Sunshine) is a free streaming host for
Windows, Linux and macOS. GeForce Experience's streaming works too on older NVIDIA
setups.

1. Install and start Sunshine on your PC.
2. On the console: Home → Applications → **Moonlight**. PCs on your network appear by
   themselves; otherwise add one by address.
3. Choose your PC. The console shows a 4-digit PIN: type it in Sunshine's web page
   (*PIN* tab).
4. Choose an application (Desktop, Steam Big Picture, a game) and play.

During a stream, the Menu button opens the Quick Menu: **PC Home Button** and
**Steam Quick Access** send the Guide button to the PC, **Performance Overlay** shows
latency, bitrate and lost frames, **Quit Stream** (or **Quit and Close
Application**).

**Stream Settings** (from the Moonlight page): resolution (automatic = the
console's screen, up to 1080p on a TV), frame rate, bitrate (lower it on a weak
Wi-Fi), codec (H.264 or HEVC), audio channels, play audio on the PC, optimise game
settings, quit the app on the PC after streaming.

**Wake PC**: a paired PC that supports Wake-on-LAN can be woken from the console
when it is off.

## Steam Link

| | |
|---|---|
| ![Download Steam Link](images/steamlink_absent.png) | ![Ready to open](images/steamlink_installed.png) |
| *Download Steam Link* | *Ready to open* |


Valve's Steam Link app streams from Steam on your PC. It is not included in nuubOS:
Home → Applications → **Steam Link** → **Download** fetches it from Valve (its use is
subject to the Steam Subscriber Agreement). Then **Open** it and pair it with
your PC as on any Steam Link.

The Quick Menu offers the same actions as for Moonlight; **Performance Overlay**
switches Valve's statistics display. Steam Link updates itself (**Automatic
Updates**); if an update fails to start, the previous version comes back
automatically, and **Restore Version** goes back by hand.

## Tips

- Sleep, restart or power off end the stream; the game keeps running on the PC.
- During a stream, Wi-Fi power saving is off for the lowest latency.
- Known limitations: see [Known Issues](Known-Issues).
