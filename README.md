# Rosewood Theme (Sublime Text)

The Sublime Text port of [Rosewood Theme](https://rosewoodtheme.com/) — a
color scheme built on one shared 14-role structure across all 6 variants.

All 6 variants are ported: **Rosewood**, **Spruce**, **Mahogany** (dark),
**Aspen**, **Birch**, **Maple** (light).

## Install

Not yet published to Package Control. For now, install manually:

```sh
# macOS
ln -s "$(pwd)/themes" "$HOME/Library/Application Support/Sublime Text/Packages/Rosewood Theme"
```

(On Linux this is `~/.config/sublime-text/Packages/`; on Windows,
`%APPDATA%\Sublime Text\Packages\`.)

Then in Sublime Text: **Preferences → Color Scheme...** and pick a variant
(e.g. "Rosewood", "Rosewood Spruce", "Rosewood Aspen").

## Developing

This repo holds only what Sublime Text needs — the generated
`.sublime-color-scheme` files. There's no separate "UI theme" layer the way
the VS Code and JetBrains ports have; a color scheme alone is a complete,
usable Sublime theme.

The palette (`pinecone.config.js`) and the generator script that produces
`themes/*.sublime-color-scheme` both live in the
[head repo](https://github.com/Rosewood-Theme/rosewood-theme), which writes
its output into this repo (expects this repo checked out as a sibling
directory). See that repo's README for how to regenerate.

`themes/_pinecone-color-scheme-template.json` is the source template the
generator fills in — don't hand-edit the generated
`*.sublime-color-scheme` files next to it, since a rebuild overwrites them.

## License

MIT — see [LICENSE](LICENSE).
