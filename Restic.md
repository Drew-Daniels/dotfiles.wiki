# TODO:

- [ ] Look into running `restic` on an automatic schedule, and configuring it to run as a user without `root` privileges:
  - https://www.tomsquest.com/blog/2024/12/backup-restic-setup/
  - https://restic.readthedocs.io/en/stable/080_examples.html#backing-up-your-system-without-running-restic-as-root

# Backup Strategy

Arch Desktop backups are stored in S3, and `restic` is configured to automatically upload backups using these environment variables:

```conf
RESTIC_REPOSITORY=s3:s3.<region>.amazonaws.com/<bucket-name>
RESTIC_PASSWORD=<repository-password>
AWS_ACCESS_KEY_ID=<aws-access-key-id>
AWS_SECRET_ACCESS_KEY=<aws-secret-access-key>
```

## Backup Folders

The following folders are backed up:

`~/.config/restic/includes.txt`:

```
/etc
/home
/root
/opt
/usr
```

The following folders are excluded:

`~/.config/restic/excludes.txt`:

```
**/.cache
**/.local
```

## Backing up

Dry-run:

```bash
restic backup \
  --exclude-file="$HOME/.config/restic/exclude.txt" \
  --include-file="$HOME/.config/restic/include.txt" \
  --dry-run \
  -vv
```

Uploads backup snapshot to S3:

```bash
restic backup \
  --exclude-file="$HOME/.config/restic/exclude.txt" \
  --include-file="$HOME/.config/restic/include.txt" \
  -vv
```

# Restoring from a Backup

Get a list of all snapshots:

```bash
restic snapshots
```

List all the files contained within snapshot with `<snapshot-id>` (Ex., `123`) :

```bash
restic ls 123
```

Restore backup:

```bash
restic restore 123 --target /tmp/restored-backup
```
