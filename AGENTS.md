# Nord

Nord is a Valley theme: polar-night surfaces with frost-blue accents in Dark, snow surfaces with deep fjord blues in Light. The research and design notes live in the development realm at `research/nord/`; icon style guide, palette and contrast scripts in the workspace lane `Work/lanes/nord-theme/`.

## Decisions

- Palette (18 Dec): the sixteen classic Nord colours are the source. Dark: editor `#2e3440`, chrome a half step darker `#2a2f3a`, wells, menus and inline code `#3b4252`, hairlines `#3b4252`/`#4c566a`. Light ("snow"): editor `#f8f9fb`, chrome `#eceff4`, wells `#e5e9f0`, menus white. Neutrals stay blue-grey, never warmed or saturated.
- Accent: frost `#88c0d0` in Dark (with dark ink on fills); deep fjord blue `#46688f` in Light, because the classic frost tones are 1.7–3.5:1 on snow. Links and tags `#88c0d0` / `#3d618b`, underlined with a translucent line so they never rely on colour alone.
- Headings cascade through the frost family (Dark `#88c0d0`, `#8fbcbb`, lifted `#9ab8d6`; Light `#3d618b`, `#2f6f7d`, `#46688f`), H4 and below neutral. Aurora colours are kept for status, callouts and syntax, each lifted (Dark) or darkened (Light) to at least 4.5:1; raw `#4c566a` is never used for text.
- No accent edge bars: no stripe on the active tab, no side or underline bar on Icon Rail or top bar, no coloured left border on quotes or callouts. Active states use the frost tint with the accent icon or text; the active tab is the editor fill with a neutral outline.
- Tooltips: Light keeps the app's default; Dark uses a `#434c5e` chip with a frost keycap.
- Typography (18 Dec, picked by the owner: IBM Plex): IBM Plex Sans for interface, notes and headings (600 weight, −0.01em on H1/H2 and the title), IBM Plex Mono for code. Note text is set at 87.5% of the user's text size like every Valley theme; line height 1.7. A user's own font choice still applies.
- Icons (18 Dec): the theme ships its own drawing for every system icon id, registered in `config.json`; `-active` variants only for bookmarks, home, data-hub and panels-menu. Language: 24 grid, stroke 1.6, round caps and joins, containers with 1.75 radius ("ice blocks"), one main body tinted at 0.14 (0.32 active), six-fold crystal, aurora-line and snow-peak motifs only where the meaning is appearance, theme, settings or realm. `task-*` markers use stroke 2.25 with a 4.5-radius box and no tint. When the app adds a system icon id, draw it in this style (guide: `Work/lanes/nord-theme/ICON-STYLE.md`) before the next release.
- The theme icon is an original six-fold ice crystal inside a hexagon.
- Every Light and Dark text pair stays at least 4.5:1 and every control border at least 3:1; recheck both modes with `Work/lanes/nord-theme/contrast.py` after any colour change.
- Everything bundled is redistributable: theme code and artwork are MIT, fonts are SIL OFL 1.1 with the licence text in `assets/fonts/`. Public files name no other application, theme or author, and nothing is copied from another theme.
