# SafeHER — Post-Cleanup Test Report

> Updated: 2026-11-27 10:14 IST  
> All checks executed after workspace organization and duplicate/stale-cache quarantine

---

## 1. Git Repository Integrity (`C:\Projects\SafeHER\VSB\SafeHER`)

| Check | Result |
|---|---|
| Repository root (`git rev-parse --show-toplevel`) | ✅ `C:/Projects/SafeHER/VSB/SafeHER` |
| Active branch (`git branch --show-current`) | ✅ `feature/safeher-open-source-integration` (also present: `feature/safeher-complete-remediation`, `main`) |
| HEAD commit (`git log -3 --oneline`) | ✅ `2be34a8 feat: unify internal SafeHER brand lockup and mobile header spacing` |
| Remote (`git remote -v`) | ✅ `https://github.com/bindudharad/SafeHER.git` |
| Tracked files (`git ls-files`) | ✅ 313 files |
| Working-tree state | ✅ 16 modified, ~40 untracked preserved intact |

---

## 2. Backend Verification (`backend/`)

- **Python:** 3.10.11
- **Imports (`import app, db, auth, schemas, ai_service`):** ✅ Passed (`Backend imports OK`)
- **Integration Tests (`python -m pytest test_backend_integration.py -v --tb=short -p no:asyncio`):**
  - ✅ **6 passed**, 1 warning (`StarletteDeprecationWarning`) in 47.69s (exit code 0)
  - `test_health_and_root` PASSED
  - `test_auth_and_cross_user_isolation` PASSED
  - `test_evidence_upload_integrity_download_and_delete` PASSED
  - `test_ai_text_analysis_real_model_and_validation` PASSED
  - `test_ai_image_validation_and_schema` PASSED
  - `test_complaints_cases_reporting_and_dashboard_workflow` PASSED

---

## 3. AI Model Readiness (`get_ai_health()`)

- **Text Model:** `Hate-speech-CNERG/indic-abusive-allInOne-MuRIL + unitary/toxic-bert` (`v4.0.0-multilingual`, `loaded: true`, supports `kn`, `kn-Latn`, `kn-en`, `hi`, `hi-Latn`, `en`)
- **Image Model:** `AdamCodd/vit-base-nsfw-detector` (`loaded: true`)
- **Model A:** `Effort-AIGI-Detection` (`models/effort_clip_l14_genimage.pth`, 1,213,769,519 bytes)
- **Model B:** `RetinaFace + DeepfakeBench` (`models/xception_best.pth`, 87,763,531 bytes)
- **C2PA:** `c2pa-python (Adobe / CAI)`

---

## 4. Frontend Verification (`frontend/`)

- **Node.js / npm:** `v24.22.3` / `11.19.1`
- **TypeScript (`npx tsc --noEmit`):** ✅ Exit 0
- **Vitest (`npx vitest run`):** ✅ **17 test files passed (17), 58 tests passed (58)** in 12.22s (exit 0)
- **Production Build (`npm run build` — `tsc -b && vite build`):** ✅ **2907 modules transformed, built in 6.86s** (exit 0)

---

## 5. Database, Evidence Vault & Keys

- **SQLite (`backend/safeher.db`):** ✅ 425,984 bytes, **29 tables** accessible (`users`: 109, `incidents`: 55, `evidence`: 15, `custody_records`: 15, `timeline_events`: 17, `user_safety_settings`: 10, `revoked_tokens`: 6, `journey_checkins`: 5, `threat_analyses`: 1, `complaint_drafts`: 1, `cases`: 1)
- **Encrypted Evidence (`backend/storage/evidence/`):** ✅ 15 `.enc` files + 6 quarantined malware test artifacts in `quarantine/`
- **Encryption Keys (`backend/storage/keys/`):** ✅ `kek-local-v1.key`, `master-v1_private.pem`, `master-v1_public.pem` intact
