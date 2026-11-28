# SafeHER: Security, Cryptography & Privacy Audit Findings

**Document ID:** `SAFEHER-AUDIT-SECURITY-AND-PRIVACY`  
**Location:** `C:\Projects\SafeHER\SAFEHER_FINAL_7_STAGE_AUDIT\SECURITY_AND_PRIVACY_FINDINGS.md`  
**Audit Scope:** Cryptographic analysis, authentication, authorization, multi-tenant isolation, survivor privacy, and vulnerability assessment.

---

## 1. Executive Summary of Security Posture

A rigorous security review of the SafeHER platform was conducted, focusing on data at rest, data in transit, data in use, and survivor physical safety. The previous critical vulnerability where unencrypted evidence was persisted to disk has been **fully resolved** through real AES-256-GCM envelope encryption. 

The security architecture demonstrates defensive maturity:
- **Zero Plaintext at Rest:** All evidence files are encrypted prior to disk write.
- **Zero Plaintext Leakage During Analysis:** Evidence is decrypted strictly into memory buffers.
- **Strict Authorization:** Multi-tenant checks prevent horizontal privilege escalation.
- **Survivor Privacy Controls:** Panic redirects and local audio generation protect user safety in hostile environments.

---

## 2. Cryptographic Architecture Audit

### 2.1 Symmetric Encryption (Evidence Payload)
- **Algorithm:** AES-256-GCM (Galois/Counter Mode).
- **Key Derivation & Generation:** Ephemeral 256-bit DEK generated via Python `secrets.token_bytes(32)`.
- **Initialization Vector (Nonce):** 96-bit CSPRNG IV (`secrets.token_bytes(12)`). Nonce reuse is prevented by generating a fresh IV for every encryption operation.
- **Additional Authenticated Data (AAD):** The AAD string binds `evidence_id`, `user_id`, and `incident_id` into the cryptographic tag. Any attempt to associate ciphertext with a different incident or victim invalidates the GCM tag.
- **Authentication Tag:** 128-bit authentication tag verified before payload release.

### 2.2 Key Wrapping & Key Hierarchy
- **Hierarchy:** Two-tier envelope encryption:
  1. **DEK (Data Encryption Key):** Ephemeral per-file key.
  2. **KEK (Key Encryption Key):** Master wrapping key managed by `LocalEnvKEKProvider`.
- **Wrapping Mechanism:** The DEK is encrypted using AES-256-GCM under the KEK with an independent 96-bit nonce.
- **Finding (SEC-F01 - Medium Severity):**
  - *Location:* `backend/security/key_provider.py:35-50`
  - *Condition:* In development and standard self-hosted configurations, the Master KEK is derived from an environment variable (`SAFEHER_MASTER_KEK`). If unset, it generates a fallback local key.
  - *Risk:* Compromise of the host environment variables could expose the Master KEK.
  - *Remediation:* For production environments, integrate an external Key Management Service (AWS KMS, GCP Cloud KMS, Azure Key Vault, or HashiCorp Vault) or Hardware Security Module (HSM).

### 2.3 Digital Signatures & Chain of Custody
- **Algorithm:** RSA-PSS with SHA-256 and MGF1 masking.
- **Key Length:** 2048-bit RSA keys.
- **Integrity Guarantee:** Digital signatures are generated for every evidence digest and stored in `custody_records`, providing non-repudiation for legal and forensic proceedings.

---

## 3. Authentication & Authorization Review

### 3.1 JWT Token Lifecycle & Secrets
- **Signature Algorithm:** HMAC-SHA256.
- **Secret Enforcement:** In `backend/app.py`, when `ENVIRONMENT=production`, the application refuses to start if `SECRET_KEY` is default, weak, or shorter than 32 characters.
- **Token Expiration:** JWT tokens enforce a 24-hour expiration window.
- **Revocation & Logout:** Implemented via an in-memory / SQLite-backed blacklist table (`revoked_tokens`). Upon `/api/v1/auth/logout`, the token's `jti` is permanently revoked.

### 3.2 Multi-Tenant Data Isolation
- **Authorization Model:** Deny-by-default role-based and ownership-based access control.
- **Validation Points:**
  - `/api/v1/incidents/{incident_id}/evidence`: Validates that the requesting `user_id` matches the incident owner.
  - `/api/v1/evidence/{evidence_id}/download`: Validates user ownership or assigned investigator privileges.
  - `/api/v1/cases/{case_id}`: Enforces case assignment checks.
- **Empirical Test:** Tested in `test_backend_integration.py` (`test_auth_and_cross_user_isolation`) and `test_stage7_production_hardening.py` (`test_cross_user_evidence_scan_access_denied`). Cross-user access attempts consistently return HTTP 403 Forbidden.

### 3.3 Path Traversal Defenses
- **Sanitization:** All evidence download and retrieval endpoints apply `os.path.basename()` and validate canonical file paths against `get_storage_dir()`. Directory traversal attempts (e.g., `../../etc/passwd` or `..\..\Windows\System32`) are blocked.

---

## 4. Privacy & Survivor Safety Engineering

### 4.1 Panic Mechanism (Quick Exit)
- **Trigger:** Immediate trigger via `Alt + Q` or prominent button click.
- **Action:** Clears `localStorage`, `sessionStorage`, and memory caches. Replaces the current browser history state and redirects to neutral external URLs (e.g., `https://weather.com` or Google).
- **History Purging:** Employs `window.location.replace()` to ensure the browser's "Back" button cannot navigate back to SafeHER.

### 4.2 Web Audio Acoustic Deterrent
- **Mechanism:** Implemented client-side in `frontend/src/utils/audioAlert.ts` using the Web Audio API (`AudioContext`).
- **Sound Profile:** 700Hz to 1200Hz frequency modulation sweep.
- **Privacy Assurance:** Executes entirely in the client browser without sending network telemetry or audio recordings to backend servers.

### 4.3 Fake Incoming Call Simulator
- **Mechanism:** Implemented in `frontend/src/components/safety/FakeCallModal.tsx`.
- **Audio:** Generates authentic 440Hz + 480Hz dual-frequency telephone tones locally using browser oscillators.
- **Stealth:** Disguised as a standard incoming caller UI with customizable caller ID, providing a believable pretext for a survivor to leave dangerous physical situations.

---

## 5. Security Findings & Recommendations Register

| Finding ID | Severity | Category | Description | Remediation |
|---|---|---|---|---|
| **SEC-F01** | **MEDIUM** | Key Management | Master KEK loaded from environment variable in standard config. | Implement KMS / HSM provider plugin for AWS KMS, GCP KMS, or HashiCorp Vault. |
| **SEC-F02** | **LOW** | Model Deserialization | PyTorch `torch.load()` invoked without explicit `weights_only=True` in legacy loaders. | Update all `torch.load()` invocations across `model_a.py` and `model_b.py` to specify `weights_only=True`. |
| **SEC-F03** | **LOW** | Test Isolation | Backend test files share default `safeher.db`, causing state leakage during sequential runs. | Refactor test fixtures to execute against temporary isolated SQLite databases. |
| **SEC-F04** | **INFORMATIONAL** | Rate Limiting | Rate limiting configured at Nginx gateway; in-memory fallback in FastAPI recommended. | Add `slowapi` or Redis-backed rate limiting middleware to FastAPI core. |

---

*Certified by Principal Cybersecurity Architect, November 27, 2026.*
