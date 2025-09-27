# Links

> TODO: Email PikaPods to increase storage limit: https://docs.pikapods.com/faq#account-limits
> TODO: Set env vars to enable Last.FM Integration

[`PikaPods` SFTP Documentation](https://docs.pikapods.com/manage/files#accessing-pod-files-using-sftp)
[`rclone` SFTP Documentation](https://rclone.org/sftp/)

# Pre-Sync

> TODO: Determine what is generating files prefixed with `._` - either `rsync` or `streamrip`

```bash
sudo rm -rf /mnt/usb-drive/**/._*
```

# Syncing to PikaPods

```bash
rclone copy --verbose --progress --exclude='.**' /run/media/drew/MusicSSD/ pikapods-navidrome:music/

# NOTE: 'sync' deletes any files in 'target' not in 'source'
# rclone sync --verbose --progress --exclude='.**' /run/media/drew/MusicSSD/ pikapods-navidrome:music/
```
