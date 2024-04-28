### Why mini.move with hydra?

Requirements with underlying code model change or text becomes too big or
reformatting makes the graphics ugly. Now one has to move boxes or block
selections or line selections repeatedly until the layout looks nice.
Having a plugin to handle edge cases consistently sounds like a good idea.

### General

- Prefer pink hydras for simplicity.
- Catchy keymaps: venn boxmove, venn linemove
- Dependency mini.move
- [Block movements upstream issue](https://github.com/echasnovski/mini.nvim/issues/838)

#### Recommended setup

Usual error handling.

```lua
local ok_hydra, Hydra = pcall(require, 'hydra')
if not ok_hydra then
  vim.notify('hydra not installed...', vim.log.ERROR)
  return
end

local M = {}

-- your hydra configuration

return M
```

##### Venn box and line movements

Includes setup and graceful error handling, if wanted.

```lua
local selmove_hint = [[
 Arrow^^^^^^
 ^ ^ _k_ ^ ^
 _h_ ^ ^ _l_
 ^ ^ _j_ ^ ^                      _<C-c>_
]]

local ok_minimove, minimove = pcall(require, 'mini.move')
assert(ok_minimove)
if ok_minimove == true then
  local opts = {
    mappings = {
      left = '',
      right = '',
      down = '',
      up = '',
      line_left = '',
      line_right = '',
      line_down = '',
      line_up = '',
    },
  }
  minimove.setup(opts)
  -- setup here prevents needless global vars for opts required by `move_selection()/moveline()`
  M.minimove_box_hydra = Hydra {
    name = 'Move Box Selection',
    hint = selmove_hint,
    config = {
      color = 'pink',
      invoke_on_body = true,
    },
    mode = 'v',
    body = '<leader>vb',
    heads = {
      {
        'h',
        function() minimove.move_selection('left', opts) end,
      },
      {
        'j',
        function() minimove.move_selection('down', opts) end,
      },
      {
        'k',
        function() minimove.move_selection('up', opts) end,
      },
      {
        'l',
        function() minimove.move_selection('right', opts) end,
      },
      { '<C-c>', nil, { exit = true } },
    },
  }
  M.minimove_line_hydra = Hydra {
    name = 'Move Line Selection',
    hint = selmove_hint,
    config = {
      color = 'pink',
      invoke_on_body = true,
    },
    mode = 'n',
    body = '<leader>vl',
    heads = {
      {
        'h',
        function() minimove.move_line('left', opts) end,
      },
      {
        'j',
        function() minimove.move_line('down', opts) end,
      },
      {
        'k',
        function() minimove.move_line('up', opts) end,
      },
      {
        'l',
        function() minimove.move_line('right', opts) end,
      },
      { '<C-c>', nil, { exit = true } },
    },
  }
end
```