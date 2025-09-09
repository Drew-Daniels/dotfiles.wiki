# TODO

- [ ] Wireguard client configuration
- [ ] Determine a backup strategy (using `restic` and `resticprofile`)
- [ ] Either install a file manager like `dolphin` or `thunar` or figure out a way to easily mount USB drives without needing to do all the steps in [USB/USB%20Drives.md](./USB Drives.md)
- [ ] Figure out why Strawberry not respecting dark theme
- [ ] Figure out why `sway-audio-idle-inhibit` doesn't seem to be working when watching YT videos
- [ ] Configure `markdown-preview.nvim` plugin to work with Arch and MacOS but keep disabled on NixOS (or create alternative plugin that can be used on any OS)
- [ ] Figure out why some icons cannot be displayed:
  - Specifically, some icons in Waybar, and the icons displayed here (as an example): https://github.com/dlvhdr/gh-dash?tab=readme-ov-file#-features
- [ ] Create a script to sync music from `~/Music` to `/mnt/usb-drive`
- [ ] Consolidate music backup onto one SSD
- [ ] Look into Cryptomator as a long-term storage solution, and using `rclone` to upload files to cloud providers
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
