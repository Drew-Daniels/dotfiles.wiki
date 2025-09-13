# TODO

- [ ] Determine how to use `qt5ct` to configure `kiwix-desktop` theme. Unsure if it's possible to use the `QT_QPA_PLATFORMTHEME` for both `qt6ct` and `qt5ct`
  - Ex., `strawberry` uses QT 6 and `kiwix-desktop` uses QT 5
- [ ] Configure Strawberry to always use currently selected output device
- [ ] Configure `markdown-preview.nvim` plugin to work with Arch and MacOS but keep disabled on NixOS (or create alternative plugin that can be used on any OS)
- [ ] Look into using `keepassxc` and browser extension as alternative to 1Password, and sync vaults across computers using `syncthing`

# Setup

Install dotfiles dependencies:

```bash
sudo pacman -S git chezmoi
```

Download and install dotfiles:

```bash
chezmoi init Drew-Daniels/dotfiles --apply
```

> NOTE: This will install all Arch Repository packages listed in `~/.local/share/chezmoi/.chezmoidata/archpackages.jsonc`

Initialize the `man-db` database:

```bash
sudo mandb
```

Set default `rust` toolchain:

```bash
rustup default stable
```

Install `mise`-managed runtimes:

```bash
mise install
```

Update `npm`:

```bash
npm update -g npm
```

Update `pip`:

```bash
pip install --upgrade pip
```

Initialize `yay` database, and also allow automatic upgrades of development dependencies:

```bash
yay -Y --gendb
yay -Syu --devel
```

Install AUR packages using `yay`, and initialize:

[yay](https://github.com/Jguer/yay)

```bash
yay "1password"
yay "1password-cli"
yay "git-credential-oauth"
yay "swayr"
yay "swayrbar"
# TODO: Look into maintaining this package? Currently doesn't build, but would be nice to be able to use subsonic with mopidy
# yay "mopidy-subidy"
yay "mullvad-vpn-bin"
yay "terraform-ls"
yay "clojure-lsp-bin"
yay "resticprofile"
yay "cljfmt"
yay "golines"
yay "sway-audio-idle-inhibit"
yay "docker-desktop" # choose 'qemu-full' when prompted
yay "trezor-suite-appimage"
yay "newsraft"
yay "jdtls"
yay "tidal-hifi-bin"
yay "codelldb-bin"
yay "electrum-ltc-appimage"
```

> NOTE: If I want to make development package updates permanently enabled (i.e., yay and yay -Syu will always check dev packages for updates): `yay -Y --devel --save`

# Wayland Configuration

Add my user to the `seat` group:

```bash
sudo usermod -aG seat $(whoami)
```

Enable the seatd service

```bash
sudo systemctl start seatd.service
```

# Setting Hardware & System Clocks

https://wiki.archlinux.org/title/System_time

Check the current hardware clock time

```bash
sudo hwclock --show
```

If the system clock time is out of date, update it to the current timezone's time:

```bash
timedatectl set-timezone $(curl https://ipapi.co/timezone)
```

Then, set the hardware clock to match the system time, if it's incorrect:

```bash
sudo hwclock --systohc
```

# Editor setup

## Install `neorg` parser

```bash
nvim

# :Neorg sync-parsers
```

## `vale-ls`

```bash
curl -LO "https://github.com/errata-ai/vale-ls/releases/download/v0.4.0/vale-ls-x86_64-unknown-linux-gnu.zip"
unzip vale-ls-x86_64-unknown-linux-gnu.zip
sudo mv vale-ls /usr/bin/
rm vale-ls-x86_64-unknown-linux-gnu.zip
```

## `XDG_*` Directory Initialization

https://wiki.archlinux.org/title/XDG_user_directories

```bash
xdg-user-dirs-update
```

## QT Application Theming

https://bbs.archlinux.org/viewtopic.php?id=259721

```bash
sudo vim /etc/environment
```

Add this line:

```conf
QT_QPA_PLATFORMTHEME=qt6ct
```
