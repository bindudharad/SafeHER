# Security & Dependency Report

1. **Critical C2PA Validation Fix**: Fixed `backend/ai/c2pa_service.py` where `getattr(reader, "is_valid", False)` returned a bound method object that evaluated truthy even for tampered manifests (`assertion.dataHash.mismatch`). Now `is_valid()` is invoked and `validation_state` + `validation_errors` are enforced.
2. **Magic-Byte Upload Verification**: Added `filetype` (MIT) in `backend/forensics/metadata_service.py` to detect disguised/spoofed file extensions and MIME types.
3. **Dependency Reproducibility**: Completed `backend/requirements.txt` with all runtime security, crypto, vision, and forensic packages (`c2pa-python`, `cryptography`, `PyJWT`, `slowapi`, `retina-face`, `opencv-python-headless`, `scikit-learn`, `joblib`, `ExifRead`, `filetype`, `ImageHash`).
4. **Docker & KEK Configuration**: Fixed `docker-compose.prod.yml` to pass `SAFEHER_KEK_B64` (matching `LocalEnvKEKProvider` in `backend/security/key_provider.py`).
5. **CI/CD Supply-Chain Hardening**: Added Trivy (`aquasecurity/trivy-action`), Syft (`anchore/sbom-action`), and OpenSSF Scorecard (`ossf/scorecard-action`) workflows in `.github/workflows/`.
6. **Malware Scanning**: `backend/security/malware_scanner.py` supports ClamAV `INSTREAM` TCP scanning (`clamav/clamav` service in `docker-compose.prod.yml`) with local EICAR/executable/polyglot/zip-bomb fallback when `clamd` is not running locally.
