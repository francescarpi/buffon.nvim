<div align="center">
  <img alt="buffon.nvim logo" height="180" src="./imgs/logo.png" />

  <h1>Buffon</h1>

  <p><strong>An always-visible, keyboard-driven buffer list for Neovim.</strong></p>

  <img alt="CI" src="https://img.shields.io/github/actions/workflow/status/francescarpi/buffon.nvim/default.yml?branch=main&style=for-the-badge" />
  <img alt="Neovim" src="https://img.shields.io/badge/Neovim-0.10.4%2B-57A143?style=for-the-badge&logo=neovim" />
  <img alt="Lua" src="https://img.shields.io/badge/Made%20with%20Lua-blueviolet.svg?style=for-the-badge&logo=lua" />
</div>

<br />

Buffon keeps a small floating window with all your open buffers, sorted the way *you* want and split into pages.
Every buffer gets a one-key shortcut, so jumping between files is just `;q`, `;w`, `;e`…

![Buffon demo](./imgs/demo.gif)

## ✨ Features

- **Always visible**: the buffer list stays on screen in a corner, no need to open and close it.
- **Zero curation**: every open buffer shows up automatically.
- **Direct access**: `<leader>` + a letter jumps to any buffer.
- **Your order**: move buffers up/down, to the top or bottom.
- **Pages**: group buffers into up to 4 pages and move buffers between them.
- **Smart closing**: close one buffer, all of them, the ones above/below, or the others. Reopen the last closed one.
- **Persistence**: buffer order and cursor position are restored per working directory.
- **Modified indicator**, unloaded-buffer dimming, transparent background and colorscheme integration.
- **Built-in help window** with every shortcut.
- **Extensible** through a small Lua API.

## 📦 Installation

Requires **Neovim 0.10.4+**, [plenary.nvim](https://github.com/nvim-lua/plenary.nvim) and [nvim-web-devicons](https://github.com/nvim-tree/nvim-web-devicons).

<details open>
<summary><a href="https://github.com/folke/lazy.nvim">lazy.nvim</a></summary>

```lua
{
  "francescarpi/buffon.nvim",
  branch = "main",
  ---@type BuffonConfig
  opts = {},
  dependencies = {
    "nvim-tree/nvim-web-devicons",
    "nvim-lua/plenary.nvim",
  },
}
```

</details>

<details>
<summary><code>vim.pack</code> (Neovim 0.12+)</summary>

```lua
vim.pack.add({
  "https://github.com/nvim-lua/plenary.nvim",
  "https://github.com/nvim-tree/nvim-web-devicons",
  { src = "https://github.com/francescarpi/buffon.nvim", version = "main" },
})

require("buffon").setup({})
```

</details>

## 🚀 Quick start

1. Open a few files. They appear in the Buffon window, top right.
2. Each buffer has a shortcut on its left. Press `;` followed by that letter (`;q`, `;w`, `;e`…) to jump to it.
3. Use `Shift+J` / `Shift+K` to go to the next / previous buffer, and `;;` to toggle with the last one used.
4. Reorder with `Shift+H` / `Shift+L`, close with `;d`, and bring it back with `;t`.
5. Lost? Press `;h` to show the help window.

![Buffon with the help window](./imgs/withhelp.png)

## ⌨️ Default keybindings

`;` is Buffon's leader key (`leader_key`), shown below as `<buffonleader>`.
Buffer shortcuts are built from `mapping_chars` (`qweryuiop` by default): the first buffer is `;q`, the second `;w`, and so on.

| Action | Key | Config name |
| --- | --- | --- |
| Next buffer | `<S-j>` | `goto_next_buffer` |
| Previous buffer | `<S-k>` | `goto_previous_buffer` |
| Last used buffer | `;;` | `switch_previous_used_buffer` |
| Move buffer up | `<S-l>` | `move_buffer_up` |
| Move buffer down | `<S-h>` | `move_buffer_down` |
| Move buffer to top | `<S-t>` | `move_buffer_top` |
| Move buffer to bottom | `<S-b>` | `move_buffer_bottom` |
| Close buffer | `;d` | `close_buffer` |
| Close buffers above | `;v` | `close_buffers_above` |
| Close buffers below | `;b` | `close_buffers_below` |
| Close all buffers | `;cc` | `close_all_buffers` |
| Close other buffers | `;cd` | `close_others` |
| Reopen last closed buffer | `;t` | `reopen_recent_closed_buffer` |
| Previous / next page | `;z` / `;x` | `previous_page` / `next_page` |
| Move buffer to previous / next page | `;a` / `;s` | `move_to_previous_page` / `move_to_next_page` |
| Toggle Buffon window | `;n` | `toggle_buffon_window` |
| Toggle window position (top/bottom right) | `;nn` | `toggle_buffon_window_position` |
| Show help | `;h` | `show_help` |

Page shortcuts are only registered when `num_pages` is greater than 1.

> [!TIP]
> `<S-k>` may clash with LSP hover if you map it there. Remap one of them, e.g. `vim.keymap.set("n", "<C-l>", vim.lsp.buf.hover)`.

### Disabling keybindings

If you don't need some actions, set their keybinding to `"false"` or `""`:

```lua
opts = {
  keybindings = {
    close_buffer = "false",
    close_others = "",
  },
}
```

Every action can be disabled except the window toggles, the help window and the page shortcuts.

## ⚙️ Configuration

Pass only the options you want to change in `opts` (or `setup()`); everything else keeps its default.

<details>
<summary>Default configuration</summary>

```lua
{
  -- Wrap around when navigating past the first/last buffer
  cyclic_navigation = true,
  -- Where new buffers are added: "start", "end" or "after" (after the active buffer)
  new_buffer_position = "end",
  -- Number of pages (1 to 4)
  num_pages = 2,
  open = {
    -- Show the window on startup
    by_default = true,
    offset = {
      x = 0,
      y = 0,
    },
    -- Filetypes where the window is not shown
    ignore_ft = {
      "gitcommit",
      "gitrebase",
    },
    -- "top_right" or "bottom_right"
    default_position = "top_right",
  },
  -- Buffers ignored by Buffon (list of regex patterns)
  ignore_buff_names = {
    "diffpanel_",
  },
  -- Group loaded buffers before unloaded ones
  sort_buffers_by_loaded_status = false,
  theme = {
    unloaded_buffer = "#404040",
    shortcut = "#CC7832",
    active = "#51afef",
    unsaved_indicator = "#f70067",
    transparent = false,
  },
  leader_key = ";",
  mapping_chars = "qweryuiop",
  keybindings = {
    goto_next_buffer = "<s-j>",
    goto_previous_buffer = "<s-k>",
    move_buffer_up = "<s-l>",
    move_buffer_down = "<s-h>",
    move_buffer_top = "<s-t>",
    move_buffer_bottom = "<s-b>",
    toggle_buffon_window = "<buffonleader>n",
    toggle_buffon_window_position = "<buffonleader>nn",
    switch_previous_used_buffer = "<buffonleader><buffonleader>",
    close_buffer = "<buffonleader>d",
    close_buffers_above = "<buffonleader>v",
    close_buffers_below = "<buffonleader>b",
    close_all_buffers = "<buffonleader>cc",
    close_others = "<buffonleader>cd",
    reopen_recent_closed_buffer = "<buffonleader>t",
    show_help = "<buffonleader>h",
    previous_page = "<buffonleader>z",
    next_page = "<buffonleader>x",
    move_to_previous_page = "<buffonleader>a",
    move_to_next_page = "<buffonleader>s",
  },
}
```

</details>

## 🎨 Theming

<img alt="buffon.nvim highlight groups" height="100" src="./imgs/hlgroups.png" />

Buffon uses four highlight groups:

| Element | Highlight group | `theme` option |
| --- | --- | --- |
| Unloaded buffers | `BuffonUnloadedBuffer` | `unloaded_buffer` |
| Shortcut letters | `BuffonShortcut` | `shortcut` |
| Active buffer | `BuffonLineActive` | `active` |
| Modified indicator | `BuffonUnsavedIndicator` | `unsaved_indicator` |

You can set the colors in the `theme` option, or with Neovim's API:

```lua
vim.api.nvim_set_hl(0, "BuffonUnloadedBuffer", { fg = "#404040" })
```

> [!NOTE]
> Highlight groups already defined (by you or your colorscheme) take precedence over the `theme` option. Buffon only fills in the groups that have no foreground color.

[catppuccin](https://github.com/catppuccin/nvim) ships with Buffon integration out of the box.

### Transparent background

Set `theme.transparent = true` to render the Buffon and help windows without a background.
Buffon then defines a `BuffonWindow` group with `bg = "NONE"` and applies it to the window's `Normal`, `FloatBorder`, `FloatTitle`, `FloatFooter` and `EndOfBuffer` groups. Foreground colors come from your colorscheme.

## 🔌 Extensions

Community extensions are listed in [extensions.md](./extensions.md).

You can write your own with `require("buffon").add()`. It receives a callback that gets the [main controller](./lua/buffon/maincontroller.lua) once Buffon is set up:

```lua
require("buffon").add(function(maincontroller)
  vim.notify(vim.inspect(maincontroller.config))
end)
```

<details>
<summary>Packaging an extension as a plugin</summary>

```lua
local M = {}
local config = {}

---@type BuffonPluginFunc
local function initialize_plugin(maincontroller)
  if config.remap["x"] then
    maincontroller.config.mapping_chars["x"] = "z"
  else
    maincontroller.config.mapping_chars = ""
  end
end

function M.setup(opts)
  config = opts
  require("buffon").add(initialize_plugin)
end

return M
```

Users install it like any other plugin:

```lua
{
  "plugin-author/plugin-repo",
  opts = {},
}
```

Built one? Add it to [extensions.md](./extensions.md)!

</details>

## 💡 Why Buffon?

Buffon is inspired by [harpoon](https://github.com/ThePrimeagen/harpoon) and [tide](https://github.com/jackMort/tide.nvim). Both are great, but neither fit my workflow:

- **Harpoon** has persistence, sortable lists and a good API, but you have to pick which buffers to track, and open a window every time you want to see or change them.
- **Tide** has a nice always-visible list with direct shortcuts, but you also pick buffers by hand, they can't be sorted, and nothing is persisted.

Buffon takes the best of both: every buffer, always visible, sortable and persisted.

And the name? *Buffer* + *navigation* = *buffon*, the medieval jester who entertained the king. 🃏

## 🤝 Contributing

Contributions are welcome! Read [CONTRIBUTING.md](./CONTRIBUTING.md) before opening a pull request (against `develop`).

If Buffon fits your workflow, a ⭐ is greatly appreciated.
