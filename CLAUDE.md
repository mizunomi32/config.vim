# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a LazyVim-based Neovim configuration. LazyVim is a framework built on top of lazy.nvim that provides sensible defaults with a spec-based customization system.

## Common Commands

### Plugin Management
- `:Lazy` - Open lazy.nvim UI to manage plugins
- `:Lazy update` - Update all plugins
- `:Lazy sync` - Install missing plugins and update existing ones
- `:Lazy clean` - Remove unused plugins
- `:Lazy check` - Check for plugin updates
- `:Lazy restore` - Restore plugins to versions in lazy-lock.json

### Code Formatting
- Format Lua files: Use stylua (configured in stylua.toml with 2-space indent, 120 column width)
- Format is typically bound to `<leader>cf` in LazyVim
- Mason-managed formatters are available via `:Mason`

### LSP & Tool Management
- `:Mason` - Open Mason UI to manage LSP servers, linters, and formatters
- `:LspInfo` - Show LSP server status for current buffer
- `:checkhealth` - Run health checks for Neovim and plugins

### Development & Testing
- After modifying configuration files, restart Neovim or use `:source $MYVIMRC`
- To test a new plugin configuration, add it to `lua/plugins/` and run `:Lazy sync`
- Check for Lua errors: `:messages` or `:checkhealth`

## Architecture

### Initialization Flow
1. `init.lua` (entry point) → requires `config.lazy`
2. `config/lazy.lua` bootstraps lazy.nvim (auto-clones if missing)
3. lazy.nvim processes plugin specs:
   - Loads LazyVim core (`LazyVim/LazyVim`)
   - Auto-imports all files from `lua/plugins/`
4. Configuration modules load:
   - `config/options.lua` (immediately)
   - `config/keymaps.lua` (VeryLazy event)
   - `config/autocmds.lua` (VeryLazy event)

### Plugin Specification System

**Critical concept**: All files in `lua/plugins/` are automatically loaded as plugin specs. Each file should return a Lua table (or array of tables) with plugin specifications.

**Example structure**:
```lua
return {
  -- Add a new plugin
  { "author/plugin-name" },

  -- Override LazyVim plugin config
  {
    "plugin/name",
    opts = { setting = value },
  },

  -- Extend config with function
  {
    "plugin/name",
    opts = function(_, opts)
      -- Modify opts table
      table.insert(opts.list, "new-item")
    end,
  },
}
```

**Important**: The file `lua/plugins/example.lua` is disabled by an early return (`if true then return {} end`). It's meant as documentation only.

### Configuration Extension Pattern

This config extends LazyVim defaults rather than replacing them:
- `config/options.lua` - Add editor options (extends LazyVim defaults)
- `config/keymaps.lua` - Add keybindings (extends LazyVim defaults)
- `config/autocmds.lua` - Add autocommands (extends LazyVim defaults)

To override a LazyVim autocmd, prefix it with `lazyvim_` and disable it.

### Lazy Loading Strategy

- **LazyVim plugins**: Lazy-loaded by default
- **Custom plugins**: Load at startup unless configured otherwise (see `defaults.lazy = false` in config/lazy.lua)
- **VeryLazy event**: Used for keymaps/autocmds to improve startup performance

### Tool Integration Architecture

Three main systems work together:
1. **Mason** (`williamboman/mason.nvim`): Installs LSP servers, formatters, linters
2. **nvim-lspconfig**: Configures language servers
3. **Treesitter**: Provides syntax highlighting and parsing

**Pattern for adding language support**:
```lua
-- In lua/plugins/mylang.lua
return {
  -- Install LSP via lspconfig
  {
    "neovim/nvim-lspconfig",
    opts = {
      servers = {
        mylang_ls = {
          -- LSP settings here
        },
      },
    },
  },

  -- Ensure parser is installed
  {
    "nvim-treesitter/nvim-treesitter",
    opts = function(_, opts)
      vim.list_extend(opts.ensure_installed, { "mylang" })
    end,
  },

  -- Ensure tools are installed
  {
    "williamboman/mason.nvim",
    opts = {
      ensure_installed = { "mylang-formatter" },
    },
  },
}
```

### State Files

- `lazy-lock.json` - Locks plugin versions to specific commits (version control this)
- `lazyvim.json` - Tracks LazyVim metadata and enabled extras
- `.neoconf.json` - Neoconf settings for language servers

## File Modification Guidelines

### When adding plugins
- Create new file in `lua/plugins/` (e.g., `lua/plugins/git.lua`)
- Return a table with plugin spec(s)
- Run `:Lazy sync` to install

### When modifying options/keymaps/autocmds
- Edit files in `lua/config/`
- Options load immediately; keymaps/autocmds load on VeryLazy
- Source file or restart Neovim to apply

### When adding language support
- Prefer importing LazyVim extras when available: `{ import = "lazyvim.plugins.extras.lang.typescript" }`
- Otherwise use the three-system pattern (Mason + LSPConfig + Treesitter)

### Formatting standards
- Lua files must follow stylua.toml config (2 spaces, 120 columns)
- Run `stylua .` from config root to format all Lua files

## Performance Considerations

- Disabled built-in plugins for performance (see `config/lazy.lua`): gzip, tar, zip, tohtml, tutor
- Version pinning disabled (`version = false`) because many plugins have outdated stable releases
- Plugin updates checked automatically but notifications disabled (`checker.notify = false`)
