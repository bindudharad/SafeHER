# Test & Regression Results

All tests were executed **after** the final code edits on branch `feature/safeher-open-source-integration`.

## 1. Backend Full Pytest Suite
- **Command**: `python -m pytest -p no:asyncio -q --tb=short` (in `C:\Projects\SafeHER\VSB\SafeHER\backend`)
- **Result**: **`109 passed in 103.33s (0:01:43)`** (0 failed, 0 skipped).
- Includes all 104 baseline tests (Stages 1–7, crypto vault, security hardening, C2PA & forensics, AI pretrained models, backend integration) **plus** 5 new tests in `backend/test_forensic_metadata_and_c2pa_fixtures.py` covering:
  - Magic-byte file type verification & extension/MIME spoofing detection (`filetype`)
  - EXIF metadata extraction (`ExifRead`)
  - Perceptual hashing & near-duplicate similarity (`ImageHash`)
  - Authenticated `GET /api/v1/evidence/{evidence_id}/metadata` endpoint (owner 200, unauthorized 404)
  - Real `c2pa-org/public-testfiles` valid manifest inspection and tampered-byte detection (`c2pa_status='invalid_credentials'`, `signature_valid=False`).

## 2. Frontend Automated Vitest Suite
- **Command**: `npm test -- --run` (in `C:\Projects\SafeHER\VSB\SafeHER\frontend`)
- **Result**: **`17 passed (17)` test files, `58 passed (58)` tests** in `8.73s` (0 failed).

## 3. Frontend Production Build & TypeScript Check
- **Command**: `npm run build` (in `C:\Projects\SafeHER\VSB\SafeHER\frontend`)
- **Result**: **`built in 4.56s`** (`dist/` generated cleanly, 0 errors).

## 4. CycloneDX SBOM Generation
- **Command**: `python backend/scripts/generate_sbom.py --out C:\Projects\SafeHER\SAFEHER_GITHUB_RESEARCH_AND_COMPLETION_REPORT\safeher-sbom.json`
- **Result**: **86 components** (59 Python packages, 27 npm packages).
