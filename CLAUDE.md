# Rosewood Theme (Sublime Text) — working notes for Claude

The Sublime Text port of Rosewood Theme (6 variants: Rosewood/Spruce/Mahogany
dark, plus a light counterpart for each — Maple/Birch/Aspen). This repo
holds the Sublime-specific schema templates
(`themes/_pinecone-color-scheme-template.json` for editor text,
`themes/_pinecone-ui-theme-template.json` for window chrome) and their
generated `.sublime-color-scheme`/`.sublime-theme` files — nothing else.
Sublime doesn't need a separate manifest or extension entry point the way
VS Code and JetBrains do; these files themselves are the whole package.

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
the scheme/theme files symlinked or copied into its `Packages/User/` folder
(or dropped into a `Packages/Rosewood Theme/` folder), then selected via
Preferences → Color Scheme / Preferences → Theme. Reserve that for when
something a JSON read can't confirm is in question (e.g. whether a scope
selector you hand-wrote is being matched at all, or how a chrome variable
actually renders) — not after every small color nudge.

Sublime Text is a native app, not a browser tab, so there's no devtools
screenshot tool for it — use macOS's own `screencapture`. Target the exact
window, not a screen region: get its process name and window position from
`System Events` (note the process name is `sublime_text`, not "Sublime
Text"), confirm it's actually frontmost right before capturing
(`set frontmost of process "sublime_text" to true`, then re-read
`first process whose frontmost is true` to confirm), and only then run
`screencapture -R<x>,<y>,<w>,<h>`. A screen-region capture taken without
that confirmation can silently grab whatever window the OS actually has on
top at that pixel region instead — on a desktop with other apps/projects
open, that can be a different, unrelated window.

## Format notes specific to this port

- `.sublime-theme` (window chrome: title bar, tabs, status bar, sidebar) is
  a separate layer from `.sublime-color-scheme` (editor text only), the
  same split as VS Code's `colors` object vs. JetBrains' `.theme.json`.
  Ours extends Sublime's own bundled `Default.sublime-theme` and only
  overrides its color variables (see `Default.sublime-theme` inside the
  installed app's `Theme - Default.sublime-package` for the full variable
  list) rather than redefining every class from scratch — the same
  "translation, not a redesign" instinct README.md's porting guide asks
  for, just applied to chrome instead of code.
- Background roles for chrome follow the same mapping the VS Code port
  already uses: `$base` for the title bar/tab bar/status bar/sidebar
  (matches `titleBar.activeBackground`/`statusBar.background`/
  `sideBar.background` there), `$surface` only for actual popover-style
  surfaces (dropdowns, tooltips, the command palette/quick panel). Check
  the VS Code template's own role for a UI element before guessing which
  of the two a new override belongs to.
- On macOS, the native title bar strip (traffic lights + window title)
  stays OS-controlled dark gray no matter what `"style"` is set to on the
  `title_bar` class — only Windows/Linux support a fully custom-drawn title
  bar (`custom_title_bar`). Not a bug to chase; the tab bar immediately
  below it is the themeable "header" surface.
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
