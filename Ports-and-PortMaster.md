# Ports and PortMaster

**Ports** are PC games and game engines adapted to run on handhelds. nuubOS installs
them with [PortMaster](https://portmaster.games), an open-source manager of ports.
Many ports are free and ready to play; others need the data files of a game you own
(PortMaster tells you which, and where to put them).

## Get PortMaster

1. On Home, go down to **Applications** and open **PortMaster**.
2. Choose **Download PortMaster**. It needs Wi-Fi and some free space; you can cancel
   the download while it runs.
3. Choose **Open PortMaster**: browse the list and install ports over Wi-Fi.

The PortMaster page also has:

| | |
|---|---|
| **Update to …** / **Check for Updates** | A new PortMaster version, checked each time you open the page |
| **Automatic Updates** | New versions install when the page checks for updates |
| **Restore Version …** | Go back to the version you had before the last update |
| **Ports on SD2** | Keep PortMaster and the ports on the SD2 card (see below) |
| **Remove PortMaster** | Press twice. The installed ports stay, but need PortMaster to start |

## Play ports

Installed ports appear on Home under the **Ports** system, with their cover, year and
genre, like any other game: in Recently Played, with play time, collections, tags
and [Find a Game](Home-and-Game-Library).

- A port always starts from its own beginning: there are no save states. Most ports
  save by themselves, like the original game.
- The **Menu button** opens the [Quick Menu](Quick-Menu) over the port: the port
  pauses; **Quit Game** closes it. Over PortMaster's own screen the section is called
  **PORTMASTER**, with **Quit PortMaster**.
- **Sleep** keeps the port where it is. **Restart** and **Power Off** close it.
- **Menu + Start** closes the port too.
- Ports use the button names printed on the console (A on the right, B at the
  bottom). With an Xbox-style controller A and B are therefore the other way round.

Ports live in `roms/ports` on the console's own storage (SD1). With **Ports on SD2**
on, PortMaster and the ports use the `ports` folder of the SD2 card instead: nuubOS
moves the installed ports there for you (a port already on the other card stays
where it is), and while the card is out the ports wait for it. Turn it off to move
them back.

After you install or remove ports in PortMaster, they appear on Home or leave it
right away.

## Safety: the sandbox

Every port, and PortMaster itself, runs in a **sandbox**: it sees only the ports
folder, not your games, saves, settings or other users. It cannot change the system.

A port that plays your own music or videos can be allowed to see them, one port at a
time: **Game Details → Music & Videos Access** (off by default). It can then read
your music and videos, not change them.

## Known limits

- Ports made for X11 only do not start yet.
- PortMaster shows "Device: unknown": that is expected.

See also: [Known Issues](Known-Issues) · [Playing Games](Playing-Games).
