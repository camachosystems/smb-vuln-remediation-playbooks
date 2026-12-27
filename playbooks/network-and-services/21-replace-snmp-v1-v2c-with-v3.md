# 21 — Replace SNMP v1/v2c with SNMPv3

**Platform:** Network devices, printers, UPS units, Linux and Windows hosts with SNMP enabled
**Typical severity:** High (Critical when default communities such as "public" or "private" are used)
**Estimated time:** 30–60 minutes per device or monitoring change

## Why it matters

SNMP is used by monitoring tools to collect information from network devices, printers, and servers. Versions 1 and 2c send their community string (a shared password) in clear text, and default community strings like "public" are widely known. Anyone who learns the community string can read device details, and with write access can change device settings. SNMPv3 adds authentication and encryption.

## Pre-checks & impact

- **Monitoring support:** Confirm the monitoring platform supports SNMPv3 with authentication and privacy (authPriv).
- **Device support:** Some older printers or appliances only support v1/v2c. Plan to restrict or replace them.
- **Inventory:** List every device using SNMP and every monitoring server that polls it.
- **Change window:** Changing SNMP settings can interrupt monitoring and alerting until the monitoring tool is updated.

Check whether SNMP v1/v2c responds (from an authorized admin workstation, with permission):

```bash
snmpwalk -v2c -c public 10.10.10.1 sysDescr.0
```

## How to fix it

**Linux (Net-SNMP)** — create an SNMPv3 read-only user (you will be prompted for passphrases), then remove v1/v2c community lines from `/etc/snmp/snmpd.conf`:

```bash
sudo systemctl stop snmpd
sudo net-snmp-create-v3-user -ro -a SHA-256 -x AES monitorv3
sudo systemctl start snmpd
```

Restrict the SNMP agent to localhost or the management network in `/etc/snmp/snmpd.conf`, for example:

```text
agentAddress udp:10.10.10.20:161
```

**Windows** — remove SNMP community strings and permitted managers through the SNMP Service properties, or remove the SNMP feature if it is not needed:

```powershell
Get-WindowsFeature -Name SNMP-Service
Get-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\SNMP\Parameters\ValidCommunities' -ErrorAction SilentlyContinue
```

```powershell
Uninstall-WindowsFeature -Name SNMP-Service
```

On Windows clients, use `Get-WindowsOptionalFeature -Online -FeatureName SNMP` and `Disable-WindowsOptionalFeature -Online -FeatureName SNMP`.

**Network devices (Cisco IOS-style example)** — configure an SNMPv3 group and user with authentication and privacy, then remove v1/v2c communities:

```text
configure terminal
snmp-server group MONITOR-GRP v3 priv
snmp-server user monitorv3 MONITOR-GRP v3 auth sha AUTH-PASSPHRASE priv aes 128 PRIV-PASSPHRASE
snmp-server view MONITOR-VIEW iso included
no snmp-server community public
no snmp-server community private
end
write memory
```

Use strong, unique passphrases in place of the placeholders. Syntax varies by vendor and firmware; check the vendor documentation for printers, firewalls, and other appliances.

Update the monitoring platform to poll each device with SNMPv3 (authPriv).

## How to verify

```bash
snmpwalk -v2c -c public 10.10.10.1 sysDescr.0
snmpwalk -v3 -l authPriv -u monitorv3 -a SHA-256 -A 'AUTH-PASSPHRASE' -x AES -X 'PRIV-PASSPHRASE' 10.10.10.1 sysDescr.0
```

The v2c query should time out or be refused, and the SNMPv3 query should return the device description. Confirm monitoring dashboards and alerts are updating.

## Rollback

If monitoring breaks, temporarily restore a v2c community with a long random value, restricted by an access list to the monitoring server only, while you fix SNMPv3 support. Remove it again once SNMPv3 works.
