# 16 — Harden sudoers Permissions and Rules

**Platform:** Linux (all distributions using `sudo`)
**Typical severity:** High
**Estimated time:** 20–40 minutes per host

## Why it matters

The `sudo` configuration decides who can run commands as root. If `/etc/sudoers` or files in `/etc/sudoers.d/` can be edited by non-administrators, a regular user can grant themselves full root access. Overly broad rules, such as allowing a user to run any command without a password, create the same risk.

## Pre-checks & impact

- **Always edit with `visudo`**, which checks syntax before saving. A broken sudoers file can stop everyone from using `sudo`.
- **Keep a root session open** (console or an existing root shell) while making changes.
- **Automation accounts:** Review service accounts that use passwordless sudo and limit them to the specific commands they need.

Check ownership, permissions, and syntax:

```bash
sudo ls -l /etc/sudoers
sudo ls -l /etc/sudoers.d/
sudo visudo -c
```

Review who has sudo rights:

```bash
sudo grep -Ev '^\s*(#|$)' /etc/sudoers
sudo grep -REv '^\s*(#|$)' /etc/sudoers.d/
```

## How to fix it

Set correct ownership and permissions (`0440`, owned by `root`):

```bash
sudo chown root:root /etc/sudoers
sudo chmod 0440 /etc/sudoers
sudo chown root:root /etc/sudoers.d /etc/sudoers.d/*
sudo chmod 0750 /etc/sudoers.d
sudo chmod 0440 /etc/sudoers.d/*
```

Review rules with `sudo visudo` (and `sudo visudo -f /etc/sudoers.d/FILENAME` for drop-ins):

- Remove rules for users or groups that no longer need admin rights.
- Replace broad `NOPASSWD: ALL` rules with the specific commands an account needs.
- Avoid allowing commands that can spawn a shell (editors, `less`, `find -exec`, interpreters) unless intended.

Example of a limited rule for a backup account:

```text
backupsvc ALL=(root) NOPASSWD: /usr/bin/rsync
```

## How to verify

```bash
sudo ls -l /etc/sudoers
sudo ls -l /etc/sudoers.d/
sudo visudo -c
sudo -l -U username
```

`/etc/sudoers` and drop-in files should show `-r--r-----` and `root root`, `visudo -c` should report `parsed OK`, and each account should have only the rights it needs.

## Rollback

Restore permissions recorded earlier if a specific application required different ones (rare), or restore a backup copy:

```bash
sudo cp -a /etc/sudoers.bak /etc/sudoers
sudo visudo -c
```

Create the backup before editing: `sudo cp -a /etc/sudoers /etc/sudoers.bak`.
