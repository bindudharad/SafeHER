# Cross-Stage Integration Tests

Verified end-to-end via `backend/test_e2e_complete_workflow.py` (`test_complete_20_step_user_journey`, **PASSED in 57.04s**) and `backend/test_forensic_metadata_and_c2pa_fixtures.py` (**5 passed in 18.18s**):
- **Stage 1 -> Stage 2 -> Stage 3 -> Stage 4 -> Stage 5 -> Stage 7**:
  - Registration -> Login -> Incident Creation -> Case Creation -> Encrypted Evidence Upload (`.enc`, zero plaintext on disk) -> SHA-256 Receipt -> Forensic Metadata (`filetype` magic-byte, `ExifRead`, `ImageHash` pHash) -> C2PA + RetinaFace + AI Media Analysis -> Multilingual NLP Threat Analysis (`severity`, `predicted_categories`) -> Evidence Graph Sync -> Normalized Timeline Reconstruction -> Case Investigation Note -> Hash-Chained Custody Verification -> Investigation Summary -> Cross-User Authorization Rejection (403/404) -> Logout & JWT Revocation (401 on `/api/v1/auth/me`).
