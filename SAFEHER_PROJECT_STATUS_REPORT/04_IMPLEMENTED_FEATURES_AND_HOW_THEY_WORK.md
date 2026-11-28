# 04 — Implemented Features and How They Work

1. **Encrypted Evidence Upload & Retrieval** (`backend/app.py`, `backend/security/evidence_storage.py`):
   - Uploaded bytes are scanned by `malware_scanner.py`, hashed (SHA-256), assigned a fresh 256-bit DEK, encrypted with AES-256-GCM + AAD (`evidence_id|user_id`), and the DEK is wrapped by `LocalEnvKEKProvider` (or `KMSKeyProvider` when `SAFEHER_KMS_KEY_ARN` is set). Only `.enc` ciphertext is written to disk.
2. **Forensic Metadata & Perceptual Hashing** (`backend/forensics/metadata_service.py`, `GET /api/v1/evidence/{id}/metadata`):
   - Decrypts evidence in-memory, verifies magic bytes via `filetype` (MIT) to detect spoofed extensions/MIME, extracts EXIF/GPS presence via `ExifRead` (BSD-3-Clause), and computes `pHash`/`dHash`/`aHash` via `ImageHash` (BSD-2-Clause). Surfaced in `EvidenceVaultPage.tsx` Custody Inspector.
3. **C2PA & RetinaFace** (`backend/ai/c2pa_service.py`, `face_detection.py`):
   - `c2pa.Reader` parses JUMBF manifests and validates signatures via `reader.is_valid()` and `get_validation_state()`. Valid signatures confirm cryptographic integrity only, not factual truth. RetinaFace localizes faces and 5-point landmarks for 256×256 alignment (not deepfake classification).
4. **AI Image & Deepfake Detection** (`backend/ai/models/model_a.py`, `model_b.py`):
   - Model A runs Effort-AIGI (CLIP ViT-L/14 + SVD residual layers). Model B runs DeepfakeBench Xception on RetinaFace-aligned 256×256 face crops. Both verify SHA-256 checksums and load with `weights_only=True`.
5. **Multilingual NLP** (`backend/ai/nlp/`):
   - Detects `en`, `hi`, `kn`, `hi-Latn`, `kn-Latn`, preserves original text, runs `Hate-speech-CNERG/indic-abusive-allInOne-MuRIL`, `unitary/toxic-bert`, `Hate-speech-CNERG/deoffxlmr-mono-kannada`, and applies 12-category contextual rules with benign-context disambiguation.
6. **Evidence Graph, Timeline, Cases & Tampering**:
   - Graph (`graph_service.py`), Normalized Timeline (`timeline_service.py`), Case Workspace & Custody (`case_service.py`), and Tampering Localization (`tampering_localization.py` — returns `unavailable` when `trufor.pth.tar`/`IMDLBenCo` is absent).
7. **Survivor Safety** (`EmergencyDrawer.tsx`, `QuickExitButton.tsx`, `FakeCallModal.tsx`, `app.py`):
   - Quick Exit purges `sessionStorage` and JWT `localStorage` and redirects (does not erase browser history). Fake Call and Siren are local browser simulations. Trusted Contacts & Journey Check-In persist in SQLite; external SMS dispatch requires gateway credentials.
