---
title: Copying and Synchronising Files with rsync
description: Use rsync to copy files locally or over SSH, preview changes, exclude files and mirror a directory.
weight: 2
categories: [tutorial]
tags: [rsync, linux, ssh, backup, file-transfer]
---

## Overview

`rsync` copies files and directories locally or between computers. On later runs, it normally skips files whose size and modification time have not changed. You can preview changes before copying and optionally remove destination files that no longer exist in the source.

**Prerequisites:** a terminal and `rsync` installed on both computers for remote transfers. For SSH transfers, you also need SSH access and permission to read the source and write to the destination. Replace the example paths, username and host with your own.

On Debian or Ubuntu, install rsync with:

```bash
sudo apt update
sudo apt install rsync
```

## 1. Copy a directory locally

Create a destination, then preview the copy:

```bash
mkdir -p "$HOME/backup"
rsync -avhn "$HOME/Documents/" "$HOME/backup/"
```

The options are:

- `-a`: archive mode; copies recursively and preserves attributes such as timestamps, permissions and symbolic links where possible.
- `-v`: list files being processed.
- `-h`: display numbers in a human-readable format.
- `-n`: dry run; show what would happen without changing files.

If the preview looks right, remove `-n` to copy:

```bash
rsync -avh "$HOME/Documents/" "$HOME/backup/"
```

The trailing slash on `Documents/` copies its **contents** into `backup/`. Without it, `Documents` itself is copied inside `backup/`. This distinction also matters when using `--delete`.

## 2. Copy over SSH

Create the destination directory on the server first, then preview and run the transfer from your local computer:

```bash
ssh user@example.com 'mkdir -p ~/backup'
rsync -avhn "$HOME/Documents/" user@example.com:~/backup/
rsync -avh "$HOME/Documents/" user@example.com:~/backup/
```

Reverse the source and destination to download instead:

```bash
rsync -avhn user@example.com:~/backup/ "$HOME/backup/"
rsync -avh user@example.com:~/backup/ "$HOME/backup/"
```

For a non-default SSH port, add `-e 'ssh -p 2222'` to the rsync command. SSH handles authentication and encrypts the transfer.

## 3. Exclude files

Use `--exclude` to skip matching files or directories. For example:

```bash
rsync -avhn --exclude='*.tmp' --exclude='node_modules/' "$HOME/Documents/" "$HOME/backup/"
```

After checking the preview, remove `-n` to run it. The quotes prevent the local shell from expanding the patterns. Excluded files already at the destination are normally left alone, even with `--delete`.

## 4. Mirror a directory

By default rsync leaves extra destination files alone. To make the destination match the source, add `--delete`:

```bash
rsync -avhn --delete "$HOME/Documents/" "$HOME/backup/"
```

{{% callout warning %}}
`--delete` removes files from the destination if they are absent from the source. Check the paths and every deletion in the dry-run output before running the command without `-n`.
{{% /callout %}}

Once the preview is correct:

```bash
rsync -avh --delete "$HOME/Documents/" "$HOME/backup/"
```

## Notes

- Archive mode does not include ACLs, extended attributes or hard-link preservation by default. Ownership and group preservation also depend on permissions and the destination filesystem.
- A mirror is not a versioned backup: overwrites and deletions can propagate. Keep separate backups if you need to recover older files.
- Add `--progress` to see per-file transfer progress. For all options, see `man rsync` or the [rsync manual](https://download.samba.org/pub/rsync/rsync.1).
