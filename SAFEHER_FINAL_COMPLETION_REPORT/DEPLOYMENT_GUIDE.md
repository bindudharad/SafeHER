# SafeHER Deployment Guide

## 1. Local Development
```powershell
# Backend
cd C:\Projects\SafeHER\VSB\SafeHER\backend
python -m uvicorn app:app --reload --port 8000

# Frontend (separate terminal)
cd C:\Projects\SafeHER\VSB\SafeHER\frontend
npm run dev
```

## 2. Integration / Sandbox Testing
```powershell
cd C:\Projects\SafeHER\VSB\SafeHER\backend
python -m pytest -p no:asyncio test_cloud_kms.py test_tampering_localization_real.py test_sms_delivery.py test_clamav_and_tls.py -v
```

## 3. Staging & Production (Docker Compose + Caddy + ClamAV)
1. Copy `.env.example` to `.env` in `C:\Projects\SafeHER\VSB\SafeHER`.
2. Populate required secrets and infrastructure variables (see `OWNER_ACTION_REQUIRED.md`).
3. For **Staging** (Let's Encrypt Staging CA), mount `./caddy/Caddyfile.staging:/etc/caddy/Caddyfile:ro` in `docker-compose.prod.yml`.
4. For **Production**:
   ```bash
   docker compose -f docker-compose.prod.yml up -d --build
   ```
5. Verify health:
   - `https://<SAFEHER_DOMAIN>/api/v1/health`
   - `GET /api/v1/security/operational/health` (authenticated admin/analyst)

## 4. Local-KEK to Cloud KMS Migration & Backup
```bash
# 1. Dry-run inventory & integrity check
python backend/scripts/migrate_local_to_kms.py

# 2. Execute migration (creates automatic timestamped *.pre_kms_migration_*.bak DB backup)
python backend/scripts/migrate_local_to_kms.py --execute
```
- **Rollback:** Stop backend, restore `safeher.db` from `safeher.db.pre_kms_migration_<timestamp>.bak`, and revert `SAFEHER_KMS_PROVIDER=local`.
