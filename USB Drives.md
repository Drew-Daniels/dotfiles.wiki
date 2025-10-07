# Mounting

Locate the block device:

```bash
lsblk
```

Optionally list the FileSystem Type (`exfat`, `vfat`, `ext4`, etc.) by adding the `-f` flag:

```bash
lsblk -f
```

Create the mount directory:

```bash
sudo mkdir /mnt/usb-drive
```

Mount the drive (specifically, a partition) to this directory:

```bash
sudo mount /dev/sda2 /mnt/usb-drive
```

Access the files:

```bash
cd /mtn/usb-drive || exit
```

# Unmounting

```bash
sudo unmount /mnt/usb-drive
```

## Mounting - With `udisksctl`

List devices (E.g., `/dev/sda`)

```bash
udisksctl status
```

Mount a block device partition:

```bash
udisksctl mount /dev/sda2
```

Unmount a block device partition:

```bash
udisksctl unmount /dev/sda2
```

# Formatting

https://linuxvox.com/blog/linux-usb-stick-format/

Example of formatting a USB partition, and giving it a persistent label of `SANDISK-USB`, instead of whatever it was before, or a default value.

```bash
sudo mkfs.fat -F 32 /dev/sda1 -n 'SANDISK-USB'
```

# Changing Device Label

Unmount the device:

```bash
udisksctl unmount -b /dev/sdb1
```

Update the label (assuming device is formatted as `exFAT`)

```bash
sudo tune.exfat -L 'MusicSSD' /dev/sdb
```
