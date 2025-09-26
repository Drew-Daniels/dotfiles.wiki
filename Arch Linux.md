# TODO

- [ ] Determine how to use `qt5ct` to configure `kiwix-desktop` theme. Unsure if it's possible to use the `QT_QPA_PLATFORMTHEME` for both `qt6ct` and `qt5ct`
  - Ex., `strawberry` uses QT 6 and `kiwix-desktop` uses QT 5
- [ ] Configure Strawberry to always use currently selected output device
- [ ] Configure `markdown-preview.nvim` plugin to work with Arch and MacOS but keep disabled on NixOS (or create alternative plugin that can be used on any OS)
- [ ] Look into using `keepassxc` and browser extension as alternative to 1Password, and sync vaults across computers using `syncthing`
- [ ] Create an issue with `python-simple-term-menu` AUR package. Cannot build the latest version because of the following error:

```console
❯ yay -Syu --devel
:: Synchronizing package databases...
 core is up to date
 extra is up to date
:: Searching AUR for updates...
:: Checking development packages...
:: Searching databases for updates...
 -> Missing AUR Debug Packages: qt5-wayland-decorations-debug
 -> Flagged Out Of Date AUR Packages: git-credential-oauth
:: 1 package to upgrade/install.
1  aur/python-simple-term-menu  1.6.4-3 -> 1.6.6-3
==> Packages to exclude: (eg: "1 2 3", "1-3", "^4" or repo name)
 -> Excluding packages may cause partial upgrades and break systems
==>
AUR Dependency (1): python-simple-term-menu-1.6.6-3
:: PKGBUILD up to date, skipping download: python-simple-term-menu
  1 python-simple-term-menu          (Installed) (Build Files Exist)
==> Packages to cleanBuild?
==> [N]one [A]ll [Ab]ort [I]nstalled [No]tInstalled or (1 2 3, 1-3, ^4)
==> A
:: Deleting (1/1): /home/drew/.cache/yay/python-simple-term-menu
HEAD is now at ffc14a5 Update .SRCINFO for version 1.6.6-3
warning: could not open directory 'pkg/': Permission denied
Removing pkg/
Removing simple_term_menu-1.6.6.tar.gz
Removing src/
  1 python-simple-term-menu          (Installed) (Build Files Exist)
==> Diffs to show?
==> [N]one [A]ll [Ab]ort [I]nstalled [No]tInstalled or (1 2 3, 1-3, ^4)
==> A
 -> python-simple-term-menu: No changes -- skipping

:: Proceed with install? [Y/n] y
==> Making package: python-simple-term-menu 1.6.6-3 (Tue 23 Sep 2025 12:40:18 PM MDT)
==> Retrieving sources...
  -> Downloading simple_term_menu-1.6.6.tar.gz...
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100 35493  100 35493    0     0  1136k      0 --:--:-- --:--:-- --:--:-- 1155k
==> WARNING: Skipping verification of source file PGP signatures.
==> Validating source files with sha256sums...
    simple_term_menu-1.6.6.tar.gz ... Passed
:: (1/1) Parsing SRCINFO: python-simple-term-menu
==> Making package: python-simple-term-menu 1.6.6-3 (Tue 23 Sep 2025 12:40:19 PM MDT)
==> Checking runtime dependencies...
==> Checking buildtime dependencies...
==> Retrieving sources...
  -> Found simple_term_menu-1.6.6.tar.gz
==> Validating source files with sha256sums...
    simple_term_menu-1.6.6.tar.gz ... Passed
==> Removing existing $srcdir/ directory...
==> Extracting sources...
  -> Extracting simple_term_menu-1.6.6.tar.gz with bsdtar
==> Starting pkgver()...
==> Sources are ready.
==> Making package: python-simple-term-menu 1.6.6-3 (Tue 23 Sep 2025 12:40:20 PM MDT)
==> Checking runtime dependencies...
==> Checking buildtime dependencies...
==> WARNING: Using existing $srcdir/ tree
==> Starting pkgver()...
==> Starting build()...
Traceback (most recent call last):
  File "/home/drew/.cache/yay/python-simple-term-menu/src/simple_term_menu-1.6.6/setup.py", line 7, in <module>
    from setuptools import Command, setup
ModuleNotFoundError: No module named 'setuptools'
==> ERROR: A failure occurred in build().
    Aborting...
 -> error making: python-simple-term-menu-exit status 4
 -> Failed to install the following packages. Manual intervention is required:
python-simple-term-menu - exit status 4
```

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

## Troubleshooting

#### Unable to Boot Into Arch

- Boot into BIOS Menu
  - On Dell, press `F12` when logo appears, and when presented with the menu, select `BIOS Setup` option
  - On Thinkpad, press `Enter` when logo appears
- Under `System Configuration > SATA Operation`, verify that SATA Controller mode is set to `AHCI` instead of something else (like `RAID`)
  - https://bbs.archlinux.org/viewtopic.php?pid=1839451#p1839451

## `joplin-desktop`

NOTE: Installing manually since the AUR package doesn't appear to work

https://joplinapp.org/help/install/#desktop-applications

```bash
wget -O - https://raw.githubusercontent.com/laurent22/joplin/dev/Joplin_install_and_update.sh | bash

sudo mv ~/.joplin/Joplin.AppImage /usr/bin/joplin-desktop

rm -rf ~/.joplin
```

> > > > > > > 5bc9160 (add instructions on installing joplin-desktop on arch)
