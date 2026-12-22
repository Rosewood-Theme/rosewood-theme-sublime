<h2 align="center">
  <img src="images/rosewood-theme-icon.png" width="80" /><br/><br/>
  Rosewood Theme
</h2>

<p align="center">
  <a href="https://rosewoodtheme.com/"><img src="images/chips/website.png" width="103" height="32" /></a>&nbsp;&nbsp;<a href="#variants"><img src="images/chips/variants.png" width="110" height="32" /></a>&nbsp;&nbsp;<a href="#install"><img src="images/chips/install.png" width="103" height="32" /></a>
</p>

<p align="center"><em>A color scheme and matching UI theme built on one semantic role structure for syntax highlighting, with touches of woodsmoke, fireside amber, and spruce shadow.</em></p>

A family of 6 original color palettes — three dark (Rosewood, Spruce, Mahogany), three light (Aspen, Birch, Maple) — all mapped onto one shared semantic color role structure, so every variant is built the same way and reasons about contrast and emphasis the same way.

This theme uses **sparse strong color to highlight what is actually meaningful**:
- function definitions, function calls, class names, and constants are highlighted;
- variables, attributes, and parameters are neutral (the equivalent of plain text);
- code keywords, code "punctuation," and comments recede visually.

Visit our [website](https://rosewoodtheme.com/) to read more about the rationale behind this palette, the full semantic color role structure, and a guide for porting it to another editor.

## Package Contents

This package installs 6 variants (Rosewood, Spruce, Mahogany, Aspen, Birch,
Maple). Each variant is **two separate files**, selected independently via
Sublime Text's settings:

- a **`.sublime-color-scheme`** — editor text only (syntax highlighting),
  selected via **Select Color Scheme...**;
- a **`.sublime-theme`** — window chrome only (title bar, tabs, status bar,
  sidebar), selected via **Select Theme...**.

(On macOS: **Sublime Text → Settings → Select Color Scheme.../Select
Theme...**. On Linux/Windows: **Preferences → Select Color Scheme.../Select
Theme...**.)

Each variant's color scheme and theme share a name (e.g. both named
"Rosewood Spruce") and the same underlying palette, but Sublime Text treats
them as unrelated settings — nothing stops you from pairing a color scheme
from one variant with a theme from another.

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
Package Control: Install Package** → search for "Rosewood Theme".

Or install manually:

```sh
# macOS
ln -s "$(pwd)/themes" "$HOME/Library/Application Support/Sublime Text/Packages/Rosewood Theme"
```

(On Linux this is `~/.config/sublime-text/Packages/`; on Windows,
`%APPDATA%\Sublime Text\Packages\`.)

Then in Sublime Text — on macOS: **Sublime Text → Settings → Select Color
Scheme...**; on Linux/Windows: **Preferences → Select Color Scheme...** —
and pick a variant (e.g. "Rosewood", "Rosewood Spruce", "Rosewood Aspen")
for the editor text. Do the same via **Select Theme...** and pick the
matching one (e.g. "Rosewood") for the window chrome — title bar, tabs,
status bar, and sidebar.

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
