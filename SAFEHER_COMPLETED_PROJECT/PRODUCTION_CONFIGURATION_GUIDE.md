# SafeHER Production Configuration Guide

1. Copy `.env.example` to `.env` in `C:\Projects\SafeHER\VSB\SafeHER`.
2. Set `SAFEHER_ENV=production`.
3. Generate and set a 32-byte Master KEK (`SAFEHER_KEK_B64`) or configure `SAFEHER_KMS_KEY_ARN` (requires `boto3` and AWS/cloud KMS credentials).
4. Set a strong `SAFEHER_JWT_SECRET_KEY`.
5. Enable ClamAV (`SAFEHER_ENABLE_CLAMAV=true`, `SAFEHER_REQUIRE_CLAMAV=true`) and deploy with `docker-compose.prod.yml`.
6. For **commercial SaaS** deployments, set `SAFEHER_ENABLE_NONCOMMERCIAL_RESEARCH_MODELS=false` and replace CC BY-NC 4.0 Model A/B checkpoints with Apache-2.0/MIT models.
