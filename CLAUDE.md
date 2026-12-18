# Rosewood Theme (Sublime Text) — working notes for Claude

The Sublime Text port of Rosewood Theme (6 variants: Rosewood/Spruce/Mahogany
dark, plus a light counterpart for each — Maple/Birch/Aspen). This repo
holds the Sublime-specific schema template
(`themes/_pinecone-color-scheme-template.json`) and the generated
`.sublime-color-scheme` files — nothing else. Sublime's color scheme format
doesn't need a separate manifest or extension entry point the way VS Code
and JetBrains do; the `.sublime-color-scheme` files themselves are the
whole package.

**The palette and the build tooling do not live here.** `pinecone.config.js`
and the `build:sublime` script live in the head repo:
https://github.com/Rosewood-Theme/rosewood-theme — it writes its output
into this repo's `themes/` folder (expects this repo checked out as a
sibling directory). Read the head repo's README and CLAUDE.md first for
*why* a role exists and how to regenerate; don't hand-edit
`themes/*.sublime-color-scheme` here, since it'll just be overwritten.

## Verification loop

There's no browser preview for this port (unlike the VS Code port's Chrome
preview tool). After a rebuild lands new JSON here, the cheap check is the
same as the head repo's: read the resolved value straight out of
`themes/<Variant>.sublime-color-scheme` with `python3 -c "import json; ..."`
to confirm a hex landed correctly — that covers most of what matters
without opening Sublime Text itself.

To actually see it render, Sublime Text needs to be installed locally and
the scheme files symlinked or copied into its `Packages/User/` folder (or
dropped into a `Packages/Rosewood Theme/` folder), then selected via
Preferences → Color Scheme. Reserve that for when something a JSON read
can't confirm is in question (e.g. whether a scope selector you hand-wrote
is being matched at all) — not after every small color nudge.

## Format notes specific to this port

- Sublime's color scheme format has no separate "UI theme" layer the way
  VS Code (`colors` object) or JetBrains (`.theme.json`) do — the `globals`
  block here only themes editor chrome (background, caret, selection,
  gutter, brackets, etc.), not the whole application's panels/sidebar/menus.
  That's expected and matches README.md's porting guide: a color scheme
  alone is a complete, usable Sublime theme.
- Base Sublime Text has no semantic-highlighting layer (no language-server
  token overlay the way VS Code's `semanticTokenColors` or an LSP-aware
  JetBrains editor scheme does) — only TextMate scope selectors, in
  `rules`. The LSP community package layers its own separate semantic
  token coloring on top via its own settings; that's a different
  integration from this base color scheme and isn't covered here.
- `$role/NN` placeholders (e.g. `$subtle/70`) resolve to 8-digit
  `#rrggbbaa` hex, which Sublime's color scheme format accepts natively —
  no need for its `color(var(...) alpha(...))` function syntax for these.

## Packaging / publishing

Not yet published anywhere. The planned route is Package Control (the
de facto Sublime package manager) — see the head repo's `NEXT-PORTS.md`
for the specific steps (forking `package_control_channel`, adding a channel
entry, running its Channel Repository Tools tests, then a PR). No
Package-Control-specific manifest lives in this repo; Package Control
reads the GitHub repo itself as the package.
