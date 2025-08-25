# `Xterm` notes

- To scroll in console history, press `Fn+s` to enter Scroll Lock mode and then use the up and down arrow keys to scroll through history.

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

Install `vim` for initial edits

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

```sh
pkg install sway swayidle swaylock-effects alacritty dmenu-wayland dmenu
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

#### Base Dependencies

```bash
pkg install \
  mise \
  chezmoi \
  neovim \
  strawberry-1.2.12
```

#### Extraneous Dependencies
