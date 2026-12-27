# 01 — Disable SMBv1 (Server and Client)

**Platform:** Windows Server 2012 R2+ / Windows 10 and 11
**Typical severity:** High
**Estimated time:** 15–30 minutes per host (plus a reboot)

## Why it matters

SMBv1 is the original, decades-old version of the Windows file-sharing protocol. It lacks modern protections and was the protocol abused by worms such as WannaCry and NotPetya. Turning it off removes a well-known way for malware to spread between machines on the same network.

## Pre-checks & impact

- **Legacy devices:** Very old NAS appliances, multifunction printers/scanners that "scan to folder", Windows XP/Server 2003 systems, and some industrial or medical devices only speak SMBv1. List them before you change anything.
- **Audit first:** Turn on SMBv1 auditing and watch for a few days to see which clients still connect with SMBv1.
- **Reboot:** Removing the SMBv1 feature requires a restart.
- **Windows versions:** Windows 10 version 1709+ and Windows Server 2019+ do not install SMBv1 by default, but it may have been re-enabled or carried over from an upgrade.

Audit SMBv1 usage on the server:

```powershell
Set-SmbServerConfiguration -AuditSmb1Access $true -Force
Get-WinEvent -LogName Microsoft-Windows-SMBServer/Audit -MaxEvents 50 | Where-Object { $_.Id -eq 3000 } | Format-List TimeCreated, Message
```

## How to fix it

Disable SMBv1 on the SMB **server** (file sharing) side:

```powershell
Set-SmbServerConfiguration -EnableSMB1Protocol $false -Force
```

Disable SMBv1 on the SMB **client** side:

```powershell
Set-SmbClientConfiguration -EnableSMB1Protocol $false -Force
sc.exe config lanmanworkstation depend= bowser/mrxsmb20/nsi
sc.exe config mrxsmb10 start= disabled
```

Remove the SMBv1 feature entirely (Windows client and server with Desktop Experience):

```powershell
Disable-WindowsOptionalFeature -Online -FeatureName SMB1Protocol -NoRestart
```

On Windows Server, you can also use:

```powershell
Remove-WindowsFeature -Name FS-SMB1
```

For many machines, deploy through Group Policy Preferences (Registry) or your RMM:

- `HKLM\SYSTEM\CurrentControlSet\Services\LanmanServer\Parameters` → `SMB1` = `0` (DWORD)
- `HKLM\SYSTEM\CurrentControlSet\Services\mrxsmb10` → `Start` = `4` (DWORD)

Restart the computer to complete the change.

## How to verify

```powershell
Get-SmbServerConfiguration | Select-Object EnableSMB1Protocol
Get-SmbClientConfiguration | Select-Object EnableSMB1Protocol
Get-WindowsOptionalFeature -Online -FeatureName SMB1Protocol* | Select-Object FeatureName, State
```

`EnableSMB1Protocol` should be `False`, and the optional feature state should be `Disabled` (or the feature absent). From another host, a rescan should no longer report SMBv1 support on TCP 445.

## Rollback

If a confirmed legacy device still needs SMBv1 and cannot be replaced or upgraded yet, re-enable it only on the specific server that device uses, isolate that device on its own VLAN, and record the exception.

```powershell
Enable-WindowsOptionalFeature -Online -FeatureName SMB1Protocol -NoRestart
Set-SmbServerConfiguration -EnableSMB1Protocol $true -Force
Set-SmbClientConfiguration -EnableSMB1Protocol $true -Force
sc.exe config mrxsmb10 start= system
```

Restart after rolling back.
