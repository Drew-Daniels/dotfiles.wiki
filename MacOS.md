# TODO
- [ ] Configure [commitlint](https://commitlint.js.org/) so that in every git repository I use, a git hook is run that ensures convention commit messages are used

# User Setup

NOTE: Will need Administrator privileges to use `root` permission

## App Store

Sign into the App Store using personal Apple account - since I'll need to be authenticated for `brew bundle` to download MAS apps

## Download and Install Dotfiles

### Process Notes

- Installs `chezmoi` binary
- Clones dotfiles into `~/.local/share/chezmoi`
- Runs `read-source-state.pre` hook, which:
  - Creates expected directories (`~/projects`, `/usr/local/bin`, `~/.config/mpd/playlists`, `~/.mpd`)
  - Installs Homebrew (macOS only) and adds it to `PATH`
  - Installs `mise` via Homebrew
  - Installs Python via `mise use --global python@latest`
  - Installs Ansible via `pip install --user ansible`
- Runs `run_once_after_01-ansible.sh.tmpl`, which invokes `ansible-playbook` to:
  - Install all Homebrew taps, brews, casks, and Mac App Store apps (split by home/work machine)
  - Install 1Password Desktop and CLI
  - Install rustup, Lua 5.1, luarocks, and Postgres.app
  - Install debug adapters (codelldb, vscode-js-debug, vscode-chrome-debug, lemminx)
  - Fetch newsboat/newsraft feed URLs from 1Password
- Runs `run_once_after_05-install-git-hooks.sh.tmpl` to install gitleaks pre-commit hook
- Reads source state, target state, and begins applying changes to target
- After `apply` completes, runs the `apply.post` hook which removes the `chezmoi` binary installed into `/usr/local/bin` (macOS only)

Package lists are defined in `~/.local/share/chezmoi/ansible/roles/packages/vars/darwin.yml`.

### Command

```zsh
sh -c "$(curl -fsLS get.chezmoi.io)" -- -b /usr/local/bin
# chezmoi init https://codeberg.org/drewdaniels/dotfiles.git --apply
chezmoi init https://github.com/Drew-Daniels/dotfiles --apply
```

NOTE: I stopped using Codeberg to host my dotfiles because of this issue, where lockfiles can get stuck in a broken state, and there isn't a way to remove these in an automated way. The only way to fix them is to contact Codeberg admin to clear the lock on the remote.

https://codeberg.org/Codeberg/Community/issues/1474
https://codeberg.org/forgejo/forgejo/issues/1946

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
