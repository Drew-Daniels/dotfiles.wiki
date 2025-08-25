# `Xterm` notes

- To scroll in console history, press `Fn+s` to enter Scroll Lock mode and then use the up and down arrow keys to scroll through history.
- To exit scroll lock, press `Fn+s` again

# Copy/Paste Notes

- To copy, select text with mouse and press middle button on touchpad
- To paste, `Shift+Insert`

# Initial configuration

Install `sudo` package

```console
$ su

# pkg install sudo

```

Enable `wheel` users to execute any command as `root`:

```console
# vi /usr/local/etc/sudoers
```

Uncomment this line:

```ini
# %wheel ALL=(ALL:ALL) ALL
```

Exit `root` shell:

```console
exit
```

Make user owner of `/home/<user>` folder if not already:

```sh
sudo chown -R drew /home/drew
```

# Software Installation

## Fonts

```sh
sudo pkg install jetbrains-mono
fc-cache # just in case manual refresh necessary
```

## Editor

Install `vim` and `wl-clipboard` for initial edits

```sh
sudo pkg install vim
```

#### Setting up Desktop Environment

Install Intel graphics modules

```sh
sudo pkg install drm-kmod
```

Add the module to `/etc/rc.conf`:

```console
sudo sysrc kld_list+=i915kms
```

Install `X.org` server:

```sh
sudo pkg install xorg
```

Install `wayland` and `seatd`:

```sh
sudo pkg install wayland seatd
```

NOTE: May need to update `XDG_RUNTIME_DIR` to below

```sh
# Previously: XDG_RUNTIME_DIR=/var/run/xdg/drew
export XDG_RUNTIME_DIR=/var/run/user/$(id -u)
```

Start the `seatd` daemon now, and enable to run on startup.

```sh
sudo sysrc seatd_enable="YES"
sudo sysrc dbus_enable="YES"
sudo service seatd start
```

Install `sway` and other dependencies:

> NOTE: Is `dmenu` necessary?

```sh
pkg install sway waybar pavucontrol swayrbar swayidle swayr sway-audio-idle-inhibit swaylock-effects alacritty wmenu
```

Add my user to the `video` group

```sh
pw groupmod video -m drew
```

Create `sway` configuration:

```sh
mkdir ~/.config/sway
cp /usr/local/etc/sway/config ~/.config/sway
```

Install browser:

```sh
sudo pkg install firefox
```

#### `rust`

```sh
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

Install nightly:

```sh
rustup toolchain install nightly
```

Set it as the default toolchain:

```sh
rustup default nightly
```

### `cargo-binstall`

```bash
cargo install --locked cargo-binstall
```

### `cargo-update`

```bash
cargo install --locked cargo-update
```

### `tree-sitter-cli`:

```sh
cargo binstall tree-sitter-cli
```

### `mergiraf`

<!-- ```bash -->
<!-- version="0.13.0" -->
<!-- pkg="mergiraf_x86_64-unknown-linux-gnu.tar.gz" -->
<!-- curl -LO "https://codeberg.org/mergiraf/mergiraf/releases/download/v${version}/${pkg}" -->
<!-- tar -xzf "${pkg}" -->
<!-- sudo mv mergiraf /usr/bin/mergiraf -->
<!-- rm "${pkg}" -->
<!-- ``` -->

```bash
cargo install --locked mergiraf
```

### `mise`

```sh
cargo binstall mise
```

#### `ruby` dependencies

Install core dependencies for building `ruby`:

```sh
pkg install devel/autoconf devel/bison devel/patch lang/gcc databases/gdbm devel/gmake devel/libffi textproc/libyaml devel/ncurses security/openssl devel/readline
```

### `starship`

```bash
curl -sS https://starship.rs/install.sh | sh -s -- --bin-dir /usr/bin
```

### `chezmoi`

Installs `chezmoi` into `/usr/local/bin`, downloads dotfiles, and symlinks them to target directory (`$HOME`)

```sh
cd /usr/local || exit
sh -c "$(curl -fsLS get.chezmoi.io)" -- init --apply Drew-Daniels
```

Install other core dependencies

```bash
pkg install \
  wget \
  jq \
  git \
  git-credential-oauth \
  neovim \
  wl-clipboard \
  ripgrep \
  git-delta \
  fish \
  fzf \
  fd-find \
  bat \
  ctags \
  tmux \
  automake \
  zoxide \
  yq \
  dust \
  rofi \
  librespeed-cli \
  feh \
  xmlstarlet \
  nmap \
  openvpn \
  wireguard-tools \
  plocate \
  foliate \
  neomutt \
  nvme-cli \
  obs-studio \
  direnv \
  gitleaks \
  weechat \
  hexyl \
  qutebrowser \
  gh \
  glab \
  ncmpcpp \
  libmpd \
  qt6ct \
  mpv \
  usbutils \
  strawberry \
  lsd \
  hs-pandoc \
  zathura-pdf-mupdf \
  mumble \
  qalculate-qt \
  isync \
  py311-urlscan \
  msmtp \
  abook \
  tree-sitter \
  llvm20 \
  cheese \
  ImageMagick7 \
  difftastic \
  libreoffice \
  yazi \
  jdtls \
  1password-client \
  keepassxc \
  jless \
  viu
```

> NOTE: `jdtls` not available in FreeBSD Packages

#### non-`mise`-managed runtimes

##### `node`

Install runtime and compatible `npm`

```sh
sudo pkg install node22 npm-node22
```

Install global dependencies:

```sh
sudo npm i -g \
  pnpm \
  jgit \
  fsh-sushi \
  gofsh \
  oclif \
  tree-sitter-cli \
  yarn \
  nx \
  @nestjs/cli \
  json-sort-cli \
  vim-language-server \
  @olrtg/emmet-language-server \
  @microsoft/compose-language-service \
  live-server \
  eslint_d \
  @fsouza/prettierd \
  vscode-langservers-extracted \
  vue-language-server \
  tailwindcss-language-server \
  bash-language-server \
  dockerfile-language-server-nodejs \
  yaml-language-server \
  typescript-language-server
```

##### `python`

```sh
sudo pkg install python311 py311-pip
```

```sh
pip install --user \
  visidata \
  xlrd \
  openpyxl \
  PyYAML \
  python-language-server \
  beets \
  basedpyright \
  ruff \
  stay-awake
```

##### `openjdk`

```sh

```

#### `mise`-managed runtimes

```sh
mise install
```

#### Extraneous Dependencies

##### 1Password Desktop:

TBD - Need to come back and edit these steps

https://support.1password.com/install-linux/?openChat#arm-or-other-distributions-targz

Import public key for 1Password using below fingerprint:

```sh
gpg --recv-keys "3FEF9748469ADBE15DA7CA80AC2D62742012EA22"
```

Download 1Password for amd64 - signed with public key `3FEF9748469ADBE15DA7CA80AC2D62742012EA22`

```sh
curl -sSO https://downloads.1password.com/linux/tar/stable/x86_64/1password-latest.tar.gz
```

Download the signature file.

```sh
curl -sSO https://downloads.1password.com/linux/tar/stable/x86_64/1password-latest.tar.gz.sig
```

Verify the signature:

```sh
gpg --verify 1password-latest.tar.gz.sig 1password-latest.tar.gz
```

Extract and move the files:

> NOTE: Move the `.tar.gz` file into `/usr/local/1Password` also - the `after-install.sh` script will need it.

```sh
sudo tar -xf 1password-latest.tar.gz
sudo mkdir -p /usr/local/1Password
sudo mv 1password-*/* /usr/local/1Password
```

Edit the installation script (replacing `/opt` with `/usr/local`)

```sh
vim /usr/local/1Password/after-install.sh
```

Run the installation script

```sh
sudo /usr/local/1Password/after-install.sh
```

Open 1Password Desktop

```sh
1password
```

##### `py311-electrum`:

Electrum Bitcoin wallet

```sh
sudo pkg install py311-electrum
```

Add user to operator group (for hardware wallet support)

```sh
pw groupmod operator -m drew
```

Edit configuration

```sh
vim /usr/local/etc/devd/hardware_wallet.conf
```

Restart devd to load the new rules

```sh
/etc/rc.d/devd restart
```

##### `cheese`

Start `webcamd` automatically at system startup:

```sh
sudo sysrc webcamd_enable=YES
```

Restart `devd` to start `webcam`:

```sh
sudo service devd restart
```

Add user to the `webcamd` group

```sh
sudo pw groupmod webcamd -m drew
```
