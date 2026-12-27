# 15 — Disable Unused Network Services

**Platform:** Linux (systemd-based distributions)
**Typical severity:** Medium
**Estimated time:** 20–40 minutes per host

## Why it matters

Every service listening on the network is a potential way in. Servers often ship with or accumulate services that nobody uses, such as print servers, discovery daemons, or old RPC services. Stopping and disabling unused services reduces the attack surface and the number of packages that need patching.

## Pre-checks & impact

- **Know what each service does** before disabling it. Check with the application owner.
- **Dependencies:** Some services are required by others (for example `rpcbind` for NFS).
- **Common candidates on servers:** `cups` (printing), `avahi-daemon` (mDNS discovery), `rpcbind` (if NFS is not used), legacy `telnet`, `rsh`, `tftp`, and unused web or database servers.

List listening ports and the processes behind them:

```bash
sudo ss -tulpn
```

List enabled services:

```bash
systemctl list-unit-files --type=service --state=enabled
```

## How to fix it

Identify the service behind a listening port, then stop and disable it. Example for CUPS on a server that does not print:

```bash
sudo systemctl status cups --no-pager
sudo systemctl disable --now cups cups-browsed
```

Example for Avahi on a server that does not need local discovery:

```bash
sudo systemctl disable --now avahi-daemon avahi-daemon.socket
```

Example for rpcbind when NFS is not used:

```bash
sudo systemctl disable --now rpcbind rpcbind.socket
```

If a service is needed only locally, keep it running but bind it to localhost instead of disabling it (see playbook 19 for databases).

Optionally remove packages that are no longer needed:

```bash
sudo apt purge -y cups
```

```bash
sudo dnf remove -y cups
```

## How to verify

```bash
sudo ss -tulpn
systemctl list-units --type=service --state=running
```

Only expected ports and services should appear. Confirm applications, backups, and monitoring still work, and rescan the host to confirm the unused services are no longer reported.

## Rollback

```bash
sudo systemctl enable --now cups
```

Replace `cups` with the service you disabled.
