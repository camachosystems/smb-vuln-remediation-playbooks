# 10 — Disable Unencrypted WinRM (HTTP / AllowUnencrypted)

**Platform:** Windows Server 2012 R2+ / Windows 10 and 11
**Typical severity:** Medium to High
**Estimated time:** 30–45 minutes per host

## Why it matters

Windows Remote Management (WinRM) lets administrators run commands remotely. If WinRM allows unencrypted traffic or listens on plain HTTP (TCP 5985), management commands and data can be exposed or tampered with on the network. Requiring HTTPS and refusing unencrypted traffic keeps remote administration protected.

## Pre-checks & impact

- **Management tools:** RMM tools, monitoring, PowerShell remoting scripts, and automation may use WinRM over HTTP. Confirm which tools connect and whether they support HTTPS (TCP 5986).
- **Certificate:** An HTTPS listener needs a server certificate whose name matches the host, issued by a CA the management clients trust.
- **Group Policy:** WinRM settings are often controlled by Group Policy (Windows Remote Management / WinRM service settings).
- **Do not lock yourself out:** Keep console or another remote access path available while changing listeners.

Review the current WinRM configuration and listeners:

```powershell
winrm get winrm/config/service
winrm enumerate winrm/config/listener
```

## How to fix it

Refuse unencrypted WinRM traffic for the service and the client:

```powershell
Set-Item -Path WSMan:\localhost\Service\AllowUnencrypted -Value $false
Set-Item -Path WSMan:\localhost\Client\AllowUnencrypted -Value $false
```

Create an HTTPS listener using a certificate already installed in the Local Machine store (replace the thumbprint):

```powershell
New-Item -Path WSMan:\localhost\Listener -Transport HTTPS -Address * -CertificateThumbPrint 'PASTE_CERT_THUMBPRINT_HERE' -Force
```

Find available certificate thumbprints:

```powershell
Get-ChildItem -Path Cert:\LocalMachine\My | Select-Object Subject, DnsNameList, NotAfter, Thumbprint
```

Allow inbound HTTPS WinRM and, once management tools use HTTPS, remove the HTTP listener:

```powershell
New-NetFirewallRule -DisplayName 'WinRM HTTPS 5986' -Direction Inbound -Protocol TCP -LocalPort 5986 -Action Allow -Profile Domain, Private
Get-ChildItem -Path WSMan:\localhost\Listener | Where-Object { $_.Keys -contains 'Transport=HTTP' } | Remove-Item -Recurse
```

## How to verify

```powershell
winrm get winrm/config/service
winrm enumerate winrm/config/listener
Get-NetTCPConnection -State Listen | Where-Object { $_.LocalPort -in 5985, 5986 } | Select-Object LocalAddress, LocalPort
```

`AllowUnencrypted` should be `false`, only an HTTPS listener should be listed, and only TCP 5986 should be listening. Test a remote PowerShell session over SSL:

```powershell
Test-WSMan -ComputerName server01.example.com -UseSSL
```

## Rollback

Re-create the HTTP listener and allow the previous behavior only if a management tool cannot yet use HTTPS:

```powershell
New-Item -Path WSMan:\localhost\Listener -Transport HTTP -Address * -Force
```
