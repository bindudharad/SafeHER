# ClamAV and TLS Verification

- **ClamAV (`backend/security/malware_scanner.py`):**
  - Verified against an in-process TCP `clamd` server speaking `zPING\0`, `zVERSION\0`, and `zINSTREAM\0` (16KB chunks).
  - Clean file, EICAR test signature detection, `0o600` quarantine isolation, 25 MB size limit, daemon-unavailable, and timeout (`scanner_unavailable`, `is_clean=False`) all passed.
- **TLS & Proxy (`caddy/Caddyfile`, `backend/app.py`):**
  - Configured Caddy 2.9 automatic ACME HTTPS, TLS 1.2/1.3, HTTP->HTTPS redirect, HSTS, CSP, `ProxyHeadersMiddleware`, and `SAFEHER_CORS_ORIGINS`.
  - `test_caddyfile_and_docker_compose_prod_tls_config` and `test_https_proxy_hsts_header` passed (**13/13** combined with Stage 7 tests).
- **Pending:** Live `clamav/clamav:1.4` container + live public-domain ACME certificate issuance.
