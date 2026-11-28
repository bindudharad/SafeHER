# Final Deployment Guide

## Local Development
```powershell
cd C:\Projects\SafeHER\VSB\SafeHER\backend
python -m uvicorn app:app --reload --port 8000

cd C:\Projects\SafeHER\VSB\SafeHER\frontend
npm run dev
```

## Production (Docker Compose + Caddy + ClamAV)
```bash
cp .env.example .env  # Populate secrets & domain
docker compose -f docker-compose.prod.yml up -d --build
```

## Local-KEK to Cloud KMS Migration & Rollback
```bash
python backend/scripts/migrate_local_to_kms.py          # Dry-run
python backend/scripts/migrate_local_to_kms.py --execute # Creates timestamped DB backup first
```
Rollback: Stop backend, restore `safeher.db` from `*.pre_kms_migration_<ts>.bak`, set `SAFEHER_KMS_PROVIDER=local`.
