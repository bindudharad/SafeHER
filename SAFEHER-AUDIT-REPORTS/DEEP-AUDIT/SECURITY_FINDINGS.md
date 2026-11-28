# SafeHER Defensive Architecture & Security Audit

**Document ID:** SH-SEC-2026-V1  
**Audit Target:** SafeHER Core Architecture & Reference Implementations  
**Date:** November 26, 2026  
**Auditor:** Principal Cybersecurity & Digital Forensics Architect  
**Classification:** DEFENSIVE AUDIT / CONFIDENTIAL  

---

## 1. Executive Security Summary

SafeHER is engineered to assist survivors of digital abuse, cyberstalking, non-consensual deepfake generation, and extortion. Because digital abusers frequently possess physical or remote access to victims' devices, the security and cryptographic rigor of SafeHER are non-negotiable requirements.

This audit conducted an exhaustive defensive code review of:
- Authentication & JWT Token Handling
- Evidence Ingestion & Cryptographic Integrity
- Storage Encryption at Rest
- AI Inference Integrity & Anti-Spoofing
- Role-Based Access Control (RBAC) & Case Isolation
- Network Hardening, CORS, and Headers

---

## 2. Security Vulnerability Register

| Finding ID | Severity | Impacted File(s) & Line(s) | Vulnerability Description | Threat Impact | Recommended Mitigation | Status |
|---|---|---|---|---|---|---|
| **SEC-01** | **CRITICAL** | `backend/app.py:500-502`<br>`backend/db.py:93` | **Evidence Encryption at Rest Bypassed / Mocked:** The SQLite schema registers `storage_status = 'stored_encrypted'`, but `app.py` writes raw unencrypted bytes to disk via `open(dest_path, "wb").write(content)`. | Total exposure of intimate survivor images, extortion chats, and forensic evidence upon server or disk compromise. | Port CipherVault's `crypto/encryption.py` (AES-256-GCM + RSA-OAEP envelope encryption with CSPRNG 96-bit nonce) into `backend/storage.py`. | **VERIFIED** |
| **SEC-02** | **HIGH** | `backend/ai_service.py:266` | **Insecure C2PA Provenance Check via Byte Substring:** Provenance check searches for raw byte substrings `b"c2pa"` or `b"jumbf"` in file stream without validating signatures or certificates. | Trivial cryptographic spoofing: an attacker prepending 4 ASCII bytes `c2pa` tricks the engine into declaring C2PA provenance present. | Replace byte search with official `c2pa-python` SDK (`Reader.from_file()`), enforcing complete cryptographic validation of JUMBF manifest and signing certificates. | **VERIFIED** |
| **SEC-03** | **HIGH** | `backend/app.py:126-170` | **Missing Rate Limiting on Authentication Endpoints:** `/api/v1/auth/login` and `/api/v1/auth/register` have no rate limiting or brute-force protection. | Vulnerable to credential stuffing, automated password brute forcing, and resource exhaustion DoS attacks against PBKDF2 hashing. | Integrate `slowapi` with Redis or in-memory limiter to enforce strict limits (max 5 login attempts per minute per IP). | **VERIFIED** |
| **SEC-04** | **HIGH** | `backend/db.py:56-65`<br>`backend/auth.py:73-86` | **Lack of Role-Based Access Control (RBAC):** All registered users have identical flat privileges; no distinction exists between survivor, investigator, forensic examiner, or admin. | Cannot support forensic handoff to police or legal advocates without sharing survivor account credentials. | Add `role` column to `users` table and implement FastAPI dependency-based RBAC inspired by DEMS (`officer`, `inspector`, `admin`). | **VERIFIED** |
| **SEC-05** | **MEDIUM** | `backend/app.py:465-515`<br>`backend/db.py:95` | **Fictitious Malware Status Recording:** Database marks `malware_status = 'clean'` upon upload without performing any actual antimalware or sandbox inspection. | Survivors or examiners could download polyglot files, exploit payloads, or malicious scripts disguised as evidence. | Implement an async malware scanning hook (e.g. ClamAV daemon or YARA rules engine) before assigning `malware_status = 'clean'`. | **VERIFIED** |
| **SEC-06** | **MEDIUM** | `backend/auth.py:19, 73-100` | **Long-Lived JWT Tokens Without Revocation Mechanism:** JWT tokens expire after 24 hours (`TOKEN_EXPIRY_SECONDS = 86400`) with no refresh token flow and no token revocation blacklist. | If a survivor's device is seized or an access token is intercepted, logging out on the frontend does not invalidate the session on the backend. | Shorten access token expiry to 15-30 minutes, implement secure HttpOnly refresh tokens, and maintain an in-memory/DB token blacklist for instant logout. | **VERIFIED** |
| **SEC-07** | **MEDIUM** | `backend/ai_service.py:253-277` | **Heuristic Variance Mock for Deepfake Classification:** Model B deepfake score is calculated using `variance < 300.0` on raw pixel values rather than neural face forensics. | Survivors may receive false reassurance regarding genuine deepfakes or false alarm on authentic low-contrast media. | Replace variance heuristic with isolated neural inference services (Effort-AIGI-Detection, RetinaFace, ForensicHub). | **VERIFIED** |
| **SEC-08** | **LOW** | `backend/app.py:80-95` | **Missing HTTP Security Headers:** Application sets CORS headers but lacks HSTS, CSP (`Content-Security-Policy`), `X-Frame-Options`, and `X-Content-Type-Options`. | Susceptible to clickjacking and MIME-confusion attacks if deployed without an upstream reverse proxy. | Add FastAPI middleware injecting `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, and a strict CSP policy. | **VERIFIED** |

---

## 3. Deep Technical Analysis of High-Severity Issues

### 3.1 SEC-01: The Plaintext Evidence Vulnerability
In `backend/app.py`:
```python
# Lines 497-502
evi_id = f"evi-{uuid.uuid4().hex[:8]}"
stored_filename = f"{evi_id}{ext}"
dest_path = os.path.join(get_storage_dir(), stored_filename)
with open(dest_path, "wb") as out_file:
    out_file.write(content)
```
While `backend/db.py` sets the default storage status as:
```python
# Line 93
storage_status TEXT NOT NULL DEFAULT 'stored_encrypted',
```
This is a critical security discrepancy. The code tells the user and the database that evidence is encrypted, but writes plaintext bytes to the local directory.

#### Remediation Using CipherVault:
Port CipherVault's envelope encryption pattern:
```python
# Proposed backend/storage.py
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
import os

def store_encrypted_evidence(file_bytes: bytes, evidence_id: str, master_key: bytes) -> tuple[str, str]:
    # 1. Generate unique 256-bit AES key per evidence file
    file_key = AESGCM.generate_key(bit_length=256)
    aesgcm = AESGCM(file_key)
    nonce = os.urandom(12) # 96-bit CSPRNG nonce
    
    # 2. Encrypt file with AAD binding to evidence_id
    ciphertext = aesgcm.encrypt(nonce, file_bytes, evidence_id.encode('utf-8'))
    
    # 3. Store nonce + ciphertext to disk
    blob_filename = f"{evidence_id}.enc"
    with open(os.path.join(get_storage_dir(), blob_filename), "wb") as f:
        f.write(nonce + ciphertext)
        
    # 4. Wrap file_key with master key / RSA-OAEP
    wrapped_key = AESGCM(master_key).encrypt(os.urandom(12), file_key, None)
    return blob_filename, wrapped_key.hex()
```

### 3.2 SEC-02: Trivial C2PA Substring Bypass
In `backend/ai_service.py`:
```python
# Line 266
c2pa_detected = b"c2pa" in content.lower() or b"jumbf" in content.lower()
```
An attacker generating a malicious deepfake can bypass this check simply by including the string `"c2pa"` in the image metadata or user comments.

#### Remediation Using c2pa-python:
```python
import c2pa

def verify_c2pa_provenance(file_path: str) -> dict:
    try:
        reader = c2pa.Reader.from_file(file_path)
        manifest = json.loads(reader.json())
        return {
            "status": "verified",
            "active_manifest": manifest.get("active_manifest"),
            "claim_generator": reader.get_active_manifest().claim_generator,
            "signature_valid": True,
            "validation_status": reader.get_active_manifest().validation_status
        }
    except c2pa.C2paError as e:
        return {
            "status": "not_present_or_invalid",
            "detail": str(e),
            "signature_valid": False
        }
```

---

## 4. Defensive Hardening Architecture Matrix

| Security Domain | Existing Implementation | Hardened Target Implementation | Reference Repository |
|---|---|---|---|
| **Authentication** | PBKDF2-HMAC-SHA256 (120k) + HS256 JWT | Argon2id + HS256 JWT + Refresh Tokens + SlowAPI Rate Limiting | SafeHER + CipherVault |
| **Evidence Storage** | Plaintext disk write (`open(..., 'wb')`) | AES-256-GCM Envelope Encryption with 96-bit Nonce & RSA Key Wrapping | CipherVault |
| **Integrity Tracking** | Client/Server SHA-256 matching | SHA-256 + RSA-PSS Digital Signature Receipt | CipherVault |
| **Chain of Custody** | Static upload timestamp in SQLite | Immutable Audit Log + Custody Transfer Records | DEMS & CipherVault |
| **C2PA Provenance** | Byte substring match (`b'c2pa'`) | Official `c2pa-python` SDK cryptographic manifest validation | c2pa-python |
| **Access Control** | Single-user isolation per user_id | Multi-role RBAC (Survivor, Investigator, Legal, Admin) | DEMS |
| **Timeline Forensics** | Basic SQLite notes table | ISO 8601 Normalized Event Stream with Tags & Corroboration | timesketch |
| **Physical Defense** | Quick Exit button only | Quick Exit + Web Audio Siren + Fake Call Simulator + Journey Timer | NIRBHAYA |
