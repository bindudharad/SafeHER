# Dependency Reproducibility & Database/Evidence Integrity Report

## 1. Reproducible Dependencies (`backend/requirements.txt`)
- Added all missing runtime and test packages: `c2pa-python>=0.39.0`, `cryptography>=45.0.0`, `PyJWT>=2.10.0`, `slowapi>=0.1.9`, `ExifRead>=3.5.1`, `filetype>=1.2.0`, `ImageHash>=4.3.2`, `PyWavelets>=1.8.0`, `scipy>=1.15.0`, `opencv-python-headless>=4.11.0`, `retina-face>=0.0.19`, `scikit-learn>=1.7.0`, `joblib>=1.4.2`, `pytest>=8.4.0`.
- Fixed `docker-compose.prod.yml` to pass `SAFEHER_KEK_B64=${SAFEHER_KEK_B64}` matching `LocalEnvKEKProvider`.
- Generated CycloneDX SBOM (`86` components: 59 Python, 27 npm) via `backend/scripts/generate_sbom.py`.

## 2. Database & Evidence Integrity
- SQLite WAL mode with `PRAGMA foreign_keys = ON` (`backend/db.py`), supporting `SAFEHER_DB_PATH` and `SAFEHER_STORAGE_DIR`.
- AES-256-GCM per-evidence DEK + AAD + wrapped KEK (`backend/security/crypto.py`, `evidence_storage.py`), SHA-256 pre-encryption and post-decryption verification, hash-chained custody records, and verified backup/restore roundtrip (`test_stage7_production_hardening.py`).
