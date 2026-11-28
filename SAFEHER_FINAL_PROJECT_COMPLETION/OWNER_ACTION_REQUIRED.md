# Owner Action Required

1. **AWS KMS (Blocker 1):** Provision an AWS KMS symmetric CMK and attach least-privilege IAM permissions (`kms:Encrypt`, `kms:Decrypt`, `kms:GenerateDataKey`, `kms:ReEncrypt*`, `kms:DescribeKey`, `kms:GetKeyRotationStatus`); set `SAFEHER_KMS_PROVIDER=aws`, `SAFEHER_KMS_KEY_ARN`, and `AWS_REGION`.
2. **External SMS (Blocker 3):** Provision a Twilio account (and India DLT registration if applicable); set `SAFEHER_SMS_PROVIDER=twilio`, `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_FROM_NUMBER`, and supply an approved test phone number for live verification.
3. **Hosting, ClamAV & Public Domain TLS (Blocker 4):** Deploy on a Linux/Docker host with ports `80/tcp`, `443/tcp`, and `443/udp` open; point DNS for `SAFEHER_DOMAIN` to the host and set `SAFEHER_ACME_EMAIL`.
4. **Commercial AI Licensing (if Commercial SaaS):** Obtain commercial licenses or swap `trufor.pth.tar` (GRIP-UNINA non-profit), `effort_clip_l14_genimage.pth`, and `xception_best.pth` (CC BY-NC 4.0) to Apache-2.0/MIT weights.
5. **Human Usability Sessions:** Recruit authorized volunteer participants and execute the 10-task synthetic usability protocol in `HUMAN_USABILITY_AND_ACCESSIBILITY_REPORT.md`.
