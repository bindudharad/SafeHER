# SafeHER — Repository Comparison Report

> Generated: 2026-11-27 09:57 IST

---

## Discovered Git Repositories: 13 total

### 1. AUTHORITATIVE APPLICATION REPOSITORY

| Property | Value |
|---|---|
| **Path** | `C:\Projects\SafeHER\VSB\SafeHER` |
| **Remote** | `https://github.com/bindudharad/SafeHER.git` |
| **Current Branch** | `feature/safeher-complete-remediation` |
| **Latest Commit** | `2be34a8` feat: unify internal SafeHER brand lockup and mobile header spacing |
| **Other Branches** | `main`, `remotes/origin/main` |
| **Tracked Files** | 313 |
| **Modified Files** | 16 (working-tree changes) |
| **Untracked Files** | ~40 (new features, tests, models, reports) |
| **Classification** | ✅ **CANONICAL APPLICATION** |

### 2. STAGE0 BASELINE BACKUP REPOSITORY

| Property | Value |
|---|---|
| **Path** | `C:\Projects\SafeHER\SAFEHER-BACKUPS\STAGE0-BASELINE\BACKUP_2026-11-27_0047\project_filesystem` |
| **Remote** | `https://github.com/bindudharad/SafeHER.git` |
| **Current Branch** | `main` |
| **Latest Commit** | `2be34a8` (same commit hash as canonical) |
| **Tracked Files** | 313 (identical tracked file list) |
| **Working-tree** | 4 modified files, ~10 untracked (earlier snapshot of untracked work) |
| **Classification** | 📦 **HISTORICAL BACKUP** — Earlier snapshot taken before remediation began. Contains node_modules (now quarantined). Key source files partially differ from canonical (older versions of `app.py`, `ai_service.py`, `db.py`). |

### 3–13. RESEARCH REPOSITORIES (11 independent clones)

All located under `C:\Projects\SafeHER\SafeHER-Research\`:

| # | Repository | Remote Owner | Purpose | Classification |
|---|---|---|---|---|
| 3 | `c2pa-python` | contentauth/c2pa-python | C2PA content authenticity SDK | 🔬 Reference |
| 4 | `CipherVault` | third-party | Evidence encryption vault reference | 🔬 Reference |
| 5 | `DeepfakeBench` | SCLBD/DeepfakeBench | Deepfake detection benchmark | 🔬 Reference |
| 6 | `DEMS-DIGITAL_EVIDENCE_MANAGEMENT_SYSTEM` | third-party | Evidence management reference | 🔬 Reference |
| 7 | `Effort-AIGI-Detection` | third-party | AI-generated image detection | 🔬 Reference |
| 8 | `ForensicHub` | third-party | Digital forensics reference | 🔬 Reference |
| 9 | `Guardify` | third-party | Security platform reference | 🔬 Reference |
| 10 | `iris-web` | dfir-iris/iris-web | Incident response platform | 🔬 Reference |
| 11 | `NIRBHAYA` | third-party | Women's safety application | 🔬 Reference |
| 12 | `retinaface` | serengil/retinaface | Face detection model library | 🔬 Reference |
| 13 | `timesketch` | google/timesketch | Timeline forensic analysis | 🔬 Reference |

> **Note:** All research repositories are independent Git clones used as reference material. None are duplicates of the SafeHER application. None were modified or merged. All are preserved as-is.

---

## Duplicate Repository Analysis

| Comparison | Main App (VSB\SafeHER) | Stage0 Backup |
|---|---|---|
| Same remote? | ✅ Yes | ✅ Yes |
| Same commit history? | ✅ Yes (same HEAD commit `2be34a8`) | ✅ Yes |
| Same tracked files? | ✅ 313 tracked | ✅ 313 tracked |
| Same branch? | `feature/safeher-complete-remediation` | `main` |
| Working-tree state | 16 modified + ~40 untracked (latest work) | 4 modified + ~10 untracked (earlier state) |
| Verdict | **AUTHORITATIVE** — has the latest remediation work | **BACKUP** — preserved for recovery |
