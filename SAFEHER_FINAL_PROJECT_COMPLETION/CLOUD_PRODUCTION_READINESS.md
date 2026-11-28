# Cloud Production Readiness

- **Deployment Architecture:** [docker-compose.prod.yml](file:///C:/Projects/SafeHER/VSB/SafeHER/docker-compose.prod.yml), [Caddyfile](file:///C:/Projects/SafeHER/VSB/SafeHER/caddy/Caddyfile), [Caddyfile.staging](file:///C:/Projects/SafeHER/VSB/SafeHER/caddy/Caddyfile.staging), [.env.example](file:///C:/Projects/SafeHER/VSB/SafeHER/.env.example).
- **Services Configured:** `clamav/clamav:1.4`, `safeher-backend` (with `AwsKmsKeyProvider`, `TruFor`, `SmsQueueWorker`), `safeher-frontend`, and `caddy:2.9-alpine` (automatic Let's Encrypt ACME TLS 1.2/1.3).
- **Network Isolation:** `backend`, `frontend`, and `clamav` run on `safeher-internal` (`internal: true`); only `gateway` exposes ports `80/443`.
- **Status:** **IMPLEMENTED & LOCALLY VERIFIED** (`test_clamav_and_tls.py`). Live staging/production deployment is **PENDING OWNER ACTION** (Docker is not installed on this Windows dev machine, and public domain DNS + cloud credentials are required).
