# Owner Action Required (External Provisioning Only)

All code, models, tests, and deployment configurations are implemented and verified locally/in-sandbox. Live production verification of external services requires the following owner-supplied items:

1. **AWS KMS (Blocker 1):**
   - Create an AWS KMS symmetric CMK (`SYMMETRIC_DEFAULT`) with least-privilege IAM policy (`kms:Encrypt`, `kms:Decrypt`, `kms:GenerateDataKey`, `kms:ReEncrypt*`, `kms:DescribeKey`, `kms:GetKeyRotationStatus`).
   - Set `SAFEHER_KMS_PROVIDER=aws`, `SAFEHER_KMS_KEY_ARN=<arn>`, `AWS_REGION=<region>`, and attach an IAM role (or AWS credentials) to the runtime.
2. **External SMS Gateway (Blocker 3):**
   - Provision a Twilio account (or India DLT-registered sender if targeting Indian carriers).
   - Set `SAFEHER_SMS_PROVIDER=twilio`, `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_FROM_NUMBER` (or `TWILIO_MESSAGING_SERVICE_SID`).
   - Supply an explicitly approved test phone number for live E2E SMS verification.
3. **Hosting, Docker, ClamAV & Public Domain TLS (Blocker 4):**
   - Deploy on a Linux/Docker host with ports `80/tcp`, `443/tcp`, and `443/udp` open (Docker is not installed on this Windows dev machine).
   - Point DNS `A`/`AAAA` record for `SAFEHER_DOMAIN` to the host and set `SAFEHER_ACME_EMAIL`.
4. **Commercial Licensing (if deploying as a Commercial SaaS):**
   - `trufor.pth.tar` (GRIP-UNINA), `effort_clip_l14_genimage.pth`, and `xception_best.pth` (CC BY-NC 4.0) are restricted to non-commercial/non-profit use. Obtain commercial licenses or swap to Apache-2.0/MIT weights before commercial SaaS launch.
