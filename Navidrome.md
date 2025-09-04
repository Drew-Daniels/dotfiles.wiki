# Pre-Sync

```bash
sudo rm -rf /mnt/usb-drive/**/._*
```

# Syncing to PikaPods

```bash
rclone sync --verbose --progress --exclude=.** /mnt/usb-drive/ pikapods-navidrome:music/
```
