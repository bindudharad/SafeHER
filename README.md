# SafeHER Workspace Index

**Workspace Root:** `C:\Projects\SafeHER`

## Directory Guide

- **`VSB\SafeHER\`** — **Authoritative SafeHER Application** (Git repository, FastAPI backend, React/Vite frontend, SQLite database, encrypted evidence vault, AI model weights, and engineering docs).
- **`SafeHER-Research\`** — **11 Independent Reference Repositories** (kept separate from the main application).
- **`SAFEHER-AUDIT-REPORTS\`** — **Consolidated Historical Audit Reports** (`DEEP-AUDIT`, `FINAL-7-STAGE-AUDIT`, `REMEDIATION-FINAL-REPORT`, `USER-FRIENDLINESS`).
- **`SAFEHER-BACKUPS\`** — **Preserved Recovery Points & Early Archives** (`STAGE0-BASELINE`, `REMEDIATION-BACKUP`, `EARLY-ARCHIVES`).
- **`SAFEHER-DOCUMENTATION\`** — **Standalone Project Blueprints, Requirements, PDFs & Presentation Docs**.
- **`SAFEHER_DUPLICATE_QUARANTINE\`** — **Quarantined Duplicates & Stale Caches** (nothing permanently deleted; recoverable).
- **`SAFEHER_PROJECT_CLEANUP_REPORT\`** — **Complete Inventory, Duplicate, Quarantine & Post-Cleanup Verification Reports**.

## Quick Commands (from `VSB\SafeHER`)

```powershell
# Backend integration tests
cd C:\Projects\SafeHER\VSB\SafeHER\backend
python -m pytest test_backend_integration.py -v --tb=short -p no:asyncio

# Frontend tests & production build
cd C:\Projects\SafeHER\VSB\SafeHER\frontend
npx vitest run
npm run build
```
