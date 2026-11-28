# Issues Found and Fixed

1. **Cloud KMS Placeholder (`key_provider.py`, `evidence_storage.py`):** Replaced placeholder with full `AwsKmsKeyProvider` (`boto3`), `EncryptionContext` AAD binding, `kms:ReEncrypt` rotation, no silent fallback on KMS outage/denial, legacy `kek-local*` compatibility, and `scripts/migrate_local_to_kms.py`.
2. **Missing TruFor Weights & IMDL Runtime (`tampering_localization.py`):** Installed `imdlbenco==0.1.45`, acquired official GRIP-UNINA `trufor.pth.tar`, fixed `myEncoderDecoder` config & `[0,1]` tensor scaling, added SHA-256 verification and `suspicious_regions`, and added Side-by-Side UI in `TamperingAnalysisPage.tsx`.
3. **Foreign Key Insertion Bug (`forensics/router.py`):** Fixed `sqlite3.IntegrityError` where `tampering_artifacts` was inserted before `tampering_analyses`.
4. **Missing External SMS Gateway & Worker (`safety/sms_service.py`, `sms_worker.py`, `db.py`, `EmergencyDrawer.tsx`):** Implemented `TwilioSmsProvider`, durable SQLite `sms_notifications` queue, `SmsQueueWorker` with exponential backoff, dead-letter, idempotency, OTP verification, and minimal non-PII SMS text.
5. **ClamAV & TLS (`malware_scanner.py`, `caddy/Caddyfile`, `docker-compose.prod.yml`, `app.py`):** Added `zVERSION`, 25 MB limit, fail-closed `SAFEHER_REQUIRE_CLAMAV`, Caddy 2.9 automatic ACME TLS, `ProxyHeadersMiddleware`, and `SAFEHER_CORS_ORIGINS`.
6. **HTTP Security Headers Early Return (`app.py`):** Fixed early `return response` in `add_security_headers` that skipped `Referrer-Policy` and `Content-Security-Policy`.
7. **Frontend Entry Bundle Size (`router.tsx`):** Added route-level `React.lazy()` + `Suspense`, reducing main `index` chunk by 69.5% (`1,102.58 kB` -> `335.78 kB` raw).
8. **Multilingual NLP `kn-en` Language ID (`language_detection.py`):** Expanded `_COMMON_ENGLISH_STOPWORDS` and tuned threshold, improving overall language ID accuracy from `0.9583` to `0.9750` (`kn-en`: `0.80` -> `1.00`).
