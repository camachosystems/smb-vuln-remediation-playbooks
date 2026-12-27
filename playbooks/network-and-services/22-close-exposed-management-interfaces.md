# 22 — Close Exposed Management Interfaces

**Platform:** Firewalls, routers, switches, hypervisors, IPMI/iLO/iDRAC, admin web consoles
**Typical severity:** High to Critical
**Estimated time:** 30–90 minutes per site

## Why it matters

Management interfaces are the control panels for firewalls, switches, servers, and remote server hardware (IPMI, iLO, iDRAC). If they are reachable from the internet or from general user networks, attackers can try default passwords, exploit known vulnerabilities, or brute-force logins. Keeping management access on a dedicated management network or VPN greatly reduces this risk.

## Pre-checks & impact

- **Inventory first:** List all management interfaces and how administrators currently reach them.
- **Alternative access:** Make sure administrators have VPN or management-network access before restricting interfaces, and keep console or out-of-band access available.
- **Remote management needs:** Managed service providers and monitoring tools may need specific source addresses allowed.
- **Default credentials:** Change any default administrator passwords on management interfaces.

From an external, authorized vantage point, check which management ports respond on public IPs (common examples: 22, 23, 443, 3389, 5900, 5985/5986, 623, 8080, 8443, 8291, 9090):

```bash
nmap -Pn -p 22,23,80,443,3389,5900,5985,5986,623,8080,8443,8291,9090 203.0.113.10
```

Only scan systems you own or are authorized to test.

## How to fix it

1. **Move management to a dedicated network:** Place management interfaces on a management VLAN that user devices cannot reach.
2. **Require VPN for remote administration:** Allow management access from outside only through a VPN or a secured remote-access gateway.
3. **Restrict by source address:** Limit management access to administrator workstations, jump hosts, or the MSP's management addresses.

Example firewall rule logic (vendor syntax varies):

```text
Allow: source = Management VLAN / VPN pool, destination = device management IP, ports = management ports
Deny:  source = any, destination = device management IP, ports = management ports
```

4. **Disable unused management services:** Turn off HTTP management (use HTTPS), Telnet (use SSH), and unused vendor remote-management features.
5. **Harden the interface itself:** Change default credentials, enable MFA where supported, keep firmware up to date, and set idle timeouts.

On Linux hosts, restrict SSH to management sources with the host firewall (see playbook 20). On Windows, restrict RDP with firewall rules (see playbook 05).

## How to verify

Repeat the external check from an authorized outside vantage point:

```bash
nmap -Pn -p 22,23,80,443,3389,5900,5985,5986,623,8080,8443,8291,9090 203.0.113.10
```

Management ports should be closed or filtered from the internet and from user networks. Confirm administrators can still reach each interface through the VPN or management network.

## Rollback

If administrators lose access, use console or out-of-band access to restore the previous rule temporarily, then correct the allowed sources and reapply the restriction.
