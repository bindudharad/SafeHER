# Application Security Audit

- **Static & Dependency Scans Executed (2026-11-27):**
  - `python -m flake8 --select=E9,F63,F7,F82 .` -> **0 errors**
  - `python -m bandit -r . -lll -q` -> **0 High-severity findings**
  - `npm audit --omit=dev --json` -> **0 critical, 2 high** (transitive `@modelcontextprotocol/server` / build-chain advisories; no direct runtime exploit in browser bundle).
- **Security Controls Verified:**
  - JWT validation + token revocation blacklist (`test_token_revocation_and_blacklist`).
  - HTTP security headers (`X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `X-XSS-Protection`, `Referrer-Policy`, `Content-Security-Policy`, `Strict-Transport-Security`).
  - Cross-user isolation & RBAC on evidence, cases, tampering artifacts, and `/api/v1/security/operational/health` (redacts ARNs/infra details for non-admin users).
  - ClamAV fail-closed mode in production (`SAFEHER_REQUIRE_CLAMAV`), EICAR rejection, and quarantine `0o600`.
  - No silent fallback from Cloud KMS to local keys.
- **Note:** Clean static scans do not prove total security; live penetration testing in staging is recommended prior to public launch.
