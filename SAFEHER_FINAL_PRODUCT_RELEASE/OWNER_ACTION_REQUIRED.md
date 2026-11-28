# Owner Action Required

1. **AWS KMS:** Provision symmetric CMK + IAM role (`kms:Encrypt`, `kms:Decrypt`, `kms:GenerateDataKey`, `kms:ReEncrypt*`, `kms:DescribeKey`, `kms:GetKeyRotationStatus`); configure `SAFEHER_KMS_PROVIDER=aws`, `SAFEHER_KMS_KEY_ARN`, `AWS_REGION`.
2. **External SMS:** Provision Twilio account + sender (`TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_FROM_NUMBER`) and supply an approved test number.
3. **Hosting, ClamAV & Public Domain TLS:** Deploy `docker-compose.prod.yml` on a Docker/Linux host with `SAFEHER_DOMAIN` DNS and ports `80/443` open.
4. **Commercial AI Licensing (if Commercial SaaS):** Obtain commercial licenses or replace `trufor.pth.tar`, `effort_clip_l14_genimage.pth`, and `xception_best.pth`.
5. **Human Usability Sessions:** Execute the 10-task synthetic usability protocol with authorized volunteers.
