# User Setup

Administrator privileges are required for Homebrew, Lua installation, and cleanup of the temporary `chezmoi` binary.

## Before Running Chezmoi

1. Sign into the App Store with the personal Apple account so `mas` can install App Store apps.
2. Make sure `git ls-remote https://github.com/Drew-Daniels/books.git` works if private external repos should clone on the first run.
3. Be ready for password prompts from Homebrew, Lua, and post-apply cleanup.

## Download and Install Dotfiles

```zsh
sh -c "$(curl -fsLS https://get.chezmoi.io)" -- init --apply https://github.com/Drew-Daniels/dotfiles.git
```

If that check fails, apply once without externals, authenticate GitHub, then apply again:

```zsh
sh -c "$(curl -fsLS https://get.chezmoi.io)" -- init --apply --exclude=externals https://github.com/Drew-Daniels/dotfiles.git
chezmoi apply
```

## What The First Apply Does

- Installs a temporary `chezmoi` binary.
- Clones dotfiles into `~/.local/share/chezmoi`.
- Creates expected directories.
- Installs Homebrew and loads `/opt/homebrew/bin` into `PATH`.
- Runs `mise install`.
- Installs or updates rustup.
- Builds Lua 5.1.5 and luarocks if needed.
- Installs Homebrew taps, formulae, casks, and Mac App Store apps from `~/.local/share/chezmoi/.chezmoidata/packages.yaml`.
- Trusts `homebrew-zathura/zathura` and installs zathura from that tap.
- Installs debug adapters for Neovim.
- Installs git hooks.
- Removes the temporary `/usr/local/bin/chezmoi` binary after Homebrew's `chezmoi` is installed.

Package data is documented in [Bootstrap](Bootstrap).

## `iterm2` Configuration

Open `iterm2`, open Settings > General > Settings and under `External settings`, load settings from configuration path (Ex., /Users/drew/.config/iterm2) and reload.

## `strawberry` Music Player

Install MacOS Distribution: https://www.patreon.com/c/jonaskvinge/posts

## `age` encryption

```bash
age-keygen -o "$HOME"/key.txt
# copy public key, and add it as an entry to `recipients` key in ~/.local/share/chezmoi/.chezmoi.toml.tmpl
```

## `rcmd` Configuration

Open `rcmd` in menu bar and navigate to Settings > Import JSON > `~/.config/rcmd/settings.json`

## `XCode` Configuration

Open `XCode` and:

- Accept Terms
- Install tooling for MacOS and iOS

## `mongodb` Configuration:

Optionally:

```bash
brew services start mongodb/brew/mongodb-community
```

## `apache` Configuration

```bash
brew install httpd
```

Optionally:

```bash
# to start
apachectl start

# to stop
apachectl stop
```

# `PHP` Configuration

```bash
brew services start php
```

```bash
cat <<EOF >>/opt/homebrew/etc/httpd/httpd.conf
### CUSTOM BEGIN ###
LoadModule php_module /opt/homebrew/opt/php/lib/httpd/modules/libphp.so

<FilesMatch \.php$>
  SetHandler application/x-httpd-php
</FilesMatch>
### CUSTOM END ###
EOF
```

Edit this line:

```bash
# from
<IfModule dir_module>
    DirectoryIndex index.html
</IfModule>

# to
<IfModule dir_module>
    DirectoryIndex index.php index.html
</IfModule>
```

# `gdb` configuration

https://sourceware.org/gdb/wiki/PermissionsDarwin

Required to use `gdb` on MacOS:

```bash
curl -L https://raw.githubusercontent.com/conda-forge/gdb-feedstock/refs/heads/main/recipe/macos-codesign/macos-setup-codesign.sh | zsh
```

## `bzl` installation

https://docs.stack.build/docs/cli/installation/

```zh
curl -JLO https://get.bzl.io/darwin_amd64/bzl
chmod +x bzl
mv bzl /usr/local/bin/
```

## `groovy-language-server` installation

- [ ] Automate this step

https://github.com/GroovyLanguageServer/groovy-language-server?tab=readme-ov-file#build

```zsh
cd ~/projects/groovy-language-server

./gradlew build
```

## `ostui` installation

https://pkg.go.dev/ser1.net/ostui#readme-installation

- [ ] Wait until fix for https://todo.sr.ht/~ser/ostui/4 is implemented

```bash
curl -LO https://downloads.ser1.net/software/ostui/ostui_darwin_arm64_latest.gz
gunzip ostui_darwin_arm64_latest.gz
chmod +x ostui_darwin_arm64_latest
sudo mv ostui_darwin_arm64_latest /usr/local/bin/ostui
```
