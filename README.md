# Rosewood Theme (Sublime Text)

The Sublime Text port of [Rosewood Theme](https://rosewoodtheme.com/) — a
color scheme built on one shared 14-role structure across all 6 variants.

All 6 variants are ported: **Rosewood**, **Spruce**, **Mahogany** (dark),
**Aspen**, **Birch**, **Maple** (light).

## Variants

**Rosewood**
![Rosewood variant](screenshots/rosewood.png)

**Spruce**
![Spruce variant](screenshots/spruce.png)

**Mahogany**
![Mahogany variant](screenshots/mahogany.png)

**Aspen**
![Aspen variant](screenshots/aspen.png)

**Birch**
![Birch variant](screenshots/birch.png)

**Maple**
![Maple variant](screenshots/maple.png)

## Install

Via [Package Control](https://packagecontrol.io/): **Command Palette →
Package Control: Install Package** → search for "Rosewood Theme" (submitted,
pending review).

Or install manually:

```sh
# macOS
ln -s "$(pwd)/themes" "$HOME/Library/Application Support/Sublime Text/Packages/Rosewood Theme"
```

(On Linux this is `~/.config/sublime-text/Packages/`; on Windows,
`%APPDATA%\Sublime Text\Packages\`.)

Then in Sublime Text: **Preferences → Color Scheme...** and pick a variant
(e.g. "Rosewood", "Rosewood Spruce", "Rosewood Aspen") for the editor text,
and **Preferences → Theme...** and pick the matching one (e.g. "Rosewood")
for the window chrome — title bar, tabs, status bar, and sidebar.

## Developing

This repo holds only what Sublime Text needs — the generated
`.sublime-color-scheme` (editor text) and `.sublime-theme` (window chrome)
files.

The palette (`pinecone.config.js`) and the generator script that produces
both live in the
[head repo](https://github.com/Rosewood-Theme/rosewood-theme), which writes
its output into this repo (expects this repo checked out as a sibling
directory). See that repo's README for how to regenerate.

`themes/_pinecone-color-scheme-template.json` and
`themes/_pinecone-ui-theme-template.json` are the source templates the
generator fills in — don't hand-edit the generated
`*.sublime-color-scheme`/`*.sublime-theme` files next to them, since a
rebuild overwrites them.

The `.sublime-theme` extends Sublime's own bundled `Default.sublime-theme`
and only overrides its color variables, reusing the same layout/widgets —
on macOS, the native title bar strip itself (traffic lights + window title)
stays OS-controlled dark gray regardless of theme; only the tab bar below
it, the sidebar, and the status bar are themeable.

## License

MIT — see [LICENSE](LICENSE).
