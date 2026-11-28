# SafeHER — Master Project Inventory

> Generated: 2026-11-27 10:13 IST  
> Workspace Root: `C:\Projects\SafeHER`

---

## 1. Authoritative Application Root

- **Path:** `C:\Projects\SafeHER\VSB\SafeHER`
- **Git Remote:** `https://github.com/bindudharad/SafeHER.git`
- **Active Branch:** `feature/safeher-open-source-integration` (also present: `feature/safeher-complete-remediation`, `main`, `remotes/origin/main`)
- **Latest Commit:** `2be34a8` (`feat: unify internal SafeHER brand lockup and mobile header spacing`)
- **Tracked Files:** 313
- **Working Tree:** 16 modified files, ~40 untracked files/directories (active Stage 1–7 remediation & feature work)

---

## 2. Top-Level Workspace Inventory (`C:\Projects\SafeHER`)

| Directory / File | Purpose | Classification |
|---|---|---|
| `VSB\SafeHER\` | Canonical SafeHER application Git repository (backend, frontend, models, docs, tests, stage reports) | **Authoritative Application** |
| `SafeHER-Research\` | 11 independent third-party reference Git repositories (`c2pa-python`, `CipherVault`, `DeepfakeBench`, `DEMS-DIGITAL_EVIDENCE_MANAGEMENT_SYSTEM`, `Effort-AIGI-Detection`, `ForensicHub`, `Guardify`, `iris-web`, `NIRBHAYA`, `retinaface`, `timesketch`) | **Research References (Preserved)** |
| `SAFEHER-AUDIT-REPORTS\` | Consolidated historical audit reports (`DEEP-AUDIT`, `FINAL-7-STAGE-AUDIT`, `REMEDIATION-FINAL-REPORT`, `USER-FRIENDLINESS`) | **Historical Audits (Preserved)** |
| `SAFEHER-BACKUPS\` | Recovery points (`STAGE0-BASELINE`, `REMEDIATION-BACKUP`, `EARLY-ARCHIVES` containing `SafeHER.zip` and `SafeHER (2).zip`) | **Backups & Archives (Preserved)** |
| `SAFEHER-DOCUMENTATION\` | Standalone project blueprints, requirements, work distribution, PDFs, and presentation DOCX | **Standalone Documentation** |
| `SAFEHER_DUPLICATE_QUARANTINE\` | Timestamped quarantine folders (`CLEANUP_2026-11-27_0952`, `CLEANUP_2026-11-27_1012`) holding verified duplicates and stale caches | **Quarantine (Recoverable)** |
| `SAFEHER_PROJECT_CLEANUP_REPORT\` | All 10 cleanup, inventory, duplicate, quarantine, and verification reports | **Cleanup Reports** |
| `README.md` | Workspace-level index explaining all top-level directories | **Workspace Index** |

---

## 3. Application Architecture & Technology Stack (`VSB\SafeHER`)

### Backend (`backend/`)
- **Runtime:** Python 3.10.11, FastAPI, Uvicorn, Pydantic v2
- **Database:** SQLite (`backend/safeher.db`, 425,984 bytes, 29 tables)
- **Authentication & Security:** `auth.py`, `security/` (PBKDF2-HMAC-SHA256, HS256 JWT, RSA-2048 + AES-256 KEK in `backend/storage/keys/`)
- **Evidence Vault:** `backend/storage/evidence/` (15 encrypted `.enc` files + 6 quarantined malware test artifacts in `quarantine/`)
- **AI/ML & Forensics:** `ai_service.py`, `ai/` (`models/model_a.py`, `inference_coordinator.py`, `nlp/`, `workers/`), `forensics/` (C2PA verification, tampering localization, evidence graph)
- **Model Weights (`models/`):**
  - `effort_clip_l14_genimage.pth` (1,213,769,519 bytes / 1.21 GB)
  - `xception_best.pth` (87,763,531 bytes / 87.8 MB)

### Frontend (`frontend/`)
- **Runtime:** Node.js v24.22.3, npm 11.19.1
- **Stack:** React 19, TypeScript, Vite 8, Tailwind CSS, Three.js, WebGPU (`vgpu`), GSAP
- **Testing:** Vitest 5.1.1 (17 test files, 58 tests)
- **Build Output:** `frontend/dist/` (verified clean with `npm run build`)

### In-Repo Documentation & Stage Reports (`VSB\SafeHER\`)
- `docs/` (43 tracked files: project architecture & Member 3 handover)
- `reports/final-project-audit/` (tracked audit artifacts)
- `SAFEHER_STAGE1_REPORT/` through `SAFEHER_STAGE6_STAGE7_REPORT/`
- `SAFEHER_IMPLEMENTATION_REPORT/`, `SAFEHER_PRETRAINED_AI_REPORT/`, `SAFEHER_MULTILINGUAL_DATASET/`
- Canonical compliance/provenance docs: `C2PA_LICENSE_COMPLIANCE.md`, `MODEL_PROVENANCE.md`, `THIRD_PARTY_NOTICES.md`, `FORENSIC_LICENSE_COMPLIANCE.md`, `FORENSIC_MODEL_PROVENANCE.md`, `SAFEHER_PRETRAINED_MODEL_CATALOG.md`
