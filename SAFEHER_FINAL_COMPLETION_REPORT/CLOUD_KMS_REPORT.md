# Cloud KMS Integration Report (Blocker 1)

## 1. Architecture & Provider Interface
- **File:** [key_provider.py](file:///C:/Projects/SafeHER/VSB/SafeHER/backend/security/key_provider.py)
- **Active Production Provider:** `AwsKmsKeyProvider` (using `boto3` KMS client).
- **Extensible Multi-Cloud Registry:** `BaseKeyProvider` abstract interface + `build_key_provider_from_env()` supporting `SAFEHER_KMS_PROVIDER` (`local`, `aws`, `azure`, `gcp`), with `AzureKeyVaultProvider` and `GcpKmsKeyProvider` adapter stubs.
- **Backward Compatibility:** If `SAFEHER_KMS_KEY_ARN` is set without `SAFEHER_KMS_PROVIDER`, `aws` is selected automatically.

## 2. Implemented Capabilities
- **Envelope Encryption:** `wrap_key()` (`kms:Encrypt`), `unwrap_key()` (`kms:Decrypt`), and `generate_data_key()` (`kms:GenerateDataKey`, AES-256).
- **AAD / EncryptionContext Binding:** Binds `safeher_aad_hex` (`evidence_id:user_id:version`) into KMS `EncryptionContext`.
- **Key Rotation & Re-Wrapping:** `enable_automatic_rotation()` (`kms:EnableKeyRotation`) and `rewrap_dek()` (`kms:ReEncrypt`) for zero-plaintext-exposure DEK rotation.
- **Failure & Security Handling:**
  - `AccessDeniedException`, `DisabledException`, `KMSInvalidStateException`, `NotFoundException` -> `KMSAccessError`.
  - `ThrottlingException`, `LimitExceededException`, `ConnectTimeoutError`, `ReadTimeoutError`, `EndpointConnectionError` -> bounded exponential backoff then `KMSUnavailableError`.
  - **No Silent Fallback:** In [evidence_storage.py](file:///C:/Projects/SafeHER/VSB/SafeHER/backend/security/evidence_storage.py), Cloud KMS errors (`KMSUnavailableError`, `KMSAccessError`) propagate immediately and never fall back to `LocalEnvKEKProvider` or RSA-OAEP.
- **Legacy Evidence Compatibility & Migration:**
  - Existing records with `key_id` matching `kek-local*` remain decryptable via `LocalEnvKEKProvider` even when `AwsKmsKeyProvider` is active.
  - [migrate_local_to_kms.py](file:///C:/Projects/SafeHER/VSB/SafeHER/backend/scripts/migrate_local_to_kms.py) supports `--dry-run` (default) and `--execute`, creates a timestamped SQLite backup (`*.pre_kms_migration_<ts>.bak`), verifies SHA-256 before and round-trip Cloud KMS decryption after re-wrapping, before committing DB updates.
- **Health Endpoint:** `GET /api/v1/security/kms/health` (redacts ARN/region for non-admin/analyst users).

## 3. Verification Evidence
- **Test File:** [test_cloud_kms.py](file:///C:/Projects/SafeHER/VSB/SafeHER/backend/test_cloud_kms.py)
- **Sandbox Result:** 6/6 Cloud KMS tests + 18/18 Stage 1 encryption tests = **24/24 passed** using `moto.mock_aws()`.
- **Live Cloud Status:** Pending owner-provisioned AWS KMS CMK ARN and IAM credentials.
