# Pre-Vault Sync

```bash
cd ~/vaults || exit
rm -rf personal work # ...
```

Move onto remote sync steps

# Vault Sync

- Launch Obsidian
- Choose to sync from remote vaults
- Set destination folder for each local vault to `~/vaults`

# Post-Vault Sync

```bash
chezmoi apply # all-overwrite
```
