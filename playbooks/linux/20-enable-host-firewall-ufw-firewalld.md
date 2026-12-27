# 20 — Enable the Host Firewall (UFW or firewalld)

**Platform:** Linux (Ubuntu/Debian: UFW; RHEL/Rocky/Alma: firewalld)
**Typical severity:** Medium to High
**Estimated time:** 20–40 minutes per host

## Why it matters

A host firewall controls which incoming connections a server accepts. Without one, every listening service is reachable from any network the server is connected to. A default-deny inbound policy means only the services you choose, such as SSH and HTTPS, are exposed, and only to the sources you allow.

## Pre-checks & impact

- **Do not lock yourself out:** Allow SSH from your management addresses **before** enabling the firewall, especially on remote servers.
- **List required services:** Web (80/443), mail, database ports used by application servers, monitoring agents, and backup agents.
- **Cloud firewalls:** Cloud security groups are an additional layer; keep the host firewall enabled as well.
- **Console access:** Have console access available in case of a mistake.

Check current status and listening services:

```bash
sudo ss -tulpn
sudo ufw status verbose
sudo firewall-cmd --state; sudo firewall-cmd --list-all
```

## How to fix it

**UFW (Ubuntu / Debian)**

```bash
sudo apt install -y ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 10.10.50.0/24 to any port 22 proto tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
```

Allow a database port only from an application server:

```bash
sudo ufw allow from 10.10.20.30 to any port 5432 proto tcp
```

**firewalld (RHEL / Rocky / AlmaLinux)**

```bash
sudo systemctl enable --now firewalld
sudo firewall-cmd --set-default-zone=public
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="10.10.50.0/24" service name="ssh" accept'
sudo firewall-cmd --reload
```

If SSH is allowed for everyone by default in the zone, remove the general SSH allowance after confirming the restricted rule works:

```bash
sudo firewall-cmd --permanent --remove-service=ssh
sudo firewall-cmd --reload
```

## How to verify

```bash
sudo ufw status verbose
```

```bash
sudo firewall-cmd --list-all
```

Open a **new** SSH session to confirm management access still works, then confirm websites and applications respond. From an unapproved host, confirm other ports are blocked.

## Rollback

```bash
sudo ufw disable
```

```bash
sudo systemctl stop firewalld
```

If you are locked out, use console access to disable the firewall, then fix the rules before enabling it again.
