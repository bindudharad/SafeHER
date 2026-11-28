# Implementation Changelog (`feature/safeher-open-source-integration`)

1. **Fixed Critical C2PA Signature Validation Bug** (`backend/ai/c2pa_service.py`):
   - `reader.is_valid` was evaluated as a bound method (`bool(method) == True`) instead of calling `reader.is_valid()`.
   - Updated `validate_manifest_signature` to call `is_valid()` and enforce `validation_state.lower() != "invalid"` and `not validation_errors`.
2. **Added Forensic Metadata, Magic-Byte & Perceptual Hashing Service** (`backend/forensics/metadata_service.py`):
   - Integrated `filetype==1.2.0` (MIT), `ExifRead==3.5.1` (BSD-3-Clause), and `ImageHash==4.3.2` (BSD-2-Clause).
   - Exposed `GET /api/v1/evidence/{evidence_id}/metadata` in `backend/forensics/router.py` and `getEvidenceMetadata()` in `frontend/src/services/api/client.ts`.
3. **Reconciled Model Provenance Documentation** (`MODEL_PROVENANCE.md`):
   - Resolved Stage 2 vs Stage 3/5 contradictions regarding Model A (`effort_clip_l14_genimage.pth`), Model B (`xception_best.pth`), and Multilingual NLP (`indic-abusive-allInOne-MuRIL` + `unitary/toxic-bert` + `deoffxlmr-mono-kannada`).
4. **Hardened Reproducibility, Docker & CI/CD**:
   - Completed `backend/requirements.txt` with all required runtime/test packages.
   - Fixed `SAFEHER_KEK_B64` env var in `docker-compose.prod.yml`.
   - Added Trivy (`aquasecurity/trivy-action`) & Syft (`anchore/sbom-action`) to `.github/workflows/ci.yml` and created `.github/workflows/scorecard.yml` (`ossf/scorecard-action`).
   - Updated `THIRD_PARTY_NOTICES.md`.
5. **Added Integration & Fixture Tests** (`backend/test_forensic_metadata_and_c2pa_fixtures.py`):
   - Verified magic-byte spoofing detection, EXIF extraction, perceptual hashing, authenticated `/api/v1/evidence/{id}/metadata`, and real `c2pa-org/public-testfiles` valid/tampered manifest detection.
