# TODO

- [ ] Figure out why `obsidian` is not launched in pane 3 in `sway` (but is on NixOS)
- [ ] Figure out why `sway` is not starting automatically upon login
- [ ] Ensure default browser is set to `qutebrowser` - when authenticating with `git-credential-oauth` Firefox is being used
- [ ] Program the `fn` key to act as `ctrl` and vice-versa
- [ ] Configure light/dark theming: https://wiki.archlinux.org/title/Dark_mode_switching
- [ ] Figure out why `jetbrains-mono-nerd` font is being used as the font for all applications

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

Install `yay`

```bash
sudo pacman -S yay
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
