# ClamAV Antivirus Integration Report (Blocker 4A)

## 1. Implementation Summary
- **Backend:** [malware_scanner.py](file:///C:/Projects/SafeHER/VSB/SafeHER/backend/security/malware_scanner.py)
  - Connects to `clamd` over TCP using `zINSTREAM\0` (16KB chunked streaming), `zPING\0`, and `zVERSION\0`.
  - Enforces configurable `SAFEHER_CLAMAV_MAX_BYTES` (default 25 MB) and `SAFEHER_CLAMAV_TIMEOUT_SECONDS` (default 5.0s).
  - In production (`SAFEHER_ENV=production`), `SAFEHER_REQUIRE_CLAMAV` defaults to `true` when `SAFEHER_ENABLE_CLAMAV=true`: any daemon unavailability or timeout returns `status="scanner_unavailable"` and `is_clean=False` (never silently marks unscanned files clean).
  - Quarantines detected threats in `storage/quarantine/` with `0o600` permissions while preserving original evidence hashes and custody records.
- **Container Deployment:** [docker-compose.prod.yml](file:///C:/Projects/SafeHER/VSB/SafeHER/docker-compose.prod.yml)
  - Pinned `clamav/clamav:1.4` service with `CLAMAV_NO_FRESHCLAMD=false` for automatic signature updates, persistent `clamav_defs` volume, and `clamdscan --ping 3310` healthcheck.

## 2. Verification Evidence
- **Test File:** [test_clamav_and_tls.py](file:///C:/Projects/SafeHER/VSB/SafeHER/backend/test_clamav_and_tls.py) & [test_stage7_production_hardening.py](file:///C:/Projects/SafeHER/VSB/SafeHER/backend/test_stage7_production_hardening.py)
- **Verified Locally:** Real TCP `clamd` protocol tests (`zPING`, `zVERSION`, `zINSTREAM`) passed for clean files, standard EICAR test signature detection, quarantine isolation, daemon-unavailable, and timeout states (13/13 passed).
- **Live Container Daemon Status:** Docker is not installed on this Windows development host; live `clamav/clamav:1.4` container verification is pending deployment on a Docker/Linux host.
