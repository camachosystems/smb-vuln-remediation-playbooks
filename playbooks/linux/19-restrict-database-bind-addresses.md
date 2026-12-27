# 19 — Restrict Database Bind Addresses

**Platform:** Linux database servers (MySQL/MariaDB, PostgreSQL, Redis, MongoDB, Microsoft SQL Server on Linux)
**Typical severity:** High to Critical (when reachable from untrusted networks)
**Estimated time:** 20–40 minutes per server

## Why it matters

Databases hold the most valuable data in many businesses. When a database listens on all network interfaces (`0.0.0.0`), anyone who can reach the server over the network can try to connect, and an exposed database on the internet is a frequent cause of data breaches. Limiting databases to localhost or specific internal addresses keeps them reachable only by the applications that need them.

## Pre-checks & impact

- **Remote application servers:** If applications on other servers connect to the database, bind to the database server's internal IP instead of localhost, and restrict access with the host firewall.
- **Replication and clustering:** Cluster members need to reach each other on specific addresses.
- **Restart required:** Most databases apply listen-address changes only after a restart. Schedule a maintenance window.
- **Internet exposure:** Check from outside whether database ports (3306, 5432, 6379, 27017, 1433) are reachable.

See which addresses database ports are listening on:

```bash
sudo ss -tulpn | grep -E ':(3306|5432|6379|27017|1433)\b'
```

## How to fix it

**MySQL / MariaDB** — in `/etc/mysql/mysql.conf.d/mysqld.cnf` or `/etc/my.cnf.d/` under `[mysqld]`:

```ini
bind-address = 127.0.0.1
```

```bash
sudo systemctl restart mysql
```

**PostgreSQL** — in `postgresql.conf`:

```conf
listen_addresses = 'localhost'
```

Also limit `pg_hba.conf` entries to the hosts that need access, then restart:

```bash
sudo systemctl restart postgresql
```

**Redis** — in `/etc/redis/redis.conf`:

```conf
bind 127.0.0.1 -::1
protected-mode yes
```

```bash
sudo systemctl restart redis-server
```

**MongoDB** — in `/etc/mongod.conf`:

```yaml
net:
  bindIp: 127.0.0.1
```

```bash
sudo systemctl restart mongod
```

**Microsoft SQL Server on Linux** — listen on a specific internal IP instead of all interfaces:

```bash
sudo /opt/mssql/bin/mssql-conf set network.ipaddress 10.10.20.15
sudo systemctl restart mssql-server
```

Add host firewall rules so only approved application servers can reach a database that must accept remote connections (see playbook 20).

## How to verify

```bash
sudo ss -tulpn | grep -E ':(3306|5432|6379|27017|1433)\b'
```

The `Local Address` column should show `127.0.0.1` (or the approved internal IP), not `0.0.0.0` or `*`. Confirm applications can still connect, and from an untrusted network confirm the database port is closed.

## Rollback

Restore the previous listen address in the configuration file and restart the service. Example for MySQL:

```ini
bind-address = 0.0.0.0
```

If remote access is required, prefer binding to a specific internal IP and restricting sources with the firewall rather than listening on all interfaces.
