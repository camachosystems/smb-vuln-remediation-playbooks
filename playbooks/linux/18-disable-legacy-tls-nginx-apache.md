# 18 — Disable Legacy TLS on NGINX and Apache

**Platform:** Linux web servers running NGINX or Apache HTTP Server
**Typical severity:** Medium
**Estimated time:** 20–30 minutes per server

## Why it matters

Web servers that still accept TLS 1.0 or TLS 1.1 use outdated encryption that modern browsers and standards have retired. These findings show up often in external scans, PCI DSS checks, and insurance questionnaires. Allowing only TLS 1.2 and TLS 1.3 keeps website and API traffic protected with current encryption.

## Pre-checks & impact

- **Old clients:** Legacy browsers, embedded devices, old Java clients, and payment terminals may only support TLS 1.0/1.1. Review web server access logs (if the protocol is logged) or vendor requirements.
- **Configuration location:** TLS settings may be in the main config, a site file, or an included snippet (for example Certbot's `options-ssl-nginx.conf`). The most specific setting for a virtual host applies.
- **Test before reload:** Always validate configuration syntax before reloading.

Show the files that define TLS protocols:

```bash
sudo grep -RniE '^\s*(ssl_protocols|SSLProtocol)\b' /etc/nginx /etc/apache2 /etc/httpd 2>/dev/null
```

## How to fix it

**NGINX** — in the `http`, `server`, or included SSL snippet, set:

```nginx
ssl_protocols TLSv1.2 TLSv1.3;
ssl_prefer_server_ciphers off;
ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305;
```

Validate and reload:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

**Apache** — in the SSL configuration (for example `/etc/apache2/mods-available/ssl.conf` or `/etc/httpd/conf.d/ssl.conf`), set:

```apache
SSLProtocol -all +TLSv1.2 +TLSv1.3
SSLCipherSuite ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305
SSLHonorCipherOrder off
```

Validate and reload:

```bash
sudo apachectl configtest && sudo systemctl reload apache2
```

On RHEL-family systems the service is `httpd`:

```bash
sudo apachectl configtest && sudo systemctl reload httpd
```

## How to verify

From an admin workstation, confirm legacy protocols fail and modern ones succeed:

```bash
openssl s_client -connect www.example.com:443 -servername www.example.com -tls1 </dev/null
openssl s_client -connect www.example.com:443 -servername www.example.com -tls1_1 </dev/null
openssl s_client -connect www.example.com:443 -servername www.example.com -tls1_2 </dev/null
openssl s_client -connect www.example.com:443 -servername www.example.com -tls1_3 </dev/null
```

TLS 1.0 and TLS 1.1 should fail the handshake; TLS 1.2 and TLS 1.3 should show a successful connection. Load the site in a browser and confirm applications and APIs still work.

## Rollback

Restore the previous protocol line if a confirmed legacy client must be supported temporarily, then validate and reload. Example for NGINX:

```nginx
ssl_protocols TLSv1.1 TLSv1.2 TLSv1.3;
```

Plan to upgrade or retire the legacy client.
