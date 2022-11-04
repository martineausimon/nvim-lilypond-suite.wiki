> **⚠ All the following settings are in lua (with e.g. `init.lua`)**
> If you use a vimscript config with `init.vim`, you can insert the lua lines surrounded by `lua << EOF` and `EOF`


# CUSTOMIZE DEFAULT SETTINGS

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

---

# PER-FOLDER CONFIGURATION

This plugin also has a feature for per-folder configuration (see the [Multiple files projects](https://github.com/martineausimon/nvim-lilypond-suite/wiki/Usage#multiple-files-projects) section in the wiki) : Create a `.lilyrc` file in the project folder containing `require('nvls').setup()` function. It will be automatically loaded when editing files in the relevant directory.

---

# HIGHLIGHTINGS

## Recommended syntax sync settings

Add this lines to your `init.lua` :

```lua
vim.api.nvim_create_autocmd('BufEnter', { 
  command = "syntax sync fromstart",
  pattern = { '*.ly', '*.ily', '*.tex' }
})
```

## Highlight groups

Here are the groups used for syntax highlighting :

| Group     | Elements                                                     |
| ---       | ---                                                          |
| Function  | Pitches                                                      |
| Statement | Music functions like `\relative` ...                         |
| Keyword   | Markup functions, contained in `\markup { ... }`             |
| Label     | Clefs, repeat types, pitch language name, accidentals styles |
| Tag       | Variable like `melody =`                                     |
| PreCondit | Attributes and scheme attributes                             |
| Include   | Grobs, like `TimeSignature`                                  |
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

## Highlight pitches for others languages

If you use others languages for pitch names, you can configure nvim-lilypond-suite to highlight the right words with `pitches_language` option in [`require('nvls').setup()`](https://github.com/martineausimon/nvim-lilypond-suite/wiki/Configuration#customize-default-settings)

For now, only *english*, *français*, *nohl* (no highlight) and *default* highlights are availables.  

>TODO : create pitches pattern for other languages

## Lighter syntax highlighting

Since [7df532e](https://github.com/martineausimon/nvim-lilypond-suite/commit/7df532ef0476299b03cc72e3160e13c7ae54488c) commit, I changed my method for syntax highlighting and avoided word lists as much as possible, for more lightness. You can also define `pitches_language = "nohl"` in [`require('nvls').setup()`](#configuration) to avoid pitches highlighting.

## Colorschemes

I haven't tested this plugin with different colorschemes, but it should work. In the [screenshot](https://user-images.githubusercontent.com/89019438/191845626-4ba6224c-46c3-484f-a355-5cf10a66889f.png), I use the default colorscheme in [st](https://st.suckless.org/) terminal with Xresouces patch. Here are the colors from my `.Xresources` :

```config
*color0:  #222D31
*color1:  #AB4642
*color2:  #7E807E
*color3:  #F7CA88
*color4:  #81A1C1
*color5:  #BA8BAF
*color6:  #88C0D0
*color7:  #d8d8d8
*color8:  #384245
*color9:  #BF616A
*color10: #8D8F8D
*color11: #EBCB8B
*color12: #81A1C1
*color13: #B48EAD
*color14: #8FBCBB
*color15: #f8f8f8
```

---

# ERROR MESSAGES

Error messages are sended to the QuickFix window (see [:h quickfix](https://vimhelp.org/quickfix.txt.html#quickfix)). You can open it manually with `:copen`, or using an autocommand. The following autocmd will open quickfix when there are recognized errors. If the window is already open and there are no recognized errors, close the window :

```lua
vim.api.nvim_create_autocmd( 'QuickFixCmdPost', { 
  command = "cwindow",
  pattern = "*"
})
```

---

# AUTO-COMPLETION

## Recommended settings

Install [coc.nvim](https://github.com/neoclide/coc.nvim) and `coc-dictionary` & `coc-tabnine` : works out of the box !

## Dictionary files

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

---

# POINT AND CLICK

## Neovim Remote

To use the "point and click", Nvim must be launched with remote function.

### Vanilla Neovim

Since a few months, there's a built-in option :

Open your file with a server listening :

```bash 
nvim --listen ~/.cache/nvim/server.pipe file.ly
```

Configure your point & click with something like the following (read the next sections of the wiki to adjust it) :

```bash
nvim --server ~/.cache/nvim/server.pipe --remote-send "<cmd>call cursor($line,$col)<cr>"
```

That's basically the principle. But Nvim does not have the `--servername` functionality, so there can only be one file per Nvim instance, and you must manually specify a server for all files, which greatly limits the use of this function for point and click.

### Neovim-remote

I really recommend using the [neovim-remote](https://github.com/mhinz/neovim-remote) package, which for me solves all remote issues. You can open your `.ly` files as usual, and neovim-remote works perfectly, even with multiple `.ly` files open in the same session.

**The rest of this section will be exclusively a config with neovim-remote, but you can adapt the commands to use the built-in function if you prefer.**

## Configure the Point and Click

### Easy (and quite robust) way

* Install [neovim-remote](https://github.com/mhinz/neovim-remote)

The `lilypond-invoke-editor` is very good, but it sometimes causes problems, especially with filenames containing spaces. And `xdg-open` is (for me) quite bloated and complicated to use for a simple resource opener.  
The following configuration will bypass these two softwares. It's much simpler and more effective for me, but if you opt for a more classic configuration, go directly to the [next section](https://github.com/martineausimon/nvim-lilypond-suite/wiki/Configuration#classic-way).

* Option 1 : Add this lines to `/usr/bin/xdg-open` (e.g. line 36) :

```bash
if [[ "$@" == textedit://*ly:* ]]; then
  tmp=${@#*://} tmp="${tmp%%:*}" attr=${@#*ly:}
  file="${tmp//%20/\\ }"
  line=${attr%:*:*}
  col=${attr##*:}
  nvr -s +:"dr $file | call cursor($line, $col)"
  exit
fi
```

And that is all !

* Option 2 : if you don't want to modify `xdg-open` :

Create a file called `xdg-open` in `$HOME/.local/bin/` containing this code :

```bash
if [[ "$@" == textedit://*ly:* ]]; then
  tmp=${@#*://} tmp="${tmp%%:*}" attr=${@#*ly:}
  file="${tmp//%20/\\ }"
  line=${attr%:*:*}
  col=${attr##*:}
  nvr -s +:"dr $file | call cursor($line, $col)"
  exit
fi
/usr/bin/xdg-open "$@"
```

Make this file executable : 

```bash
chmod +x $HOME/.local/bin/xdg-open
```

Add the folder to your path (in `.bashrc`) :

```bash
export PATH="$HOME/.local/bin:$PATH"
```

### Classic way

> ⚠ This config don't work with files names (and dir names) containing spaces.

* Install [neovim-remote](https://github.com/mhinz/neovim-remote) 

* Add this line to `~/.profile` (or `~/.bashrc`) :

```bash
export LYEDITOR="nvr -s +:'dr %(file)s | call cursor(%(line)s,%(char)s+1)'"
```

* Follow the instructions on the [LilyPond website](https://lilypond.org/doc/v2.23/Documentation/usage/configuring-the-system-for-point-and-click#) to configure the system and create `lilypond-invoke-editor.desktop`

* Reboot or reload session

## Pdf reader

### Zathura

Recommended pdf viewer : [zathura](https://pwmt.org/projects/zathura/) with [zathura-pdf-mupdf plugin](https://pwmt.org/projects/zathura-pdf-mupdf/)

### Okular

Alternate `custom text editor` command, for [Okular](https://github.com/KDE/okular) :
```bash
nvr +:'dr %f | call cursor(%l,%c+1)'
```
