# LATEX

## Justify score with lilypond-book

Add this lines to your preamble to avoid the padding on the left side and keep the score justified :

```tex
\def\preLilyPondExample{\hspace*{-3mm}}
\newcommand{\betweenLilyPondSystem}[1]{\linebreak\hspace*{-3mm}}
```

## Adjust spaces between systems

Adjust space between systems using this line (in `\renewcommand` or `\newcommand`) :

```tex
{\betweenLilyPondSystem}[1]{\vspace{5mm}\linebreak\hspace*{-3mm}}
```

---

# OTHERS

## Compile automatically on save

Trick from [kflak](https://github.com/kflak) (see [Issue #6](https://github.com/martineausimon/nvim-lilypond-suite/issues/6)) :

Use [nvim-overseer](https://github.com/stevearc/overseer.nvim) to run a continuous compilation pipeline every time you save an .ly file. The work-flow goes like this:

Define a template for overseer somewhere in your configuration like this:

```lua
local overseer = require('overseer')

overseer.register_template({
  name = "lilypond",
  builder = function(params)
    return {
      cmd = {"lilypond", vim.fn.expand("%:p:t")},
      name = "lilypond",
      cwd = "",
      env = {},
      components = {
        "default",
      },
      metadata = {},
    }
  end,
  desc = "Compile lilypond file",
  tags = {overseer.TAG.BUILD},
  params = {},
  priority = 50,
  condition = {
    filetype = {"lilypond"},
  },
})
```

After opening a lilypond file, run `:OverseerRun` and select the job from the list. After this, run `:OverseerQuickaction watch` and hit enter to select current working directory. 

This will start a background job where overseer compiles to pdf every time you save. If you combine this with an autosave-plugin and a pdf viewer that automatically updates, you will get live, immediate feedback on your scores.

