# SafeHER: Prioritized Remaining Work Roadmap (Post-Audit)

**Document ID:** `SAFEHER-AUDIT-REMAINING-WORK-ROADMAP`  
**Location:** `C:\Projects\SafeHER\SAFEHER_FINAL_7_STAGE_AUDIT\REMAINING_WORK_ROADMAP.md`  
**Audit Scope:** Prioritized technical backlog (P0, P1, P2, P3) required to advance SafeHER from **STAGING READY** to **PRODUCTION CANDIDATE**.

---

## 1. Overview of Priority Framework

- **P0 (Critical Pre-Production):** Mandatory legal, security, and architectural items that block commercial or multi-tenant production launch.
- **P1 (High Priority Staging Polish):** Stability, test reliability, and operational hardening items required for high-availability staging.
- **P2 (Medium Priority Production Hardening):** Performance optimizations, caching, and infrastructure resilience.
- **P3 (Low Priority Enhancements):** Ergonomic features, code-splitting, and extended localized dialects.

---

## 2. Itemized Prioritized Task Register

### P0 — Critical Pre-Production Blockers

#### Task P0-01: Model Licensing & Commercial Weight Replacement
- **Description:** Replace research-only CC BY-NC 4.0 pretrained checkpoints (`Effort_checkpoint.pth` and `meso_inception.pth`) with commercially cleared weights (Apache 2.0 / MIT / BSD) or obtain enterprise commercial licensing.
- **Impacted Files:**
  - `backend/ai/models/model_a.py`
  - `backend/ai/models/model_b.py`
  - `backend/ai/models/README.md`
- **Dependencies:** None.
- **Acceptance Criteria:** Checkpoint manifest reflects permissible commercial licenses; automated inference benchmarks confirm parity or superior detection accuracy on synthetic forgery test sets.

#### Task P0-02: Hardware Security Module (HSM) / Cloud KMS KEK Integration
- **Description:** Implement a production `KMSKEKProvider` connecting to AWS KMS, GCP Cloud KMS, or HashiCorp Vault, deprecating raw environment variable KEK derivation in production.
- **Impacted Files:**
  - `backend/security/key_provider.py`
  - `backend/security/crypto.py`
  - `backend/.env.production`
- **Dependencies:** Cloud infrastructure setup.
- **Acceptance Criteria:** `LocalEnvKEKProvider` is disabled when `ENVIRONMENT=production`; KEK envelope wrapping and unwrapping is executed via authenticated KMS API calls with automatic key rotation support.

---

### P1 — High Priority Staging Polish

#### Task P1-01: Pytest Test Isolation & SQLite State Decoupling
- **Description:** Refactor backend test fixtures (`conftest.py`) to execute all unit tests against temporary in-memory or ephemeral file-based SQLite databases, preventing test state leakage during full sequential pytest runs.
- **Impacted Files:**
  - `backend/test_stage7_production_hardening.py`
  - `backend/test_backend_integration.py`
  - `backend/conftest.py`
- **Dependencies:** None.
- **Acceptance Criteria:** Running the entire 104-test backend suite via `python -m pytest` passes with 100% pass rate in a single run without test order dependencies or leftover `.db` state.

#### Task P1-02: TruFor / CatNet Native Weights Packaging
- **Description:** Download and package the native 400MB TruFor PyTorch weights into the deployment image, enabling true pixel-level tampering localization heatmaps and retiring the heuristic fallback.
- **Impacted Files:**
  - `backend/ai/tampering_localization.py`
  - `backend/Dockerfile`
- **Dependencies:** Model weight hosting storage.
- **Acceptance Criteria:** `/api/v1/forensics/tampering-heatmap` outputs genuine neural tampering probability matrices for spliced images.

#### Task P1-03: PyTorch Model Deserialization Hardening (`weights_only=True`)
- **Description:** Update all `torch.load()` invocations across AI loaders to explicitly set `weights_only=True` to eliminate arbitrary code execution risks from unpickling untrusted model artifacts.
- **Impacted Files:**
  - `backend/ai/models/model_a.py:157`
  - `backend/ai/models/model_b.py:234`
  - `backend/ai/face_detection.py:75`
- **Dependencies:** None.
- **Acceptance Criteria:** PyTorch loads weights cleanly without emitting `FutureWarning` or deprecation notices.

---

### P2 — Medium Priority Production Hardening

#### Task P2-01: FastAPI Core In-Memory / Redis Rate Limiting
- **Description:** Implement application-layer rate limiting middleware using `slowapi` or Redis to protect against brute-force attacks and denial-of-service on unauthenticated endpoints (`/api/v1/auth/login`, `/api/v1/evidence/upload`).
- **Impacted Files:**
  - `backend/app.py`
  - `backend/requirements.txt`
- **Dependencies:** Optional Redis container in `docker-compose.prod.yml`.
- **Acceptance Criteria:** Repeated requests exceeding 10 req/minute on sensitive routes receive HTTP 429 Too Many Requests with informative retry headers.

#### Task P2-02: Pydantic V2 Migration (`.dict()` to `.model_dump()`)
- **Description:** Refactor remaining deprecated Pydantic v1 methods (`payload.dict()`) across request handling logic to standard Pydantic v2 `.model_dump()`.
- **Impacted Files:**
  - `backend/app.py:1962`
- **Dependencies:** None.
- **Acceptance Criteria:** All API schemas serialize cleanly without Pydantic deprecation warnings during test execution.

---

### P3 — Low Priority Enhancements

#### Task P3-01: Frontend Bundle Code-Splitting & Lazy Loading
- **Description:** Apply dynamic `React.lazy()` and `Suspense` chunking to large Three.js canvas modules (`SpiralGalaxyHeroBackground`, `ThreatNetwork3D`, `html2canvas`) to reduce initial bundle chunk size below 500 kB.
- **Impacted Files:**
  - `frontend/src/App.tsx`
  - `frontend/vite.config.ts`
- **Dependencies:** None.
- **Acceptance Criteria:** Initial index bundle size drops below 400 kB gzip, optimizing initial paint times on mobile networks.

#### Task P3-02: Extended Indic Regional Dialect Dictionaries
- **Description:** Expand the rule-based transliteration tables to cover additional regional Indian languages, including Telugu, Tamil, and Bengali colloquial abuse terminology.
- **Impacted Files:**
  - `backend/ai/nlp/transliteration.py`
  - `backend/ai/nlp/threat_classifier.py`
- **Dependencies:** Collaboration with regional digital rights NGOs.
- **Acceptance Criteria:** Detection accuracy for South Asian regional harassment exceeds 92% on expanded dialect benchmarks.

---

*Authored by Principal Software Architect & DevOps Lead, November 27, 2026.*
