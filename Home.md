# Dotfiles

Dotfiles and first-run setup are managed by [chezmoi](https://www.chezmoi.io/). Package installation and dev tool setup are handled by chezmoi hooks and run-once scripts.

## New Machine Setup

### macOS

1. Sign into the App Store.
2. Make sure `git ls-remote https://github.com/Drew-Daniels/books.git` works if private external repos should clone on the first run.
3. Run:

```bash
sh -c "$(curl -fsLS https://get.chezmoi.io)" -- init --apply https://github.com/Drew-Daniels/dotfiles.git
```

If that check fails, apply once without externals, authenticate GitHub, then apply again:

```bash
sh -c "$(curl -fsLS https://get.chezmoi.io)" -- init --apply --exclude=externals https://github.com/Drew-Daniels/dotfiles.git
chezmoi apply
```

4. Complete [manual post-install steps](MacOS).

### Debian

1. [Set up sudoers](Debian)
2. Run:

```bash
sudo apt install -y git curl
sh -c "$(curl -fsLS https://get.chezmoi.io)" -- init --apply https://github.com/Drew-Daniels/dotfiles.git
systemctl reboot
```

### Arch Linux

1. Run:

```bash
sudo pacman -S git chezmoi
chezmoi init https://github.com/Drew-Daniels/dotfiles.git --apply
```

2. Complete [manual post-install steps](Arch-Linux) (mandb, yay init, Wayland, etc.)

### QubesOS

1. From dom0: set up qubes and template packages via [Salt](QubesOS-Salt)
2. From personal AppVM:

```bash
chezmoi init https://github.com/Drew-Daniels/dotfiles.git --apply
```

3. Complete [manual post-install steps](QubesOS) (electrum-ltc, Whonix, Monero, i3)

### FreeBSD

Follow the [manual setup guide](FreeBSD).

### NixOS

Follow the [NixOS guide](NixOS).

## How It Works

`chezmoi init --apply` triggers a bootstrap chain:

1. **Pre-hook** creates baseline directories and installs the platform package manager.
2. **chezmoi** applies dotfiles, templates, and externals.
3. **Run-once scripts** install packages, runtimes, stubs, git hooks, and debug adapters.
4. **Post-apply hook** removes the temporary `/usr/local/bin/chezmoi` installer binary on macOS.

See [Bootstrap](Bootstrap) for package data, hook order, and update workflow.

## Reference

| Page | Description |
|------|-------------|
| [Bootstrap](Bootstrap) | Hook order, package lists, update workflow |
| [QubesOS Salt](QubesOS-Salt) | Salt states for template VM and qube setup |
| [Secrets](Secrets) | Secret export workflow (1Password, mise, fish) |
| [Restic](Restic) | Backup strategy (S3) |
| [Git](Git) | Worktree workflow |
| [SSH](SSH) / [GnuPG](GnuPG) | Key management |
| [Theme](Theme) | Light/dark toggle |

## Per-Application Notes

[Alacritty](Alacritty) - [Bat](Bat) - [Email](Email) - [Flutter](Flutter) - [Ghostty](Ghostty) - [kew](kew) - [Mopidy](Mopidy) - [Navidrome](Navidrome) - [Neovim](Neovim) - [Obsidian](Obsidian) - [Ollama](Ollama) - [Podman](Podman) - [StreamRip](StreamRip) - [USB Drives](USB-Drives) - [Vue.js](Vue.js) - [Wireguard](Wireguard)
