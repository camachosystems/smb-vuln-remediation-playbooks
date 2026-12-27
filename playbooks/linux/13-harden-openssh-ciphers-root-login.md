# 13 — Harden OpenSSH (Root Login, Weak Algorithms)

**Platform:** Linux (Debian/Ubuntu, RHEL/Rocky/Alma, SUSE) running OpenSSH
**Typical severity:** Medium to High
**Estimated time:** 20–30 minutes per host

## Why it matters

SSH is the main remote administration door on Linux servers. Allowing direct root login, password logins, or outdated encryption algorithms makes brute-force attacks and traffic downgrade attacks easier. Tightening SSH settings keeps remote administration limited to approved users and modern encryption.

## Pre-checks & impact

- **Keep your current session open.** Open a second SSH session to test changes before closing the first one, so a mistake cannot lock you out.
- **Automation and keys:** Confirm administrators and automation tools log in with SSH keys before disabling password authentication.
- **Root login:** If scripts or backup tools log in directly as root, switch them to a dedicated account with `sudo`.
- **Legacy clients:** Very old SSH clients may not support modern algorithms. Check vendor requirements for appliances that connect over SSH/SFTP.
- **Drop-in files:** On many distributions, files in `/etc/ssh/sshd_config.d/` are read first and can override `/etc/ssh/sshd_config`.

Show the effective settings:

```bash
sudo sshd -T | grep -Ei '^(permitrootlogin|passwordauthentication|pubkeyauthentication|ciphers|macs|kexalgorithms|maxauthtries|x11forwarding) '
```

## How to fix it

Back up the configuration, then create a hardening drop-in:

```bash
sudo cp -a /etc/ssh/sshd_config /etc/ssh/sshd_config.bak.$(date +%F)
sudo mkdir -p /etc/ssh/sshd_config.d
```

Create `/etc/ssh/sshd_config.d/00-hardening.conf` with:

```text
PermitRootLogin no
PubkeyAuthentication yes
MaxAuthTries 4
X11Forwarding no
LoginGraceTime 60
KexAlgorithms curve25519-sha256,curve25519-sha256@libssh.org,diffie-hellman-group16-sha512,diffie-hellman-group18-sha512,diffie-hellman-group-exchange-sha256
Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com,aes128-gcm@openssh.com,aes256-ctr,aes192-ctr,aes128-ctr
MACs hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com,umac-128-etm@openssh.com
```

Make sure `/etc/ssh/sshd_config` contains `Include /etc/ssh/sshd_config.d/*.conf` near the top (default on current Debian, Ubuntu, and RHEL releases). If the distribution does not support drop-ins, add the lines directly to `/etc/ssh/sshd_config`.

Once key-based login is confirmed working for every admin, disable password authentication by adding this line to the same file:

```text
PasswordAuthentication no
```

Validate the configuration, then reload SSH:

```bash
sudo sshd -t && sudo systemctl reload sshd
```

On Debian/Ubuntu the service is usually named `ssh`:

```bash
sudo sshd -t && sudo systemctl reload ssh
```

## How to verify

```bash
sudo sshd -T | grep -Ei '^(permitrootlogin|passwordauthentication|ciphers|macs|kexalgorithms) '
ssh -Q cipher
```

`permitrootlogin` should be `no`. From another machine, confirm an admin can log in with a key and that root login is refused:

```bash
ssh adminuser@server.example.com 'echo ok'
ssh root@server.example.com
ssh -vv adminuser@server.example.com exit 2>&1 | grep -E 'kex: algorithm|cipher:'
```

A rescan should no longer report weak SSH algorithms or permitted root login.

## Rollback

```bash
sudo rm -f /etc/ssh/sshd_config.d/00-hardening.conf
sudo sshd -t && sudo systemctl reload sshd
```

Or restore the backup:

```bash
sudo cp -a /etc/ssh/sshd_config.bak.YYYY-MM-DD /etc/ssh/sshd_config
sudo sshd -t && sudo systemctl reload sshd
```
