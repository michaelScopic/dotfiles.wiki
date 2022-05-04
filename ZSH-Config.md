# This page is dedicated to ZSH configuration

# IMPORTANT!: the `pluginInstall.sh` script is not completely flawless, and still has some issues. I will try to iron that out soon.

## Files in `dotfiles/zsh` (basically what you see when you run `ls -a` in the directory):
* `.aaa.txt` (this is a trimmed portion of my `.zshrc` file, I will talk about this soon.)
* `.p10k.zsh` (this is my entire config file for the powerlevel10k prompt)
* `.zshrc` (this is my entire zsh config file)
* `pluginInstall.sh` (shell script to install oh-my-zsh, some plugins, and append `.aaa.txt` to user's `.zshrc`)

## `.aaa.txt`
This file is basically the last several lines of my `.zshrc`, but only containing my aliases and autostart programs.

In `pluginInstall.sh`, I append the contents of `.aaa.txt` to the user's zshrc so they only have the important parts of my zsh config.

I do that because I don't to completely replace the user's zshrc with mine, which can cause a multitude of problems, as well as it being dangerous (because I would be overwriting the user's zshrc with mine).

It is still **highly** suggested to review your new zshrc and look at what I appended and change/edit aliases and autostart programs to what you prefer!

## `.p10k.zsh` 
This file is intended for people who use the [powerlevel10k](https://github.com/romkatv/powerlevel10k) prompt.

If you want to replace your `.p10k.zsh` file with mine, go for it, but I do not know if that can potentially cause problems. I'd imagine it wouldn't, but do so at your own risk. 

## `pluginInstall.sh`