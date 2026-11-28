# Git Tracked Files Audit

- **Repository Root:** `C:\Projects\SafeHER\VSB\SafeHER`
- **Cleanup Branch:** `cleanup/safeher-independent-release` (branched from `feature/safeher-100-percent-completion` @ `8c6c6c7`)
- **Pre-Cleanup Backup Bundle:** `C:\Projects\SafeHER\SAFEHER-BACKUPS\PRE-CLEANUP-8c6c6c7.bundle`
- **Tracked Files Before Cleanup:** 477
- **Tracked Files After Cleanup:** 310
- **Total Tracked Size After Cleanup:** 16.53 MB
- **Nested `.git` Repositories Found:** None (only root `.git`)

## Ignored / Excluded Runtime Artifacts (Verified via `.gitignore`)
- `.env`, `.env.*` (except `.env.example`)
- `backend/safeher.db`, `*.db`, `backend/storage/`
- `models/*.pth`, `*.pt`, `*.onnx`, `*.safetensors`
- `frontend/node_modules/`, `frontend/dist/`, `.vite/`
- `__pycache__/`, `.pytest_cache/`, `.mypy_cache/`, `.ruff_cache/`
- `*.log`, `*.zip`, `*.tar.gz`, `sbom.json`
