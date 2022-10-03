# This page is dedicated to ZSH configuration
## Prerequisites
```
zsh 
git
```
You will also need [CaskaydiaCove Nerd Font](https://github.com/ryanoasis/nerd-fonts/releases/download/v2.2.2/CascadiaCode.zip) installed
  
## Contents in `dotfiles/zsh`:
* `ArchLabs_zshrc` (the default zshrc in ArchLabs, I based my personal zshrc from this.)
* `zshrc` (my actual zshrc)
* `pluginInstall.sh` (Script to install plugins and copy my zshrc to user's home directory)


## `ArchLabs_zshrc`
This is the default `.zshrc` in ArchLabs Linux. It is extremely comprehensive with a handful of features, so I decided to base my personal zshrc off of this. ArchLabs is a really cool distro, so ty dev team for this amazing work :)

## `pluginInstall.sh`
Just a basic shell script I wrote to install zsh plugins and copy the `zshrc` in this directory to the user's home directory, then reload zsh.

Steps the script does in depth:
1. Make a directory in `$HOME/.zsh-plugins` to store the plugins
2. Clone the following plugins in said directory:
    * [fast-syntax-highlighting](https://github.com/zdharma-continuum/fast-syntax-highlighting)
    * [zsh-autosuggestions](https://github.com/zsh-users/zsh-autosuggestions)
3. Ask user if they want to use my zshrc. __If they answer yes__, the script will:
    * Create a backup of their current zshrc
    * Put `zshrc` in user's home directory
    * Reload zsh so that the new zshrc takes effect
       * NOTE: This will backup their current `.zshrc`, if it exists. Backup will be in `~/.zshrc.bak`
