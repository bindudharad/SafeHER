# 15 — Remaining Issues and Blockers

1. **Commercial AI Licensing (Severity: High for Commercial SaaS / Low for NGO/Academic)**: `effort_clip_l14_genimage.pth` and `xception_best.pth` are **CC BY-NC 4.0**. Commercial deployment requires replacing with Apache-2.0/MIT models (e.g. `abacusai/Smaug-AI-Image-Detector`, `shivani1511/deepfake-image-detector-new-latest-v2`).
2. **Cloud KMS Credentials (Severity: Medium)**: `KMSKeyProvider` in `backend/security/key_provider.py` requires `boto3` and AWS/cloud KMS credentials.
3. **IMDL Tampering Weights (Severity: Low)**: `models/trufor.pth.tar` (~400MB) and `IMDLBenCo` are not bundled; `tampering_localization.py` honestly returns `unavailable`.
4. **External ClamAV Daemon on Windows Dev (Severity: Low)**: Containerized in `docker-compose.prod.yml`; local Windows dev uses heuristic fallback (`antivirus_verified=False`).
5. **External SMS Gateway for Offline Check-Ins (Severity: Low)**: Requires Twilio/SNS credentials and Celery/Redis worker.
6. **Frontend Chunk Size**: Main chunk reduced by 52% (`263.09 kB` gzip), though `vendor-pdf` (`600.17 kB` raw) and `index` (`1,038.86 kB` raw) still exceed Vite's 600 kB raw warning threshold without route-level `React.lazy()`.
