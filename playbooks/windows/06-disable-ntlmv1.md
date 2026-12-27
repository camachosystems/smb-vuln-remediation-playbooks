# 06 — Disable NTLMv1 and LM Authentication

**Platform:** Windows Server 2012 R2+ / Windows 10 and 11
**Typical severity:** High
**Estimated time:** 30–60 minutes (plus auditing time)

## Why it matters

NTLMv1 and LM are older Windows authentication methods whose responses can be captured and cracked or relayed by an attacker on the network. If a machine still accepts them, one captured login can lead to compromised accounts. Requiring NTLMv2 (and preferring Kerberos) removes this weak link.

## Pre-checks & impact

- **Legacy systems:** Old NAS devices, printers, Linux/Samba systems with old configurations, and legacy applications may only support NTLMv1 or LM.
- **Audit first:** Enable NTLM auditing on domain controllers and review the logs before enforcing.
- **Domain-wide setting:** `LmCompatibilityLevel` is normally controlled by Group Policy across the domain.

Enable and review NTLM auditing on domain controllers (Group Policy: Computer Configuration → Windows Settings → Security Settings → Local Policies → Security Options → **Network security: Restrict NTLM: Audit NTLM authentication in this domain** → **Enable all**), then check the log:

```powershell
Get-WinEvent -LogName 'Microsoft-Windows-NTLM/Operational' -MaxEvents 100 | Select-Object TimeCreated, Id, Message | Format-List
```

Check the current level:

```powershell
Get-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa' -Name 'LmCompatibilityLevel' -ErrorAction SilentlyContinue
```

## How to fix it

**Group Policy:** Computer Configuration → Windows Settings → Security Settings → Local Policies → Security Options → **Network security: LAN Manager authentication level** → **Send NTLMv2 response only. Refuse LM & NTLM**.

**Registry equivalent** (value `5` = send NTLMv2 only, refuse LM and NTLMv1):

```powershell
New-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa' -Name 'LmCompatibilityLevel' -PropertyType DWord -Value 5 -Force | Out-Null
```

Stop storing the weak LM hash of passwords:

```powershell
New-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa' -Name 'NoLMHash' -PropertyType DWord -Value 1 -Force | Out-Null
```

Group Policy equivalent: **Network security: Do not store LAN Manager hash value on next password change** → **Enabled**.

## How to verify

```powershell
Get-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa' | Select-Object LmCompatibilityLevel, NoLMHash
```

Both values should be as set (`LmCompatibilityLevel` = `5`, `NoLMHash` = `1`). After enforcement, review the NTLM operational log and application logs for authentication failures from legacy devices, and confirm file shares, printing, and line-of-business apps still work.

## Rollback

```powershell
New-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa' -Name 'LmCompatibilityLevel' -PropertyType DWord -Value 3 -Force | Out-Null
```

Value `3` still sends NTLMv2 only but does not refuse NTLMv1 from clients. If Group Policy controls the setting, change **Network security: LAN Manager authentication level** there instead and run `gpupdate /force`.
