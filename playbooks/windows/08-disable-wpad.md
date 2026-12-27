# 08 — Disable WPAD (Web Proxy Auto-Discovery)

**Platform:** Windows 10 version 1809+ / Windows Server 2019+
**Typical severity:** Medium
**Estimated time:** 15–30 minutes

## Why it matters

WPAD lets Windows automatically find proxy settings by looking up the name "wpad" on the network. If no legitimate WPAD server exists, an attacker on the same network can answer that lookup and route the user's web traffic through their own machine. Disabling WPAD where it is not needed removes this interception opportunity.

## Pre-checks & impact

- **Proxy auto-configuration in use:** If the organization distributes proxy settings with a PAC file through WPAD, do **not** disable WPAD. Configure the proxy or PAC URL explicitly instead.
- **Two settings are involved:** Microsoft documents `DisableWpad` for WinHTTP, and notes that WPAD should also be turned off in Windows proxy settings because browsers and third-party apps may use those settings.
- **Manual proxy:** After disabling WPAD, any required proxy must be configured manually or by policy.

Check whether a WPAD host exists in DNS and review current proxy settings:

```powershell
Resolve-DnsName -Name 'wpad' -ErrorAction SilentlyContinue
Get-ItemProperty -Path 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Internet Settings\WinHttp' -Name 'DisableWpad' -ErrorAction SilentlyContinue
Get-ItemProperty -Path 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings' | Select-Object AutoDetect, AutoConfigURL, ProxyEnable, ProxyServer
```

## How to fix it

Disable WPAD for WinHTTP (computer-wide):

```powershell
New-Item -Path 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Internet Settings\WinHttp' -Force | Out-Null
New-ItemProperty -Path 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Internet Settings\WinHttp' -Name 'DisableWpad' -PropertyType DWord -Value 1 -Force | Out-Null
```

Turn off **Automatically detect settings** for the current user (equivalent to clearing it under Settings → Network & internet → Proxy):

```powershell
Set-ItemProperty -Path 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings' -Name 'AutoDetect' -Value 0
```

For all users, deploy both settings with Group Policy Preferences (Registry), targeting the computer setting to computers and the user setting to users. Optionally, add a DNS entry or DHCP reservation strategy that prevents rogue WPAD registrations, and block untrusted WPAD responses at the network layer.

Restart the computer so WinHTTP picks up the change.

## How to verify

```powershell
Get-ItemProperty -Path 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Internet Settings\WinHttp' -Name 'DisableWpad'
Get-ItemProperty -Path 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings' -Name 'AutoDetect'
```

`DisableWpad` should be `1` and `AutoDetect` should be `0`. Confirm web browsing and required applications still connect, and that a packet capture shows no WPAD lookups from the host after reconnecting to the network.

## Rollback

```powershell
Remove-ItemProperty -Path 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Internet Settings\WinHttp' -Name 'DisableWpad'
Set-ItemProperty -Path 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings' -Name 'AutoDetect' -Value 1
```

Restart after rolling back.
