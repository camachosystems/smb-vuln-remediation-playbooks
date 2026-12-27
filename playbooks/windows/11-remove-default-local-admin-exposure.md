# 11 — Remove Default and Shared Local Administrator Exposure

**Platform:** Windows Server 2012 R2+ / Windows 10 and 11
**Typical severity:** High
**Estimated time:** 30–60 minutes per site

## Why it matters

The built-in Administrator account is well known, and many environments use the same local administrator password on every computer. If one machine is compromised, an attacker can reuse that password to log in to every other machine. Unique passwords, a disabled or renamed built-in account where appropriate, and a disabled Guest account stop this kind of lateral movement.

## Pre-checks & impact

- **Dependencies:** Some legacy applications, scheduled tasks, services, or imaging processes use the local Administrator or Guest account. Identify them first.
- **Break-glass access:** Keep a documented emergency access method before disabling accounts.
- **Password management:** Plan how unique local admin passwords will be stored and rotated, for example with Windows LAPS (built into current Windows versions) or an enterprise password vault.
- **Domain controllers:** The built-in Administrator on domain controllers is the domain Administrator; handle it under domain account procedures.

Inventory local accounts and local Administrators group membership:

```powershell
Get-LocalUser | Select-Object Name, Enabled, PasswordRequired, PasswordLastSet, LastLogon
Get-LocalGroupMember -Group 'Administrators'
```

## How to fix it

Disable the Guest account:

```powershell
Disable-LocalUser -Name 'Guest'
```

Set a strong, unique password for the local administrator account (you will be prompted; the password is not shown or stored in the command):

```powershell
Set-LocalUser -Name 'Administrator' -Password (Read-Host -AsSecureString 'New unique local admin password')
```

Rename the built-in Administrator account to reduce targeting by name (optional, per policy):

```powershell
Rename-LocalUser -Name 'Administrator' -NewName 'LocalOpsAdmin'
```

Where workstations do not need the built-in account enabled for support, disable it (Group Policy: **Accounts: Administrator account status** → **Disabled**):

```powershell
Disable-LocalUser -Name 'Administrator'
```

For ongoing unique passwords, configure Windows LAPS through Group Policy or Intune so each device gets its own automatically rotated local administrator password.

Remove unexpected members from the local Administrators group (replace the example name):

```powershell
Remove-LocalGroupMember -Group 'Administrators' -Member 'EXAMPLE\FormerTech'
```

## How to verify

```powershell
Get-LocalUser | Select-Object Name, Enabled, PasswordLastSet
Get-LocalGroupMember -Group 'Administrators'
```

Guest should be disabled, local administrator passwords should be unique (or managed by LAPS), and the Administrators group should contain only approved accounts. A credentialed rescan should no longer report default or shared local administrator findings.

## Rollback

```powershell
Enable-LocalUser -Name 'Administrator'
Rename-LocalUser -Name 'LocalOpsAdmin' -NewName 'Administrator'
```

Re-enable Guest only if a documented business requirement exists, and restrict where it can log on.
