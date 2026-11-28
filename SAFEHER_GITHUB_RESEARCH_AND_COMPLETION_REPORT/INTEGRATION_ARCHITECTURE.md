# Integration Architecture

## 1. Modular Adapter Design

All new open-source integrations follow SafeHER's strict isolation principles:
- **Zero plaintext on disk**: `backend/forensics/metadata_service.py` operates strictly on in-memory `bytes` decrypted by `retrieve_and_decrypt_evidence(...)` in `backend/forensics/router.py`.
- **Permissive licensing**: Only MIT (`filetype`), BSD-3-Clause (`ExifRead`), and BSD-2-Clause (`ImageHash`) libraries were added to runtime dependencies.
- **No external app embedding**: `c2pa-org/public-testfiles` (CC BY-SA 4.0) is kept strictly in `SafeHER-Research/additional-repositories/public-testfiles` for external test verification only.
- **CI/CD Supply-Chain Isolation**: Trivy, Syft, and OpenSSF Scorecard run as GitHub Actions workflows (`.github/workflows/ci.yml`, `.github/workflows/scorecard.yml`) without adding runtime container bloat.

## 2. New Endpoint Contract

- `GET /api/v1/evidence/{evidence_id}/metadata` (authenticated, owner-scoped)
  - Returns: `sha256`, `byte_size`, `file_type` (`detected_mime`, `detected_extension`, `extension_mismatch`, `mismatch_reason`), `exif` (`exif_present`, `tag_count`, `gps_present`, `fields`), `perceptual_hashes` (`phash`, `dhash`, `ahash`, `width`, `height`), and `warnings`.
  - Frontend client method: `apiClient.getEvidenceMetadata(evidenceId)` in `frontend/src/services/api/client.ts`.
