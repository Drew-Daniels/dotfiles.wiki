# TODO

- [ ] Configure `git-lfs` on NixOS: https://wiki.nixos.org/wiki/Git
  > NOTE: However, do not let `home-manager` manage `gitconfig`, since this needs to be managed using `chezmoi`

# Setup

```bash
curl --silent --location --remote-name-all \
  https://channels.nixos.org/nixos-24.11/latest-nixos-plasma6-x86_64-linux.iso.sha256 \
  https://channels.nixos.org/nixos-24.11/latest-nixos-plasma6-x86_64-linux.iso
```

# Updating

```console
nix-update
```

# Rebuilding

```console
nix-switch
```

# Reboot

```console
systemctl reboot
```

# Garbage Collection

Remove all generations but the current one with:

```console
sudo nix-collect-garbage -d
```

Remove all user-specific generations (i.e., `home-manager` profiles)

```console
nix-collect-garbage -d
```

# Rebuild

To ensure that the previous generations no longer display in the boot loader menu when rebooting, run either: `nix-switch` or `nix-boot` (utility functions for running `nixos-rebuild --switch` or `nixos-rebuild boot`)

[Reference](https://discourse.nixos.org/t/why-doesnt-nix-collect-garbage-remove-old-generations-from-efi-menu/17592/2?u=drew-daniels)
