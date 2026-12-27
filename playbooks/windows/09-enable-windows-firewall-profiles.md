# 09 — Enable Windows Defender Firewall for All Profiles

**Platform:** Windows Server 2012 R2+ / Windows 10 and 11
**Typical severity:** High
**Estimated time:** 15–30 minutes per host

## Why it matters

The Windows host firewall controls which network connections can reach a computer. When the Domain, Private, or Public profile is turned off, every listening service on that machine is reachable by anything on the network. Keeping all three profiles on limits exposure if one device on the network is compromised.

## Pre-checks & impact

- **Required inbound traffic:** Applications such as backup agents, monitoring agents, database servers, or line-of-business services may need specific inbound rules. With the firewall on and default inbound blocking, that traffic is allowed only if a rule exists.
- **Group Policy:** Domain environments often manage firewall profiles through Group Policy, which overrides local changes.
- **Remote management:** Make sure management tools (RDP, WinRM, your RMM agent) have the inbound rules they need before enabling the firewall remotely.

Review profiles and recent blocked connections:

```powershell
Get-NetFirewallProfile | Select-Object Name, Enabled, DefaultInboundAction, DefaultOutboundAction
```

## How to fix it

Turn on all three profiles and keep the default behavior of blocking unsolicited inbound connections:

```powershell
Set-NetFirewallProfile -Profile Domain, Private, Public -Enabled True -DefaultInboundAction Block -DefaultOutboundAction Allow
```

**Group Policy equivalent:** Computer Configuration → Administrative Templates → Network → Network Connections → Windows Defender Firewall → **Domain Profile**, **Private Profile**, and **Public Profile** → **Windows Defender Firewall: Protect all network connections** → **Enabled**.

If an application stops working, add a narrow allow rule instead of turning the firewall off (example for a line-of-business app on TCP 8443 from the internal subnet):

```powershell
New-NetFirewallRule -DisplayName 'LOB App 8443' -Direction Inbound -Protocol TCP -LocalPort 8443 -RemoteAddress '10.10.0.0/16' -Action Allow -Profile Domain, Private
```

## How to verify

```powershell
Get-NetFirewallProfile | Select-Object Name, Enabled, DefaultInboundAction
netsh advfirewall show allprofiles state
```

All three profiles should show `Enabled: True` / `State ON`. Confirm business applications, backups, monitoring, and remote management still work.

## Rollback

If a profile must be turned off temporarily for troubleshooting, turn it back on as soon as testing is finished:

```powershell
Set-NetFirewallProfile -Profile Domain, Private, Public -Enabled True
```

To undo a rule you added:

```powershell
Remove-NetFirewallRule -DisplayName 'LOB App 8443'
```
