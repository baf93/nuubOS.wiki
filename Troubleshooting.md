# Troubleshooting

## The console does not start after flashing

- Check `DEVICE=` in `nuubos.cfg` on the **NUUBOS_BOOT** partition: the name must
  match one of the [Supported Devices](Supported-Devices) (upper/lower case,
  spaces, quotes and Windows line endings do not matter).
- The console freezes or restarts by itself: check that **Fast Startup** is off in
  **Settings → System → EXPERIMENTAL**.
- Black or garbled screen on an RG35XX/RG34XX/RG40XX: try the `-v2` or `-v6` variant
  of your device name.
- Write the card again with Raspberry Pi Imager ([Installation](Installation)); try
  another card if it keeps failing.

## The console does not charge

Use a USB-A to USB-C cable. Some USB-C to USB-C chargers do not power these consoles
(see [Supported Devices](Supported-Devices#charging)). Also check **Settings → Power
→ Charge Limit**: charging stops at the limit you set.

## The console shows a battery screen instead of starting

When you plug in the charger while the console is off, it shows the charging screen
(battery level) and does not start. Press **Power** or **Start** to start nuubOS.
With a TV connected, or without a battery, the console starts directly.

## Safe mode

| | |
|---|---|
| ![Safe mode](images/safe_screen.png) |   |
| *Safe mode* |   |


If the interface crashes three times in a short time, nuubOS starts in **safe mode**:
the default look, and a screen with:

- **Restart Normally**: leaves safe mode,
- **Repair Settings**: finds and fixes damaged settings files,
- **Save Diagnostic Report**,
- **Reset User Profile**,
- **Settings** (for example to connect Wi-Fi and turn on remote access),
- **Factory Reset** and **Full Factory Reset**.

## Recovery

| | |
|---|---|
| ![Recovery](images/recovery.png) | ![Diagnostics](images/diagnostics.png) |
| *Recovery* | *Diagnostics* |


**Settings → System → Troubleshooting → Recovery** (also in safe mode):

| Action | What it does | What it keeps |
|---|---|---|
| Repair Settings | Fixes damaged settings files | Everything |
| Reset User Profile | Resets the current user's preferences, controls and app settings, then restarts | Saves, states, screenshots, library |
| Restore from Backup | See [Storage, SD2 and Backup](Storage-SD2-and-Backup#restoring) | — |
| Factory Reset | Erases users, settings, Wi-Fi networks and Bluetooth pairings, then starts the setup wizard | Games, BIOS, saves |
| Full Factory Reset | Like Factory Reset, and erases every user's saves, states, screenshots and app data | Games, BIOS |

Destructive actions ask you to press again to confirm (the full reset once more).

## Diagnostic report

**Settings → System → Troubleshooting → Diagnostics → Save Diagnostic Report**
writes a file in the `diagnostics` folder of internal storage (reach it with the
[Web Control Panel](Web-Control-Panel), File Sharing or by reading the card on a
PC). It contains system information and logs; passwords, Wi-Fi keys and tokens are
removed, and it never contains games, saves or BIOS files. Attach it to your
[bug report](https://github.com/baf93/nuubOS/issues). Not sure it is a bug? Ask in
`#help` on [Discord](https://discord.gg/VHfUANfVvX) first.

## A game does not start

- Check its BIOS files: **Settings → Library → BIOS Files** ([BIOS Files](BIOS-Files)).
- Arcade games need sets for the right emulator version ([Adding Games](Adding-Games#files-that-need-care)).
- Try the other emulator: Game Details → Game Settings → Emulator.

## A game is slow

Turn off Bezels and the CRT Effect for it, turn **Battery Saver** off in the Quick
Menu, or try the other emulator. See
[Systems and Emulators](Systems-and-Emulators#how-well-do-they-run).

## Wi-Fi drops or is slow

- Prefer a 5 GHz network.
- Check the time zone (it decides which channels are allowed).
- Forget the network and connect again.

## Going back to the previous version

If an update causes problems, nuubOS returns to the previous version by itself when
the new one does not start. Otherwise, flash the previous image from
the [download page](https://sourceforge.net/projects/nuubos/files/) after a backup.
