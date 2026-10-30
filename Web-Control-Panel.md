# Web Control Panel

Manage the console from a computer or phone browser on the same network: add games
and BIOS files, browse files, and change almost every setting.

## Turning it on

1. **Settings → Connectivity → SERVICES → Web Administration**: on.
2. The row shows the address, for example `https://192.168.1.42`. Open it in your
   browser.
3. The browser warns that the connection is not private. This is expected: the
   console makes its own security certificate, which no public authority signed. The
   connection is still encrypted. Accept the warning (*Advanced* → *Proceed*). The
   browser remembers it.
4. Sign in with user `root` and the **Password** shown in the same SERVICES section.

## What you can do

- **Overview**: battery, storage, network, the running game.
- **Library**: drop games or whole folders on **Add Games** (nuubOS sorts them into
  systems), search, edit collections, download a game, reset statistics, delete,
  and each game's Game Settings. While files upload, a card shows the progress, the
  speed and the time left, with **Cancel**; keep the page open until it says the
  upload is complete.
- **Files**: browse internal storage, SD2 and USB drives; upload and download.
- **BIOS Files**: which files each system needs, with a drop zone.
- **Settings**: the same categories as on the console, System Settings included.
- **SSH Keys** (Connectivity → SERVICES): add your public keys for password-less SSH.

The pages use your Mood's colours and the console user's language. Things that need
the console's buttons (controller remapping, the input tester) are only on the
console.

## Security

- HTTPS only; plain `http://` redirects to it.
- After 4 wrong passwords, sign-in is blocked for a while, longer each time.
- **Regenerate Password** creates a new password and signs out every browser.
- Turn Web Administration off when you do not need it. It is off by default.
