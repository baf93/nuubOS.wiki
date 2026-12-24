# Themes in Code

> **New in 1.1 nightly 4.** The theme format is still a preview until the first
> 1.1 release candidate, so small things may change. After that it is frozen: a theme
> made then keeps working in every later version.

A theme is a folder with one text file, `theme.json`, and the files it uses: pictures,
fonts, sounds. No code runs: the console reads the file, checks it and draws its own
parts the way the file says. The [Theme Studio](Theme-Studio) writes this same file
(its **Code** tab shows it), so you can start in the Studio and finish by hand, or the
other way round.

## 1. The smallest theme

```
my-theme/
  theme.json
```

```json
{
  "format": 2,
  "id": "my-theme",
  "name": "My Theme",
  "author": "Your Name",
  "version": "1.0",
  "license": "CC-BY-4.0",
  "min_nuubos": "1.1",
  "extends": "nuubos",
  "description": "Pink accents on a dark night.",
  "moods": {
    "night": { "name": "Night", "colors": { "accent": "#ff2fa0", "background": "#120a14" } }
  }
}
```

- `id`: lower-case letters, numbers and `-`, at most 32 characters. The folder has the
  same name.
- `extends`: the theme you build on. You only write what is different, everything else
  comes from it. `nuubos` is the default look; any installed theme works, for example
  `kapow` or `gazette`.
- `version`: raise it when you share a new version: the console refuses to replace a
  theme with an older one.

## 2. Try it on the console

Pick one:

- **Theme Studio**: make a **New From Scratch** theme (or a copy) in the Theme Editor,
  open **Code** and paste your file. Every change is checked and shown on the console a
  moment later, and the problems are listed under the buttons.
- **Copy the folder** into `themes/` on internal storage (Files page of the web panel,
  File Sharing or SFTP), then open **Settings → General → Theme**. The console checks
  the theme the first time it lists it. A theme with errors is not listed.
- **SSH**: `nuubos-themectl install /userdata/themes/my-theme` prints every problem
  with its reason.

Errors stop the theme (the console keeps the last version that worked). Warnings, such
as low contrast, very small text or a piece past the edge of the screen, are only
advice.

## 3. Sizes and positions

- A number is a length in **u**: one u is a 480th of the screen height, so `20` is 20
  pixels on a 640x480 screen and grows with bigger screens. A string `"50%"` is a
  share of the parent (the screen, or the card for the pieces of a card).
- `pos` is `[x, y]` from the parent's top-left corner, `size` is `[w, h]`.
- `anchor` (`top-left`, `top`, `top-right`, `left`, `center`, `right`,
  `bottom-left`, `bottom`, `bottom-right`) measures `pos` from another point of the
  parent; `pivot` is the point of the piece placed there; `rot` turns it (degrees).
- One theme fits every screen: 4:3 (640x480), 3:2 (720x480), 1:1 (720x720) and 16:9
  (TV). Where one shape needs something else, `overrides` changes single pieces:

```json
"overrides": { "1:1": { "title": { "pos": ["5%", 300] } } }
```

## 4. Colours, fonts, shapes, motion, sounds

```json
"moods": {
  "night": { "name": "Night", "colors": { "accent": "#ff2fa0", "text": "#f5f6f8" } },
  "day":   { "name": "Day",   "colors": { "accent": "#c2185b", "background": "#fafafa" } }
},
"fonts":  { "ui": "fonts/MyFont-Regular.ttf", "title": "fonts/MyFont-Bold.ttf" },
"shape":  { "corners": { "tiny": 2, "small": 4, "medium": 8, "large": 12, "huge": 20 }, "border": 1 },
"motion": { "speed": 1.2, "page": "fade", "easing": "ease-out" },
"sounds": { "navigation": "sfx/move.wav", "select": "sfx/ok.wav", "back": "sfx/back.wav" }
```

- **Moods** are colour sets; the first one is the theme's default. Colours are
  `#RRGGBB` or `#RRGGBBAA`. The tokens: `accent`, `accent-light`, `accent-muted`,
  `accent-text`, `focus-fill`, `text`, `text-secondary`, `text-dim`, `text-faint`,
  `text-disabled`, `background`, `surface`, `border`, `border-soft`, `warning`,
  `success`, `danger`, `notice`, `dimmed`, `avatar-fill`. Anywhere a colour is
  asked, you can write a token name instead (`"accent"`), so it follows the Mood.
- **Fonts**: TTF or OTF files in the theme. `ui` is the text, `title` the big titles.
  If a font is wider than the standard one, text is scaled down a little so labels
  still fit.
- **Corners** in pixels (0 = square), **border** width of panels.
- **Motion**: `speed` 0.5 to 2, `page` = `slide`, `fade` or `none`, `easing`.
- **Sounds** (WAV): `navigation`, `select`, `back`, `error`, `launch`,
  `quick-settings`, `screenshot`.

## 5. Components: the look of each part

```json
"components": {
  "background": { "variant": "image", "image": "img/background.jpg", "focus": [50, 40], "dim": 0.2 },
  "focus":      { "variant": "border", "color": "accent", "width": 3 },
  "game_card":  { "variant": "cover", "radius": "medium" },
  "list_row":   { "variant": "pill", "fill": "surface" },
  "top_bar":    { "variant": "minimal", "left": ["user"], "center": ["clock"], "right": ["wifi", "battery"] },
  "toggle":     { "variant": "square" }
}
```

| Component | Variants | What it is |
|---|---|---|
| `background` | solid, gradient, image, per_system | behind everything; an image is cropped around `focus` and darkened by `dim` |
| `focus` | ring, border | the highlight of the chosen item, everywhere |
| `game_card` | cover | the cards with the game art (corners, outline, shadow, texture, caption, sticker, a frame picture and the window for the art) |
| `system_logo` | glyph, text, image | how a system is shown |
| `list_row` | card, flat, pill | rows of Settings and menus |
| `chevron` | arrow, triangle, plus, none | the arrow of rows that open something |
| `section_title`, `page_title`, `settings_menu` | default | titles and the Settings menu |
| `button`, `popup` | default, card | buttons and pop-ups |
| `toggle` | switch, square, checkbox, radio | on/off switches |
| `slider` | line, thin | sliders |
| `top_bar`, `bottom_bar` | default, minimal | the bars; `left`, `center`, `right` list what each zone shows |
| `quick_menu` | panel, sheet | the Quick Menu |
| `toast` | pill, card | notifications |
| `osd` | card, pill, bar | the volume and brightness indicator |
| `user_picker` | carousel, list, grid | the login screen |
| `keyboard` | default | the on-screen keyboard |
| `app_page` | gradient, solid, none | the header of an app's page |

Top bar items: `user`, `clock`, `controllers`, `audio`, `wifi`, `battery`. Bottom bar
hints: `confirm`, `details`, `back`, `find`, `settings`, `menu`. Leave a zone empty
and nothing shows there. The easiest way to see every option of a component is to
click it in the Theme Studio and look at the **Code** tab afterwards.

## 6. Screens: where things go

Home, the game list (`game_list`), Game Details (`game_details`) and Start Game
(`start_game`) can be laid out freely: a list of `elements`, drawn in order (later =
in front).

```json
"screens": {
  "home": {
    "elements": [
      { "id": "panel", "kind": "rect", "pos": ["3%", 44], "size": ["46%", 240], "fill": "surface", "radius": 12 },
      { "id": "recent", "kind": "list", "bind": "recent", "layout": "hero", "pos": ["4%", 50], "size": ["44%", 228],
        "nav": { "right": "apps", "down": "systems" } },
      { "id": "name", "kind": "text", "bind": "game.name", "pos": ["52%", 60], "size": ["44%", 60],
        "font_size": 22, "weight": 900, "color": "text", "wrap": true },
      { "id": "apps", "kind": "list", "bind": "apps", "layout": "carousel", "pos": ["52%", 200], "size": ["45%", 80],
        "item": [124, 70], "gap": 8, "nav": { "left": "recent", "down": "systems" } },
      { "id": "systems", "kind": "list", "bind": "systems", "layout": "carousel", "pos": ["3%", 296], "size": ["94%", 72],
        "item": [120, 58], "nav": { "up": "recent" } }
    ]
  }
}
```

Every element has an `id`, a `kind`, `pos` and `size`. The kinds:

- **Lists**: `list` with `bind` = `systems`, `games`, `recent`, `collections`, `apps`
  (or `rows`, nuubOS's own Home rows) and `layout` = `carousel`, `grid`, `list`,
  `wheel`, `shelf`, `hero`. Options: `item` (card size), `gap`, `wrap`, `center`,
  `focus_scale`, `direction`, `columns`. `nav` says which list the D-pad reaches on
  each side; without it, the console finds the nearest one.
- **Text**: `text` with your own `text` or a `bind`: `game.name`, `game.system`,
  `game.year`, `game.players`, `game.genre`, `game.playtime`, `game.last_played`,
  `system.name`, `system.count`, `section.title`, `clock`, `battery`, `wifi`,
  `user.name`. Style: `font_size`, `weight`, `color`, `align`, `uppercase`, `wrap`,
  `font` (`ui`, `title` or a font file of the theme).
- **Pictures and shapes**: `image` (with `image` and `fit`), `rect` (with `fill`,
  `radius`, `border`, `border_w`, `shadow`, `opacity`), `cover`, `logo`.
- **Bar pieces**: `clock`, `battery` (`show` = icon, label or both), `wifi`, `user`,
  `controllers`, `audio`, `hint` (one button hint), each with its own `font` and an
  optional own `icon` picture.
- **Game Details and Start Game parts**: `actions`, `chips`, `description`,
  `caption`, `backdrop`, `save_preview`.

`visible_when` shows an element only sometimes: `focused`, `unfocused`, `selected`,
`has_art`, `no_art`, `battery_low`. `hidden: true` keeps it in the file without
drawing it.

Home must keep a way to your systems and to your applications: the console refuses a
Home without them.

### Your own game cards

A list can draw its cards from your own pieces with a `template`. Positions inside a
card are best in `%`, so any card size keeps the design:

```json
{ "id": "recent", "kind": "list", "bind": "recent", "layout": "carousel", "item": [120, 160],
  "pos": ["3%", 50], "size": ["94%", 200],
  "template": [
    { "id": "art", "kind": "cover", "pos": [0, 0], "size": ["100%", "100%"], "radius": 4 },
    { "id": "band", "kind": "rect", "fill": "accent", "pos": [0, "80%"], "size": ["100%", "20%"], "visible_when": "focused" },
    { "id": "title", "kind": "text", "bind": "item.title", "color": "accent-text", "font_size": 13, "weight": 700,
      "align": "center", "pos": ["4%", "80%"], "size": ["92%", "20%"], "visible_when": "focused" }
  ] }
```

Inside a card, texts bind to `item.title`, `item.detail`, `item.system`,
`item.last_played`, `item.playtime` or `item.tag`.

## 7. Bezels and shaders for games

```json
"games": {
  "default": {
    "bezel": {
      "matte": { "texture": "img/bezel-dots.png" },
      "frame": { "image": "img/bezel-frame.png", "slice": [14, 14, 14, 14] },
      "decor": [ { "at": "left", "image": "img/burst.png", "min_gap": 50 }, { "at": "right", "logo": true, "min_gap": 60 } ]
    },
    "shader": { "id": "crt" }
  },
  "systems": { "gb": { "shader": { "id": "grid" } } }
}
```

The bezel fills the space around the game and never covers it: a `matte` (colour or
tiled texture), a `frame` around the picture (its corners stay sharp, the edges
stretch), and decorations on the sides that appear only when there is room
(`min_gap`). Shaders: `sharp`, `smooth`, `pixel`, `grid`, `crt`. A player's own
choices in Game Settings always win over the theme.

## 8. Files and limits

- Pictures: PNG or JPG. Big backgrounds are fine: the console scales them once for
  each screen shape when it installs the theme.
- Fonts: TTF or OTF, at most 8 MB each. Sounds: WAV. Music: MP3.
- Keep paths inside the theme folder, for example `img/`, `fonts/`, `sfx/`.
- Unknown keys are ignored with a warning, so a theme made for a newer nuubOS still
  loads on an older one, without the new parts.

## 9. Share it

Zip the folder and rename it `name.nuubtheme`, or use **Export** in the Theme Editor.
See [Themes](Themes#sharing-your-theme). The built-in themes are good examples to
learn from: open one in the Theme Editor and look at its **Code** tab.
