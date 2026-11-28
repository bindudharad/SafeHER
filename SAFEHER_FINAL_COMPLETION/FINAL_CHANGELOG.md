# Final Changelog (`feature/safeher-complete-product`)

1. `backend/ai/c2pa_service.py`: Fixed `reader.is_valid()` method call in `validate_manifest_signature`.
2. `backend/forensics/metadata_service.py`: Created magic-byte (`filetype`), EXIF (`ExifRead`), and perceptual hashing (`ImageHash`) service.
3. `backend/forensics/router.py`: Added `GET /api/v1/evidence/{evidence_id}/metadata`.
4. `backend/db.py`: Added missing `import json` (fixed `flake8 F821`).
5. `backend/ai_service.py` & `backend/api_sk1.py`: Replaced `hashlib.md5` with `hashlib.sha256` (fixed `Bandit B324` High severity).
6. `backend/security/malware_scanner.py`: Added `antivirus_verified`, `fallback_mode`, and `SAFEHER_REQUIRE_CLAMAV` strict mode.
7. `frontend/nginx.conf`: Removed `'unsafe-inline'` from `script-src 'self'` CSP header.
8. `frontend/src/services/api/client.ts` & `frontend/src/pages/evidence/EvidenceVaultPage.tsx`: Wired `getEvidenceMetadata()` and Custody Inspector Forensic Metadata UI.
9. `backend/requirements.txt`, `docker-compose.prod.yml`, `.github/workflows/ci.yml`, `.github/workflows/scorecard.yml`, `MODEL_PROVENANCE.md`, `THIRD_PARTY_NOTICES.md`: Reproducibility, KEK env fix, Trivy/Syft/Scorecard CI, and provenance/license updates.
10. `backend/test_forensic_metadata_and_c2pa_fixtures.py` & `backend/test_e2e_complete_workflow.py`: Added forensic metadata, `c2pa-org/public-testfiles`, and 20-step E2E workflow tests.
