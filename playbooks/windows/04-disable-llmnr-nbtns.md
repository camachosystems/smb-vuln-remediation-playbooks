# 04 — Disable LLMNR and NetBIOS Name Service (NBT-NS)

**Platform:** Windows Server 2012 R2+ / Windows 10 and 11
**Typical severity:** Medium to High
**Estimated time:** 20–40 minutes (Group Policy rollout)

## Why it matters

When DNS cannot resolve a name, Windows asks every machine on the local network using LLMNR and NBT-NS. Any device can answer, including an attacker, who can then collect password hashes from the victim. Turning off these fallback protocols removes one of the easiest ways to capture credentials on an internal network.

## Pre-checks & impact

- **Name resolution without DNS:** Networks that rely on broadcast name resolution (no DNS, or very old applications using NetBIOS names) may lose the ability to find hosts by short name. Confirm DNS is working and correctly configured first.
- **Legacy applications:** Some old software uses NetBIOS names for file or print sharing.
- **Scope:** LLMNR is controlled by a single policy. NBT-NS is set per network adapter (or by DHCP option 001).

Check current NBT-NS state per adapter:

```powershell
Get-CimInstance -ClassName Win32_NetworkAdapterConfiguration | Where-Object { $_.IPEnabled } | Select-Object Description, TcpipNetbiosOptions
```

`TcpipNetbiosOptions`: `0` = use DHCP setting (default), `1` = enabled, `2` = disabled.

## How to fix it

**Disable LLMNR with Group Policy:** Computer Configuration → Administrative Templates → Network → DNS Client → **Turn off multicast name resolution** → **Enabled**.

Registry equivalent:

```powershell
New-Item -Path 'HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient' -Force | Out-Null
New-ItemProperty -Path 'HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient' -Name 'EnableMulticast' -PropertyType DWord -Value 0 -Force | Out-Null
```

**Disable NBT-NS on all IP-enabled adapters:**

```powershell
Get-CimInstance -ClassName Win32_NetworkAdapterConfiguration | Where-Object { $_.IPEnabled } | ForEach-Object { Invoke-CimMethod -InputObject $_ -MethodName SetTcpipNetbios -Arguments @{ TcpipNetbiosOptions = [uint32]2 } }
```

For DHCP-managed clients, you can also set DHCP scope option **001 Microsoft Disable Netbios Option** to `0x2`.

## How to verify

```powershell
Get-ItemProperty -Path 'HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient' -Name 'EnableMulticast'
Get-CimInstance -ClassName Win32_NetworkAdapterConfiguration | Where-Object { $_.IPEnabled } | Select-Object Description, TcpipNetbiosOptions
```

`EnableMulticast` should be `0`, and `TcpipNetbiosOptions` should be `2` on each adapter. On the network, a packet capture filtered for UDP 5355 (LLMNR) and UDP 137 (NBT-NS) from the host should show no queries after the change. Test file shares and printing by name.

## Rollback

```powershell
Remove-ItemProperty -Path 'HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient' -Name 'EnableMulticast'
Get-CimInstance -ClassName Win32_NetworkAdapterConfiguration | Where-Object { $_.IPEnabled } | ForEach-Object { Invoke-CimMethod -InputObject $_ -MethodName SetTcpipNetbios -Arguments @{ TcpipNetbiosOptions = [uint32]0 } }
```

If LLMNR was disabled by Group Policy, set **Turn off multicast name resolution** back to **Not Configured** and run `gpupdate /force`.
