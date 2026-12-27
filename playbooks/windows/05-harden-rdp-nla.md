# 05 — Harden Remote Desktop (Require Network Level Authentication)

**Platform:** Windows Server 2012 R2+ / Windows 10 and 11
**Typical severity:** High (Critical if RDP is exposed to the internet)
**Estimated time:** 20–30 minutes per host

## Why it matters

Remote Desktop is one of the most common ways attackers get into a business, usually by guessing or reusing passwords. Network Level Authentication (NLA) makes users prove who they are before a full RDP session is created, which blocks many attacks and reduces exposure to pre-authentication bugs. Combined with TLS and strong encryption, RDP sessions are far harder to intercept or abuse.

## Pre-checks & impact

- **Internet exposure:** First check whether TCP 3389 is reachable from the internet. RDP should be reachable only through a VPN, RD Gateway, or another secured remote-access path.
- **Very old clients:** Clients older than Windows XP SP3 / older non-Microsoft RDP clients (some thin clients) may not support NLA or CredSSP.
- **Account lockouts:** Confirm users know their credentials; NLA prompts before the session starts.
- **MFA:** Where possible, add multi-factor authentication to remote access.

Check current RDP settings:

```powershell
Get-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp' | Select-Object UserAuthentication, SecurityLayer, MinEncryptionLevel
Get-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' | Select-Object fDenyTSConnections
```

## How to fix it

Require NLA, require TLS for the security layer, and set encryption to High:

```powershell
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp' -Name 'UserAuthentication' -Value 1
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp' -Name 'SecurityLayer' -Value 2
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp' -Name 'MinEncryptionLevel' -Value 3
```

**Group Policy equivalent:** Computer Configuration → Administrative Templates → Windows Components → Remote Desktop Services → Remote Desktop Session Host → Security:

- **Require user authentication for remote connections by using Network Level Authentication** → **Enabled**
- **Require use of specific security layer for remote (RDP) connections** → **Enabled**, Security Layer = **SSL**
- **Set client connection encryption level** → **Enabled**, Encryption Level = **High**

If a server does not need Remote Desktop at all, turn it off:

```powershell
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name 'fDenyTSConnections' -Value 1
```

Restrict inbound RDP to management addresses or the VPN subnet with Windows Firewall (replace the example addresses):

```powershell
Set-NetFirewallRule -DisplayGroup 'Remote Desktop' -RemoteAddress '10.10.50.0/24'
```

## How to verify

```powershell
Get-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp' | Select-Object UserAuthentication, SecurityLayer, MinEncryptionLevel
Get-NetFirewallRule -DisplayGroup 'Remote Desktop' | Get-NetFirewallAddressFilter | Select-Object RemoteAddress
```

`UserAuthentication` should be `1`, `SecurityLayer` `2`, and `MinEncryptionLevel` `3`. Connect with Remote Desktop from an admin workstation and confirm the credential prompt appears before the session opens. From outside, confirm TCP 3389 is not reachable.

## Rollback

```powershell
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp' -Name 'UserAuthentication' -Value 0
Set-NetFirewallRule -DisplayGroup 'Remote Desktop' -RemoteAddress 'Any'
```

Only disable NLA temporarily for a confirmed legacy client, and replace that client as soon as possible.
