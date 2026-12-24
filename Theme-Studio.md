# Theme Studio

> **New in 1.1 nightly 4, first beta.** Some things will be rough: tell me on the
> [Discord community](https://discord.gg/VHfUANfVvX) or in
> [GitHub Issues](https://github.com/baf93/nuubOS/issues).

The Theme Studio is a visual theme editor in the
[Web Control Panel](Web-Control-Panel). You build the theme on your computer, tablet
or phone, and the console shows every change a moment later. You don't need to know
any code. If you prefer a text editor, see [Themes in Code](Themes-in-Code): both edit
the same theme.

## 1. Open the Theme Editor

1. Turn on **Settings → Connectivity → SERVICES → Web Administration** on the console
   and open the address it shows in a browser: see [Web Control Panel](Web-Control-Panel).
2. Go to **Manage → Theme Editor**.

You see every installed theme with its picture. Each one has:

- **Edit**: change one of your own themes. On a nuubOS theme it says **Edit a
  Copy**: built-in themes stay as shipped, you get your own copy.
- **Duplicate**: a copy to try something new without touching the original.
- **Use**: put it on the console now.
- **Delete**: only your own themes.

Or start with **New From Scratch**: an empty screen with only the list of your games,
you add the rest. Starting from a theme you like is usually quicker.

## 2. Find your way around

![The Theme Studio](images/theme_studio.png)

- **Scenes**, across the top: **Home**, **Game List**, **Game Details**, **Start
  Game**, **Settings**, **Quick Menu**, **Notifications**, **Volume Indicator**,
  **Keyboard**, **User Picker**, **App Page** and **Overall Style**. Each one is a
  screen of the console, with its own canvas.
- **Screen shapes**: 4:3, 1:1, 3:2 and 16:9. One theme fits every console and a TV,
  and the small pictures under the canvas show the other shapes at a glance.
- **Left**: the **Ready-Made** pieces (Home's lists, clock, battery, Wi-Fi, user,
  controllers, volume, button hints, cover, game title and more), **Your Own** pieces
  (shapes, lines, stars, arrows, text, pictures) and the **Layers**.
- **Middle**: the canvas, the screen as the console draws it.
- **Right**: the settings of whatever you selected.
- **Undo / Redo** (also Ctrl+Z and Ctrl+Y), **Sync with Console** and **Try on the
  Console**.

A short guide opens the first time. The **?** button brings it back.

## 3. Choose the overall style

Open **Overall Style** first, it changes everything at once:

- **Colors**: the theme's colour set (a *Mood*): accent, background, panels, text,
  selection.
- **Fonts**: one for the text, one for titles. Pick from the font catalogue (retro,
  fun, tech, elegant, hand-written, display, plain), or upload your own `.ttf` or
  `.otf` file.
- **Corners, background, sounds**: a colour, a gradient or your own picture for the
  background; your own sounds for moving, selecting, going back and the rest.

## 4. Change any part of a screen

Click anything on the canvas. Every part of the same kind is outlined, and the right
side shows what you can change: variants, colours, corners, sizes, fonts, capitals,
icons. **Reset to the Base Theme** undoes one part.

- **Move and resize**: drag a piece, or the handles around it. Arrow keys nudge it,
  Shift + arrows move it more.
- **Add**: drag a piece from the left onto the screen, or click it.
- **Hide or delete**: the eye in **Layers** hides a piece, the bin deletes it (or the
  Delete key). Some parts must stay, for example the list of your systems on Home: the
  Studio tells you why.
- **Order**: the top of **Layers** is in front. Use the arrows to move a piece forward
  or back.
- **Bars**: the clock, battery, Wi-Fi, user, controllers and the button hints are
  pieces of their own. Put them anywhere, choose whether the battery shows its icon,
  the percentage or both, give it your own icon, and pick a font for its text.

## 5. Lay out Home's lists

Every list of Home (Recently Played, Systems, Collections, Applications) is a piece.
Select one to choose:

- what it **shows**, and its **layout**: Carousel, Grid, List, Wheel, Hero or Shelf;
- **Card Width**, **Card Height**, **Spacing**, **Focus Zoom** (how much the focused
  card grows), the focus ring, the direction, wrap around and keep the focus centred.

L1/R1 on the console jump from one list to the next, and L2/R2 move a screen of cards
at a time, so even a busy Home stays quick to use.

## 6. Design your own game cards

Under **Card Design** pick a ready-made design: **Cover Only**, **Cover and Title**,
**Title Below**, **Row**, **Poster** (the title shows only on the focused card) or
**Text Only**. **nuubOS** goes back to the standard card.

Then press **Open the Card Editor**. It opens full screen:

![The card editor](images/theme_card_editor.png)


- **Left**: the designs, **new pieces** (cover, title, shape, picture) and the list of
  the card's **pieces**, to choose, show or hide and order them.
- **Middle**: the card, large. Drag a piece to move it, drag its corner to resize it.
  Below it, **As on the Console**: the focused card and the others, the way the
  console lays them out.
- **Right**: the chosen piece's settings: what a text shows (title, system, last
  played, play time...), colour, size, font, shadow, opacity, and **Shown When**
  (**Always**, **Focused**, **Not Focused**). With nothing chosen: the
  card's size.

Arrows move the chosen piece, Delete removes it, Ctrl+Z undoes, **Esc** or **Done**
closes the editor.

## 7. See it on the console

With **Sync with Console** on, every change is shown on the console a moment later.
Turn it off to work in peace and send your changes when you are ready.

**Try on the Console** switches to the console's real screen inside the browser: drive
it with the on-screen buttons (D-pad, A, B, L1/R1...) to any screen, and click
anything on the picture to restyle it there.

If something can't be used, a red message says **Not applied: fix the problems
below** and lists them. The console keeps the last version that worked. Low contrast,
very small text or a piece past the edge of the screen are only warnings: your taste,
your theme.

## 8. Save and share

There is no save button: every change is kept on the console as you go. **Export**
downloads your theme as one `.nuubtheme` file with everything inside. See
[Themes](Themes#sharing-your-theme) to share it, and post a screenshot on Discord: I
really want to see what you make!

**Code** shows the same theme as a `theme.json` file: see
[Themes in Code](Themes-in-Code).
