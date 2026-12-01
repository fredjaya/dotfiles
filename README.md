# dotfiles  

Colour palette with `wpgtk`

## Installation

* [starship](https://starship.rs/guide/#%F0%9F%9A%80-installation)
* [FiraCode Nerd Font](https://github.com/ryanoasis/nerd-fonts/releases/download/v3.5.1/FiraCode.zip)
* [autojump](https://github.com/wting/autojump#linux)

In VSCode, open `Preferences: Open User Settings (JSON)` and add the following to `~/Code/User`: 

```json
{
    "editor.fontFamily": "FiraCode Nerd Font Mono"
}
```

## Usage  

```bash
ln -s dotfiles/.bash_aliases ~/.bash_aliases
cat "source ~/.bash_aliases" >> .bashrc
source ~/.bashrc
```
