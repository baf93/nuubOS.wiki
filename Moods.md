# Moods (themes)

> **From 1.1 nightly 4, Moods grew into [Themes](Themes)**: fonts, backgrounds,
> sounds, layouts and more, and a visual editor, the [Theme Studio](Theme-Studio).
> Your Moods keep working there. This page describes nuubOS 1.0.

A Mood changes the colours of nuubOS: Home, Settings, the Quick Menu, the web control
panel, the bezels around games and, with Aurora lighting, the RGB rings. Each user
picks their own in **Settings → General → Mood**. Moving through the list previews
each Mood live; Back keeps the current one.

nuubOS comes with several Moods. The default **nuubOS** Mood is always available
and is used in safe mode or if a Mood is broken.

| | |
|---|---|
| ![nuubOS (default)](images/home_recent.png) | ![Ember](images/theme_ember.png) |
| *nuubOS (default)* | *Ember* |

## Installing a Mood

A Mood is a folder with one text file, `theme.conf`, and an optional preview image.
It contains no code.

1. Copy the folder into `themes/` on internal storage, for example with the
   [Web Control Panel](Web-Control-Panel) Files page, File Sharing or SFTP. The
   folder name must be the Mood's `ID`.
2. Open **Settings → General → Mood**: it appears in the list. A Mood with errors is
   not listed.

## Making a Mood

```
FORMAT=1
ID=neon
NAME=Neon
AUTHOR=Your Name
VERSION=1.0
MIN_NUUBUI=0.5
DESCRIPTION=Pink accents
LICENSE=CC-BY-4.0
PREVIEW=preview.png

accent=#ff2fa0
text=#f5f6f8
```

Colours are `#RRGGBB`. Tokens you leave out keep the default value. The full list of
tokens is in the
[theme format reference](https://github.com/baf93/nuubOS/blob/main/docs/themes.md).
Keep good contrast: the focus must stay visible on the handheld screen and on a TV.
