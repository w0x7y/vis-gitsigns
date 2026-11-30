# vis-gitsigns

git signs for [vis](https://github.com/martanne/vis): marks lines added, changed or removed since the git index, updated as you type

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
~ four display styles, switchable at runtime with `:set gitsigns <display>`: `number` (colored line number), `bar` (tinted gap before the text), `background` (tinted block behind the number) and `sign` (a colored cell and a `shade` cell before the number, like gitsigns.nvim on a shaded sign column; removed lines get an underline)\
~ `sign` widens the number column by two cells through vis' `numberwidth`, which the plugin then owns\
~ the index is read on open and save, so a `git add` from a shell shows up after the next save

### config

```lua
local gitsigns = require("plugins/vis-gitsigns")
gitsigns.display = "background" -- "number", "bar", "background" or "sign"
gitsigns.opacity = 0.1          -- 0 to 1, how much of the color a tint keeps (default 0.35)
gitsigns.base = "#23272e"       -- background #rrggbb tints fade into
gitsigns.colors = { add = "#9ad8ac", change = "#7aa4e4", removed = "#d98a9c" }
gitsigns.shade = "#2b3038"      -- the sign display's cell after the bar, one shade above the editor
```

without `#rrggbb` colors and `base`, tints stay solid named colors

### a thin bar

stock vis can only restyle cells, so `sign` paints the bar as a whole colored cell. [`patches/text_pos.patch`](patches/text_pos.patch) adds `win:text_pos(id, x, y, text)` to vis, the text version of `win:style_pos`, and with it the plugin draws gitsigns.nvim's own `┃` and `▁`. it applies to vis `bfef30a` (the arch `0.9.r538` package):

```sh
git clone https://github.com/martanne/vis && cd vis
git checkout bfef30a
git apply ~/.config/vis/plugins/vis-gitsigns/patches/text_pos.patch
./configure --prefix=/usr && make
install -Dm755 vis ~/.local/bin/vis # ahead of /usr/bin in PATH
```

the plugin checks for `win.text_pos`, so the same `init.lua` runs on stock and patched vis

_license: [mit](./LICENSE)_
