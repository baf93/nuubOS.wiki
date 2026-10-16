# Remote Access

All remote services are **off by default**. Turn them on in **Settings →
Connectivity → SERVICES**. They share one device password, shown in the same
section (**Password**; confirm to reveal it). **Regenerate Password** makes a new
one.

| | |
|---|---|
| ![Settings → Connectivity → Services](images/connectivity_services.png) |   |
| *Settings → Connectivity → Services* |   |

## File Sharing (SMB)

Turn on **File Sharing (SMB)**. From your computer, open:

- Windows: `\\<console address>\nuubOS` in File Explorer
- macOS: Finder → Go → Connect to Server → `smb://<console address>/nuubOS`
- Linux: `smb://<console address>/nuubOS` in your file manager

User `root`, the device password. You see the internal storage (USERDATA): `roms`,
`bios`, `music`, `videos`, `users` (saves, states, screenshots per user).

## SSH and SFTP

Turn on **SSH**. Then `ssh root@<console address>` with the device password. SFTP
(FileZilla, WinSCP, Cyberduck) works with the same login and opens in the internal
storage. You can add public keys from the [Web Control Panel](Web-Control-Panel)
(Connectivity → SERVICES → SSH Keys) to sign in without the password.

## Network folders

The console can also open folders shared by a PC or NAS: **Files** → **Add Network
Location**. nuubOS looks for computers on the network and lists their shared
folders; or type an address such as `192.168.1.10` or `nas.local`. Leave the user
name empty for guest access. Connected folders appear in Files and in the Media app.
