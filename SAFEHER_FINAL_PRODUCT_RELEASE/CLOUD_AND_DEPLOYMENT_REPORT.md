# Cloud and Deployment Report

- **Production Compose (`docker-compose.prod.yml`):** `clamav/clamav:1.4`, `safeher-backend` (`AwsKmsKeyProvider`, `TruFor`, `SmsQueueWorker`), `safeher-frontend`, and `caddy:2.9-alpine` (automatic Let's Encrypt ACME TLS 1.2/1.3).
- **Reverse Proxy (`caddy/Caddyfile`, `caddy/Caddyfile.staging`):** Automatic HTTP->HTTPS redirect, HSTS, CSP, 25 MB upload limit, WebSocket support, and `safeher-internal` network isolation.
- **Verification:** `test_clamav_and_tls.py` passed (`clamd` TCP `zPING`/`zVERSION`/`zINSTREAM`, `Caddyfile`/`docker-compose.prod.yml` schema, `X-Forwarded-Proto: https` HSTS).
- **Pending:** Live container deployment and public-domain ACME TLS (`OWNER_ACTION_REQUIRED.md`).
