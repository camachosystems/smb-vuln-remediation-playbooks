# 25 — Fix Open DNS Recursion and NTP Amplification

**Platform:** DNS servers (BIND, Windows DNS, appliances) and NTP servers (ntpd, chrony) exposed to the internet
**Typical severity:** Medium to High
**Estimated time:** 30–60 minutes per server

## Why it matters

An open DNS resolver answers queries from anyone on the internet, and an NTP server that answers certain status queries can be abused the same way. Attackers use these servers to amplify traffic in denial-of-service attacks against others, which can get the organization's IP addresses blocklisted and consume bandwidth. Limiting these services to trusted clients keeps them from being misused.

## Pre-checks & impact

- **Who needs the service:** Internal clients, VPN users, and branch offices may need recursion. List their IP ranges.
- **Authoritative DNS:** Public authoritative name servers must still answer queries for their own zones; only recursion for outside clients should be disabled.
- **Time sync clients:** Restricting NTP mode 6/7 queries does not stop clients from synchronizing time.

Test from an external, authorized host:

```bash
dig @203.0.113.10 example.com A
dig @203.0.113.10 version.bind CH TXT
ntpdc -c monlist 203.0.113.10
ntpq -c rv 203.0.113.10
```

If the DNS query for an unrelated domain returns an answer with the `ra` (recursion available) flag from outside, recursion is open. If `monlist` returns a list of recent clients, NTP amplification is possible.

## How to fix it

**BIND DNS** — in `named.conf.options` (or `named.conf`), allow recursion only for trusted networks:

```text
acl trusted {
    127.0.0.1;
    10.10.0.0/16;
    192.168.0.0/16;
};

options {
    recursion yes;
    allow-recursion { trusted; };
    allow-query-cache { trusted; };
    version "not disclosed";
};
```

For an authoritative-only public server:

```text
options {
    recursion no;
};
```

```bash
sudo named-checkconf && sudo systemctl reload named
```

On Debian/Ubuntu the service is often `bind9`:

```bash
sudo named-checkconf && sudo systemctl reload bind9
```

**Windows DNS Server** — recursion is normally used by internal clients. Make sure the DNS server is not reachable from the internet, and if it should not perform recursion, disable it:

```powershell
Set-DnsServerRecursion -Enable $false
Get-DnsServerRecursion
```

**NTP (ntpd)** — in `/etc/ntp.conf`, restrict default access and disable mode 6/7 queries from outside:

```text
restrict default kod nomodify notrap nopeer noquery limited
restrict -6 default kod nomodify notrap nopeer noquery limited
restrict 127.0.0.1
restrict -6 ::1
disable monitor
```

```bash
sudo systemctl restart ntp
```

(On some distributions the service is `ntpd`.)

**chrony** — chrony does not support `monlist`. If the host serves time, allow only trusted clients in `/etc/chrony/chrony.conf` or `/etc/chrony.conf`, and block command access:

```text
allow 10.10.0.0/16
cmdallow 127.0.0.1
cmddeny all
```

```bash
sudo systemctl restart chrony
```

Block inbound UDP 53 and UDP 123 from the internet at the perimeter except where the server must be publicly reachable.

## How to verify

From an external, authorized host:

```bash
dig @203.0.113.10 example.com A
ntpdc -c monlist 203.0.113.10
ntpq -c rv 203.0.113.10
```

The DNS response for unrelated domains should be `REFUSED` (or time out), and the NTP status queries should be refused or time out. From an internal client, confirm DNS resolution and time synchronization still work:

```bash
dig @10.10.0.10 example.com A
chronyc tracking
```

## Rollback

Restore the previous configuration from backup and reload the service if legitimate clients lose access, then narrow the trusted ACL instead of reopening the service to everyone.
