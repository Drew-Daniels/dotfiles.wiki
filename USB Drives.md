# Mounting

Locate the block device:

```bash
lsblk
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
