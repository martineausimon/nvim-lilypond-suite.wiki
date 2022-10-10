### nvim-lilypond-suite plugin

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

### Dependences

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
