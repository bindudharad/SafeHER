# SafeHER — Cleanup Summary

> Generated: 2026-11-27 09:58 IST

---

## Scan Statistics

| Metric | Value |
|---|---|
| **Total files scanned** | ~58,000+ |
| **Total directories scanned** | ~2,500+ |
| **Git repositories discovered** | 13 (1 app + 1 backup + 11 research) |

---

## Duplicate Analysis Results

| Category | Count |
|---|---|
| **Exact duplicate files** | 41 (3 standalone docs + 38 files across 4 folder duplicates) |
| **Exact duplicate folders** | 4 (Stage 1, 2, 3, 6-7 report folders at workspace root) |
| **Duplicate git bundles** | 1 (identical 16.5 MB bundle in two locations) |
| **Similar but different files** | 1 (`THIRD_PARTY_NOTICES.md` — older/smaller version at root vs newer in app) |
| **Redundant reproducible caches** | 1 (404 MB `node_modules` in Stage0 backup) |
| **Orphaned generated files** | 1 (`.pytest_cache` at workspace root) |

---

## Actions Taken

### Quarantined (moved to `SAFEHER_DUPLICATE_QUARANTINE\CLEANUP_2026-11-27_0952\`)

| Item | Reason | Space Recovered |
|---|---|---|
| 4 stage report folders from workspace root | Exact SHA-256 match with copies inside `VSB\SafeHER\` | ~190 KB |
| `C2PA_LICENSE_COMPLIANCE.md` from root | Exact SHA-256 match with `VSB\SafeHER\` copy | 1.5 KB |
| `MODEL_PROVENANCE.md` from root | Exact SHA-256 match with `VSB\SafeHER\` copy | 2.5 KB |
| `THIRD_PARTY_NOTICES.md` from root | Older version; authoritative copy in `VSB\SafeHER\` | 2.4 KB |
| `safeher_history.bundle` from Stage0 | Exact SHA-256 match with Remediation backup bundle | 16.5 MB |
| `.pytest_cache` from root | Orphaned cache, no Python project at root | 0.5 KB |
| `node_modules` from Stage0 backup | Reproducible from `package-lock.json` | ~404 MB |

**Total space recovered: ~420 MB** (mostly from the duplicate node_modules)

### Reorganized

| Original Location | New Location | Purpose |
|---|---|---|
| `SAFEHER_DEEP_AUDIT_REPORT` | `SAFEHER-AUDIT-REPORTS\DEEP-AUDIT` | Consolidated audit reports |
| `SAFEHER_FINAL_7_STAGE_AUDIT` | `SAFEHER-AUDIT-REPORTS\FINAL-7-STAGE-AUDIT` | Consolidated audit reports |
| `SAFEHER_REMEDIATION_FINAL_REPORT` | `SAFEHER-AUDIT-REPORTS\REMEDIATION-FINAL-REPORT` | Consolidated audit reports |
| `SAFEHER_USER_FRIENDLINESS_REPORT` | `SAFEHER-AUDIT-REPORTS\USER-FRIENDLINESS` | Consolidated audit reports |
| `SAFEHER_STAGE0_BASELINE` | `SAFEHER-BACKUPS\STAGE0-BASELINE` | Consolidated backups |
| `SAFEHER_REMEDIATION_BACKUP` | `SAFEHER-BACKUPS\REMEDIATION-BACKUP` | Consolidated backups |

### Preserved (NOT modified)

| Item | Reason |
|---|---|
| `VSB\SafeHER\` (entire application) | Authoritative application — untouched |
| `SafeHER-Research\` (11 repositories) | Independent reference repos — untouched |
| All stage reports inside `VSB\SafeHER\` | In-repo reports, part of project history |
| All backups (Stage0 + Remediation) | Recovery points — only moved to organized location |
| All databases, evidence, keys | Protected sensitive data — untouched |
| All AI model weights | Required for inference — untouched |
| VSB folder PDFs, blueprints, archives | Project documentation/archives — untouched |

---

## Items Requiring Manual Review

| Item | Location | Recommendation |
|---|---|---|
| `SafeHER (2).zip` (112 MB) | `VSB\` | Likely a full project archive. Consider if still needed alongside the live repo. |
| `SafeHER.zip` (5.6 KB) | `VSB\` | Very small — may be incomplete or placeholder. Inspect contents. |
| `SAFEHER-DOCUMENTATION\` | Root | Currently empty — created for future standalone documentation. Populate or remove. |
| Duplicate `THIRD_PARTY_NOTICES.md` variations | Multiple locations inside app | 4 different versions exist within the app repo (root, Stage6, Implementation Report, Remediation). Consider consolidating to one authoritative version. |

---

## Final Locations

| Resource | Authoritative Location |
|---|---|
| **Application Git repository** | `C:\Projects\SafeHER\VSB\SafeHER` |
| **Research repositories** | `C:\Projects\SafeHER\SafeHER-Research` |
| **Audit reports** | `C:\Projects\SafeHER\SAFEHER-AUDIT-REPORTS` |
| **Backups** | `C:\Projects\SafeHER\SAFEHER-BACKUPS` |
| **Quarantined duplicates** | `C:\Projects\SafeHER\SAFEHER_DUPLICATE_QUARANTINE` |
| **Cleanup reports** | `C:\Projects\SafeHER\SAFEHER_PROJECT_CLEANUP_REPORT` |
| **Workspace root** | `C:\Projects\SafeHER` |

---

## Remaining Issues

1. **Pytest version incompatibility**: The backend `pytest-asyncio` plugin has a compatibility issue with the installed pytest version (AttributeError on `Package.obj`). This is a pre-existing issue, not caused by cleanup. Individual test files work when asyncio plugin is disabled.

2. **Working-tree changes uncommitted**: 16 modified files and ~40 untracked files on the `feature/safeher-complete-remediation` branch. This is intentional work-in-progress, not a cleanup issue.

3. **Multiple THIRD_PARTY_NOTICES.md versions**: 4 different versions exist within the application repo at different locations. Consider consolidating.

4. **Two ZIP archives in VSB folder**: May be redundant with the live repository. Manual review recommended.
