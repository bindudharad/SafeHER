# Deployment and Recovery Guide

## 1. Local Development
```powershell
cd C:\Projects\SafeHER\VSB\SafeHER\backend
python -m uvicorn app:app --reload --port 8000

cd C:\Projects\SafeHER\VSB\SafeHER\frontend
npm run dev
```

## 2. Production Deployment (Docker Compose + Caddy + ClamAV)
1. Copy `C:\Projects\SafeHER\VSB\SafeHER\.env.example` to `.env` and fill in `OWNER_ACTION_REQUIRED.md` values.
2. Start services:
   ```bash
   docker compose -f docker-compose.prod.yml up -d --build
   ```
3. Verify `https://<SAFEHER_DOMAIN>/api/v1/health` and `GET /api/v1/security/operational/health`.

## 3. Local-KEK to Cloud KMS Migration & Recovery
```bash
python backend/scripts/migrate_local_to_kms.py          # Dry-run
python backend/scripts/migrate_local_to_kms.py --execute # Creates *.pre_kms_migration_<ts>.bak backup first
```
- **Rollback:** Stop backend, restore `safeher.db` from `safeher.db.pre_kms_migration_<timestamp>.bak`, and set `SAFEHER_KMS_PROVIDER=local`.
