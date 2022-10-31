# Customize default settings

Here is the default configuration that you can copy-paste and modify in your init.lua :

```lua
require('nvls').setup({
  lilypond = {
    mappings = {
      player = "<F3>",
      compile = "<F5>",
      open_pdf = "<F6>",
      switch_buffers = "<A-Space>",
      insert_version = "<F4>",
      hyphenation = "<F12>",
      hyphenation_change_lang = "<F11>",
      insert_hyphen = "<leader>ih",
      add_hyphen = "<leader>ah",
      del_next_hyphen = "<leader>dfh",
      del_prev_hyphen = "<leader>dFh",
      del_selected_hyphen = "<leader>dh"
    },
    options = {
      pitches_language = "default",
      output = "pdf",
      main_file = "main.ly",
      main_folder = "%:p:h",
      hyphenation_language = "en_DEFAULT",
    },
  },
  latex = {
    mappings = {
      compile = "<F5>",
      open_pdf = "<F6>",
      lilypond_syntax = "<F3>"
    },
    options = {
      clean_logs = false
    },
  },
  player = {
    mappings = {
      quit = "q",
      play_pause = "p",
      loop = "<A-l>",
      backward = "h",
      small_backward = "<S-h>",
      forward = "l",
      small_forward = "<S-l>",
      decrease_speed = "j",
      increase_speed = "k",
      halve_speed = "<S-j>",
      double_speed = "<S-k>"
    },
    options = {
      row = "2%",
      col = "99%",
      width = "37",
      height = "1",
      border_style = "single",
      winhighlight = "Normal:Normal,FloatBorder:Normal"
    },
  },
})
```

It is possible to modify only part of the parameters, as follows :

```lua
require('nvls').setup({
  latex = {
    mappings = {
      compile = "<leader>c"
    },
    options = {
      clean_logs = true
    }
  }
```

# Per-folder configuration

This plugin also has a feature for per-folder configuration (see the Multiple files projects section in the wiki) : Create a `.lilyrc` file in the project folder containing `require('nvls').setup() function. It will be automatically loaded when editing files in the relevant directory.

# Highlightings

## Recommended sync settings

Add this lines to your `init.lua` :

```lua
vim.api.nvim_create_autocmd('BufEnter', { 
  command = "syntax sync fromstart",
  pattern = { '*.ly', '*.ily', '*.tex' }
})
```

## Highlight groups

| Group     | Elements                                                     |
| ---       | ---                                                          |
| Function  | Pitches                                                      |
| Statement | Music functions like `\relative` ...                         |
| Keyword   | Markup functions, contained in `\markup { ... }`             |
| Label     | Clefs, repeat types, pitch language name, accidentals styles |
| Tag       |  Variable like `melody =`                                    |
| PreCondit | Attributes and scheme attributes                             |
| Include   |  Grobs, like `TimeSignature`                                 |
| Type      | Engravers, like `Arpeggio_engraver`, Contexts                |

You can choose your Highlights in `init.lua`, e.g :

```lua
local hi = vim.api.nvim_set_hl

hi(0, 'Keyword',        { ctermfg = "yellow", bold = true })
hi(0, 'Tag',            { ctermfg = "blue" })
hi(0, 'Label',          { ctermfg = "lightYellow" })
hi(0, 'SpecialComment', { ctermfg = "lightCyan" })
hi(0, 'SpecialChar',    { ctermfg = "lightMagenta", bold = true })
hi(0, 'PreCondit',      { ctermfg = "cyan" })
```

N.B.: in the [screenshot](https://user-images.githubusercontent.com/89019438/191845626-4ba6224c-46c3-484f-a355-5cf10a66889f.png), I don't use any colorscheme, it's just [st](https://st.suckless.org/) terminal with Xresouces patch. Here's the colors from my `.Xresources` :

```xdefaults
!! black dark/light
*color0:                 #222D31
*color8:                 #384245
!! red dark/light
*color1:                 #AB4642
*color9:                 #BF616A
!! green dark/light
*color2:                 #7E807E
*color10:                #8D8F8D
!! yellow dark/light
*color3:                 #F7CA88
*color11:                #EBCB8B
!! blue dark/light
*color4:                 #81A1C1
*color12:                #81A1C1
!! magenta dark/light
*color5:                 #BA8BAF
*color13:                #B48EAD
!! cyan dark/light
*color6:                 #88C0D0
*color14:                #8FBCBB
!! white dark/light
*color7:                 #d8d8d8
*color15:                #f8f8f8
!! black dark/light
*color0:                 #222D31
*color8:                 #384245
!! red dark/light
*color1:                 #AB4642
*color9:                 #BF616A
!! green dark/light
*color2:                 #7E807E
*color10:                #8D8F8D
!! yellow dark/light
*color3:                 #F7CA88
*color11:                #EBCB8B
!! blue dark/light
*color4:                 #81A1C1
*color12:                #81A1C1
!! magenta dark/light
*color5:                 #BA8BAF
*color13:                #B48EAD
!! cyan dark/light
*color6:                 #88C0D0
*color14:                #8FBCBB
!! white dark/light
*color7:                 #d8d8d8
*color15:                #f8f8f8
```

# Auto-completion

## Recommended settings

Install [coc.nvim](https://github.com/neoclide/coc.nvim) and `coc-dictionary` & `coc-tabnine` : works out of the box !

If you want to use another completion plugin like [hrsh7th/nvim-cmp](https://github.com/hrsh7th/nvim-cmp) with [uga-rosa/cmp-dictionary](https://github.com/uga-rosa/cmp-dictionary), nvim-lilypond-suite uses the following dictionary files :

```bash
$LILYDICTPATH/grobs
$LILYDICTPATH/keywords
$LILYDICTPATH/musicFunctions
$LILYDICTPATH/articulations
$LILYDICTPATH/grobProperties
$LILYDICTPATH/paperVariables
$LILYDICTPATH/headerVariables
$LILYDICTPATH/contextProperties
$LILYDICTPATH/clefs
$LILYDICTPATH/repeatTypes
$LILYDICTPATH/languageNames
$LILYDICTPATH/accidentalsStyles
$LILYDICTPATH/scales
$LILYDICTPATH/musicCommands
$LILYDICTPATH/markupCommands
$LILYDICTPATH/contextsCmd
$LILYDICTPATH/dynamics
$LILYDICTPATH/contexts
$LILYDICTPATH/translators
```

## My current config

It requires the following plugins :

[nvim-cmp](https://github.com/hrsh7th/nvim-cmp)
[cmp-buffer](https://github.com/hrsh7th/cmp-buffer)
[cmp-path](https://github.com/hrsh7th/cmp-path)
[cmp-vsnip](https://github.com/hrsh7th/cmp-vsnip)
[vim-vsnip](https://github.com/hrsh7th/vim-vsnip)
[cmp-dictionary](https://github.com/uga-rosa/cmp-dictionary)
[cmp-tabnine](https://github.com/tzachar/cmp-tabnine)

```lua
local cmp = require('cmp')

vim.o.completeopt="menu,menuone,noselect"

cmp.setup({
  formatting = {
    format = function(entry, item)
      item.kind = ({
        Text = "",
        })[item.kind]
      item.menu = ({
        cmp_tabnine = ' ',
        path        = ' ',
        dictionary  = ' ', 
        buffer      = ' ', 
        })[entry.source.name]
      return item
    end,
  },
  snippet = {
    expand = function(args)
      vim.fn["vsnip#anonymous"](args.body)
    end,
  },
  completion = {
    keyword_length = 2
  },
  window = {
    completion = {
      border = {'┌', '─', '┐', '│', '┘', '─', '└', '│'},
      winhighlight = 'Normal:CmpPmenu,' ..
        'FloatBorder:CmpPmenuBorder,' ..
        'CursorLine:PmenuSel,' ..
        'Search:None'
    },
    documentation = false
  },
  mapping = cmp.mapping.preset.insert({
    ['<tab>'] = cmp.mapping(
      cmp.mapping.select_next_item(), { 'i', 's' }
    ),
    ['<S-Tab>'] = cmp.mapping(
      cmp.mapping.select_prev_item(), { 'i', 's' }
    ),
    ['<C-b>'] = cmp.mapping.scroll_docs(-4),
    ['<C-f>'] = cmp.mapping.scroll_docs(4),
    ['<C-Space>'] = cmp.mapping.complete(),
    ['<C-e>'] = cmp.mapping.abort(),
    ['<CR>'] = cmp.mapping.confirm({ select = false }),
  }),
  sources = cmp.config.sources({
    { name = 'cmp_tabnine' },
    { name = 'path', keyword_length = 1 },
    { name = 'nvim_lsp' },
    { name = 'vsnip' },
    { name = 'dictionary' },
    { name = 'buffer' },
  })
})

require("cmp_dictionary").setup({
  dic = {
    ["lilypond"] = {
      "$LILYDICTPATH/grobs",
      "$LILYDICTPATH/keywords",
      "$LILYDICTPATH/musicFunctions",
      "$LILYDICTPATH/articulations",
      "$LILYDICTPATH/grobProperties",
      "$LILYDICTPATH/paperVariables",
      "$LILYDICTPATH/headerVariables",
      "$LILYDICTPATH/contextProperties",
      "$LILYDICTPATH/clefs",
      "$LILYDICTPATH/repeatTypes",
      "$LILYDICTPATH/languageNames",
      "$LILYDICTPATH/accidentalsStyles",
      "$LILYDICTPATH/scales",
      "$LILYDICTPATH/musicCommands",
      "$LILYDICTPATH/markupCommands",
      "$LILYDICTPATH/contextsCmd",
      "$LILYDICTPATH/dynamics",
      "$LILYDICTPATH/contexts",
      "$LILYDICTPATH/translators",
    }
  },
})
```
