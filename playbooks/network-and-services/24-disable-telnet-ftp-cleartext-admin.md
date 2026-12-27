# 24 — Disable Telnet and FTP Clear-Text Administration

**Platform:** Linux and Windows servers, network devices, printers, NAS appliances
**Typical severity:** High
**Estimated time:** 20–45 minutes per device

## Why it matters

Telnet and FTP send usernames, passwords, and data in clear text. Anyone who can observe network traffic can capture administrator credentials and reuse them. Replacing them with encrypted alternatives such as SSH, SFTP, or HTTPS protects logins and file transfers.

## Pre-checks & impact

- **Legacy workflows:** Old scripts, scanners, manufacturing devices, or business partners may upload files over FTP. Identify them and plan a move to SFTP or FTPS.
- **Network devices:** Some older switches or appliances only offer Telnet. Restrict access until they can be replaced or upgraded.
- **Firewall rules:** SFTP uses TCP 22; FTPS uses TCP 21 plus a passive port range.

Find Telnet and FTP services:

```bash
sudo ss -tulpn | grep -E ':(21|23)\b'
```

```powershell
Get-Service -Name Telnet, FTPSVC -ErrorAction SilentlyContinue | Select-Object Name, Status, StartType
Get-WindowsFeature -Name Telnet-Server, Web-Ftp-Server -ErrorAction SilentlyContinue
```

## How to fix it

**Linux** — stop and disable Telnet and FTP services:

```bash
sudo systemctl disable --now telnet.socket inetd 2>/dev/null
sudo systemctl disable --now vsftpd proftpd pure-ftpd 2>/dev/null
```

Use SSH/SFTP instead. To give a file-transfer account SFTP-only access, add to `/etc/ssh/sshd_config`:

```text
Match User transferuser
    ChrootDirectory /srv/sftp/transferuser
    ForceCommand internal-sftp
    AllowTcpForwarding no
    X11Forwarding no
```

```bash
sudo sshd -t && sudo systemctl reload sshd
```

**Windows** — remove Telnet Server and, if FTP is not required, the FTP Server role:

```powershell
Uninstall-WindowsFeature -Name Telnet-Server
Uninstall-WindowsFeature -Name Web-Ftp-Server
```

If FTP must remain temporarily on IIS, require SSL for FTP in **FTP SSL Settings** → **Require SSL connections**, and restrict access by IP.

**Network devices (Cisco IOS-style example)** — allow only SSH on management lines and disable Telnet:

```text
configure terminal
ip ssh version 2
line vty 0 15
 transport input ssh
end
write memory
```

Block TCP 21 and 23 at the perimeter and between network segments where these services are not needed.

## How to verify

```bash
sudo ss -tulpn | grep -E ':(21|23)\b'
```

```powershell
Get-Service -Name Telnet, FTPSVC -ErrorAction SilentlyContinue | Select-Object Name, Status, StartType
```

No Telnet or FTP listeners should remain (unless a documented FTPS exception exists). From an admin workstation, confirm the ports are closed:

```bash
nc -vz server.example.com 23
nc -vz server.example.com 21
ssh transferuser@server.example.com
```

## Rollback

Re-enable a service only temporarily for a confirmed legacy dependency, restrict it to specific source addresses, and set a date to retire it:

```bash
sudo systemctl enable --now vsftpd
```
