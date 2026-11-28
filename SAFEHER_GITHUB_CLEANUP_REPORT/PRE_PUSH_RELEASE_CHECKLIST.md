# Pre-Push Release Checklist

- [x] Authoritative Git root verified (`C:\Projects\SafeHER\VSB\SafeHER`)
- [x] Dedicated cleanup branch created (`cleanup/safeher-independent-release`)
- [x] Pre-cleanup Git bundle backup created (`C:\Projects\SafeHER\SAFEHER-BACKUPS\PRE-CLEANUP-8c6c6c7.bundle`)
- [x] External research workspace (`C:\Projects\SafeHER\SafeHER-Research`) preserved untouched outside repo
- [x] No nested `.git` directories inside application repo
- [x] Scraped third-party site (`zsure_reference`, `zsure_preview.html`) and ZSure branding removed
- [x] Duplicate root 3D demos, legacy `*_sk1` prototypes, and redundant stage/audit report folders removed
- [x] Unused Python dependencies (`torchaudio`, `PyJWT`, `scikit-learn`, `joblib`) removed & `requirements.txt` converted to UTF-8
- [x] `frontend/package.json` & `package-lock.json` synced
- [x] Third-party notices (`THIRD_PARTY_NOTICES.md`) and model provenance (`MODEL_PROVENANCE.md`) verified
- [x] Secret scan (0 matches), `flake8` (0 errors), `bandit` (0 High), SBOM (82 components) verified
- [x] Frontend `oxlint`, `vitest` (58/58), and `vite build` passed
- [x] Backend `pytest` verified (108 passed, 0 failed, 2 optional fixture skips)
- [ ] **Awaiting user approval before committing and pushing `cleanup/safeher-independent-release` to GitHub**
