# Themes

> **New in 1.1 nightly 4.** On nuubOS 1.0 the look is chosen with [Moods](Moods)
> (colours only). Your Moods keep working as themes.

A theme changes the whole look of nuubOS, not only its colours: fonts, backgrounds,
sounds, the top and bottom bars, the login screen, menus, the Quick Menu,
notifications, the volume indicator and the keyboard, and where things are on Home,
the game list, Game Details and Start Game. A theme can also bring its own bezels and
shaders for games.

A theme is data, never code: it cannot break your console or slow it down. If a
theme has a problem, the console keeps the default nuubOS theme, and safe mode
always uses it.

| | |
|---|---|
| ![Kapow!](images/theme_kapow.jpg) | ![Jingle](images/theme_jingle.jpg) |
| *Kapow!: a comic book page* | *Jingle: a snowy winter night* |
| ![Cartridge](images/theme_cartridge.jpg) | ![Gazette](images/theme_gazette.jpg) |
| *Cartridge: every game is a cartridge* | *Gazette: a magazine page* |
| ![Lounge](images/theme_lounge.jpg) | ![Terminal](images/theme_terminal.jpg) |
| *Lounge: a living-room console* | *Terminal: a glowing retro terminal* |

## Choosing a theme

**Settings → General → Theme** opens the theme gallery: a picture of each theme in
its own look, with its name and author. Move with left and right (or L1/R1), press
**A** to use one: it applies at once. **B** closes the gallery.

Every user has their own theme. The login screen wears the theme of the last user
who played.

## Making your own

There are two ways, and they edit the same theme, so you can switch between them
whenever you like:

- **[Theme Studio](Theme-Studio)**: a visual editor in the
  [Web Control Panel](Web-Control-Panel). Click anything on the screen to change it,
  drag pieces around, design your own game cards. Nothing to install, every change
  shows on the console a moment later. *First beta: tell me what feels rough.*
- **[Themes in Code](Themes-in-Code)**: write the `theme.json` file by hand, for
  people who like a text editor. The Studio has a **Code** tab with the same file.

One theme works on every screen: 640x480, 720x480, 720x720 and a TV over HDMI. You
never draw four versions.

## Installing a theme someone shared

A theme is one `.nuubtheme` file (a zip) or a folder with a `theme.json`.

1. Copy the folder (unzipped) into `themes/` on internal storage, for example with
   the [Web Control Panel](Web-Control-Panel) Files page or File Sharing. The folder
   name must be the theme's `id`.
2. Open **Settings → General → Theme**: the console checks and prepares the theme the
   first time it lists it (a few seconds with big pictures). A theme with errors is
   not listed.

Coming later: a **theme store** to browse and download the community's themes right
from the console.

## Sharing your theme

In the Theme Editor, open your theme and press **Export**: you get a `.nuubtheme`
file with everything inside (theme file, pictures, fonts, sounds). Post it on the
[Discord community](https://discord.gg/VHfUANfVvX) with a screenshot (Menu + L2 on
the console). I can't wait to see what you make!

Before sharing, please check:
- the fonts, pictures and sounds are yours or under a licence that lets you share
  them (for example SIL Open Font License fonts), and say which in `license`;
- no logos or artwork of brands, consoles or games you don't own.

## Good to know

- Built-in themes stay as shipped: editing one makes your own copy.
- A theme built on another one (`extends`) takes that theme's updates.
- The console warns about low contrast, very small text or pieces off the edge of the
  screen, but lets you keep them: your taste, your theme. What would break the console
  (no way to reach your games, broken files) is refused, and the last good version
  stays on screen.
