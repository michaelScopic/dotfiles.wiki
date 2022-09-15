# Installation:

If you already have git installed, you can simply run this command:
```
git clone https://github.com/michaelScopic/dotfiles.git
```
And then copy the folders with the needed configs in your `~/.config/` folder. (eg: nvim, kitty, and neofetch config files)

If you **don't** have git installed, you can [install it](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) and run the above command. 

Or if you're a lazy ass, you can just [download this repo as a zip file](https://github.com/michaelScopic/dotfiles/archive/refs/heads/main.zip)  and extract it to somewhere.

# Dependencies
<pre>neovim latte-dock kitty neofetch zsh</pre>
(This is kinda useless)
<details>
<summary>Debian/Ubuntu:</summary>

```sh
sudo apt-get install neovim latte-dock kitty neofetch zsh curl git
```
</details>

<details>
<summary>Arch (btw):</summary>

```sh
sudo pacman -S neovim latte-dock kitty neofetch zsh curl git
```
</details>

<details>
<summary>Fedora (and RPM based distros):</summary>

```sh
sudo dnf install neovim latte-dock kitty neofetch zsh curl git
```
</details>

<details>

<summary>openSUSE:</summary>

```sh
sudo zypper in neovim latte-dock kitty neofetch zsh curl git
```
</details>

<details>
<summary>Other distro:</summary>

```
The Linux philosophy is ‘Laugh in the face of danger’.
Oops. Wrong One. ‘Do it yourself’.

- Linus Torvalds
```
</details>

## Important notes:
These dotfiles are tested on my Linux machine running openSUSE Tumbleweed. 
This **will** work on other Linux distros (like Ubuntu, Arch, Fedora, Gentoo, etc.), and **NO** compatibility errors should arise.

In the extremely rare event that there are errors (which would be rarer than my dad returning with the milk), DM me on Discord for help: Michael_Scopic.sh#0102

I do not know if they will work (or work the way they should) out of the box on Mac. Although Mac and Linux are both Unix based, Apple (being Apple) configures and tweaks their OS to behave differently, so I can't guarantee that it works, nor can I test it. If it works, that's great. If it doesn't work, maybe try smashing your head on your keyboard and desperately look how to fix whatever the issue is. 

**This most definitely NOT work on Windows!!** (unless your brain cells are bigger than your future, and you somehow get it to work. Tell me how that goes 😅) 