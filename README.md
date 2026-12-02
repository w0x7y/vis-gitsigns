# vis-gitsigns

git signs for [vis](https://github.com/martanne/vis): marks lines added, changed or removed since the git index, updated as you type

![the sign display: bars before the line numbers for new, changed and removed lines, and the cursor line's blame](screenshots/sign.png)

the `sign` display on a patched vis: two new lines (green), a changed line (blue), a removed line (the red `▁` on the line above it), and the cursor line's blame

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
~ six display styles, switchable at runtime with `:set gitsigns <display>`: `number` (colored line number), `bar` (tinted gap before the text), `background` (tinted block behind the number) `sign` (a colored cell and a `shade` cell before the number, like gitsigns.nvim on a shaded sign column; removed lines get an underline) `inline` (a bar right before the number, which sits on the `shade`; removed lines get a red underline up to the number, between it and the next) and `inside` (the number on the `shade` and a bar in the gap after it, so the number column keeps its width; removed lines get a red underline on both sides of the number)\
~ `sign` widens the number column by two cells and `inline` by one, through vis' `numberwidth`, which the plugin then owns. the others keep vis' own width\
~ the index is read on open and save, so a `git add` from a shell shows up after the next save\
~ with `blame = true`, the cursor line's last commit after its end (`author, 5 days ago - summary`), like gitsigns.nvim's `current_line_blame`. git blames the buffer as it is, in the background, in normal mode. needs the patched vis below

![the same edits in the sign, number, bar and background displays](screenshots/displays.png)

the same edits in each display, `bar` and `background` at the default `opacity` of 0.35

![the inline display: a bar before each changed line's shaded number, and a red underline before the number above a removed line](screenshots/inline.png)

`inline`: the red underline stops at the digits, since a terminal underlines text in its own color

![the inside display: each changed line's number on the shade with a bar after it, the column as wide as without git](screenshots/inside.png)

`inside`: the same marks inside vis' own number column, so a file in git lines up with one that isn't

### config

```lua
local gitsigns = require("plugins/vis-gitsigns")
gitsigns.display = "background" -- "number", "bar", "background", "sign", "inline" or "inside"
gitsigns.opacity = 0.1          -- 0 to 1, how much of the color a tint keeps (default 0.35)
gitsigns.base = "#23272e"       -- background #rrggbb tints fade into
gitsigns.colors = { add = "#9ad8ac", change = "#7aa4e4", removed = "#d98a9c" }
gitsigns.shade = "#2b3038"      -- the sign, inline and inside displays' shade, one shade above the editor
gitsigns.blame = true           -- the cursor line's blame (default false)
gitsigns.blame_style = "fore:#6b768c,italics"
gitsigns.blame_after = nil      -- function(win, line): cells other text takes after that line's end
```

without `#rrggbb` colors and `base`, tints stay solid named colors

### patched vis

stock vis can only restyle cells, so `sign`, `inline` and `inside` paint the bar as a whole colored cell and the blame stays off. [`patches/text_pos.patch`](patches/text_pos.patch) adds `win:text_pos(id, x, y, text)` to vis, the text version of `win:style_pos`: it draws text over the window, keeping each cell's background unless the style sets one. with it the plugin draws gitsigns.nvim's own `┃` and `▁` (`▎` for `inline` and `inside`), and the blame. it applies to vis `bfef30a` (the arch `0.9.r538` package). on arch, [vis-plugins-w0x7y's `pkgbuild/`](https://github.com/w0x7y/vis-plugins-w0x7y/tree/main/pkgbuild) builds it as a package that replaces `vis`; elsewhere:

```sh
git clone https://github.com/martanne/vis && cd vis
git checkout bfef30a
git apply ~/.config/vis/plugins/vis-gitsigns/patches/text_pos.patch
./configure --prefix=/usr && make
install -Dm755 vis ~/.local/bin/vis # ahead of /usr/bin in PATH
```

the plugin checks for `win.text_pos`, so the same `init.lua` runs on stock and patched vis

_license: [mit](./LICENSE)_
