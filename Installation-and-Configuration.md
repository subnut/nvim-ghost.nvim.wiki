Here are the installation instructions (and configuration examples) for package managers other than the ones shown in the README.md  

Contributions are welcome!

## [lazy.nvim](https://github.com/folke/lazy.nvim)
#### `lua/plugins/nvim-ghost.lua`
```lua
{
  "subnut/nvim-ghost.nvim",
  name = "nvim_ghost",
  config = function()
    vim.api.nvim_create_autocmd('User', {
      group = "nvim_ghost_user_autocommands",
      pattern = "*reddit.com",
      command = 'setfiletype markdown'
    })
  end
  keys = {
    { "<leader>ug", ":GhostTextStart<cr>", desc = "GhostTextStart", silent = true },
  },
}
```
#### `lua/config/options.lua`
```lua
g.nvim_ghost_autostart = 0 -- with this set to 0 an error will happen with the autocommand being setup.
```