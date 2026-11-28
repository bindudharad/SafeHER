# SafeHER: Remaining Work, Technical Blockers & Pre-Production Backlog

**Document ID:** `SAFEHER-REMEDIATION-REMAINING-WORK`  
**Execution Date:** November 27, 2026  
**Location:** `C:\Projects\SafeHER\SAFEHER_REMEDIATION_FINAL_REPORT\REMAINING_WORK_AND_BLOCKERS.md`  
**Branch:** `feature/safeher-complete-remediation`

---

## 1. Overview of Remaining Backlog

Following the remediation and test stabilization across all seven stages, the platform has zero functional defects or test failures. All 104 backend tests and 58 frontend tests pass with 100% success. 

The remaining items documented below represent **licensing prerequisites, cloud hardware integrations, and operational scalings** required to advance SafeHER from **STAGING READY** to **PRODUCTION CANDIDATE**.

---

## 2. Itemized Blockers & Recommended Actions

### Blocker 1: Commercial Licensing of Academic AI Checkpoints
- **Severity:** High (for commercial production deployment) / Low (for academic, NGO, and pilot deployment).
- **Description:** Pretrained weights for Model A (`effort_clip_l14_genimage.pth`) and Model B (`xception_best.pth`) originate from research repositories distributed under **Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)**.
- **Impact:** Prevents commercial fee charging or enterprise commercial licensing without prior clearance from authors.
- **Recommended Action:**
  1. For non-profit, NGO, and academic deployments: Use as-is under CC BY-NC 4.0 compliance.
  2. For commercial SaaS deployment: Train or download an open-weights synthetic image detector (e.g. HuggingFace ViT synthetic classifier) and deepfake detector licensed under Apache-2.0 or MIT.

### Blocker 2: Hardware Security Module (HSM) / Cloud KMS KEK Provider
- **Severity:** Medium (Architectural).
- **Description:** `LocalEnvKEKProvider` reads the Master KEK from environment variables (`SAFEHER_KEK_B64` or `SAFEHER_KEK_HEX`). While hardened against auto-generation in production, high-security cloud production standards recommend integrating with managed KMS (AWS KMS, GCP Cloud KMS, or HashiCorp Vault).
- **Impact:** Compromise of host system environment variables could potentially expose the Master KEK.
- **Recommended Action:** Implement the `KMSKeyProvider` stub in `backend/security/key_provider.py` by integrating the `boto3` (AWS KMS) or `google-cloud-kms` client libraries.

### Blocker 3: Native TruFor / CatNet Tampering Checkpoint Packaging
- **Severity:** Low.
- **Description:** The full PyTorch weights for TruFor tampering localization (~400MB) are not bundled in the lightweight Git repository to avoid repository bloat. In their absence, the system operates in verified heuristic fallback mode.
- **Impact:** Tampering heatmaps reflect frequency-gradient heuristics rather than multi-scale neural feature maps.
- **Recommended Action:** Download `trufor.pth` during container build (`backend/Dockerfile`) from an external S3 or model hosting bucket.

### Blocker 4: Dedicated Server-Side SMS Gateway for Journey Check-Ins
- **Severity:** Low (Feature Enhancement).
- **Description:** Journey check-ins currently operate via local timers and server polling. If a survivor's mobile phone runs out of battery or is forcibly turned off, client-side reminders cannot run.
- **Impact:** Automated emergency SMS cannot be dispatched if the device is offline unless a server-side background cron evaluates expired check-ins.
- **Recommended Action:** Deploy an asynchronous Celery / Redis background worker running a 1-minute cron that scans `journey_checkins` for status `expired` and triggers an external SMS gateway (Twilio, AWS SNS, or Karix).

---

## 3. Prioritized Pre-Production Summary

| Priority | Task Identifier | Estimated Effort | Target Phase |
|---|---|---|---|
| **P0** | Commercial AI Checkpoint Replacement | 2–3 Days | Pre-Commercial Launch |
| **P0** | AWS / GCP Cloud KMS Provider Wiring | 1 Day | Staging Cloud Deployment |
| **P1** | TruFor 400MB Weights Container Bundling | 0.5 Day | Staging AI Worker Setup |
| **P2** | Celery / Twilio Background SMS Worker | 2 Days | Production Scaling |
| **P3** | Extended Regional Indic Dialect Dictionaries | Ongoing | Regional Rollout |

---

*Authored by Principal Software Architect & DevOps Lead, November 27, 2026.*
