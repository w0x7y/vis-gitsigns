# vis-gitsigns

git signs for [vis](https://github.com/martanne/vis): marks lines added, changed or removed since the git index, updated as you type

![the number display: colored line numbers for new, changed and removed lines, and the cursor line's blame](screenshots/number.png)

the `number` display on a patched vis: a changed line (blue), two new lines (green), the line above a removed line (red), and the cursor line's blame

### install

needs vis `0.9` or later and `git`

```sh
git clone https://github.com/w0x7y/vis-gitsigns ~/.config/vis/plugins/vis-gitsigns
```

then in `visrc.lua`:

```lua
require("plugins/vis-gitsigns")
```

### how it works

~ diffs the buffer in lua (myers' diff) against the file's version in the git index (`git show :./<file>`)\
~ added lines are green, changed lines blue, and the line above removed lines red\
~ three display styles, switchable at runtime with `:set gitsigns <display>`: `number` (colored line number), `bar` (tinted gap before the text) and `background` (tinted block behind the number). all of them stay inside vis' own number column\
~ the index is read on open and save, so a `git add` from a shell shows up after the next save\
~ with `blame = true`, the cursor line's last commit after its end (`author, 5 days ago - summary`), like gitsigns.nvim's `current_line_blame`. git blames the buffer as it is, in the background, in normal mode. needs the patched vis below

![the same edits in the number, bar and background displays](screenshots/displays.png)

the same edits in each display, `bar` and `background` at the default `opacity` of 0.35

### config

```lua
local gitsigns = require("plugins/vis-gitsigns")
gitsigns.display = "background" -- "number", "bar" or "background"
gitsigns.opacity = 0.1          -- 0 to 1, how much of the color a tint keeps (default 0.35)
gitsigns.base = "#23272e"       -- background #rrggbb tints fade into
gitsigns.colors = { add = "#9ad8ac", change = "#7aa4e4", removed = "#d98a9c" }
gitsigns.blame = true           -- the cursor line's blame (default false)
gitsigns.blame_style = "fore:#6b768c,italics"
gitsigns.blame_after = nil      -- function(win, line): cells other text takes after that line's end
```

without `#rrggbb` colors and `base`, tints stay solid named colors

### patched vis

the signs work on any vis. the blame needs to draw text, which stock vis can't, so it stays off there. [`patches/text_pos.patch`](patches/text_pos.patch) adds `win:text_pos(id, x, y, text)` to vis, the text version of `win:style_pos`: it draws text over the window, keeping each cell's background unless the style sets one. with it the plugin draws the blame. it applies to vis `bfef30a` (the arch `0.9.r538` package). on arch, [vis-plugins-w0x7y's `pkgbuild/`](https://github.com/w0x7y/vis-plugins-w0x7y/tree/main/pkgbuild) builds it as a package that replaces `vis`; elsewhere:

```sh
git clone https://github.com/martanne/vis && cd vis
git checkout bfef30a
git apply ~/.config/vis/plugins/vis-gitsigns/patches/text_pos.patch
./configure --prefix=/usr && make
install -Dm755 vis ~/.local/bin/vis # ahead of /usr/bin in PATH
```

the plugin checks for `win.text_pos`, so the same `init.lua` runs on stock and patched vis

_license: [mit](./LICENSE)_
