# Installation

You need:

- a supported console (see [Supported Devices](Supported-Devices)) and its exact
  `DEVICE` name;
- a microSD card of **8 GB or more** (16 GB or more if you keep your games on it). Everything on the card is erased;
- a computer with [Raspberry Pi Imager](https://www.raspberrypi.com/software/)
  (Windows, macOS, Linux; free).

Your stock firmware lives on the card that came with the console. Keep that card
safe, or back it up, so you can go back to it.

## 1. Download

Open the [download page](https://sourceforge.net/projects/nuubos/files/) and download
`nuubOS-<version>-anbernic-h700.img.xz` from the newest version folder (for example
`v1.0.0`; the `channel-…` and `sources` folders are for the consoles and the license). Stable
releases are also on the [GitHub Releases page](https://github.com/baf93/nuubOS/releases).

Optional: check the download against `SHA256SUMS` from the same release.

```
sha256sum -c SHA256SUMS --ignore-missing          # Linux
shasum -a 256 nuubOS-*-anbernic-h700.img.xz       # macOS: compare by eye
certutil -hashfile nuubOS-...img.xz SHA256        # Windows: compare by eye
```

## 2. Write the card with Raspberry Pi Imager

1. Insert the microSD card in your computer and start Raspberry Pi Imager.
2. **Device**: any choice works (it only filters Raspberry Pi systems), or skip it.
3. **Choose OS** → scroll to the bottom → **Use custom** → select the `.img.xz` file
   you downloaded. You do not need to unpack it.
4. **Choose Storage** → your microSD card. Check the size so you do not pick
   another drive.
5. **Next**. When Imager asks whether to apply **OS customisation settings**, answer
   **No**: those settings are for Raspberry Pi OS and nuubOS does not use them. You
   set Wi-Fi, language and users on the console itself.
6. Confirm that the card will be erased. Imager writes and verifies the card, then
   ejects it.

## 3. Set your device

1. Take the card out and put it back in the computer. A small drive called
   **NUUBOS_BOOT** appears.
2. Open the file `nuubos.cfg` on it with a plain text editor (Notepad, TextEdit in
   plain-text mode, gedit...).
3. Write your device name after `DEVICE=`, for example:

   ```
   DEVICE=rg40xx-v
   ```

   Spaces, quotes and Windows line endings around the name are fine.

   Some models were sold with a newer screen and have their own name ending in `-v2`
   or `-v6`, for example `rg40xx-v-v2` for newer RG40XX-V units. If the screen stays
   black (or shows garbled colours) while you hear the boot music and the lights come
   on, switch the console off and use the variant name: see
   [Which variant do I have?](Supported-Devices#which-variant-do-i-have). Choosing the
   wrong variant does not harm the console.

4. Save the file and eject the card safely.

> **Windows** may say that it needs to format other partitions of the card, or show
> extra drives it cannot read. Click **Cancel** and never format them: those are the
> nuubOS system partitions. **macOS** may say the disk is not readable: click
> **Ignore**.

If `DEVICE` is empty or misspelled, the console does not start (it shows the boot
logo only, or nothing). Put the card back in the computer and fix the name.

## 4. First boot

1. Put the card in the **first** slot of the console (SD1, usually labelled TF1).
2. Switch the console on. The first start takes longer than usual: nuubOS creates
   its storage partitions on the rest of the card.
3. The setup wizard opens: see [First Boot and Setup](First-Boot-and-Setup).

## Keeping games on a second card

You can keep your games on a second card in the SD2 (TF2) slot, including the card
that came with the console (nuubOS finds the ROM folders of most other firmware). See
[Storage, SD2 and Backup](Storage-SD2-and-Backup).

## Updating later

After the first installation you do not need to reflash: nuubOS updates itself from
**Settings → System → Software Update**. See [Updates](Updates).

## Going back to the stock firmware

Put the original card back in SD1. If you flashed nuubOS over it, rewrite it with
your backup or with the stock image from Anbernic.
