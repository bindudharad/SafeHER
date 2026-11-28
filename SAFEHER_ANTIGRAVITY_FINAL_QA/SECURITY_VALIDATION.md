# Security Validation

- **Browser Auth & Access Control:** Verified invalid login (`HTTP 401`), valid login, protected-route enforcement, and authenticated `fetch` blob retrieval for `/analysis/tampering` (replacing unauthenticated `<img>` tags).
- **Static & Dependency Scans:** `flake8` 0 errors, `bandit -lll` 0 High findings, `npm audit --omit=dev` 0 critical / 2 high transitive advisories.
- **Infrastructure & Privacy:** Cloud KMS (`AwsKmsKeyProvider`) fails closed, ClamAV fails closed in production (`SAFEHER_REQUIRE_CLAMAV`), SMS gated on `is_verified = 1` with minimal non-PII body, `/api/v1/security/operational/health` redacts infra ARNs for non-admin users.
