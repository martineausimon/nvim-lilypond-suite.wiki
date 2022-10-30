# nvim-lilypond-suite plugin

> **⚠ This plugin requires Nvim >= 0.7**

* Using [packer.nvim](https://github.com/wbthomason/packer.nvim)

```lua
use {
  'martineausimon/nvim-lilypond-suite',
  requires = { 'MunifTanjim/nui.nvim' }
}
```

* Using [vim-plug](https://github.com/junegunn/vim-plug)

```vim
Plug 'martineausimon/nvim-lilypond-suite'
Plug 'MunifTanjim/nui.nvim'
```

# Dependences

## Midi/mp3 Player

If you want to use the mp3/midi player, you'll need to install the following packages :

* Install and configure `fluidsynth` (e.g. on [Arch](https://wiki.archlinux.org/title/FluidSynth) with `soundfont-fluid`)

```bash
sudo pacman -S fluidsynth soundfont-fluid
```

* Specify a default soundfont

```bash
sudo ln -s /usr/share/soundfonts/FluidR3_GM.sf2 /usr/share/soundfonts/default.sf2
```
* Install `mpv` and `ffmpeg`

```bash
sudo pacman -S mpv ffmpeg
```

## Hyphenation function

The _Hyphenation_ function works by default (`en_DEFAULT` language) with the [same dictionary used within Finale](http://hindson.com.au/info/free/free-english-language-hyphenation-dictionary/), which is included in this plugin and does not require any dependency.

If you want to use a different language, you'll need to install the [pyphen](https://pyphen.org/) python module. Pyphen is available on [PyPI](https://pypi.org/project/pyphen/). To install, just type `pip install pyphen` as superuser. Pyphen is also packaged for ArchLinux, CentOS, Gentoo, Fedora and Mageia. You will also need to install `python`, and a Python 3 provider in neovim (run `:checkhealth` to confirm if you have the correct runtimes for the provider)

Read the [Hyphenation wiki page](https://github.com/martineausimon/nvim-lilypond-suite/wiki/Usage#hyphenation-function) to have more informations about this function.
