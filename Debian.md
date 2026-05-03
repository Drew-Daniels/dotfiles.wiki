# User Setup

During desktop setup, specify a `root` user password.

After logging in, add my non-root local user (E.g., `drew`) to `/etc/sudoers` file:

```bash
su
# <Enter 'root' user password>
adduser drew sudo
exit

# Restart computer so it picks up these changes.
systemctl reboot
```
Install chezmoi and git:

```bash
sudo apt install -y git curl
sh -c "$(curl -fsLS get.chezmoi.io)" -- -b /usr/local/bin
```

Download and install dotfiles. The pre-hook bootstraps Homebrew/mise/Python/Ansible, then an Ansible playbook installs all packages and dev environment dependencies:

```bash
chezmoi init https://github.com/Drew-Daniels/dotfiles --apply
systemctl reboot
```

Package lists are defined in `~/.local/share/chezmoi/ansible/roles/packages/vars/debian.yml`.

# Maintenance

Some packages have to be manually updated outside of package managers like, `apt`. To update them run:

```bash
chezmoi cd
./.debian-upgrade.sh
```
