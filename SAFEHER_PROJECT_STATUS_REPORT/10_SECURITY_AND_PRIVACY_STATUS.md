# 10 — Security and Privacy Status

- **Encryption**: AES-256-GCM + AAD + per-evidence DEK + wrapped KEK (`LocalEnvKEKProvider` refuses key auto-generation in production; `SAFEHER_KMS_KEY_ARN` hook in `key_provider.py`).
- **Authentication & Access Control**: PBKDF2-HMAC-SHA256 passwords, HS256 JWT with `revoked_tokens` blacklist on logout, SlowAPI rate limiting, strict `user_id` ownership checks (verified against cross-user IDOR).
- **C2PA & Upload Security**: Fixed `reader.is_valid()` bug in `c2pa_service.py`; added magic-byte verification (`filetype`) to detect extension/MIME spoofing.
- **Malware Scanning**: ClamAV `INSTREAM` TCP client (`docker-compose.prod.yml`) + local heuristic fallback with explicit `antivirus_verified` / `fallback_mode` flags and `SAFEHER_REQUIRE_CLAMAV` strict mode.
- **Headers & SAST**: Hardened CSP (`script-src 'self'` in `frontend/nginx.conf`); `flake8` **0 errors**; `bandit -lll` **0 High-severity issues** across 11,939 lines.
