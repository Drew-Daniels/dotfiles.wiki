# Ansible

Bootstrapping is split between chezmoi and Ansible.

**Chezmoi owns files. Ansible owns system state.**

- Chezmoi: template, encrypt, and deploy dotfiles to `$HOME`
- Ansible: install and upgrade packages, configure system services, download tools from GitHub releases

## Bootstrap Flow

When `chezmoi init --apply` runs on a new machine:

```
bare system
  -> chezmoi pre-hook (.pre-source-read.sh)
     -> create directories (~/projects, /usr/local/bin, etc.)
     -> install package manager (Homebrew on macOS)
     -> install mise
     -> install Python via mise
     -> install Ansible via pip
  -> chezmoi applies dotfiles
  -> run_once_after_01-ansible.sh.tmpl
     -> ansible-playbook ansible/playbook.yml
  -> run_once_after_05-install-git-hooks.sh.tmpl
     -> copies gitleaks pre-commit hook
  -> apply.post hook
     -> removes stale /usr/local/bin/chezmoi on macOS
```

The pre-hook is the only part that remains as shell script - everything after that is Ansible.

## Directory Structure

All Ansible files live inside the chezmoi source directory at `~/.local/share/chezmoi/ansible/`:

```
ansible/
  playbook.yml
  inventory/
    localhost.yml
  group_vars/
    all.yml                       # Shared vars (lua_version, luarocks_version, github_api_headers)
  roles/
    packages/
      tasks/
        main.yml                  # Dispatches to OS-specific task file
        darwin.yml                # Homebrew taps, brews, casks, MAS apps
        archlinux.yml             # pacman + AUR via yay
        debian.yml                # apt packages, crate installs
        fedora.yml                # dnf + COPR packages, crate installs
      vars/
        darwin.yml                # macOS package lists (home/work split)
        archlinux.yml             # Arch repo + AUR package lists
        debian.yml                # Debian package lists
        fedora.yml                # Fedora/QubesOS package lists
    password_manager/
      tasks/main.yml              # 1Password Desktop + CLI (macOS, Debian)
    dev_tools/
      tasks/main.yml              # rustup, mise, Lua 5.1, luarocks, Postgres.app
    github_releases/
      tasks/
        main.yml
        debian.yml                # ~22 tools from GitHub releases
        fedora.yml                # ~9 tools from GitHub releases
      vars/main.yml
    desktop_apps/
      tasks/
        main.yml
        debian.yml                # Apps needing special repos (Docker, Signal, Mullvad, etc.)
        fedora.yml
    build_from_source/
      tasks/
        main.yml
        debian.yml                # alacritty, waybar, bat-extras, yazi, cmusfm, electrum
        fedora.yml                # bat-extras, cmus, cmusfm
    debug_adapters/
      tasks/main.yml              # codelldb, vscode-js-debug, chrome-debug, lemminx
    feeds/
      tasks/main.yml              # newsboat/newsraft URLs from 1Password
```

## Roles

| Role | What it does |
|------|-------------|
| `packages` | OS package managers: Homebrew, pacman, apt, dnf. Includes COPR repos on Fedora and AUR via yay on Arch. |
| `password_manager` | 1Password Desktop + CLI installation (macOS via brew, Debian via apt with GPG/debsig setup). |
| `dev_tools` | rustup (install + update), cargo package updates, mise + `mise install`, Lua 5.1 from source, luarocks from source, Postgres.app on macOS. |
| `github_releases` | Tools installed and upgraded from GitHub releases (chezmoi with cosign verification, ripgrep, delta, fzf, fd, bat, neovim, tmux, nerd fonts, yq, ImageMagick, restic, gitleaks, typos-lsp, lua-language-server, marksman, clangd, etc.). Each task compares the installed version against the latest release and skips if current. Debian and Fedora only - macOS gets these through Homebrew. |
| `desktop_apps` | Apps requiring special repo setup: Docker, fish shell, Signal, Mullvad, librewolf, Zulip, Proton Mail, AWS CLI, brightnessctl, strawberry, tidal-dl-ng, beets, etc. Version-aware where applicable. |
| `build_from_source` | Software built from source: alacritty, waybar, bat-extras, yazi (cargo), cmusfm, electrum (with GPG verification). |
| `debug_adapters` | Neovim DAP adapters: codelldb, vscode-js-debug, vscode-chrome-debug, lemminx. |
| `feeds` | Fetches newsboat/newsraft feed URLs from 1Password. |

## Platform Coverage

| Platform | Package management | GitHub releases | Desktop apps | Build from source |
|----------|-------------------|-----------------|--------------|-------------------|
| macOS | Homebrew (taps, brews, casks, MAS) | N/A (uses Homebrew) | N/A (uses Homebrew) | N/A |
| Arch Linux | pacman + AUR via yay | N/A (uses pacman/AUR) | N/A | N/A |
| Debian | apt | 22 tools | 17 apps | alacritty, waybar, yazi, bat-extras, cmusfm, electrum |
| Fedora/QubesOS | dnf + COPR | 9 tools | Docker, Mullvad, Signal, Proton Mail | bat-extras, cmus, cmusfm |
| FreeBSD | Not covered | Not covered | Not covered | Not covered |
| NixOS | Not covered (uses nix config) | Not covered | Not covered | Not covered |

## Adding Packages

To add a new package, edit the vars file for the target OS:

- **macOS**: `ansible/roles/packages/vars/darwin.yml` - add to `homebrew_brews`, `homebrew_casks`, etc.
- **Arch**: `ansible/roles/packages/vars/archlinux.yml` - add to `arch_repo_packages` or `arch_aur_packages`
- **Debian**: `ansible/roles/packages/vars/debian.yml` - add to `debian_apt_packages` or `debian_apt_packages_mapped`
- **Fedora**: `ansible/roles/packages/vars/fedora.yml` - add to `fedora_dnf_packages`

For tools from GitHub releases, add a new task block in `ansible/roles/github_releases/tasks/debian.yml` or `fedora.yml`.

## Upgrading

Ansible handles both initial install and upgrades. Run the playbook to bring everything up to date:

```bash
ansible-playbook ~/.local/share/chezmoi/ansible/playbook.yml
```

To upgrade only specific roles:

```bash
ansible-playbook ~/.local/share/chezmoi/ansible/playbook.yml --tags github_releases
ansible-playbook ~/.local/share/chezmoi/ansible/playbook.yml --tags packages
```

Each tool in `github_releases` checks its installed version against the latest GitHub release and skips if already current. Set `GITHUB_DOTFILES_INSTALL_UPDATE_TOKEN` to avoid API rate limits.

Arch Linux upgrades are not covered by Ansible - use `archlinux-upgrade.sh` (`pacman -Syu`).

