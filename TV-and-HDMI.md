# TV and HDMI

Connect the console to a TV with an HDMI cable: the picture and sound move to the TV
by themselves, and come back to the built-in screen when you unplug it.

- The interface runs at 1080p (a 4K TV gets 1080p and scales it). It is laid out
  for a TV, with the same controls.
- Games are drawn at 720 lines, with whole pixel steps (a NES or SNES game at
  exactly three times its size), and the display hardware scales that to the TV,
  so they keep full speed. Consoles that were played on a TV get the CRT look when
  the CRT Effect is on.
- Sound goes to the TV. Its volume is the TV's own.
- Use an external controller (USB or Bluetooth) to play from the sofa.
- On consoles with a lid, closing the lid does not put the console to sleep while
  it is connected to a TV.

| | |
|---|---|
| ![Home on a TV](images/tv_home_recent.png) | ![Game Details on a TV](images/tv_game_details.png) |
| *Home on a TV* | *Game Details on a TV* |
| ![Music on a TV](images/tv_media_np.png) | ![Systems on a TV](images/tv_home_shelf.png) |
| *Music on a TV* | *Systems on a TV* |

## Use it as a TV box

You can run the console permanently on the TV, even **with the battery and the screen
unplugged**: power it from a USB charger, connect HDMI and a controller. nuubOS starts
directly on the TV (the charging screen, which is shown on the built-in screen, is
skipped when a TV is connected), and treats the missing battery as normal.

## If the picture or sound is wrong

- If the TV was off or in standby when you plugged the console in, nuubOS retries
  until the TV answers. If the TV still shows a low resolution or no sound, unplug
  and plug the cable again.
- Bezels and the CRT effect cost performance on a TV: if a game is slow, turn them
  off for that game.
