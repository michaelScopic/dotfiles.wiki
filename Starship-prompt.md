# This page is dedicated to the Starship prompt.

## Prerequisites:
* [starship](https://starship.rs/guide/#🚀-installation)
* A nerd font. I use [CaskaydiaCove Nerd Font](https://github.com/ryanoasis/nerd-fonts/releases/download/v2.2.2/CascadiaCode.zip) (optional )

## Contents in `dotfiles/config/starship`:
* `rounded.toml` (Looks really nice but requires a nerd font)
* `plain-text-symbols.toml` (Basic informative prompt, does not need a nerd font. Useful for people who use SSH, TTY, or just can't install a nerd font.)

## Installation (assuming you are already in my dotfiles directory)
```sh
# Use the rounded version (requires a patched nerd font)
cp config/starship/rounded.toml ~/.config/starship.toml

# OR use the plain text prompt
cp config/starship/plain-text-symbols.toml ~/.config/starship
```