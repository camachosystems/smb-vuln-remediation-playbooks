# SMB Vulnerability Remediation Playbooks

A free, practical playbook library for **MSPs** and **internal IT teams** fixing the most common recurring vulnerability findings on Windows, Linux, and network devices.

Each playbook explains the finding in plain English, lists what to check before making a change, gives copy-paste-ready PowerShell, Bash, or configuration steps, shows how to verify the fix, and explains how to roll it back if a legacy system depends on the old behavior.

## Playbook Index

The full index is also available as a spreadsheet-friendly CSV: [`playbooks-index.csv`](./playbooks-index.csv).

### Windows

| ID | Playbook | Platform | Typical Severity | Est. Time |
| --- | --- | --- | --- | --- |
| 01 | [Disable SMBv1 (Server and Client)](./playbooks/windows/01-disable-smbv1.md) | Windows | High | 15–30 min |
| 02 | [Disable Legacy TLS 1.0/1.1 and SSL 2.0/3.0](./playbooks/windows/02-disable-legacy-tls.md) | Windows | Medium to High | 30–60 min |
| 03 | [Enforce SMB Signing](./playbooks/windows/03-enforce-smb-signing.md) | Windows | Medium | 20–40 min |
| 04 | [Disable LLMNR and NetBIOS Name Service (NBT-NS)](./playbooks/windows/04-disable-llmnr-nbtns.md) | Windows | Medium to High | 20–40 min |
| 05 | [Harden Remote Desktop (Require Network Level Authentication)](./playbooks/windows/05-harden-rdp-nla.md) | Windows | High | 20–30 min |
| 06 | [Disable NTLMv1 and LM Authentication](./playbooks/windows/06-disable-ntlmv1.md) | Windows | High | 30–60 min |
| 07 | [Fix Unquoted Service Paths](./playbooks/windows/07-fix-unquoted-service-paths.md) | Windows | Medium to High | 10–20 min |
| 08 | [Disable WPAD (Web Proxy Auto-Discovery)](./playbooks/windows/08-disable-wpad.md) | Windows | Medium | 15–30 min |
| 09 | [Enable Windows Defender Firewall for All Profiles](./playbooks/windows/09-enable-windows-firewall-profiles.md) | Windows | High | 15–30 min |
| 10 | [Disable Unencrypted WinRM (HTTP / AllowUnencrypted)](./playbooks/windows/10-disable-winrm-http-unencrypted.md) | Windows | Medium to High | 30–45 min |
| 11 | [Remove Default and Shared Local Administrator Exposure](./playbooks/windows/11-remove-default-local-admin-exposure.md) | Windows | High | 30–60 min |
| 12 | [Enforce LDAP Signing and Channel Binding on Domain Controllers](./playbooks/windows/12-enforce-ldap-signing.md) | Windows Server (AD DS) | High | 1–2 hours |

### Linux

| ID | Playbook | Platform | Typical Severity | Est. Time |
| --- | --- | --- | --- | --- |
| 13 | [Harden OpenSSH (Root Login, Weak Algorithms)](./playbooks/linux/13-harden-openssh-ciphers-root-login.md) | Linux | Medium to High | 20–30 min |
| 14 | [Enable Automatic Security Updates](./playbooks/linux/14-enable-unattended-security-updates.md) | Linux | Medium | 15–30 min |
| 15 | [Disable Unused Network Services](./playbooks/linux/15-disable-unused-network-services.md) | Linux | Medium | 20–40 min |
| 16 | [Harden sudoers Permissions and Rules](./playbooks/linux/16-harden-sudoers-permissions.md) | Linux | High | 20–40 min |
| 17 | [Fix World-Writable Files, Directories, and Cron Jobs](./playbooks/linux/17-fix-world-writable-files-and-cron.md) | Linux | Medium to High | 30–60 min |
| 18 | [Disable Legacy TLS on NGINX and Apache](./playbooks/linux/18-disable-legacy-tls-nginx-apache.md) | Linux | Medium | 20–30 min |
| 19 | [Restrict Database Bind Addresses](./playbooks/linux/19-restrict-database-bind-addresses.md) | Linux | High to Critical | 20–40 min |
| 20 | [Enable the Host Firewall (UFW or firewalld)](./playbooks/linux/20-enable-host-firewall-ufw-firewalld.md) | Linux | Medium to High | 20–40 min |

### Network and Services

| ID | Playbook | Platform | Typical Severity | Est. Time |
| --- | --- | --- | --- | --- |
| 21 | [Replace SNMP v1/v2c with SNMPv3](./playbooks/network-and-services/21-replace-snmp-v1-v2c-with-v3.md) | Network devices, printers, hosts | High | 30–60 min |
| 22 | [Close Exposed Management Interfaces](./playbooks/network-and-services/22-close-exposed-management-interfaces.md) | Firewalls, switches, IPMI/iLO/iDRAC | High to Critical | 30–90 min |
| 23 | [Replace Self-Signed or Expired TLS Certificates](./playbooks/network-and-services/23-replace-self-signed-or-expired-tls-certs.md) | Web, VPN, mail, appliances | Medium | 30–60 min |
| 24 | [Disable Telnet and FTP Clear-Text Administration](./playbooks/network-and-services/24-disable-telnet-ftp-cleartext-admin.md) | Servers, network devices, NAS | High | 20–45 min |
| 25 | [Fix Open DNS Recursion and NTP Amplification](./playbooks/network-and-services/25-fix-open-dns-recursion-and-ntp-amplification.md) | DNS and NTP servers | Medium to High | 30–60 min |

## What's in Each Playbook

Every playbook follows the same five-part structure:

1. **Why it matters**: A short, plain-English explanation you can share with a client or manager.
2. **Pre-checks & impact**: What could break, what to audit first, and whether a reboot or maintenance window is needed.
3. **How to fix it**: Step-by-step remediation with PowerShell, Bash, Group Policy paths, or configuration snippets.
4. **How to verify**: The exact commands to confirm the fix is in place.
5. **Rollback**: How to revert the change if a legacy application or device depends on the previous behavior.

## How to Use

### During client remediation

1. Match each scan finding to a playbook using the index above or [`playbooks-index.csv`](./playbooks-index.csv).
2. Work through findings by severity, starting with Critical and High items and anything exposed to the internet.
3. Complete the **Pre-checks & impact** steps, and test changes on a pilot machine or during an approved maintenance window.
4. Apply the fix, then run the **How to verify** commands.
5. Rescan the affected hosts to confirm the finding is resolved, and record the result. If a retest cannot confirm the fix, mark it as inconclusive and follow up rather than closing it.
6. If a legacy system requires an exception, use the **Rollback** steps only as far as needed, isolate the system where possible, and document the exception with an owner and review date.

### During quarterly business reviews (QBRs)

- Use the **Why it matters** section to explain findings to non-technical stakeholders.
- Use the **Est. Time** column in the index to scope remediation work for the next quarter.
- Report fixes as verified only after the verification steps and a retest confirm them.
- Pair these playbooks with the [MSP Security QBR Template](https://github.com/camachosystems/msp-security-qbr-template) to present completed fixes, open issues, and next-quarter priorities, and with the [Compliance Evidence Tracker](https://github.com/camachosystems/compliance-evidence-tracker) to keep remediation and retest evidence organized.

### Tips for copy and paste

- PowerShell commands are written on a single line or as complete scripts, so pasting them into an elevated PowerShell window does not cause line-continuation errors.
- Replace example hostnames, IP addresses, service names, and placeholders such as `PASTE_CERT_THUMBPRINT_HERE` with values from your environment.
- Commands that change system settings require administrator rights on Windows or `sudo` on Linux.

> **Scope note:** These playbooks are general hardening guidance. Always test changes in your environment, follow your change-management process, and check vendor documentation for device-specific syntax.

## About ExposureSpan

This library is maintained by the team behind **[ExposureSpan](https://exposurespan.com)**, a self-hosted vulnerability assessment and compliance reporting platform for MSPs and internal IT teams. ExposureSpan runs credentialed and uncredentialed scans of internal networks, external targets, and web applications on Windows, Linux, and macOS hosts, using outbound-only workers. The core runs on Windows and Linux. Scanners run on Windows, Linux, and macOS 13 or later, on Intel and Apple silicon. It prioritizes findings, maps them to 12 compliance frameworks (CIS Controls v8, NIST CSF 2.0, ISO/IEC 27001:2022 Annex A, NIST SP 800-53 Rev. 5, PCI DSS 4.0.1, HIPAA Security Rule, FTC Safeguards Rule, NIST SP 800-171 Rev. 2 / CMMC Level 2, NIST SP 800-171 Rev. 3, NIS2, Cyber Essentials, and Essential Eight) as supporting evidence, and verifies fixes with retests. It produces branded PDF/HTML reports, generates quarterly QBR PDFs automatically, and lets MSPs share results with multiple clients through a portal, all on flat subscription pricing with no per-asset fees.

## License

MIT. Free to use, modify, and share with clients.

---

<sub>Maintained by [ExposureSpan](https://exposurespan.com). Companion resources: [MSP Security QBR Template](https://github.com/camachosystems/msp-security-qbr-template) · [Compliance Evidence Tracker](https://github.com/camachosystems/compliance-evidence-tracker).</sub>
