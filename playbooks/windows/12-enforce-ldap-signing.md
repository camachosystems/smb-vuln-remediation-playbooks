# 12 — Enforce LDAP Signing and Channel Binding on Domain Controllers

**Platform:** Windows Server domain controllers (2016+)
**Typical severity:** High
**Estimated time:** 1–2 hours (including audit period)

## Why it matters

LDAP is how applications and devices look up and change information in Active Directory. If LDAP traffic is not signed, an attacker on the network can relay or alter directory requests, which can lead to privilege escalation. Requiring LDAP signing and channel binding ensures directory requests come from legitimate clients and have not been tampered with.

## Pre-checks & impact

- **Unsigned LDAP clients:** Older applications, appliances, Linux/NAS devices doing LDAP binds, and scripts that use simple (clear-text) LDAP binds without TLS will stop working once signing is required.
- **Audit first:** Microsoft recommends reviewing Event ID 2887 (daily summary of unsigned binds) and enabling Event ID 2889 (details including client IP and user) before enforcing.
- **LDAPS:** Simple binds should use LDAPS (TCP 636) or StartTLS.

Enable detailed LDAP logging (16 LDAP Interface Events = 2) and review events:

```powershell
New-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\NTDS\Diagnostics' -Name '16 LDAP Interface Events' -PropertyType DWord -Value 2 -Force | Out-Null
Get-WinEvent -FilterHashtable @{ LogName = 'Directory Service'; Id = 2887, 2888, 2889 } -MaxEvents 100 | Select-Object TimeCreated, Id, Message | Format-List
```

## How to fix it

**Group Policy (preferred):** On the Default Domain Controllers Policy, go to Computer Configuration → Windows Settings → Security Settings → Local Policies → Security Options:

- **Domain controller: LDAP server signing requirements** → **Require signing**

For clients, on the Default Domain Policy:

- **Network security: LDAP client signing requirements** → **Require signing**

**Registry equivalents:**

```powershell
New-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\NTDS\Parameters' -Name 'LDAPServerIntegrity' -PropertyType DWord -Value 2 -Force | Out-Null
New-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\LDAP' -Name 'LDAPClientIntegrity' -PropertyType DWord -Value 2 -Force | Out-Null
```

Require LDAP channel binding on domain controllers (`2` = Always):

```powershell
New-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\NTDS\Parameters' -Name 'LdapEnforceChannelBinding' -PropertyType DWord -Value 2 -Force | Out-Null
```

Apply to every domain controller. Group Policy settings take effect at the next policy refresh; registry changes to these values generally apply without a reboot, but confirm with the verification steps.

## How to verify

```powershell
Get-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\NTDS\Parameters' | Select-Object LDAPServerIntegrity, LdapEnforceChannelBinding
Get-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\LDAP' | Select-Object LDAPClientIntegrity
Get-WinEvent -FilterHashtable @{ LogName = 'Directory Service'; Id = 2888 } -MaxEvents 20 | Select-Object TimeCreated, Id, Message | Format-List
```

`LDAPServerIntegrity` and `LDAPClientIntegrity` should be `2`, and `LdapEnforceChannelBinding` should be `2`. Event ID 2888 records rejected unsigned binds; investigate any listed clients. Confirm line-of-business applications, printers, and Wi-Fi/VPN appliances that use LDAP still authenticate.

## Rollback

```powershell
New-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\NTDS\Parameters' -Name 'LDAPServerIntegrity' -PropertyType DWord -Value 1 -Force | Out-Null
New-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\NTDS\Parameters' -Name 'LdapEnforceChannelBinding' -PropertyType DWord -Value 1 -Force | Out-Null
```

Value `1` returns to negotiate signing / channel binding when supported. If Group Policy sets these values, change the policy instead and run `gpupdate /force`.
