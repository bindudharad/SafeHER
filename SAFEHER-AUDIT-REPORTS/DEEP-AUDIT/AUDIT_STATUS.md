# SafeHER Deep Technical Audit: Audit Completion Status & Evidence Record

**Audit Record ID:** SH-STATUS-2026-V1  
**Timestamp:** 2026-11-26 23:28:00 IST  
**Audit Scope:** SafeHER Core Platform and 11 Cloned Reference Repositories  
**Lead Auditor:** Senior Principal Architect, AI/ML Research Engineer & Cybersecurity Specialist  

---

## 1. Audit Scope & Repository Verification Summary

All 12 targeted repositories (SafeHER main codebase plus 11 research repositories) were thoroughly inventoried and inspected against project-owned source, configuration, documentation, test, script, and model-related files.

| # | Repository Name | Local Path | Git Status & Commit | Total Files | Project Files | Project Size | Verification Status |
|---|---|---|---|---|---|---|---|
| **0** | **SafeHER (Main Codebase)** | `C:\Users\Bindudhara D\Downloads\VSB\SafeHER` | `main` (`2be34a8`, clean) | 27,367 | 322 | 4.88 MB | **VERIFIED FULLY** |
| **1** | **NIRBHAYA** | `C:\Projects\SafeHER\SafeHER-Research\NIRBHAYA` | `master` (`4516f0a`, clean) | 152 | 123 | 1.44 MB | **VERIFIED FULLY** |
| **2** | **DEMS** | `C:\Projects\SafeHER\SafeHER-Research\DEMS-DIGITAL_EVIDENCE_MANAGEMENT_SYSTEM` | `main` (`d25f142`, clean) | 82 | 52 | 5.88 MB | **VERIFIED FULLY** |
| **3** | **CipherVault** | `C:\Projects\SafeHER\SafeHER-Research\CipherVault` | `main` (`da711c3`, clean) | 100 | 70 | 0.38 MB | **VERIFIED FULLY** |
| **4** | **ForensicHub** | `C:\Projects\SafeHER\SafeHER-Research\ForensicHub` | `master` (`b644fa8`, clean) | 311 | 282 | 10.79 MB | **VERIFIED FULLY** |
| **5** | **DeepfakeBench** | `C:\Projects\SafeHER\SafeHER-Research\DeepfakeBench` | `main` (`f188b1c`, clean) | 271 | 240 | 4.53 MB | **VERIFIED FULLY** |
| **6** | **Guardify** | `C:\Projects\SafeHER\SafeHER-Research\Guardify` | `main` (`1d01c48`, clean) | 103 | 74 | 2.71 MB | **VERIFIED FULLY** |
| **7** | **retinaface** | `C:\Projects\SafeHER\SafeHER-Research\retinaface` | `master` (`1984ad3`, clean) | 75 | 45 | 11.90 MB | **VERIFIED FULLY** |
| **8** | **c2pa-python** | `C:\Projects\SafeHER\SafeHER-Research\c2pa-python` | `main` (`26cad53`, clean) | 159 | 130 | 48.32 MB | **VERIFIED FULLY** |
| **9** | **iris-web** | `C:\Projects\SafeHER\SafeHER-Research\iris-web` | `master` (`37c5521`, clean) | 56 | 27 | 0.99 MB | **PARTIALLY VERIFIED (Submodules Empty)** |
| **10** | **timesketch** | `C:\Projects\SafeHER\SafeHER-Research\timesketch` | `master` (`857504e`, clean) | 1,138 | 1,015 | 126.18 MB | **VERIFIED FULLY** |
| **11** | **Effort-AIGI-Detection** | `C:\Projects\SafeHER\SafeHER-Research\Effort-AIGI-Detection` | `main` (`96f5dea`, clean) | 120 | 91 | 34.03 MB | **VERIFIED FULLY** |
| **TOTAL** | **All 12 Repositories** | | | **29,934** | **2,471** | **252.03 MB** | **COMPREHENSIVE AUDIT COMPLETE** |

*Note on SafeHER Location:* The workspace root `C:\Projects\SafeHER` hosts `SafeHER-Research\` (the 11 reference repositories) and the audit output directory `SAFEHER_DEEP_AUDIT_REPORT\`. The working codebase of SafeHER itself was identified at `C:\Users\Bindudhara D\Downloads\VSB\SafeHER` (git remote: `https://github.com/bindudharad/SafeHER.git`, branch `main`, verified clean working tree).

---

## 2. Inventory & Inspection Methodology

### 2.1 Files Inventoried
- **Total Files Inventoried Across All Repositories:** 29,934 files.
- **Project-Owned Source, Configuration, and Documentation Files Audited:** 2,471 files.
- **Complete File-by-File Record:** Persisted in `REPOSITORY_INVENTORY.csv`.

### 2.2 Files Excluded from Direct Reading (Per Rule 3 & Rule 4)
In strict compliance with audit instructions ("Do not waste time reading the contents of dependency internals or generated build artifacts... Inventory those directories and explain their purpose and approximate size instead"):
- `node_modules` directories (SafeHER frontend: ~27,000 files, ~460 MB; DEMS frontend; Guardify web).
- `.git` internal object databases.
- `.pytest_cache`, `__pycache__`, and compiled `.pyc` files.
- `dist` and `build` production bundles.
- Generated temporary coverage logs and binary sample media.

---

## 3. Execution Verification Record

### 3.1 Tests & Inspection Commands Executed Safely
1. **Repository Inventory & Git Status:** Executed non-destructive Git commands (`git rev-parse`, `git status`, `git remote -v`) across all 12 repos. All working trees confirmed unmodified and clean.
2. **Directory & Size Calculation:** Executed custom Python AST and filesystem crawlers to calculate file counts, byte sizes, and file type distributions.
3. **Endpoint & Route Inspection:** Parsed FastAPI AST trees in SafeHER (`backend/app.py`), DEMS (`app/main.py`), and Guardify (`apps/api/main.py`).
4. **Cryptographic & Model Analysis:** Inspected implementation files for AES-256-GCM, RSA-OAEP, RSA-PSS, C2PA, MuRIL, and RetinaFace.
5. **License Verification:** Audited license headers, `LICENSE`, `LICENCE`, `LICENSE-MIT`, and `AUTHORS` files across all repositories.

### 3.2 Tests & Operations Explicitly NOT Run (Per Rule 3, 6, 11, 12)
1. **Did NOT download large pretrained checkpoints or datasets:** Avoided pulling multi-gigabyte models from Google Drive, Baidu, or HuggingFace during the audit.
2. **Did NOT train or fine-tune any models:** Zero GPU training runs executed.
3. **Did NOT run unknown executables or installation scripts:** Scripts like `install.sh`, `release_to_pypi.sh`, and `scripts/dev-up.sh` were read and inspected, never executed.
4. **Did NOT execute destructive database migrations:** No SQLite or PostgreSQL tables were dropped or migrated.
5. **Did NOT modify, move, rename, or touch any existing repository files:** Zero changes made outside `C:\Projects\SafeHER\SAFEHER_DEEP_AUDIT_REPORT\`.

---

## 4. Key Unverified Claims & Discrepancies Uncovered

| Claim / Documentation Reference | Actual Code Evidence | Reality Classification |
|---|---|---|
| **SafeHER Model A & Model B AI Detection:** SafeHER documentation mentions Model A (AI-generated image detection) and Model B (deepfake detection). | `backend/ai_service.py:253-256` uses `np.var(img_np) < 300.0` as a deepfake score heuristic and `AdamCodd/vit-base-nsfw-detector` for NSFW. | **MOCKED / HEURISTIC ONLY** (No facial deepfake model, no generator artifact detector). |
| **SafeHER Evidence Storage Status:** Database column records `storage_status = 'stored_encrypted'`. | `backend/app.py:500-501` writes raw unencrypted bytes to disk via `open(dest_path, "wb").write(content)`. | **FALSE INTEGRITY CLAIM / CRITICAL VULNERABILITY** (Plaintext storage). |
| **SafeHER C2PA Content Credentials Check:** System claims C2PA provenance detection. | `backend/ai_service.py:266` executes `b"c2pa" in content.lower() or b"jumbf" in content.lower()`. | **TRIVIAL HEURISTIC** (Easily spoofable byte search; no signature or certificate validation). |
| **iris-web Incident Response Platform:** `iris-web` repository claimed to contain full DFIR incident management frontend and backend. | `iris-web/.gitmodules` points to `iris-backend` and `iris-frontend`, but both submodules are completely uninitialized (empty directories). | **UNVERIFIED / SUBMODULE NOT CLONED** (Only docker-compose and build scripts present). |
| **NIRBHAYA Deepfake Detection:** NIRBHAYA frontend features a "Deepfake Detective" page. | `NIRBHAYA/backend/services/deepfake_inspector.py:1` explicitly confirms: *"This module does not claim to detect deepfakes. It validates file signatures... and reports that authenticity was NOT determined."* | **HONEST CONTAINER INSPECTION ONLY** (Accurately documented by NIRBHAYA author). |
| **Guardify Multilingual Kannada Support:** General assumption that Guardify supports Kannada digital abuse. | `Guardify/src/guardify/preprocessing/lexicon.py` contains Hindi, Hinglish, and English abuse words; zero Kannada tokens in lexicon. | **PARTIAL** (The underlying Google MuRIL model supports Kannada, but Guardify's lexicon does not). |

---

## 5. Missing Dependencies & Inaccessible External Resources

1. **Academic Cloud Weights:** Pretrained weights for Effort-AIGI-Detection, DeepfakeBench, and ForensicHub are hosted on external Google Drive and Baidu Netdisk links rather than bundled in git. They must be downloaded manually or via automated curl scripts during Stage 3.
2. **`iris-web` Git Submodules:** Running `git submodule update --init --recursive` is required if full inspection of IRIS Django backend code is desired in the future.
3. **Hardware Requirements for CLIP-L/14:** Effort-AIGI-Detection requires an NVIDIA GPU with at least 6 GB VRAM for responsive inference (<1s per frame). On CPU, inference takes 3-6 seconds.

---

## 6. Outstanding Architectural Questions for the User & Next Assistant

1. **Product Licensing Strategy:** Is SafeHER intended to be open-source (e.g. Apache-2.0 / AGPL-3.0) or a commercial/institutional SaaS platform? (This dictates whether `CC BY-NC 4.0` models like Effort and DeepfakeBench can be used directly or must be replaced with MIT-licensed alternatives).
2. **Hardware Deployment Environment:** Will SafeHER run on a server with an NVIDIA GPU (CUDA), or must all models be optimized and quantized for CPU-only inference via ONNX Runtime?
3. **User Roles Scope:** Should SafeHER support police/investigator logins directly (as in DEMS), or should it remain strictly a survivor-centric personal vault with one-way complaint export?
