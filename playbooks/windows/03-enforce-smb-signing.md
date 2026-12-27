# 03 — Enforce SMB Signing

**Platform:** Windows Server 2012 R2+ / Windows 10 and 11
**Typical severity:** Medium
**Estimated time:** 20–40 minutes (Group Policy rollout)

## Why it matters

SMB signing adds a digital signature to each file-sharing message so it cannot be altered in transit. Without required signing, an attacker on the network can relay or tamper with SMB authentication, which is a common path to privilege escalation inside a domain. Requiring signing closes that relay path.

## Pre-checks & impact

- **Third-party SMB clients and servers:** Some NAS devices, multifunction printers, Linux Samba servers, and legacy appliances do not support SMB signing. Connections to or from them will fail once signing is required.
- **Performance:** Signing adds a small CPU overhead, which is negligible on modern hardware.
- **Both sides:** Signing is negotiated. If either side requires it, both must support it.
- **Domain controllers:** Windows Server 2025 and Windows 11 24H2 require SMB signing by default. Domain controllers should always require it.

Check the current setting:

```powershell
Get-SmbServerConfiguration | Select-Object RequireSecuritySignature, EnableSecuritySignature
Get-SmbClientConfiguration | Select-Object RequireSecuritySignature, EnableSecuritySignature
```

## How to fix it

**Preferred: Group Policy** (Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → Security Options):

- **Microsoft network server: Digitally sign communications (always)** → **Enabled**
- **Microsoft network client: Digitally sign communications (always)** → **Enabled**

**Local / scripted equivalent** (useful for standalone servers or RMM deployment):

```powershell
Set-SmbServerConfiguration -RequireSecuritySignature $true -Force
Set-SmbClientConfiguration -RequireSecuritySignature $true -Force
```

Registry equivalents:

- `HKLM\SYSTEM\CurrentControlSet\Services\LanmanServer\Parameters` → `RequireSecuritySignature` = `1` (DWORD)
- `HKLM\SYSTEM\CurrentControlSet\Services\LanmanWorkstation\Parameters` → `RequireSecuritySignature` = `1` (DWORD)

Note: settings applied locally can be overwritten later by Group Policy.

## How to verify

```powershell
Get-SmbServerConfiguration | Select-Object RequireSecuritySignature
Get-SmbClientConfiguration | Select-Object RequireSecuritySignature
gpresult /h C:\Temp\gpresult.html
```

Both `RequireSecuritySignature` values should be `True`. Test access to file shares, mapped drives, SYSVOL/NETLOGON, and any NAS or printer shares from a workstation.

## Rollback

```powershell
Set-SmbServerConfiguration -RequireSecuritySignature $false -Force
Set-SmbClientConfiguration -RequireSecuritySignature $false -Force
```

If the setting came from Group Policy, set the two policies back to **Disabled** or **Not Configured** and run `gpupdate /force`.
