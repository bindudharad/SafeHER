# SafeHER Capability Gap Analysis

## 1. Summary of Verified Capabilities vs Gaps

| Domain | Existing SafeHER State | Identified Gap | Resolution in This Initiative |
|---|---|---|---|
| **Evidence Encryption (Stage 1)** | Genuine AES-256-GCM + AAD + envelope DEK/KEK (`backend/security/`) | `docker-compose.prod.yml` passed `SAFEHER_KEK_PASSPHRASE` instead of `SAFEHER_KEK_B64`; Cloud KMS is a stub | Fixed `docker-compose.prod.yml` env var; Cloud KMS remains documented external blocker |
| **C2PA & Face Localization (Stage 2)** | Genuine `c2pa-python` 0.39.0 + RetinaFace ResNet-50 | **Critical Bug**: `c2pa_service.py` checked `bool(reader.is_valid)` (bound method, always True!) instead of `reader.is_valid()` | Fixed `validate_manifest_signature` & verified with `c2pa-org/public-testfiles` |
| **Digital Forensics Metadata** | SHA-256 only; no magic-byte check, no EXIF extraction, no perceptual hashing | Missing extension-spoofing detection, EXIF/GPS inspection, and near-duplicate perceptual hashing | Built `backend/forensics/metadata_service.py` (`filetype`, `ExifRead`, `ImageHash`) + `/api/v1/evidence/{id}/metadata` |
| **AI Content Detection (Stage 3)** | Genuine Effort-AIGI (`effort_clip_l14_genimage.pth`) + DeepfakeBench Xception (`xception_best.pth`) + ViT NSFW | `MODEL_PROVENANCE.md` contradicted `FORENSIC_MODEL_PROVENANCE.md`; models are CC BY-NC 4.0 (non-commercial) | Reconciled `MODEL_PROVENANCE.md`; documented Apache-2.0/MIT commercial alternatives (`Smaug-AI-Image-Detector`, `shivani1511/deepfake-image-detector-new-latest-v2`) |
| **Tampering Localization (Stage 5)** | Honest `unavailable` status when `trufor.pth.tar` / `IMDLBenCo` absent | Large (~400MB) academic weights not bundled | Retained honest `unavailable` policy; no fake heatmaps |
| **Multilingual Abuse NLP (Stage 4)** | `indic-abusive-allInOne-MuRIL` + `unitary/toxic-bert` + `deoffxlmr-mono-kannada` + 12-category context rules | Neural Romanized transliteration (`IndicXlit`) not yet integrated | Documented `AI4Bharat/IndicXlit` (MIT) as future enhancement |
| **Infrastructure & Supply Chain (Stage 7)** | `generate_sbom.py`, `flake8`, `bandit`, ClamAV `INSTREAM` | `backend/requirements.txt` was missing `c2pa-python`, `cryptography`, `retina-face`, `slowapi`, etc.; no Trivy/Syft/Scorecard in CI | Completed `backend/requirements.txt`; added Trivy, Syft, and OpenSSF Scorecard to `.github/workflows/` |
