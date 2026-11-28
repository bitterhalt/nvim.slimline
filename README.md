# Slimline

A small Neovim statusline with a tab-styled buffer list. Pure Lua with no
runtime dependencies, for Neovim 0.10 or newer.

## Features

- Global statusline with the buffer list drawn as tabs
- File icons, git branch, diagnostics, cursor position and file progress
- Pin buffers, optionally restored with sessions
- Mouse support: click to switch, click the close button, middle-click to close
- Closing a buffer keeps your window layout
- Macro recording indicator and an optional search count
- `:checkhealth slimline` and `:help slimline`

## Screenshots

Buffers in the statusline **(default)**

> <img width="854" height="27" alt="2026-11-02-00-26-29_screenshot" src="https://github.com/user-attachments/assets/c998b3e3-8c78-42d1-abb3-91207b3e12e9" />

Buffers in the tabline

> <img width="829" height="309" alt="image" src="https://github.com/user-attachments/assets/d117a0e6-88d3-43dc-accb-5250e37b63c8" />

<details>
<summary>Requirements</summary>

- Neovim 0.10 or newer.
- Git for branch information (optional).
- A Nerd Font for the git and pin glyphs, and for the optional file icons.

`nvim-tree/nvim-web-devicons` supplies the colored file icons. Without it, files
get the plain placeholder glyph.

</details>

## Installation

### lazy.nvim

```lua
{
  "bitterhalt/nvim.slimline",
  main = "slimline",
  lazy = false,
  opts = {},
  dependencies = {
    "nvim-tree/nvim-web-devicons", -- optional
  },
},
```

### Other plugin managers

Add this repository to Neovim's runtime path with your plugin manager, then call:

```lua
require("slimline").setup()
```

## Configuration

The full spec, defaults included, plus the keybindings from `:help slimline`.
Copy it and delete the keys you don't want.

```lua
{
  "bitterhalt/nvim.slimline",
  main = "slimline",
  lazy = false,
  dependencies = {
    "nvim-tree/nvim-web-devicons", -- optional
  },
  keys = {
    {
      "<leader>bt",
      function() require("slimline").toggle_buffers() end,
      desc = "Toggle Slimline buffers",
    },
    {
      "<leader>bv",
      function() require("slimline").toggle_position() end,
      desc = "Toggle Slimline buffer position",
    },
    {
      "<leader>bp",
      function() require("slimline").toggle_pin() end,
      desc = "Toggle buffer pin",
    },
    {
      "<leader>bn",
      function() require("slimline").next_pin() end,
      desc = "Next pinned buffer",
    },
    { "<S-l>", function() require("slimline").next_buffer() end, desc = "Next buffer" },
    { "<S-h>", function() require("slimline").prev_buffer() end, desc = "Previous buffer" },
    { "<leader>bd", function() require("slimline").close_buffer() end, desc = "Close buffer" },
  },
  opts = {
    icons = true,
    encoding = { enabled = true },
    search = { enabled = false }, -- show current/total while 'hlsearch' is active
    recording = { icon = "REC" },
    mode = {
      enabled = true,
      labels = {}, -- Neovim mode codes, e.g. { n = "NORMAL", i = "INSERT" }
      hide_showmode = true, -- set 'noshowmode' so the mode is not shown twice
    },
    buffers = {
      enabled = true,
      position = "bottom", -- "top" moves the buffer list to the tabline
      max_name_length = 15, -- follows min_width when omitted
      min_width = 15, -- fixed buffer slot width (columns)
      close_icon = "×", -- empty string hides the close button
      modified_icon = "*",
      placeholder_icon = "󰈔", -- shown when devicons has no icon for the file
      saved_icon = "󰄬", -- check mark on the focused, unmodified buffer
      keep_layout = true, -- switch windows to another buffer first when closing, so splits survive
      persist_pins = false, -- store pins in g:SlimlinePins for sessions (needs "globals" in sessionoptions)
      exclude_filetypes = {}, -- e.g. { "qf", "help" }
      exclude_buftypes = {}, -- e.g. { "terminal" }
    },
    diagnostics = {
      enabled = true,
      error = " ",
      warn = " ",
      colors = {}, -- e.g. { error = "#ff5555", warn = "#f1c40f" }
    },
    git = { enabled = true, icon = "", max_length = 24 },
    cursor = { enabled = true, separator = " | ", progress = true, virtual_column = false },
    highlights = {
      -- SlimlineActive = { bold = false },
      -- SlimlineGit = { fg = "#aabbcc" },
    },
  },
},
```

<details>
<summary>Setup and configuration behavior</summary>

Setup enables the global statusline (`laststatus=3`) and installs Slimline's
`statusline`. The tabline is hidden (`showtabline=0`) unless you set
`buffers.position = "top"`, which moves the buffer list up there and leaves
mode, git, diagnostics and cursor info at the bottom. Another statusline or
bufferline plugin can overwrite any of this later.

Each `setup()` call starts from the defaults rather than from your previous
configuration. Bad options never abort startup. You get a `vim.notify`
describing the problem and the defaults are used. Rendering has the same safety
net. If it throws, Slimline draws a plain statusline and reports the error once.

While the mode indicator is on, `showmode` is switched off so the mode is not
printed twice. `mode.hide_showmode = false` keeps your value, and turning off
the indicator or the option restores it. `mode.labels` maps the mode codes from
`:help mode()`, not the labels you see on screen.

Set `enabled = false` on a component to hide it. Recording has no flag of its
own since it only appears while a macro runs. `cursor.separator` is shared by
every right-hand section, and a hidden section never leaves a stray separator
behind.

`require("slimline").toggle_buffers()` hides the list, pins included, and keeps
the rest of the statusline. `toggle_position()` swaps the bottom and top
placements. Both last until the next `setup()` or a restart.

```lua
vim.keymap.set("n", "<leader>bt", function()
  require("slimline").toggle_buffers()
end, { desc = "Toggle Slimline buffers" })
```

Run `:checkhealth slimline` when something looks wrong.

</details>

<details>
<summary>Buffer layout, icons and closing</summary>

The list holds listed buffers, not Neovim tab pages. Labels truncate to fit
their slot. Duplicate file names grow a distinguishing path, and unnamed
buffers borrow their buffer number.

`buffers.min_width` is a fixed slot width in display columns. The name is a bit
of a lie. Slots do not stretch to fill leftover space, and a narrow window can
push a slot below the configured width. `max_name_length` follows `min_width`
unless you set it yourself. Icons, padding and markers eat into the slot too,
so the visible name often ends up shorter than the limit.

Hidden-buffer counts sit on either side of the viewport, and the current listed
buffer stays in view when there is room. The active buffer is bold cyan, or
bold white when it is the only entry. Inactive buffers dim, and special or
unlisted buffers do not select anything.

File icons take their colors from devicons. Files without a devicon, or every
file when nvim-web-devicons is missing, show `placeholder_icon`.
`icons = false` turns off file icons only. The git and pin symbols stay.

Left-click a label to switch buffers. Close buttons appear only on unmodified,
inactive buffers. The focused buffer shows a check mark in their place, and a
modified buffer shows the modified marker, green while focused. Middle-click
closes a buffer as well. Closing never forces unsaved changes.

With `buffers.keep_layout` (the default), windows showing the buffer switch to
another buffer first, so splits survive. `keep_layout = false` falls back to
Neovim's plain deletion, which closes those windows.

An empty `close_icon`, `modified_icon`, `placeholder_icon` or `saved_icon`
hides that marker. `exclude_filetypes` and `exclude_buftypes` only filter the
list. They never close a buffer, and diagnostics keep working.

The list is cached and rebuilt when buffers change, not on every redraw.

</details>

<details>
<summary>Git, diagnostics, encoding and recording</summary>

Git shows the branch of the current file, or `@` and a short hash when HEAD is
detached. Unnamed buffers fall back to the working directory. Outside a
repository, and in special buffers, the section stays hidden. The lookup is
asynchronous and cached, so the statusline never waits on git. It refreshes on
buffer entry and rename, directory changes, focus gain, leaving terminal mode,
after shell commands, and on the `FugitiveChanged` user event.

Diagnostics count errors and warnings for the current buffer and hide at zero.
Hints and info are left out. Slimline renders what Neovim's diagnostic API
already has. It does not set up an LSP or a linter.

Encoding shows the buffer's `fileencoding`, or `encoding` when that is empty.
While a macro records into register `q`, `REC @q` sits beside the mode.
`recording.icon` changes the label. Playback shows nothing.

</details>

<details>
<summary>Colors and highlight groups</summary>

Most highlights use `g:terminal_color_0` through `g:terminal_color_8` in true-color
mode, falling back to `Normal` colors when undefined. Without true color they
use terminal palette indexes. Transparent `Normal` backgrounds are preserved.

Diagnostics use ANSI red and yellow by default. Override them with
`diagnostics.colors` (`error` and `warn`). Pins follow the error color, and file
icons use devicons colors. Colors and configured overrides are reapplied after
colorscheme changes.

The `highlights` table accepts Neovim highlight attributes (see `:help nvim_set_hl()`).
Overrides merge with each group's defaults. A `link` replaces the group's
attributes.

| Group                  | Purpose                                                      |
| ---------------------- | ------------------------------------------------------------ |
| `SlimlineBase`         | Inactive buffers, filler and separators                      |
| `SlimlineText`         | Encoding and cursor information                              |
| `SlimlineActive`       | Active buffer with multiple entries                          |
| `SlimlineSingle`       | Active buffer when there is only one entry                   |
| `SlimlineModified`     | Focused buffer's modified marker                             |
| `SlimlineSaved`        | Focused buffer's saved check mark                            |
| `SlimlineClose`        | Close-button highlight (currently hidden on focused buffers) |
| `SlimlineError`        | Error diagnostics and linked pin color                       |
| `SlimlineWarning`      | Warning diagnostics                                          |
| `SlimlineGit`          | Git branch or commit                                         |
| `SlimlineRecording`    | Macro recording indicator                                    |
| `SlimlinePin`          | Pin symbol, linked to `SlimlineError` by default             |
| `SlimlineModeNormal`   | Normal mode                                                  |
| `SlimlineModeInsert`   | Insert mode                                                  |
| `SlimlineModeVisual`   | Visual and select modes                                      |
| `SlimlineModeReplace`  | Replace mode                                                 |
| `SlimlineModeCommand`  | Command mode                                                 |
| `SlimlineModeTerminal` | Terminal mode                                                |

`diagnostics.colors` is the quickest way to change error, warning and pin
colors. Overriding `SlimlineError` also moves the pin, because the pin links to
it. `SlimlinePin` can be overridden on its own through `highlights`. Setup and
colorscheme refreshes restore the link. File-icon highlight groups are built
internally.

</details>

<details>
<summary>Lua API</summary>

All functions live in `require("slimline")`. No keybindings are installed.

| Function                        | Purpose                                                |
| ------------------------------- | ------------------------------------------------------ |
| `setup(opts)`                   | Enable Slimline                                        |
| `toggle_buffers()`              | Show or hide the buffer list                           |
| `toggle_position()`             | Move the buffer list between bottom and top            |
| `toggle_pin()`                  | Pin or unpin the current buffer                        |
| `next_pin()`/`prev_pin()`       | Cycle through pinned buffers, wrapping                 |
| `next_buffer()`/`prev_buffer()` | Cycle through the list, wrapping, honoring exclusions  |
| `close_buffer(buf?)`            | Close a buffer without forcing, honoring `keep_layout` |
| `refresh()`                     | Rebuild the list and refresh Git                       |

</details>

<details>
<summary>Search count and cursor details</summary>

- `search.enabled = true` shows `current/total` while `hlsearch` is active.
  Very large counts collapse to `>999`.
- `cursor.virtual_column = true` shows the screen column instead of the byte
  column, so a tab counts as its display width.

</details>

<details>
<summary>Pinning</summary>

Pinned buffers get their own area on the left and a red pin glyph in the error
color. Unpinned buffers scroll separately. If the pins overflow, that area
shows its own counts.

Pins are buffer-local and last for the session. With `buffers.persist_pins`,
pinned paths go into `g:SlimlinePins` whenever a pin changes, and `:mksession`
saves them when `sessionoptions` contains `globals`. Unnamed buffers cannot be
persisted. Pins restore on `SessionLoadPost`.

Filtering still applies, and cycling wraps through every eligible pinned
buffer, including ones hidden by overflow. New pins sort with the rest in
buffer-number order. A pin does not protect a buffer from deletion. No
keybindings are installed.

Example lazy.nvim bindings:

```lua
keys = {
  { "<leader>bp", function() require("slimline").toggle_pin() end, desc = "Toggle buffer pin" },
  { "<leader>bn", function() require("slimline").next_pin() end, desc = "Next pinned buffer" },
},
```

</details>

<details>
<summary>Development</summary>

Tests need no framework and run on Neovim 0.10 or newer:

```sh
nvim --headless -l tests/slimline.lua
```

Code style is enforced with [StyLua](https://github.com/JohnnyMorganz/StyLua)
(`stylua lua tests`). CI runs both on Neovim 0.10, stable and nightly.

Layout: `config` (options, validation), `colors` (highlight groups), `buffers`
(list cache, pins, navigation, closing), `render` (statusline and tabline),
`git` (async branch lookup), `health`, and `init` (public API and autocmds).

</details>

<details>
<summary>License</summary>

[MIT](LICENSE), copyright 2026 bitterhalt.

</details>
