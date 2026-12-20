# Supported Devices

nuubOS runs on Anbernic handhelds with the Allwinner H700 chip. The same image works
on all of them: during [installation](Installation) you write your device's name in
one file.

| Your console | `DEVICE=` | Tested |
|---|---|---|
| RG40XX-V | `rg40xx-v` | ✅ |
| RG40XX-V (newer screen) | `rg40xx-v-v2` | ✅ |
| RG CubeXX | `rgcubexx` | ✅ |
| RG35XX Pro | `rg35xx-pro` | ✅ (brightness control not tested yet) |
| RG35XX 2024 | `rg35xx-2024` or `rg35xx-2024-v6` | |
| RG35XX Plus | `rg35xx-plus` or `rg35xx-plus-v6` | Community tested |
| RG35XX H | `rg35xx-h` or `rg35xx-h-v6` | Community tested |
| RG35XX SP | `rg35xx-sp` or `rg35xx-sp-v2` | Community tested |
| RG34XX | `rg34xx` | Community tested |
| RG34XX SP | `rg34xx-sp` or `rg34xx-sp-v2` | Community tested |
| RG40XX H | `rg40xx-h` or `rg40xx-h-v2` | Community tested |
| RG28XX | `rg28xx` | |
| RG SP | `rg-sp` | Community tested |

**Tested** means the device was checked by hand and with the platform test suite.
**Community tested** means users run nuubOS on it and reported back
([Reddit](https://www.reddit.com/r/ANBERNIC/comments/1xb016y/nuubos_mainline_kernel_tuned_for_the_h700/),
[Discord](https://discord.gg/VHfUANfVvX)).
The others share the same hardware design and should work, but nobody has confirmed
them yet. If you try one, please report what works and what does not in the
[issue tracker](https://github.com/baf93/nuubOS/issues).

## Which variant do I have?

Some models were sold with a newer screen. The variant names end in `-v2` or `-v6`
(for "panel revision 6").

- Start with the plain name (for example `rg35xx-plus`).
- If the screen stays black (even with the backlight on, the boot music playing and
  the lights on) or shows garbled colours after the boot logo should appear,
  switch the console off, change the name to the variant (`rg35xx-plus-v6`) and
  try again. Choosing the wrong variant does not harm the console.

## What each model supports

| Feature | Notes |
|---|---|
| Screen | 640x480 on most models, 720x720 on the RG CubeXX, 720x480 on the RG34XX family, 480x640 turned sideways on the RG28XX |
| Analog sticks | Two on RG35XX H, RG35XX Pro, RG34XX SP, RG40XX H and RG CubeXX; one on RG40XX-V; none on the others |
| RGB lights | RG40XX H/V and RG CubeXX |
| Lid (closing puts the console to sleep, opening wakes it: Settings → System → EXPERIMENTAL → Open Lid to Wake) | RG35XX SP, RG34XX SP, RG SP |
| Second card slot (SD2) | All models |
| HDMI output | All models with an HDMI port |
| Wi-Fi and Bluetooth | Models with Wi-Fi (Realtek RTL8821CS). The original RG35XX 2024 has none |

## Without a battery or a screen

Every model also works **without its battery and without its screen**, for example as
a box under the TV powered from USB:

- connect the HDMI cable and the power: nuubOS starts straight on the TV;
- Settings → Power shows **No battery**, the battery icon disappears, and nothing
  battery-related happens (no low-battery warnings, no automatic Battery Saver).

See [TV and HDMI](TV-and-HDMI#use-it-as-a-tv-box).

## Charging

Some USB-C chargers do not charge these consoles with a USB-C to USB-C cable: the
consoles lack a part that USB-C chargers look for before they send power. Use a
USB-A to USB-C cable (or a USB-C to USB-A adapter) and it always works.
