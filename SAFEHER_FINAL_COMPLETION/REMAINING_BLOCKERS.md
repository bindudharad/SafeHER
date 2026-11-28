# Remaining Blockers & Pre-Production Prerequisites

1. **Commercial AI Checkpoint Licensing (P0 for Commercial SaaS)**:
   - `models/effort_clip_l14_genimage.pth` and `models/xception_best.pth` are licensed under **CC BY-NC 4.0** (non-commercial). Permitted for academic, NGO, and non-commercial pilot use; commercial deployment requires swapping to Apache-2.0/MIT weights.
2. **Cloud KMS / HSM Key Provider (P0 for Cloud Production)**:
   - `LocalEnvKEKProvider` requires `SAFEHER_KEK_B64` / `SAFEHER_KEK_HEX` in environment variables. Cloud KMS (`boto3` AWS KMS / `google-cloud-kms` / HashiCorp Vault) remains a stub in `backend/security/key_provider.py` requiring cloud credentials.
3. **External ClamAV Daemon in Local Windows Dev (P1)**:
   - `clamav/clamav` is configured in `docker-compose.prod.yml` for Linux/container deployments; local Windows dev without Docker falls back to `malware_scanner.py` signature/heuristic inspection.
4. **Native IMDL Checkpoints (P1)**:
   - `models/trufor.pth.tar` (~400MB) and `IMDLBenCo` are not bundled; tampering localization honestly reports `unavailable`.
5. **External SMS Gateway for Offline Journey Check-Ins (P2)**:
   - Requires Twilio / AWS SNS / Karix credentials and a background worker (Celery/Redis) for server-side expired check-in alerts.
