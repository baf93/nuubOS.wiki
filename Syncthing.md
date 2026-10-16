# Syncthing

[Syncthing](https://syncthing.net) keeps your saves in sync between your consoles, a
PC or NAS, and an Android phone. Data goes directly between your devices; there is no
cloud account.

Each user has their own Syncthing identity and devices. Only the user who is playing
syncs.

## Setting it up

**Settings → Gaming → SYNCTHING → Syncthing** on. With no device yet, a guided setup
opens:

1. **What is the other device?** Another console, a computer or server, or an
   Android phone.
2. **What to sync** (each one can be switched on or off later):
   - Saves (on by default), Save States, Screenshots,
   - Covers & Metadata,
   - Play Activity (play time and last played add up across consoles).
3. **Prepare the other device**: the guide tells you what to do there.
   - Another nuubOS console: open the same page on it.
   - A computer or NAS: install Syncthing from syncthing.net (or the NAS app).
   - Android: install **Syncthing-Fork** (the official app was discontinued).
4. **Pair**: pick the other console from the list, accept the computer's request, or
   scan the QR code with the phone.
5. **Accept the folders** on the other device. On a computer that several consoles
   use, add each console to the existing nuubOS folders.

## Good to know

- Saves are matched by the game's file name: the same game must have the same file
  name on every device to share its save.
- Games themselves are never synced.
- If two devices change the same save before syncing, Syncthing keeps both
  (`.sync-conflict` copy).
- Deleted or replaced saves are kept for 30 days in `.stversions`.
- **Sync Away from Home** (off by default) lets devices find each other over the
  Internet. **Allow Relays** (off by default) also lets the encrypted data pass
  through public relays when a direct connection is impossible.
