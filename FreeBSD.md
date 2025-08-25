# TODO

- [ ] Figure out how to install `blink.cmp` binary
- [ ] Create `node` issue in `mise`
- [ ] Create `openjdk` issue in `mise`
- [ ] Create `chezmoi` issue related to `.chezmoi.os` and `.chezmoi.osRelease` variables not working with `FreeBSD`
- [ ] Fix whatever the issue is with `vim-gutentags`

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

- [ ] Create an issue in `mise` about the inability to install `openjdk` on FreeBSD

```sh
❯ mise install java@21
mise ERROR Failed to install tool: java@21

java@21:
   0: HTTP status client error (404 Not Found) for url (https://mise-java.jdx.dev/jvm/ga/freebsd/x86_64.json)

Location:
   /home/drew/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/mise-2025.8.20/src/http.rs:291

Backtrace omitted. Run with RUST_BACKTRACE=1 environment variable to display it.
Run with RUST_BACKTRACE=full to include source snippets.
mise ERROR Run with --verbose or MISE_VERBOSE=1 for more information
mise mise 2025.8.20 by @jdx – install                                                                            ⠙  0smise WARN  Failed to resolve tool version list for java: [~/.config/mise/config.toml] java@21: HTTP status client error (404 Not Found) for url (https://mise-java.jdx.dev/jvm/ga/freebsd/x86_64.json)
```

#### `mise`-managed runtimes

```sh
mise install
```

- [ ] Create an issue in `mise` about the inability to install `nodejs` on FreeBSD:

```sh
❯ mise install node@22.17.1 --verbose
DEBUG ARGS: /home/drew/.cargo/bin/mise install node@22.17.1 --verbose
DEBUG config: ~/.config/mise/config.toml
INFO  mise 2025.8.20 by @jdx – install
DEBUG install_some_versions: node@22.17.1
DEBUG GET http://mise-versions.jdx.dev/node
DEBUG starting new connection: http://mise-versions.jdx.dev/
DEBUG GET http://mise-versions.jdx.dev/node 200 OK
INFO  node@22.17.1    install
INFO  node@22.17.1    download node-v22.17.1-freebsd-x64.tar.gz
DEBUG GET Downloading https://nodejs.org/dist/v22.17.1/node-v22.17.1-freebsd-x64.tar.gz to ~/.local/share/mise/downloads/node/22.17.1/node-v22.17.1-freebsd-x64.tar.gz
DEBUG GET https://nodejs.org/dist/v22.17.1/node-v22.17.1-freebsd-x64.tar.gz
DEBUG starting new connection: https://nodejs.org/
DEBUG GET https://nodejs.org/dist/v22.17.1/node-v22.17.1-freebsd-x64.tar.gz 404 Not Found
DEBUG precompiled node not found
INFO  node@22.17.1    download node-v22.17.1.tar.gz
DEBUG GET Downloading https://nodejs.org/dist/v22.17.1/node-v22.17.1.tar.gz to ~/.local/share/mise/downloads/node/22.17.1/node-v22.17.1.tar.gz
DEBUG GET https://nodejs.org/dist/v22.17.1/node-v22.17.1.tar.gz
DEBUG GET https://nodejs.org/dist/v22.17.1/node-v22.17.1.tar.gz 200 OK
DEBUG GET Downloading https://nodejs.org/dist/v22.17.1/SHASUMS256.txt to ~/.local/share/mise/downloads/node/22.17.1/SHASUMS256.txt
DEBUG GET https://nodejs.org/dist/v22.17.1/SHASUMS256.txt
DEBUG GET https://nodejs.org/dist/v22.17.1/SHASUMS256.txt 200 OK
DEBUG GET Downloading https://nodejs.org/dist/v22.17.1/SHASUMS256.txt.sig to ~/.local/share/mise/downloads/node/22.17.1/SHASUMS256.asc
DEBUG GET https://nodejs.org/dist/v22.17.1/SHASUMS256.txt.sig
DEBUG GET https://nodejs.org/dist/v22.17.1/SHASUMS256.txt.sig 200 OK
DEBUG $ gpg --quiet --import
DEBUG $ gpg --quiet --trust-model always --verify /home/drew/.local/share/mise/downloads/node/22.17.1/SHASUMS256.asc /home/drew/.local/share/mise/downloads/node/22.17.1/SHASUMS256.txt
gpg: Signature made Tue Jul 15 16:12:03 2025 MDT
gpg:                using RSA key 890C08DB8579162FEE0DF9DB8BEAB4DFCF555EF4
gpg: Good signature from "RafaelGSS <rafael.nunu@hotmail.com>" [expired]
INFO  node@22.17.1    checksum node-v22.17.1.tar.gz
INFO  node@22.17.1    extract node-v22.17.1.tar.gz
DEBUG tar -xf /home/drew/.local/share/mise/downloads/node/22.17.1/node-v22.17.1.tar.gz -C /tmp/mise
DEBUG $ sh -c ./configure --prefix=/home/drew/.local/share/mise/installs/node/22.17.1
INFO  node@22.17.1    Node.js configure: Found Python 3.12.10...
INFO  node@22.17.1    INFO: configure completed successfully
DEBUG $ sh -c make -j8
INFO  node@22.17.1    --- .DEFAULT ---
INFO  node@22.17.1    : invalid option -- J
INFO  node@22.17.1    Usage: gmake [options] [target] ...
INFO  node@22.17.1    Options:
INFO  node@22.17.1      -b, -m                      Ignored for compatibility.
INFO  node@22.17.1      -B, --always-make           Unconditionally make all targets.
INFO  node@22.17.1      -C DIRECTORY, --directory=DIRECTORY
INFO  node@22.17.1                                  Change to DIRECTORY before doing anything.
INFO  node@22.17.1      -d                          Print lots of debugging information.
INFO  node@22.17.1      --debug[=FLAGS]             Print various types of debugging information.
INFO  node@22.17.1      -e, --environment-overrides
INFO  node@22.17.1                                  Environment variables override makefiles.
INFO  node@22.17.1      -E STRING, --eval=STRING    Evaluate STRING as a makefile statement.
INFO  node@22.17.1      -f FILE, --file=FILE, --makefile=FILE
INFO  node@22.17.1                                  Read FILE as a makefile.
INFO  node@22.17.1      -h, --help                  Print this message and exit.
INFO  node@22.17.1      -i, --ignore-errors         Ignore errors from recipes.
INFO  node@22.17.1      -I DIRECTORY, --include-dir=DIRECTORY
INFO  node@22.17.1                                  Search DIRECTORY for included makefiles.
INFO  node@22.17.1      -j [N], --jobs[=N]          Allow N jobs at once; infinite jobs with no arg.
INFO  node@22.17.1      --jobserver-style=STYLE     Select the style of jobserver to use.
INFO  node@22.17.1      -k, --keep-going            Keep going when some targets can't be made.
INFO  node@22.17.1      -l [N], --load-average[=N], --max-load[=N]
INFO  node@22.17.1                                  Don't start multiple jobs unless load is below N.
INFO  node@22.17.1      -L, --check-symlink-times   Use the latest mtime between symlinks and target.
INFO  node@22.17.1      -n, --just-print, --dry-run, --recon
INFO  node@22.17.1                                  Don't actually run any recipe; just print them.
INFO  node@22.17.1      -o FILE, --old-file=FILE, --assume-old=FILE
INFO  node@22.17.1                                  Consider FILE to be very old and don't remake it.
INFO  node@22.17.1      -O[TYPE], --output-sync[=TYPE]
INFO  node@22.17.1                                  Synchronize output of parallel jobs by TYPE.
INFO  node@22.17.1      -p, --print-data-base       Print make's internal database.
INFO  node@22.17.1      -q, --question              Run no recipe; exit status says if up to date.
INFO  node@22.17.1      -r, --no-builtin-rules      Disable the built-in implicit rules.
INFO  node@22.17.1      -R, --no-builtin-variables  Disable the built-in variable settings.
INFO  node@22.17.1      --shuffle[={SEED|random|reverse|none}]
INFO  node@22.17.1                                  Perform shuffle of prerequisites and goals.
INFO  node@22.17.1      -s, --silent, --quiet       Don't echo recipes.
INFO  node@22.17.1      --no-silent                 Echo recipes (disable --silent mode).
INFO  node@22.17.1      -S, --no-keep-going, --stop
INFO  node@22.17.1                                  Turns off -k.
INFO  node@22.17.1      -t, --touch                 Touch targets instead of remaking them.
INFO  node@22.17.1      --trace                     Print tracing information.
INFO  node@22.17.1      -v, --version               Print the version number of make and exit.
INFO  node@22.17.1      -w, --print-directory       Print the current directory.
INFO  node@22.17.1      --no-print-directory        Turn off -w, even if it was turned on implicitly.
INFO  node@22.17.1      -W FILE, --what-if=FILE, --new-file=FILE, --assume-new=FILE
INFO  node@22.17.1                                  Consider FILE to be infinitely new.
INFO  node@22.17.1      --warn-undefined-variables  Warn when an undefined variable is referenced.
INFO  node@22.17.1    This program built for amd64-portbld-freebsd14.2
INFO  node@22.17.1    Report bugs to <bug-make@gnu.org>
INFO  node@22.17.1    *** [.DEFAULT] Error code 2
INFO  node@22.17.1    make: stopped in /tmp/mise/node-v22.17.1
1 error
ERROR sh failed
Error:
   0: Failed to install tool: node@22.17.1

      node@22.17.1:
         0: failed to install core:node@22.17.1
         1: sh exited with non-zero status: exit code 2

      Location:
         /home/drew/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/mise-2025.8.20/src/cmd.rs:479

      Backtrace omitted. Run with RUST_BACKTRACE=1 environment variable to display it.
      Run with RUST_BACKTRACE=full to include source snippets.

Location:
   /home/drew/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/mise-2025.8.20/src/toolset/mod.rs:256

Version:
   2025.8.20 freebsd-x64 (2025-08-25)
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
