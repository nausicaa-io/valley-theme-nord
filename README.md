<p align="center">
  <img src="gallery/icon.svg" width="80" height="80" alt="">
</p>

<h1 align="center">Nord</h1>

<p align="center">
  Keep long work sessions calm with polar-night and snow surfaces, frost-blue headings, muted aurora accents, crisp line icons and IBM Plex type in Light and Dark.
</p>

<p align="center">
  <a href="https://github.com/nausicaa-io"><img src="https://img.shields.io/badge/Valley-theme-4163e4" alt="Valley theme"></a>
  <a href="manifest.json"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fnausicaa-io%2Fvalley-theme-nord%2Fmain%2Fmanifest.json&query=%24.version&label=version&color=4163e4" alt="Version"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/nausicaa-io/valley-theme-nord?color=4163e4" alt="License"></a>
</p>

<p align="center">
  <a href="https://github.com/nausicaa-io"><img src="https://github.com/nausicaa-io.png?size=56" width="28" height="28" alt="" align="center"></a>&nbsp;
  A theme for <a href="https://github.com/valley-app">Valley</a> by <a href="https://github.com/nausicaa-io">nausicaa</a>
</p>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/note.png">
  <img src="gallery/light/note.png" alt="A field-station log in reading view, with a snow-depth table, a checklist and a tip, beside the file tree.">
</picture>

## Structure at a glance

Headings step through three frost blues from H1 to H3, and H4 and below stay neutral. Links are underlined with a translucent line and tags sit in frost-tinted pills, so neither relies on colour alone. Quotes and callouts are soft tinted blocks without coloured edge bars, and tables get a blue-grey header row.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/editing.png">
  <img src="gallery/light/editing.png" alt="The same station log in editing mode, showing the Markdown source and a short code block.">
</picture>

In editing mode you write in IBM Plex Sans, with code in IBM Plex Mono. Code blocks colour keywords and functions in frost blues and strings and numbers in muted green and purple, and the caret, list markers and checkboxes take the frost accent.

## Plugins in polar night and snow

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/calendar.png">
  <img src="gallery/light/calendar.png" alt="A week calendar with station rounds, ski tours and aurora watches laid out as time blocks.">
</picture>

Plugin pages, sidebars and controls take the theme's surfaces, type, frost accent and rounded corners, so a plugin such as Calendar sits in the same frame as your notes.

## Snow by day, polar night after dark

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/modes.png">
  <img src="gallery/light/modes.png" alt="The same note in Dark and Light, split diagonally: Dark on the left, Light on the right.">
</picture>

Dark sets your notes on polar-night blue-grey with a pale frost accent. Light is a snow surface with a deeper fjord blue, drawn for daylight rather than inverted from Dark. Nord follows the app's Light/Dark appearance, which you switch in the status bar, and its own icons show throughout the app, the Settings navigation included.

## What the theme includes

- **Icons.** Every system icon redrawn: 335 icons in `assets/icons/`, with fine, rounded lines and a softly tinted body.
- **Details.** Corners of 5, 7 and 10 px; tags as rounded pills; links underlined with a translucent line; quotes and callouts as tinted blocks without edge bars; no stripe on the active tab, which keeps the page colour with a neutral outline; callouts marked in frost or muted aurora colours; a soft yellow highlight; in Dark, a slate tooltip with a frost keycap.

## Palette

| Colour | Light | Dark | Used for |
| --- | --- | --- | --- |
| Page | `#f8f9fb` | `#2e3440` | Note background, active tab |
| Chrome | `#eceff4` | `#2a2f3a` | Sidebars, tab bar, status bar |
| Wells | `#e5e9f0` | `#3b4252` | Inline code, table headers |
| Code blocks | `#eef1f5` | `#292e39` | Code block background |
| Menus | `#ffffff` | `#3b4252` | Menus and dialogs |
| Title text | `#2e3440` | `#eceff4` | Note title, bold, H4 and H5 |
| Body text | `#3b4252` | `#d8dee9` | Note and interface text |
| Muted text | `#4c566a` | `#b6bfcf` | Secondary labels, quotes, done tasks |
| Accent | `#46688f` | `#88c0d0` | Caret, list markers, checkboxes, focus ring, switches |
| Links and tags | `#3d618b` | `#88c0d0` | Links, internal links, tags |
| Headings H1 / H2 / H3 | `#3d618b` / `#2f6f7d` / `#46688f` | `#88c0d0` / `#8fbcbb` / `#9ab8d6` | Heading cascade |
| Control borders | `#717c93` | `#8e99ad` | Inputs, open checkboxes, switches when off |
| Hairlines | `#dfe4ec` / `#ccd3de` | `#3b4252` / `#4c566a` | Light and medium borders |
| Red | `#a8414c` | `#eb9aa1` | Danger and bug callouts, errors |
| Orange | `#955033` | `#e6a48e` | Question callouts |
| Yellow | `#80600f` | `#ebcb8b` | Warning callouts |
| Green | `#426c38` | `#a3be8c` | Success callouts, code strings |
| Purple | `#85567f` | `#c8a2c1` | Example callouts, code numbers |

## Fonts

- **IBM Plex Sans** (interface, notes and headings; regular, italic, medium, semibold, bold, bold italic) — SIL Open Font License 1.1, text in `assets/fonts/ibm-plex-ofl.txt`.
- **IBM Plex Mono** (code; regular and bold) — SIL Open Font License 1.1, text in `assets/fonts/ibm-plex-ofl.txt`.

A font you choose in Valley's settings still takes precedence.

## Contrast

| Pair | Light | Dark |
| --- | --- | --- |
| Body text on background | 9.55:1 | 9.24:1 |
| Muted text on background | 7.00:1 | 6.74:1 |
| Links on background | 6.07:1 | 6.24:1 |
| UI borders and controls | 3.98:1 | 4.34:1 |

Body text meets 4.5:1 in both modes. Ratios are computed with the WCAG formula from the colours in `theme.css`.

---

## About this repository

This repository holds the Nord theme for Valley: its colours, fonts, icons and previews.

- `manifest.json`: the theme identity (id `nord`), version, description and author.
- `config.json`: the bundled fonts and the icon set, mapping 331 system icon ids to `assets/icons/`, with active variants for bookmarks, home, data hub and the panels menu.
- `theme.css`: the appearance. Shared tokens are scoped to `[data-design-theme='nord']`, followed by one colour block for `[data-theme='dark']` and one for `[data-theme='light']`.
- `icon.svg`: the theme icon, a six-fold ice crystal inside a hexagon.
- `assets/fonts/`: IBM Plex Sans and IBM Plex Mono as WOFF2, with the licence text.
- `assets/icons/`: one SVG per system icon, drawn for this theme.
- `SHOWCASE.md` and `gallery/`: the Community page text and its previews in Dark and Light; `gallery/icon.svg` is the tile at the top of this page.
- `tests/showcase/shots.json`: the four preview shots and their alt texts.
- `community.json`: the licence shown in the Community listing.

## Installation

Download this repository (or its release ZIP), copy the folder into `.valley/design/themes/local/` of your realm, open **Settings → Themes** and choose **Apply theme**. Once it is listed in the Valley Community, it can also be installed from **Settings → Themes → Community**.

Themes are free.

## License

MIT — see [LICENSE](LICENSE). Fonts: SIL Open Font License 1.1, texts in `assets/fonts/`.
