# Qubes OS

## Templates

### Installation

The default QubesOS Installation uses `fedora-41-xfce`, but they have a more up-to-date version can be used instead:

```
qvm-template install fedora-42-xfce
```

### Configuration

#### `fedora-X-xfce`-derived qubes

- Update all AppVMs except for Whonix-related to use this template instead of the `41` template (except for `personal`, which will use a clone of `fedora-42-xfce` since it will be installing less trusted software)
- Create a _cloned_ `fedora-42-xfce` template (`fedora-42-xfce-clone-1`)
- Install all software intended for use in the `personal` qube into this clone template
  - To install software that not available through the updates proxy, the template will need to be granted network permissions, and then once they are installed into this template, network access can be removed from this template
  - https://www.qubes-os.org/doc/how-to-install-software/#using-direct-networking
  - Set the `personal` qube to use this as it's TemplateVM (instead of `fedora-42-xfce`, or `fedora-41-xfce`)
- `Qube Manager > fedora-42-xfce-clone-1 > Settings > Basic > Disk Storage > Private storage max size`
  - Adjust this from default (2GB) to 20GB

#### `personal` qube

- Increase `Private storage max size` to `20GB`

> NOTE: Binaries installed into `/usr/local/bin` will _not_ be available to qubes - so they _must_ be installed into `/usr/bin`

#### `whonix-X-workstation`-derived qubes

- Create a clone of `whonix-gateway-17` AND `whonix-workstation-17` (named `whonix-gateway-17-clone-1`, `whonix-workstation-17-clone-1` resp.) and update:
  - `sys-whonix` AppVM to use `whonix-gateway-17-clone-1` instead of `whonix-gateway-17`
  - `anon-whonix` AppVM to use `whonix-workstation-17-clone-1` instead of `whonix-workstation-17`
- `whonix-workstation-17-dvm` will continue using the same `whonix-workstation-17` template, because extraneous dependencies likely aren't wanted/needed in disposable VMs, especially when they're expected to contain untrusted software in them. The less tools available to these probably the safer.
- Install all software needed into the `whonix-workstation-17-clone-1` template (likely a smaller subset of software than in the `fedora-42-xfce` qube)

#### Recovery

- If any template clone environment gets into a bad state, either by installing or uninstalling necessary packages, a new clone of the `fedora-42-xfce` template can always be created, and that template can then be used as the TemplateVM for all the AppVMs using it, instead of the old one.
  - NOTE: This is why no additional software should be directly installed into the `fedora-42-xfce` template

## Clipboard

The default keybinds conflict with the shortcuts used to copy and paste from and to terminal emulators.

`Qube Manager > System > Global Config > Clipboard Shortcuts`

Change `Copy keyboard shortcut` to `Ctrl+Win+C`

Change `Paste keyboard shortcut` to `Ctrl+Win+V`

## Software Installation (in `fedora-42-xfce-clone-1`)

Template VM software can be installed via Salt from dom0 (see [QubesOS Salt](QubesOS-Salt)). For manual installation, the template needs network access temporarily - grant it via `sys-net`, then revoke when done.

### Automated via Salt

The following are installed by `sudo qubesctl --targets=fedora-42-xfce-clone-1 state.apply`:

- DNF packages: core CLI tools (ripgrep, fd, bat, fzf, delta, zoxide, yq, etc.), fish, neovim, tmux, git tools, rust-analyzer, lua, luarocks, ImageMagick, desktop/WM tools, weechat
- COPR packages: yazi, ghostty
- cosign, chezmoi (with signature verification)

See [QubesOS Salt](QubesOS-Salt) for the full package list and Salt state files.

### Manual installs (require network access)

#### `electrum-ltc`

https://electrum-ltc.org/verifying-signatures.html

Import public keys of maintainers:

```bash
gpg --keyserver keyserver.ubuntu.com --recv-keys 0x6fc4c9f7f1be8fea 0xfe3348877809386c 0x3b2a6315cd51a673
```

Verify fingerprints match:

```bash
gpg --fingerprint 0x6fc4c9f7f1be8fea 0xfe3348877809386c 0x3b2a6315cd51a673
```

Should see:

```
CAE1 092A D355 3FFD 21C0 5DE3 6FC4 C9F7 F1BE 8FEA
59CA F0E9 6F23 F537 4794 5FD4 FE33 4887 7809 386C
C092 1846 FED0 BF4C F28B E1D7 3B2A 6315 CD51 A673
```

Sign keys to indicate they are trusted:

```bash
gpg --sign-key 0x6FC4C9F7F1BE8FEA
gpg --sign-key 0xFE3348877809386C
gpg --sign-key 0x3B2A6315CD51A673
```

Download files:

```bash
version="4.2.2.1"
base_url="https://electrum-ltc.org/download"
pkg="electrum-ltc-${version}-x86_64.AppImage"
sig="${pkg}.asc"

curl -L --remote-name-all \
  "$base_url/$pkg" \
  "$base_url/$sig"

if ! gpg --verify --quiet "${sig}" ${pkg}; then
  echo "Invalid signature"
  exit 1
fi

chmod +x "$pkg"

sudo mv "$pkg" /usr/bin/electrum-ltc

rm "$sig"
```

### Post-installation

Disable `sys-net` network connection in `fedora-42-xfce-clone-1` now that it is no longer needed.

Restart.

## Software Installation (in `whonix-gateway-17-clone-1` and `whonix-workstation-17-clone-1`)

NOTE: On my actual installation, I did the following configurations in both `whonix-workstation-17` and `whonix-workstation-17-clone-1`, but if doing this again, should just do this in `whonix-workstation-17-clone-1` or whatever clone of the next version of the whonix workstation template I download, instead of the base TemplateVM.

### `Whonix Apt Repository`

In `whonix-gateway-17-clone-1` terminal, run the following to check if Whonix APT repository is enabled:

```bash
systemcheck -v
```

https://www.whonix.org/wiki/Project-APT-Repository#Command_Line_Interface
https://www.whonix.org/wiki/Onionizing_Repositories#Onionize_derivative.list

```bash
sudo repository-dist --enable --repository stable --transport onion
```

> NOTE: If I ever need to make changes to the Whonix APT configuration, delete the file created (`/etc/apt/sources.list.d/derivative.list`) and re-run `sudo repository-dist`.

Run the following again to verify if packages can be upgraded:

```bash
systemcheck -v
```

Upgrade packages:

```bash
upgrade-nonroot
```

Remove unnecessary packages:

```bash
sudo apt autoremove
```

> NOTE: Repeat the same steps for `whonix-workstation-17-clone-1`!

## Software Installation (only in `whonix-workstation-17-clone-1`)

### `monero`

https://www.getmonero.org/resources/user-guides/verification-allos-advanced.html

https://www.whonix.org/wiki/Monero_Wallet_Isolation

https://www.getmonero.org/resources/user-guides/cli_wallet_daemon_isolation_qubes_whonix.html

- Create two AppVMs, `monero-wallet-ws` and `monerod-ws`, that both use the `whonix-workstation-17-clone-1` template.
- For `monero-wallet-ws`, set "Networking" to `None` and for `monerd-ws` set it to `sys-whonix`.
- Ensure that the `monero-wallet-ws` has enough storage to store the entire Monero blockchain (or a pruned section it) - about 220GB full and 85GB pruned

#### `monerod-ws` setup

Open `Qube Manager`, find `monerod-ws`, open Settings, and set Private memory amount to `100GB`, since this Qube will need to store a pruned version of the blockchain.

Open an `Xfce Terminal` in `monerod-ws` AppVM

Import GPG Public Key:

```bash
curl -sL "https://raw.githubusercontent.com/monero-project/monero/master/utils/gpg_keys/binaryfate.asc" | gpg --import
```

Verify the fingerprint matches `81AC 591F E9C4 B65C 5806  AFC3 F0AF 4D46 2A0B DF92` :

```bash
gpg --fingerprint F0AF4D462A0BDF92
```

Download and verify binary:

- [ ] Always pull in the latest binary

```bash
version="0.18.4.1"
base_url="https://downloads.getmonero.org/gui"
pkg="monero-gui-linux-x64-v${version}"
cpkg="$pkg.tar.bz2"
hashes="hashes.txt"

curl -sLO "${base_url}/${cpkg}"
curl -sLO "https://www.getmonero.org/downloads/${hashes}"

if ! gpg --verify ${hashes}; then
  echo "Invalid signature"
  exit 1
fi

if ! shasum -a 256 -c "${hashes}" --ignore-missing --quiet; then
  echo "Hash mismatch"
  exit 1
fi

tar -xvjf "$cpkg"

# TODO: Install
sudo ln -s "/home/user/monerod-gui-v${version}/monerod" /usr/bin/monerod

rm "$cpkg" "$hashes"
```

> NOTE: Will get a message saying key is not trusted, but this is expected, since it is not signed with personal key.

Follow the rest of these steps: https://www.whonix.org/wiki/Monero_Wallet_Isolation

> NOTE: Will need to update the path to `monerod` unless using symlink to monero folder
> NOTE: Using and configuring `torsocks` is not necessary

## Software Installation (in `personal` AppVM)

### `chezmoi`-managed dotfiles initialization

The Ansible playbook installs cargo crates (starship, jless, cargo-update, mergiraf), LSPs (typos-lsp, marksman, lua-language-server, stylua), npm packages (cssmodules-language-server), and desktop apps (dbeaver):

```bash
chezmoi init https://github.com/Drew-Daniels/dotfiles --apply
```

Package lists are defined in `~/.local/share/chezmoi/ansible/roles/packages/vars/fedora.yml`.

### Manual installs

```bash
# cargo-binstall
cargo install --locked cargo-binstall

# tree-sitter-cli
cargo binstall tree-sitter-cli

# electrum-ltc (see template VM section for GPG key setup)
```

## General Configurations

## `Xfce`

### `Xfce` configurations

- Set `Appearance` to `Greybird-dark`

## `i3`

https://www.qubes-os.org/doc/i3/

Open a `dom0` terminal (`Top Left Menu > Search > "dom0" > "Xfce Terminal"`)

Then run:

```bash
sudo qubes-dom0-update i3 i3-settings-qubes
```

Log out, and when logging back in, choose `i3` as display manager.

On the first time logging in, agree to generating the `i3` config in `/User/drew/.config/i3`

To edit this config, type `Mod+d` to bring up `dmenu`, then select `Application Finder`, select `Xfce Terminal`, which will open a `dom0` terminal.

From here, edit the `~/.config/i3/config` file as necessary.

### `i3` Configurations

- Increase font size from 8 to 10
- Make `dmenu` search case-insensitive by adding `-i` flag to `dmenu` command
  > https://www.ncartron.org/make-dmenu-do-case-insensitive-searches.html
- Increase gaps between windows:

```
gaps inner 5
gaps outer 5
```

## Backing Up

- [ ] Document backup strategy: https://www.qubes-os.org/doc/how-to-back-up-restore-and-migrate/
