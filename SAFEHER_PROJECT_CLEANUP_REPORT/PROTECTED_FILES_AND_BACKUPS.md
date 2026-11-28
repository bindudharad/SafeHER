# SafeHER — Protected Files and Backups

> Generated: 2026-11-27 09:57 IST

---

## 1. Encryption Keys (NEVER deleted, NEVER moved, NEVER exposed)

| File | Location | Purpose |
|---|---|---|
| `master-v1_private.pem` | `VSB\SafeHER\backend\storage\keys\` | RSA-2048 master private key |
| `master-v1_public.pem` | `VSB\SafeHER\backend\storage\keys\` | RSA-2048 master public key |
| `kek-local-v1.key` | `VSB\SafeHER\backend\storage\keys\` | AES-256 key-encryption key |

**Backup copies preserved in:**
- `SAFEHER-BACKUPS\STAGE0-BASELINE\...\backend\storage\keys\` (2 key files)
- `SAFEHER-BACKUPS\REMEDIATION-BACKUP\...\source_snapshot\backend\storage\keys\` (3 key files)

> [!CAUTION]
> Key contents are NOT displayed in this report. Keys were NOT moved, renamed, or modified during cleanup.

---

## 2. Database Files

| File | Location | Size | Status |
|---|---|---|---|
| `safeher.db` | `VSB\SafeHER\backend\` | 416 KB (425,984 bytes) | ✅ Active — most current |
| `safeher.db` | `SAFEHER-BACKUPS\REMEDIATION-BACKUP\...\source_snapshot\backend\` | 408 bytes | 📦 Backup snapshot |
| `safeher.db` | `SAFEHER-BACKUPS\STAGE0-BASELINE\...\project_filesystem\backend\` | 208 bytes | 📦 Earlier baseline |

> Database was NOT modified during cleanup. Size differences reflect the progression from initial setup through remediation.

---

## 3. Encrypted Evidence Files

15 encrypted evidence files preserved at `VSB\SafeHER\backend\storage\evidence\`:
- `evi-1b1cc7e8.enc` through `evi-ffa42d1d.enc`
- 6 quarantined malware test artifacts in `evidence\quarantine\`

**None were deleted, moved, or modified.**

---

## 4. AI Model Weights

| Model | Location | Size | Status |
|---|---|---|---|
| `effort_clip_l14_genimage.pth` | `VSB\SafeHER\models\` | 1.21 GB | ✅ Intact |
| `xception_best.pth` | `VSB\SafeHER\models\` | 87.8 MB | ✅ Intact |
| `README.md` | `VSB\SafeHER\models\` | 5.3 KB | ✅ Intact |

---

## 5. Git History

| Item | Location | Status |
|---|---|---|
| `.git/` repository | `VSB\SafeHER\.git\` | ✅ Intact — 3 commits, 2 branches |
| `repo_history.bundle` | `SAFEHER-BACKUPS\REMEDIATION-BACKUP\...\` | ✅ Preserved (16.5 MB) |
| `.git/` backup | `SAFEHER-BACKUPS\STAGE0-BASELINE\...\project_filesystem\.git\` | ✅ Preserved |

---

## 6. Configuration Files

| File | Location | Status |
|---|---|---|
| `.gitignore` | `VSB\SafeHER\` | ✅ Intact |
| `package-lock.json` | `VSB\SafeHER\frontend\` | ✅ Intact |
| `requirements.txt` | `VSB\SafeHER\backend\` | ✅ Intact |
| `docker-compose.prod.yml` | `VSB\SafeHER\` | ✅ Intact |
| `vite.config.ts` | `VSB\SafeHER\frontend\` | ✅ Intact |
| `tailwind.config.js` | `VSB\SafeHER\frontend\` | ✅ Intact |
| `tsconfig.json` | `VSB\SafeHER\frontend\` | ✅ Intact |

---

## 7. Research Repositories (All 11 preserved)

All research repositories under `SafeHER-Research\` were preserved as-is. No research repository was deleted, merged, or modified.

---

## 8. Historical Reports (All preserved)

### Inside Application Repository (VSB\SafeHER):
- SAFEHER_STAGE1_REPORT through SAFEHER_STAGE6_STAGE7_REPORT (Stages 1-7)
- SAFEHER_IMPLEMENTATION_REPORT
- SAFEHER_PRETRAINED_AI_REPORT
- SAFEHER_MULTILINGUAL_DATASET

### Consolidated in SAFEHER-AUDIT-REPORTS:
- DEEP-AUDIT (9 files)
- FINAL-7-STAGE-AUDIT (10 files)
- REMEDIATION-FINAL-REPORT (12 files)
- USER-FRIENDLINESS (6 files)

### Baseline Reports in SAFEHER-BACKUPS\STAGE0-BASELINE:
- STAGE0_MASTER_REPORT.md and 8 supporting reports

---

## 9. Licence & Compliance Documents

| Document | Authoritative Location |
|---|---|
| C2PA_LICENSE_COMPLIANCE.md | `VSB\SafeHER\` |
| MODEL_PROVENANCE.md | `VSB\SafeHER\` |
| THIRD_PARTY_NOTICES.md | `VSB\SafeHER\` (3,985 bytes — most complete) |
| FORENSIC_LICENSE_COMPLIANCE.md | `VSB\SafeHER\` |
| FORENSIC_MODEL_PROVENANCE.md | `VSB\SafeHER\` |
| SAFEHER_PRETRAINED_MODEL_CATALOG.md | `VSB\SafeHER\` |
