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

### Fedora Packages

Upgrade

```bash
sudo dnf upgrade
```

Download COPR package plugin:

```bash
sudo dnf install -y dnf-plugins-core
```

Install Fedora packages through updates proxy:

```bash
sudo dnf install -y chafa xclip rust-analyzer ShellCheck fuse fuse-libs wget automake strawberry shfmt beets beets-plugins beets-doc jq git-credential-oauth ripgrep git-delta fish fzf fd-find bat ctags awscli compat-lua luarocks neovim tmux alacritty ImageMagick ImageMagic-devel zoxide yq du-dust kiwix-desktop rofi speedtest-cli feh xmlstarlet nmap openvpn wireguard-tools plocate foliate gnome-disk-utility neomutt electrum nvme-cli obs-studio bemenu direnv gitleaks weechat hexyl qutebrowser gh glab ncmpcpp libmpd qt6ct mpv usbutils lsd pandoc zathura-pdf-mupdf mumble qalculate-qt isync urlscan msmtp abook tree-sitter clang-tools-extra difftastic libreoffice
```

Install dependencies to build ruby:

```bash
sudo dnf install -y autoconf gcc rust patch make bzip2 openssl-devel libyaml-devel libffi-devel readline-devel gdbm-devel ncurses-devel perl-FindBin zlib-ng-compat-devel
```

If installing `jless` from source:

> See https://github.com/PaulJuliusMartinez/jless/issues/87#issuecomment-1733457653

```bash
sudo dnf install -y libxcb libxcb-devel rust-x11rb+dl-libxcb-devel xcb-util
```

Install Fedora COPR packages through updates proxy:

```bash
sudo dnf copr enable jdxcode/mise
sudo dnf install -y mise

sudo dnf copr enable lihaohong/yazi
sudo dnf install -y yazi

sudo dnf copr enable karlinator/jdtls
sudo dnf install -y jdtls
```

### Non-Fedora Repository Software

#### Helper Functions

Provides definition for `get_latest_gh_release_tag` function:

```bash
source <(curl -s https://raw.githubusercontent.com/Drew-Daniels/dotfiles/refs/heads/main/utils.sh)
```

#### `cosign`

```bash
LATEST_VERSION=$(curl https://api.github.com/repos/sigstore/cosign/releases/latest | grep tag_name | cut -d : -f2 | tr -d "v\", ")
curl -O -L "https://github.com/sigstore/cosign/releases/latest/download/cosign-${LATEST_VERSION}-1.x86_64.rpm"
sudo rpm -ivh cosign-"${LATEST_VERSION}"-1.x86_64.rpm
```

### `chezmoi`

Install `chezmoi`, but do not initialize dotfiles within the template. This will be done within the `personal` AppVM.

```bash
version=$(curl -sL https://api.github.com/repos/twpayne/chezmoi/releases/latest | jq '.tag_name' | sed 's/"//g' | cut -d 'v' -f2)
# Download .rpm pkg, the checksum file, checksum file signature, and public signing key:
curl --silent --location --remote-name-all \
  "https://github.com/twpayne/chezmoi/releases/download/v$version/chezmoi_${version}_linux_x86_64.rpm" \
  "https://github.com/twpayne/chezmoi/releases/download/v$version/chezmoi_${version}_checksums.txt" \
  "https://github.com/twpayne/chezmoi/releases/download/v$version/chezmoi_${version}_checksums.txt.sig" \
  "https://github.com/twpayne/chezmoi/releases/download/v$version/chezmoi_cosign.pub"

# verify the signature on the checksums file is valid
cosign_verification_status=$(cosign verify-blob --key=chezmoi_cosign.pub --signature="chezmoi_${version}_checksums.txt.sig" "chezmoi_${version}_checksums.txt")

if [ "$cosign_verification_status" -eq 1 ]; then
  echo "Signatures on Chemzoi checksums file is invalid"
  exit 1
fi

# verify the checksum matches
if sha256sum --check "chezmoi_${version}_checksums.txt" --ignore-missing --status; then
  sudo dnf install -y "./chezmoi_${version}_linux_x86_64.rpm"
  echo "Installed chezmoi"
else
  echo "Encountered an error "
  exit 1
fi
```

### `1Password Desktop`

https://support.1password.com/install-linux/#fedora-or-red-hat-enterprise-linux

> NOTE: Releases are signed with GPG Key: 3FEF9748469ADBE15DA7CA80AC2D62742012EA22

Add the key for the 1Password yum repository

```bash
sudo rpm --import https://downloads.1password.com/linux/keys/1password.asc
```

Add the 1Password yum repository

```bash
sudo sh -c 'echo -e "[1password]\nname=1Password Stable Channel\nbaseurl=https://downloads.1password.com/linux/rpm/stable/\$basearch\nenabled=1\ngpgcheck=1\nrepo_gpgcheck=1\ngpgkey=\"https://downloads.1password.com/linux/keys/1password.asc\"" > /etc/yum.repos.d/1password.repo'
```

Install 1Password

```bash
sudo dnf install 1password
```

### `1Password CLI`

https://developer.1password.com/docs/cli/get-started/

```bash
sudo dnf check-update -y 1password-cli && sudo dnf install 1password-cli
```

### Docker

https://docs.docker.com/engine/install/fedora/#set-up-the-repository

Set up repository:

```bash
sudo dnf-3 config-manager --add-repo https://download.docker.com/linux/fedora/docker-ce.repo
```

Install latest version, and verify fingerprint matches: `060A 61C5 1B55 8A7F 742B 77AA C52F EB6B 621E 9F35`

```bash
sudo dnf install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Start Docker Engine (this way this automatically starts in the AppVMs based on this template):

https://forum.qubes-os.org/t/docker-qube/19763/3

```bash
sudo systemctl enable --now docker
```

Verify it works:

```bash
sudo docker run hello-world
```

### `dbeaver-ce`

```bash
curl -LO 'https://dbeaver.io/files/dbeaver-ce-latest-stable.x86_64.rpm'
sudo dnf install -y './dbeaver-ce-latest-stable.x86_64.rpm'
rm 'dbeaver-ce-latest-stable.x86_64.rpm'
```

### `bat-extras`:

```bash
sudo dnf copr enable awood/bat-extras
sudo dnf install bat-extras
```

### `cmus`

```bash
version="2.10.0"
pkg="v${version}.tar.gz"
curl -LO "https://github.com/cmus/cmus/archive/refs/tags/${pkg}"
tar zxpf "$pkg"
cd "cmus-${version}" || exit
./configure
sudo make install
```

### `cmusfm`

NOTE: Currently broken - `libcurl` library is not being found, even when `curl` is installed.

```bash
# Clone
git clone https://github.com/arkq/cmusfm.git ~/projects/cmusfm
cd ~/projects/cmusfm || exit
# install dependencies
sudo dnf install -y libcurl4-openssl-dev libnotify-dev
# configure
autoreconf --install
mkdir build && cd build || exit
../configure --enable-libnotify
# build & install
make && make install
```

### `mullvad`

TODO: Come back to this - first step is timing out

```bash
# Add the Mullvad repository server to dnf
sudo dnf config-manager addrepo --from-repofile=https://repository.mullvad.net/rpm/stable/mullvad.repo

# Install the package
sudo dnf install mullvad-vpn
```

### `signal-desktop`

```bash
sudo dnf config-manager addrepo --from-repofile=https://download.opensuse.org/repositories/network:im:signal/Fedora_42/network:im:signal.repo
sudo dnf install signal-desktop
```

### `electrum-ltc`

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

### `protonmail`

NOTE: This command may fail. May need to directly go to the site, download the file and move it into the TemplateVM.

```bash
version="1.9.0"
pkg="protonmail-desktop-beta.rpm"
curl -sLO "https://proton.me/download/mail/linux/${version}/${pkg}"
sudo dnf install -y "./$pkg"
```

### `protonmail-bridge`

```bash
version="3.21.2-1"
pkg="protonmail-bridge-${version}.x86_64.rpm"
curl -sLO "https://proton.me/download/bridge/$pkg"
sudo dnf install -y "./$pkg"
```

### `terraform-ls`

https://developer.hashicorp.com/terraform/tutorials/aws-get-started/install-cli
https://www.hashicorp.com/en/trust/security
https://developer.hashicorp.com/well-architected-framework/verify-hashicorp-binary

Import GPG Key:

```bash
curl -s https://www.hashicorp.com/.well-known/pgp-key.txt | gpg --import
```

Verify fingerprint is `C874 011F 0AB4 0511 0D02 1055 3436 5D94 72D7 468F`

```bash
gpg --no-default-keyring \
  --keyring /usr/share/keyrings/hashicorp-archive-keyring.gpg \
  --fingerprint
```

Sign the key with my private key to indicate I trust this imported key:

```bash
gpg --sign-key 34365D9472D7468F
```

```bash
version="0.36.5"
pkg="terraform-ls_${version}_linux_amd64.zip"
shasums="terraform-ls_${version}_SHA256SUMS"
sig="${shasums}.sig"
base_url="https://releases.hashicorp.com/terraform-ls"

curl -sL --remote-name-all \
  "${base_url}/${version}/${pkg}" \
  "${base_url}/${version}/${shasums}" \
  "${base_url}/${version}/${sig}"

# Verify signature
if ! gpg --verify --quiet "$sig" "$shasums"; then
  echo "Invalid signature"
  exit 1
fi

# Verify checksums
if ! shasum -a 256 -c $shasums --ignore-missing --quiet; then
  echo "Could not install terraform-ls - verify checksums"
  exit 1
fi

unzip "$pkg" -d tmp
sudo mv tmp/terraform-ls /usr/bin/terraform-ls
rm -rf "$pkg" "$shasums" "$sig" tmp
```

### `typos-lsp`

```bash
latest=$(get_latest_gh_release_tag "tekumara" "typos-lsp")
tgz="typos-lsp-${latest}-x86_64-unknown-linux-gnu.tar.gz"
curl -LO "https://github.com/tekumara/typos-lsp/releases/download/${latest}/$tgz"
mkdir extracted
tar -xzf "$tgz" -C extracted
sudo cp extracted/typos-lsp /usr/bin/typos-lsp
rm -rf extracted "$tgz"
```

### `marksman`

```bash
latest=$(get_latest_gh_release_tag "artempyanykh" "marksman")
curl -LO "https://github.com/artempyanykh/marksman/releases/download/${latest}/marksman-linux-x64"
chmod +x marksman-linux-x64
sudo mv marksman-linux-x64 /usr/bin/marksman
```

### `lua-language-server`

TODO: Figure out why binary isn't able to find dependencies

```bash
latest=$(get_latest_gh_release_tag "LuaLS" "lua-language-server")
base_url="https://github.com/LuaLS/lua-language-server/releases/download/${latest}"
tgz="lua-language-server-${latest}-linux-x64.tar.gz"
curl -LO "$base_url/$tgz"
mkdir extracted
tar -xzf "$tgz" -C extracted
sudo cp ./extracted/bin/lua-language-server /usr/bin/
rm -rf "$tgz" extracted
```

### `tflint`

```bash
latest=$(get_latest_gh_release_tag "terraform-linters" "tflint")
base_url="https://github.com/terraform-linters/tflint/releases/download/${latest}"
zip="tflint_linux_amd64.zip"
checksums="checksums.txt"
pem="checksums.txt.pem"
sig="checksums.txt.keyless.sig"

curl -L --remote-name-all \
  "$base_url/$zip" \
  "$base_url/$checksums" \
  "$base_url/$pem" \
  "$base_url/$sig"

if cosign verify-blob --certificate=checksums.txt.pem --signature=checksums.txt.keyless.sig --certificate-identity-regexp="^https://github.com/terraform-linters/tflint" --certificate-oidc-issuer=https://token.actions.githubusercontent.com checksums.txt; then
  if sha256sum --ignore-missing -c checksums.txt; then
    unzip "$zip"
    sudo cp tflint /usr/bin/
    rm "$zip" "$checksums" "$pem" "$sig" tflint
  else
    echo "Checksum verification failed for tflint"
    exit 1
  fi
else
  echo "Signature verification failed for tflint"
  exit 1
fi
```

### `clojure-lsp`

```bash
latest=$(get_latest_gh_release_tag "clojure-lsp" "clojure-lsp")
base_url="https://github.com/clojure-lsp/clojure-lsp/releases/download/${latest}"
zip="clojure-lsp-native-linux-amd64.zip"
sha="clojure-lsp-native-linux-amd64.zip.sha256"

curl -L --remote-name-all \
  "$base_url/$zip" \
  "$base_url/$sha"

download_sha=$(sha256sum "$zip" | cut -d ' ' -f1)
verified_sha=$(cat "$sha")

if [ "$download_sha" = "$verified_sha" ]; then
  unzip "$zip"
  sudo cp clojure-lsp /usr/bin/
  rm "$zip" "$sha" clojure-lsp
else
  echo "Could not verify clojure-lsp download SHA"
  exit 1
fi
```

### `obsidian`

```bash
version="1.9.10"
pkg="obsidian-${version}.AppImage"
# TODO: Download latest release
# NOTE: When initially syncing vaults, may need to rm -rf ~/vaults/<vault-name> so Obsidian can create a new <vault-name> folder in ~/vaults
curl -LO "https://github.com/obsidianmd/obsidian-releases/releases/download/v${version}/$pkg"
chmod +x "./$pkg"
sudo mv "$pkg" /usr/bin/obsidian
```

### `stylua`

```bash
version="2.1.0"
pkg="stylua-linux-x86_64.zip"
curl -sLO "https://github.com/JohnnyMorganz/StyLua/releases/download/v${version}/${pkg}"
unzip "$pkg"
sudo mv stylua /usr/bin/stylua
rm "$pkg"
```

<!-- ### `phpactor` -->
<!---->
<!-- ```bash -->
<!-- curl -LO "https://github.com/phpactor/phpactor/releases/latest/download/phpactor.phar" -->
<!-- chmod a+x phpactor.phar -->
<!-- sudo mv phpactor.phar /usr/bin/phpactor -->
<!-- ``` -->

### `starship`

```bash
curl -sS https://starship.rs/install.sh | sh -s -- --bin-dir /usr/bin
```

### `ueberzugpp`

> NOTE: Fedora 42 build is not available: https://github.com/jstkdng/ueberzugpp/issues/256

<!-- ```bash -->
<!-- dnf config-manager addrepo --from-repofile=https://download.opensuse.org/repositories/home:justkidding/Fedora_41/home:justkidding.repo -->
<!---->
<!-- dnf install ueberzugpp -->
<!-- ``` -->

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

Create `systemd` service file:

```bash
vim /home/user/monerod.service
```

Insert the following contents:

> NOTE: Should see if symlink from `/usr/local/bin/monerod` to `/home/usr/monero-gui-v0.18.4.1/monerod` is persisted across reboots. This way it is not necessary to hardcode a path to binary in the `monerod.service` file.

```ini
[Unit]
Description=Monero Pruned Node
After=network.target

[Service]
User=user
Group=user

Type=forking
PIDFile=/home/user/.bitmonero/monerod.pid

ExecStart=/home/user/monero-gui-v0.18.4.1/monerod --detach --data-dir=/home/user/.bitmonero \
    --no-igd --pidfile=/home/user/.bitmonero/monerod.pid \
    --log-file=/home/user/.bitmonero/bitmonero.log --p2p-bind-ip=127.0.0.1 \
    --prune-blockchain

Restart=always
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

Start this service on boot:

```bash
sudo vim /rw/config/rc.local
```

Enter contents:

```bash
cp /home/user/monerod.service /lib/systemd/system/
systemctl start monerod.service
```

Make executable:

```bash
sudo chmod +x /rw/config/rc.local
```

Create RPC Action file:

> NOTE: "usrlocal" is not a typo - this is a subdirectory of /rw

```bash
sudo mkdir /rw/usrlocal/etc/qubes-rpc
sudo nano /rw/usrlocal/etc/qubes-rpc/user.monerod
```

Add this line:

```
socat STDIO TCP:localhost:18081
```

Shutdown `monerod-ws`

#### `monero-wallet-ws` setup

Open an `Xfce` terminal in the `monero-wallet-ws` AppVM

Edit the file `/rw/config/rc.local`

```bash
sudo vim /rw/config/rc.local
```

Enter the following:

```bash
socat TCP-LISTEN:18081,fork,bind=127.0.0.1 EXEC:"qrexec-client-vm monerod-ws user.monerod"
```

Make it executable:

```bash
 sudo chmod +x /rw/config/rc.local
```

Shutdown the `monero-wallet-ws` AppVM

#### `dom0` steps

Create file:

```bash
vim /etc/qubes-rpc/policy/user.monerod
```

Add line:

```
monero-wallet-ws monerod-ws allow
```

TODO: Figure out why the service fails, but can run the daemon without issues manually.

### Workaround:

Start both `monero-wallet-ws` and `monerod-ws` AppVMs

Run the following:

```bash
/home/user/monero-gui-v0.18.4.1/monerod --detach --data-dir=/home/user/.bitmonero \
  --no-igd --pidfile=/home/user/.bitmonero/monerod.pid \
  --log-file=/home/user/.bitmonero/bitmonero.log --p2p-bind-ip=127.0.0.1 \
  --prune-blockchain
```

Monitor the process:

```bash
tail -f .bitmonero/bitmonero.log
```

## Software Installation (in `personal` AppVM)

### `JetBrains Mono Nerd Font`

```bash
mkdir -p ~/.local/share/fonts

pkg="JetBrainsMono.tar.xz"

curl -LO "https://github.com/ryanoasis/nerd-fonts/releases/latest/download/${pkg}"

tar -xf "$pkg" -C ~/.local/share/fonts

rm "$pkg"

cd ~ || exit
```

### `chezmoi`-managed dotfiles initialization

```bash
chezmoi init https://github.com/Drew-Daniels/dotfiles --apply
```

### `mise`-managed runtimes

```bash
mise install
```

### `rustup`

Rustup installs binaries into `~`. This means that in order for `rustup` to be used in an AppVM, `rustup` must be installed directly in the AppVM rather than through the TemplateVM.

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

### `cargo-binstall`

```bash
cargo install --locked cargo-binstall
```

### `cargo-update`

```bash
cargo install --locked cargo-update
```

### `tree-sitter-cli`

```bash
cargo binstall tree-sitter-cli
```

### `jless`

```bash
cargo install jless --locked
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

### `viu`

```bash
cargo install --locked viu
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
