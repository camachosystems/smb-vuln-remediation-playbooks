# 02 — Disable Legacy TLS 1.0/1.1 and SSL 2.0/3.0

**Platform:** Windows Server 2012 R2+ / Windows 10 and 11
**Typical severity:** Medium to High
**Estimated time:** 30–60 minutes per host (plus a reboot and testing)

## Why it matters

TLS 1.0, TLS 1.1, and SSL are outdated encryption protocols with known weaknesses. Scanners, PCI DSS assessments, and cyber insurance questionnaires routinely flag them. Disabling them means data sent to and from the server is protected with modern TLS 1.2 or TLS 1.3.

## Pre-checks & impact

- **Old clients and applications:** Legacy browsers, older Java/.NET applications, old printers, scanners, and line-of-business software may only support TLS 1.0/1.1. Check application vendor requirements first.
- **Check what is actually negotiated:** Review server logs or capture traffic during normal business hours to see whether any client still uses TLS 1.0/1.1.
- **Reboot required:** Schannel reads these settings at startup.
- **Pilot first:** Apply to a test server or a small pilot group before production.

Current state of the protocol registry keys:

```powershell
Get-ChildItem 'HKLM:\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols' -Recurse | ForEach-Object { $k = Get-ItemProperty $_.PSPath; [PSCustomObject]@{ Key = $_.Name; Enabled = $k.Enabled; DisabledByDefault = $k.DisabledByDefault } } | Format-Table -AutoSize
```

## How to fix it

Disable SSL 2.0, SSL 3.0, TLS 1.0, and TLS 1.1 for both the server and client roles, and make sure TLS 1.2 is enabled:

```powershell
$base = 'HKLM:\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols'
foreach ($proto in 'SSL 2.0', 'SSL 3.0', 'TLS 1.0', 'TLS 1.1') { foreach ($role in 'Server', 'Client') { $key = Join-Path (Join-Path $base $proto) $role; New-Item -Path $key -Force | Out-Null; New-ItemProperty -Path $key -Name 'Enabled' -PropertyType DWord -Value 0 -Force | Out-Null; New-ItemProperty -Path $key -Name 'DisabledByDefault' -PropertyType DWord -Value 1 -Force | Out-Null } }
foreach ($role in 'Server', 'Client') { $key = Join-Path (Join-Path $base 'TLS 1.2') $role; New-Item -Path $key -Force | Out-Null; New-ItemProperty -Path $key -Name 'Enabled' -PropertyType DWord -Value 1 -Force | Out-Null; New-ItemProperty -Path $key -Name 'DisabledByDefault' -PropertyType DWord -Value 0 -Force | Out-Null }
```

Make .NET Framework applications use strong TLS defaults instead of the OS defaults they were built with:

```powershell
foreach ($key in 'HKLM:\SOFTWARE\Microsoft\.NETFramework\v4.0.30319', 'HKLM:\SOFTWARE\WOW6432Node\Microsoft\.NETFramework\v4.0.30319', 'HKLM:\SOFTWARE\Microsoft\.NETFramework\v2.0.50727', 'HKLM:\SOFTWARE\WOW6432Node\Microsoft\.NETFramework\v2.0.50727') { New-Item -Path $key -Force | Out-Null; New-ItemProperty -Path $key -Name 'SchUseStrongCrypto' -PropertyType DWord -Value 1 -Force | Out-Null; New-ItemProperty -Path $key -Name 'SystemDefaultTlsVersions' -PropertyType DWord -Value 1 -Force | Out-Null }
```

Restart the server. For fleets, apply the same registry values with Group Policy Preferences or your RMM.

## How to verify

```powershell
Get-ChildItem 'HKLM:\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols' -Recurse | ForEach-Object { $k = Get-ItemProperty $_.PSPath; [PSCustomObject]@{ Key = $_.Name; Enabled = $k.Enabled; DisabledByDefault = $k.DisabledByDefault } } | Format-Table -AutoSize
```

From a Linux or admin workstation with OpenSSL, confirm the legacy protocols are refused and TLS 1.2 works:

```bash
openssl s_client -connect server.example.com:443 -tls1
openssl s_client -connect server.example.com:443 -tls1_1
openssl s_client -connect server.example.com:443 -tls1_2
```

The TLS 1.0 and TLS 1.1 attempts should fail the handshake; TLS 1.2 should succeed. A rescan should no longer list TLS 1.0/1.1 or SSL.

## Rollback

Re-enable a legacy protocol only if a business-critical legacy system requires it, and plan to upgrade or replace that system.

```powershell
$base = 'HKLM:\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols'
foreach ($role in 'Server', 'Client') { $key = Join-Path (Join-Path $base 'TLS 1.0') $role; Set-ItemProperty -Path $key -Name 'Enabled' -Value 1; Set-ItemProperty -Path $key -Name 'DisabledByDefault' -Value 0 }
```

Restart the server after rolling back.
