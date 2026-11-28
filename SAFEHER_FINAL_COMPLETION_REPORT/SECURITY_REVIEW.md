# Security Review

## Issues Found and Resolved
1. **Cloud KMS Silent Fallback Risk:** `evidence_storage.py` previously fell back to `rsa_unwrap_key` if `kp.unwrap_key()` raised any exception. **Resolved:** `KMSUnavailableError` and `KMSAccessError` now propagate immediately for Cloud KMS records; legacy `LocalEnvKEKProvider` fallback is strictly scoped to `kek-local*` records.
2. **TruFor Checkpoint Integrity:** `tampering_localization.py` had no SHA-256 verification and mismatched `IMDLBenCo` class names (`TruFor` vs `Trufor`) plus double-normalization risk. **Resolved:** Added `VERIFIED_CHECKPOINT_SHA256` verification, `strict=True` loading, `[0,1]` tensor input, and thread-safe singleton caching.
3. **Unverified Emergency SMS & PII Exposure:** Added `is_verified` OTP gating so emergency SMS is only dispatched to verified contacts, masked phone numbers in logs/API responses (`mask_phone`), minimal non-PII SMS body with non-guessable reference tokens, and `X-Twilio-Signature` validation on `/api/v1/safety/sms/webhook`.
4. **ClamAV Fail-Open Risk in Production:** `SAFEHER_REQUIRE_CLAMAV` now defaults to `true` when `SAFEHER_ENV=production` and `SAFEHER_ENABLE_CLAMAV=true`, plus `SAFEHER_CLAMAV_MAX_BYTES` (25 MB) enforcement.
5. **Hardcoded Localhost CORS & Missing Proxy HSTS:** Added `SAFEHER_CORS_ORIGINS`, `ProxyHeadersMiddleware`, and `Strict-Transport-Security` header emission for HTTPS requests.
6. **Admin Infrastructure Redaction:** `/api/v1/security/kms/health` and `/api/v1/security/operational/health` redact key ARNs, regions, and detailed queue/endpoint metadata for non-admin/non-analyst users.

## Remaining Risks
- **Non-Commercial AI Weights:** `effort_clip_l14_genimage.pth`, `xception_best.pth`, and `trufor.pth.tar` are non-commercial; commercial SaaS requires swapping weights or obtaining commercial licenses.
- **SQLite Concurrency:** SQLite is suitable for single-node NGO/pilot deployments; high-concurrency multi-worker production deployments should migrate to PostgreSQL.
- **Live External Provisioning:** Live AWS KMS, Twilio, ClamAV container, and Caddy ACME TLS remain pending owner-supplied credentials/domain/hosting.
