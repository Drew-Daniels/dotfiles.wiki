# TODO

- [ ] Program the `fn` key to act as `ctrl` and vice-versa

Install and initialize `man-db`:

```bash
sudo pacman -S man-db
sudo mandb # initialize the database
```

Install dotfiles dependencies:

```bash
sudo pacman -S git chezmoi
```

Download and install dotfiles:

```bash
chezmoi init Drew-Daniels/dotfiles --apply
```

> NOTE: This will install all Arch Repository packages listed in `~/.local/share/chezmoi/.chezmoidata/archpackages.txt`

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

Install extraneous `python` packages:

```bash
pip install streamrip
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
