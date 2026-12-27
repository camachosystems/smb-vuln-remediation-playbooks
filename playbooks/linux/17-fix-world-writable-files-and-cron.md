# 17 — Fix World-Writable Files, Directories, and Cron Jobs

**Platform:** Linux (all distributions)
**Typical severity:** Medium to High
**Estimated time:** 30–60 minutes per host

## Why it matters

A world-writable file can be changed by any user on the system. If that file is a script, configuration file, or scheduled job run by root, any user can change what root executes and take over the server. World-writable directories without the sticky bit also let users delete or replace other users' files.

## Pre-checks & impact

- **Expected exceptions:** Temporary directories such as `/tmp`, `/var/tmp`, and `/dev/shm` are world-writable by design but should have the sticky bit (`t`) set. Some application upload or spool folders are intentionally writable.
- **Application behavior:** Removing write access can break applications that rely on it. Check the owner and purpose of each file first.
- **Record before changing:** Save the list with permissions so you can restore if needed.

Find world-writable files (excluding symbolic links):

```bash
sudo find / -xdev -type f -perm -0002 -exec ls -l {} \; 2>/dev/null | sudo tee /root/world-writable-files.txt
```

Find world-writable directories without the sticky bit:

```bash
sudo find / -xdev -type d -perm -0002 ! -perm -1000 -exec ls -ld {} \; 2>/dev/null
```

Review cron files and permissions:

```bash
sudo ls -la /etc/crontab /etc/cron.d /etc/cron.hourly /etc/cron.daily /etc/cron.weekly /etc/cron.monthly /var/spool/cron 2>/dev/null
```

Check whether any cron job runs a script that is world-writable:

```bash
sudo grep -REv '^\s*(#|$)' /etc/crontab /etc/cron.d 2>/dev/null
```

## How to fix it

Remove world-write permission from files that should not be writable by everyone:

```bash
sudo chmod o-w /path/to/file
```

For directories that must stay shared (like `/tmp`), set the sticky bit so users can only delete their own files:

```bash
sudo chmod +t /path/to/shared-directory
```

Secure cron files and directories (owned by root, not writable by group or others):

```bash
sudo chown root:root /etc/crontab /etc/cron.d /etc/cron.hourly /etc/cron.daily /etc/cron.weekly /etc/cron.monthly
sudo chmod 0600 /etc/crontab
sudo chmod 0700 /etc/cron.hourly /etc/cron.daily /etc/cron.weekly /etc/cron.monthly
sudo chmod 0755 /etc/cron.d
sudo chmod 0600 /etc/cron.d/*
```

Make sure scripts run by cron are owned by root and not writable by other users:

```bash
sudo chown root:root /path/to/cron-script.sh
sudo chmod 0755 /path/to/cron-script.sh
```

## How to verify

```bash
sudo find / -xdev -type f -perm -0002 -exec ls -l {} \; 2>/dev/null
sudo find / -xdev -type d -perm -0002 ! -perm -1000 -exec ls -ld {} \; 2>/dev/null
sudo ls -la /etc/crontab /etc/cron.d
```

Only expected exceptions should remain. Confirm scheduled jobs still run by checking their output or logs (`journalctl -u cron` on Debian/Ubuntu or `journalctl -u crond` on RHEL-family systems).

## Rollback

Restore the original permissions from the saved list, for example:

```bash
sudo chmod o+w /path/to/file
```
