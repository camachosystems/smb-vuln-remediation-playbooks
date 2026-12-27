# 07 — Fix Unquoted Service Paths

**Platform:** Windows Server 2012 R2+ / Windows 10 and 11
**Typical severity:** Medium to High (depends on the service account)
**Estimated time:** 10–20 minutes per service

## Why it matters

When a Windows service runs a program whose path contains spaces and is not wrapped in quotes, Windows may try to run the wrong file first. For example, for `C:\Program Files\Vendor App\service.exe`, Windows also tries `C:\Program.exe`. If a local user can place a file there, they can run their own code with the service's permissions, often SYSTEM.

## Pre-checks & impact

- **Service account:** Findings matter most for services running as LocalSystem or another privileged account.
- **Vendor support:** Some vendors ship unquoted paths. Check whether a vendor update fixes it, and keep a copy of the original path.
- **Service restart:** Changing the path takes effect the next time the service starts. Restart during a maintenance window.

Find unquoted service paths that contain spaces:

```powershell
Get-CimInstance -ClassName Win32_Service | Where-Object { $_.PathName -and -not $_.PathName.StartsWith('"') -and $_.PathName -match '^(.+?\.exe)' -and $Matches[1] -match '\s' } | Select-Object Name, StartName, PathName | Format-List
```

## How to fix it

Quote the executable path in the service's `ImagePath`, keeping any arguments outside the quotes. Example for a service whose path is `C:\Program Files\Vendor App\service.exe -run`:

```powershell
$svc = 'VendorService'
Get-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\$svc" -Name 'ImagePath' | Select-Object ImagePath
Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\$svc" -Name 'ImagePath' -Value '"C:\Program Files\Vendor App\service.exe" -run'
```

Or from **Command Prompt** with `sc.exe` (note the required space after `=`, and the backslash-escaped quotes):

```bat
sc.exe config VendorService binPath= "\"C:\Program Files\Vendor App\service.exe\" -run"
```

Restart the service during a maintenance window:

```powershell
Restart-Service -Name 'VendorService'
```

Also check that non-administrators cannot write to the folders Windows checks along the path (for example `C:\` and `C:\Program Files`).

## How to verify

```powershell
Get-CimInstance -ClassName Win32_Service -Filter "Name='VendorService'" | Select-Object Name, State, PathName
Get-CimInstance -ClassName Win32_Service | Where-Object { $_.PathName -and -not $_.PathName.StartsWith('"') -and $_.PathName -match '^(.+?\.exe)' -and $Matches[1] -match '\s' } | Select-Object Name, PathName
```

The service `PathName` should start with a quote, the service should be `Running`, and the second command should no longer list it.

## Rollback

Restore the original `ImagePath` value you recorded before the change, then restart the service:

```powershell
Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\VendorService" -Name 'ImagePath' -Value 'C:\Program Files\Vendor App\service.exe -run'
Restart-Service -Name 'VendorService'
```
