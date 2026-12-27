# 23 — Replace Self-Signed or Expired TLS Certificates

**Platform:** Web servers, VPN portals, mail servers, management consoles, network appliances
**Typical severity:** Medium (High for customer-facing services)
**Estimated time:** 30–60 minutes per service

## Why it matters

A TLS certificate proves a server's identity and enables encrypted connections. Self-signed certificates are not issued by a trusted authority, so users cannot tell the real server from an impersonator, and they learn to click through browser warnings. Expired certificates break trust in the same way and can cause outages for websites, VPNs, email, and integrations.

## Pre-checks & impact

- **Inventory:** List every service using TLS, including internal portals and appliances, and note certificate expiry dates.
- **Internal services:** Internal-only services can use certificates from an internal certificate authority that managed devices trust.
- **Service restart:** Some services need a reload or restart after installing a certificate.
- **Certificate chains:** Install required intermediate certificates so clients can build the full chain.

Inspect the certificate a service presents:

```bash
echo | openssl s_client -connect portal.example.com:443 -servername portal.example.com 2>/dev/null | openssl x509 -noout -subject -issuer -dates -ext subjectAltName
```

A self-signed certificate usually shows the same subject and issuer.

## How to fix it

1. **Generate a key and certificate signing request (CSR)** on the server:

```bash
openssl req -new -newkey rsa:2048 -nodes -keyout portal.example.com.key -out portal.example.com.csr -subj "/CN=portal.example.com" -addext "subjectAltName=DNS:portal.example.com"
chmod 600 portal.example.com.key
```

2. **Obtain a certificate** from a trusted public certificate authority (for public services) or your internal CA (for internal services). Automated issuance and renewal with ACME clients is recommended for public web servers.
3. **Install the certificate and chain** in the service.

NGINX example:

```nginx
ssl_certificate     /etc/ssl/certs/portal.example.com.fullchain.pem;
ssl_certificate_key /etc/ssl/private/portal.example.com.key;
```

```bash
sudo nginx -t && sudo systemctl reload nginx
```

Apache example:

```apache
SSLCertificateFile    /etc/ssl/certs/portal.example.com.crt
SSLCertificateKeyFile /etc/ssl/private/portal.example.com.key
SSLCertificateChainFile /etc/ssl/certs/intermediate-chain.crt
```

```bash
sudo apachectl configtest && sudo systemctl reload apache2
```

Windows / IIS: import the certificate (including its private key, usually a `.pfx`) into the Local Machine certificate store, then bind it to the site on port 443 in IIS Manager or with PowerShell:

```powershell
Import-PfxCertificate -FilePath C:\Temp\portal.example.com.pfx -CertStoreLocation Cert:\LocalMachine\My -Password (Read-Host -AsSecureString 'PFX password')
```

4. **Set up renewal and expiry monitoring** so certificates are renewed before they expire.

## How to verify

```bash
echo | openssl s_client -connect portal.example.com:443 -servername portal.example.com 2>/dev/null | openssl x509 -noout -subject -issuer -dates
echo | openssl s_client -connect portal.example.com:443 -servername portal.example.com 2>&1 | grep 'Verify return code'
```

The issuer should be the trusted CA (not the server itself), the dates should be current, and the verify result should be `Verify return code: 0 (ok)`. Open the service in a browser and confirm there is no certificate warning.

## Rollback

Keep the previous certificate and key files. If the new certificate causes problems, point the service back to the previous files and reload, then fix the issue (often a missing intermediate certificate or mismatched key).
