# Qubes OS

## Templates

### Installation

The default QubesOS Installation uses `fedora-41-xfce`, but they have a more up-to-date version I can use instead:

```
qvm-template install fedora-42-xfce
```

### Configuration

#### Non-Whonix qubes

- Update all AppVMs except for Whonix-related to use this template instead of the `41` template (except for `personal`, which will use a clone of `fedora-42-xfce` since it will be installing less trusted software)
- Create a _cloned_ `fedora-42-xfce` template (`fedora-42-xfce-clone-1`)
- Install all software I want to use in my `personal` qube into this clone template
  - For software that is not available through the updates proxy, I'll need to install them by giving this template network permissions, and then once they are installed into this template, remove network access from this template
  - https://www.qubes-os.org/doc/how-to-install-software/#using-direct-networking
  - Set the `personal` qube to use this as it's TemplateVM (instead of `fedora-42-xfce`, or `fedora-41-xfce`)

#### Whonix-based qubes

- Create a clone of `whonix-workstation-17` (named `whonix-workstation-17-clone-1`) and update `anon-whonix` AppVM to use this template (`anon-whonix` ) to use the clone instead
- `whonix-workstation-17-dvm` will continue using the same `whonix-workstation-17` template, because we likely don't need extraneous dependencies in disposable VMs, especially when they're expected to contain untrusted software in them. The less tools available to these probably the safer.
- Install all software I need into the `whonix-workstation-17-clone-1` template (likely a smaller subset of software than in the `fedora-42-xfce` qube)

#### Recovery

- If I ever break my environment either by installing/uninstalling necessary packages, I can always create a new clone of the `fedora-42-xfce` template and use that as the TemplateVM for all the AppVMs using it.
  - NOTE: This is why I should never install any additional software directly in the `fedora-42-xfce` template

## Clipboard

The default keybinds conflict with the shortcuts used to copy and paste from and to terminal emulators.

`Qube Manager > System > Global Config > Clipboard Shortcuts`

Change `Copy keyboard shortcut` to `Ctrl+Win+C`

Change `Paste keyboard shortcut` to `Ctrl+Win+V`

## Software Installation

In `fedora-42-xfce-clone-1`, start a shell and:

- Install all `fedora` packages that can be installed using the updates proxy first
- Grant the `fedora-42-xfce-clone-1` TemplateVM network access through `sys-firewall` VM
- Install all other software that I expect to use in `personal` AppVM
- Disable network access from the template VM again

### Docker

https://docs.docker.com/engine/install/fedora/#set-up-the-repository

Set up repository:

```console
sudo dnf-3 config-manager --add-repo https://download.docker.com/linux/fedora/docker-ce.repo
```

Install latest version, and verify fingerprint matches: `060A 61C5 1B55 8A7F 742B 77AA C52F EB6B 621E 9F35`

```console
sudo dnf install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Start Docker Engine (this way this automatically starts in the AppVMs based on this template):

https://forum.qubes-os.org/t/docker-qube/19763/3

```console
sudo systemctl enable --now docker
```

Verify it works:

```console
sudo docker run hello-world
```
