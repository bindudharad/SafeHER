# Security Audit

- **Static & Dependency Scans:**
  - `python -m flake8 --select=E9,F63,F7,F82 .` -> **0 errors**
  - `python -m bandit -r . -lll -q` -> **0 High findings**
  - `npm audit --omit=dev --json` -> **0 critical, 2 high** (transitive build/SDK advisories).
- **Hardened Controls:**
  - Cloud KMS fails closed (`KMSUnavailableError` / `KMSAccessError`, no silent fallback).
  - ClamAV fails closed in production (`SAFEHER_REQUIRE_CLAMAV`, 25 MB limit, `0o600` quarantine).
  - SMS alerts gated on `is_verified = 1`, masked phone logging, minimal non-PII SMS body, `X-Twilio-Signature` validation.
  - HTTP security headers (`X-Content-Type-Options`, `X-Frame-Options`, `X-XSS-Protection`, `Referrer-Policy`, `Content-Security-Policy`, `Strict-Transport-Security`), `ProxyHeadersMiddleware`, `SAFEHER_CORS_ORIGINS`, and admin-only infrastructure detail exposure.
  - Git audit confirmed 0 `.env`, `.key`, `.pem`, or `safeher.db` files in untracked git files.
