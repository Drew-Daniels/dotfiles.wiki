# Dotfiles

Dotfiles are managed by [chezmoi](https://www.chezmoi.io/). System bootstrapping (package installation, dev tool setup) is handled by [Ansible](Ansible), invoked automatically by chezmoi on first apply.

## New Machine Setup

### macOS

1. Sign into the App Store (required for MAS app installs)
2. Run:

```bash
sh -c "$(curl -fsLS get.chezmoi.io)" -- -b /usr/local/bin
chezmoi init https://github.com/Drew-Daniels/dotfiles --apply
```

3. Complete [manual post-install steps](MacOS) (age keygen, rcmd, XCode, etc.)

### Debian

1. [Set up sudoers](Debian)
2. Run:

```bash
sudo apt install -y git curl
sh -c "$(curl -fsLS get.chezmoi.io)" -- -b /usr/local/bin
chezmoi init https://github.com/Drew-Daniels/dotfiles --apply
systemctl reboot
```

### Arch Linux

1. Run:

```bash
sudo pacman -S git chezmoi
chezmoi init Drew-Daniels/dotfiles --apply
```

2. Complete [manual post-install steps](Arch-Linux) (mandb, yay init, Wayland, etc.)

### QubesOS

1. From dom0: set up qubes and template packages via [Salt](QubesOS-Salt)
2. From personal AppVM:

```bash
chezmoi init https://github.com/Drew-Daniels/dotfiles --apply
```

3. Complete [manual post-install steps](QubesOS) (electrum-ltc, Whonix, Monero, i3)

### FreeBSD

Follow the [manual setup guide](FreeBSD) (no Ansible automation).

### NixOS

Follow the [NixOS guide](NixOS) (uses nix config, not Ansible).

## How It Works

`chezmoi init --apply` triggers a bootstrap chain:

1. **Pre-hook** installs Homebrew (macOS), mise, Python, and Ansible
2. **Ansible playbook** installs all packages, dev tools, debug adapters, and feeds
3. **chezmoi** applies dotfiles (templates, encryption, symlinks)

See [Ansible](Ansible) for architecture details, role descriptions, and how to add packages.

## Reference

| Page | Description |
|------|-------------|
| [Ansible](Ansible) | Bootstrap architecture, roles, package lists, how to add/test |
| [QubesOS Salt](QubesOS-Salt) | Salt states for template VM and qube setup |
| [Secrets](Secrets) | Secret export workflow (1Password, mise, fish) |
| [Restic](Restic) | Backup strategy (S3) |
| [Git](Git) | Worktree workflow |
| [SSH](SSH) / [GnuPG](GnuPG) | Key management |
| [Theme](Theme) | Light/dark toggle |

## Per-Application Notes

[Alacritty](Alacritty) - [Bat](Bat) - [Email](Email) - [Flutter](Flutter) - [Ghostty](Ghostty) - [kew](kew) - [Mopidy](Mopidy) - [Navidrome](Navidrome) - [Neovim](Neovim) - [Obsidian](Obsidian) - [Ollama](Ollama) - [Podman](Podman) - [StreamRip](StreamRip) - [USB Drives](USB-Drives) - [Vue.js](Vue.js) - [Wireguard](Wireguard)
