# Installation:

If you already have git installed, you can simply run this command:
```
git clone https://github.com/michaelScopic/dotfiles.git
```

If you **don't** have git installed, you can [install it](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) and run the above command. 

Or if you're a lazy ass, you can just [download this repo as a zip file](https://github.com/michaelScopic/dotfiles/archive/refs/heads/main.zip)  and extract it to somewhere.

# Dependencies
<pre> kitty neofetch zsh starship htop fzf exa lsd curl wget </pre>
(This is kinda useless)
<details>
<summary>Debian/Ubuntu:</summary>

```sh
sudo apt-get install git kitty neofetch zsh curl wget htop fzf exa lsd 
```
</details>

<details>
<summary>Arch (btw):</summary>

```sh
sudo pacman -S starship kitty neofetch zsh curl wget git htop fzf exa lsd 
```
</details>

<details>
<summary>Fedora (and RPM based distros):</summary>

```sh
sudo dnf install neovim kitty neofetch zsh curl wget git fzf exa 

# Installing lsd
wget https://github.com/Peltoche/lsd/releases/download/0.23.1/lsd_0.23.1_amd64.deb && sudo dpkg sudo dpkg -i lsd_0.23.1_amd64.deb
```
Or if you want to use `yum` as the package manager front-end:
```sh
sudo yum install neovim kitty neofetch zsh curl wget git fzf exa lsd 
``` 
</details>

<details>

<summary>openSUSE:</summary>

```sh
sudo zypper in neovim kitty neofetch zsh curl wget git fzf exa lsd 
```
</details>

<details>
<summary>Other distro:</summary>


> The Linux philosophy is ‘Laugh in the face of danger’.
> Oops. Wrong One. ‘Do it yourself’.
> 
> \- Linus Torvalds

</details>

## Important notes:
These dotfiles are tested on my Linux machine running Fedora 36. 
This **should** work on other Linux distros (like Ubuntu, Arch, Fedora, Gentoo, etc.), and **NO** compatibility errors should arise (hopefully).

I do not know if they will work (or work the way they should) out of the box on Mac. Although Mac and Linux are both Unix based, Apple (being Apple) configures and tweaks their OS to behave differently, so I can't guarantee that it works, nor can I test it. If it works, that's great. If it doesn't work, maybe try smashing your head on your keyboard and desperately look how to fix whatever the issue is. 
