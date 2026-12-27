# 14 — Enable Automatic Security Updates

**Platform:** Linux (Debian/Ubuntu: `unattended-upgrades`; RHEL/Rocky/Alma: `dnf-automatic`)
**Typical severity:** Medium
**Estimated time:** 15–30 minutes per host

## Why it matters

Most breaches of internet-facing servers exploit vulnerabilities that already have a patch available. If security updates depend on someone remembering to run them, servers can stay exposed for weeks. Automatic security updates close those gaps quickly and consistently.

## Pre-checks & impact

- **Change control:** Some production systems require updates to be tested first. For those, enable automatic download and alerting, and apply updates in a maintenance window.
- **Reboots:** Kernel and library updates may need a reboot. Decide whether automatic reboots are allowed and when.
- **Third-party repositories:** Decide whether vendor repositories should be included.
- **Service restarts:** Package updates can restart services.

Check pending security updates:

```bash
sudo apt update && apt list --upgradable
```

```bash
sudo dnf updateinfo list security
```

## How to fix it

**Debian / Ubuntu**

```bash
sudo apt install -y unattended-upgrades apt-listchanges
sudo dpkg-reconfigure -f noninteractive unattended-upgrades
```

Make sure `/etc/apt/apt.conf.d/20auto-upgrades` contains:

```text
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

Review which origins are allowed in `/etc/apt/apt.conf.d/50unattended-upgrades` (security origins are enabled by default). To allow automatic reboots at a set time, add:

```text
Unattended-Upgrade::Automatic-Reboot "true";
Unattended-Upgrade::Automatic-Reboot-Time "03:00";
```

**RHEL / Rocky Linux / AlmaLinux**

```bash
sudo dnf install -y dnf-automatic
sudo sed -i 's/^upgrade_type = .*/upgrade_type = security/' /etc/dnf/automatic.conf
sudo sed -i 's/^apply_updates = .*/apply_updates = yes/' /etc/dnf/automatic.conf
sudo systemctl enable --now dnf-automatic-install.timer
```

## How to verify

**Debian / Ubuntu**

```bash
cat /etc/apt/apt.conf.d/20auto-upgrades
sudo unattended-upgrade --dry-run --debug
systemctl status unattended-upgrades --no-pager
```

**RHEL / Rocky Linux / AlmaLinux**

```bash
systemctl list-timers | grep dnf-automatic
grep -E '^(upgrade_type|apply_updates)' /etc/dnf/automatic.conf
sudo dnf updateinfo list security
```

The timers should be active, and over the following days the list of pending security updates should stay short.

## Rollback

```bash
sudo systemctl disable --now unattended-upgrades
```

```bash
sudo sed -i 's/^APT::Periodic::Unattended-Upgrade .*/APT::Periodic::Unattended-Upgrade "0";/' /etc/apt/apt.conf.d/20auto-upgrades
```

```bash
sudo systemctl disable --now dnf-automatic-install.timer
```
