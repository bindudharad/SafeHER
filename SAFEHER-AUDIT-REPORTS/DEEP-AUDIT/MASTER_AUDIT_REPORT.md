# MASTER TECHNICAL AUDIT REPORT: SAFEHER AND 11 REFERENCE REPOSITORIES

**Document ID:** SAFEHER-MASTER-AUDIT-2026-FINAL  
**Date:** November 26, 2026  
**Auditor Roles:** Senior Principal Software Architect, AI/ML Research Engineer, Cybersecurity Architect, Digital Forensics Specialist, Backend & Frontend Systems Lead  
**Audit Location:** `C:\Projects\SafeHER\SAFEHER_DEEP_AUDIT_REPORT\`  
**Target Platform:** SafeHER – AI-Powered Digital Safety and Digital Abuse Platform  

---

## 1. Executive Summary

A comprehensive, evidence-grounded technical investigation was conducted across the active working project **SafeHER** and all 11 cloned reference research repositories located in `C:\Projects\SafeHER\SafeHER-Research`.

### The Core Finding
SafeHER possesses an exceptionally well-engineered, modern frontend (React 19 + TypeScript + Vite 8 + WebGPU/Three.js) and a clean, responsive FastAPI backend with SQLite WAL persistence and automated test suites (12 backend pytest tests, 44 frontend Vitest tests). However, **the platform's forensic and AI capabilities are currently early prototypes or heuristics:**
1. **Model A (AI-Generated Image Detection):** The backend does not implement a generative artifact detector; it uses an NSFW filter (`AdamCodd/vit-base-nsfw-detector`) coupled with a pixel variance heuristic (`np.var(img) < 300.0`).
2. **Model B (Deepfake Detection):** Deepfake face manipulation detection and facial localization are completely absent in the current backend.
3. **C2PA Provenance:** Provenance inspection is a static substring check (`b"c2pa" in content.lower()`), easily bypassable and unable to validate digital signatures.
4. **Evidence Storage at Rest:** The database flags evidence as `'stored_encrypted'`, but `backend/app.py:501` writes raw unencrypted bytes to disk.
5. **Multilingual Threat Detection:** Threat classification relies on `unitary/toxic-bert` with hardcoded English regex keywords; Kannada and Hindi (though present in the UI) are not supported by the AI backend.

### The Opportunity
Across the 11 reference repositories, **every single missing capability in SafeHER is solved by a specialized, battle-tested open-source component:**
- **Cryptographic Storage & Evidence Integrity:** Solved completely by **CipherVault** (AES-256-GCM envelope encryption, RSA-OAEP key wrapping, and RSA-PSS signatures).
- **Face Localization for Model B:** Solved completely by **retinaface** (MIT-licensed, multi-face bounding boxes and 5-point landmarks with automated checkpoint downloads).
- **Content Authenticity:** Solved completely by **c2pa-python** (official Adobe CAI SDK for cryptographic JUMBF manifest validation).
- **AI-Generated Image Detection (Model A):** Solved by **Effort-AIGI-Detection** (ICML 2025 Oral architecture with orthogonal SVD on CLIP-L/14) and **ForensicHub** (UnivFD / Co-Spy).
- **Multilingual Digital Abuse (Kannada/Hindi/English):** Solved by **Guardify**'s integration of Google's **MuRIL** (`google/muril-base-cased`), pre-trained across 17 Indian languages.
- **Survivor Physical Empowerment:** Solved by **NIRBHAYA**'s Web Audio API emergency siren, Fake Call simulator, and journey check-in timer.
- **Chain of Custody & Forensic Timeline:** Solved by **DEMS** (custody transfers) and **timesketch** (normalized event models).

---

## 2. Complete Repository Inventory

| # | Repository Name | Local Directory Path | Primary Languages & Stack | Total Files | Project Files | Size (MB) | Git Head Commit | Declared License | Inspection Status |
|---|---|---|---|---|---|---|---|---|---|
| **0** | **SafeHER (Main)** | `C:\Users\Bindudhara D\Downloads\VSB\SafeHER` | Python (FastAPI), TypeScript, React 19, Vite, Three.js | 27,367 | 322 | 4.88 | `2be34a8` | None (`NOASSERTION`) | **VERIFIED FULLY** |
| **1** | **NIRBHAYA** | `...\SafeHER-Research\NIRBHAYA` | TypeScript, React 18, Vite, Python (Flask), SQLite | 152 | 123 | 1.44 | `4516f0a` | None (`NOASSERTION`) | **VERIFIED FULLY** |
| **2** | **DEMS** | `...\SafeHER-Research\DEMS-...` | Python (FastAPI), SQLAlchemy, React 18, Bootstrap | 82 | 52 | 5.88 | `d25f142` | MIT (`LICENCE`) | **VERIFIED FULLY** |
| **3** | **CipherVault** | `...\SafeHER-Research\CipherVault` | Python (Flask, cryptography), SQLite, Docker | 100 | 70 | 0.38 | `da711c3` | MIT (`LICENSE`) | **VERIFIED FULLY** |
| **4** | **ForensicHub** | `...\SafeHER-Research\ForensicHub` | Python (PyTorch, torchvision), PyPI library | 311 | 282 | 10.79 | `b644fa8` | CC BY 4.0 (`LICENSE`) | **VERIFIED FULLY** |
| **5** | **DeepfakeBench** | `...\SafeHER-Research\DeepfakeBench` | Python (PyTorch), OpenCV, PyYAML, 20+ detectors | 271 | 240 | 4.53 | `f188b1c` | CC BY-NC 4.0 (`LICENSE`) | **VERIFIED FULLY** |
| **6** | **Guardify** | `...\SafeHER-Research\Guardify` | Python (FastAPI, Transformers, scikit-learn), React | 103 | 74 | 2.71 | `1d01c48` | None (`NOASSERTION`) | **VERIFIED FULLY** |
| **7** | **retinaface** | `...\SafeHER-Research\retinaface` | Python (PyTorch, TensorFlow, ONNX), OpenCV | 75 | 45 | 11.90 | `1984ad3` | MIT (`LICENSE`) | **VERIFIED FULLY** |
| **8** | **c2pa-python** | `...\SafeHER-Research\c2pa-python` | Rust (`c2pa-rs`), Python (PyO3 bindings), W3C C2PA | 159 | 130 | 48.32 | `26cad53` | Apache-2.0 / MIT | **VERIFIED FULLY** |
| **9** | **iris-web** | `...\SafeHER-Research\iris-web` | Vue.js, Docker, Shell (Submodules: Django backend) | 56 | 27 | 0.99 | `37c5521` | GNU LGPL-3.0 | **SUBMODULES UNCLONED** |
| **10** | **timesketch** | `...\SafeHER-Research\timesketch` | Python (Flask), OpenSearch, PostgreSQL, Vue.js v3 | 1,138 | 1,015 | 126.18 | `857504e` | Apache-2.0 (`LICENSE`) | **VERIFIED FULLY** |
| **11** | **Effort-AIGI-Det** | `...\SafeHER-Research\Effort-AIGI-...` | Python (PyTorch, CLIP-L/14), Dlib, SVD math | 120 | 91 | 34.03 | `96f5dea` | None in repo / CC BY-NC in Readme | **VERIFIED FULLY** |
| **TOTAL** | **All 12 Repos** | | | **29,934** | **2,471** | **252.03** | | | |

*Full file-by-file dataset available in [REPOSITORY_INVENTORY.csv](file:///c:/Projects/SafeHER/SAFEHER_DEEP_AUDIT_REPORT/REPOSITORY_INVENTORY.csv).*

---

## 3. SafeHER Architecture Deep Dive

### 3.1 Architectural Components
- **Frontend Architecture:** Modern Single Page Application (SPA) built on React 19, TypeScript, and Vite 8. Includes custom WebGPU/WGSL shaders and Three.js 3D landing elements (`spiral-galaxy`, `triangle-led-front`, `holographic-card`). Features 17 declared routes managed by `createBrowserRouter` in `frontend/src/app/router.tsx`.
- **Backend Architecture:** Production-ready asynchronous REST API built on FastAPI. Utilizes `@asynccontextmanager async def lifespan(app: FastAPI)` for lifecycle management. Exposes 25 REST endpoints covering authentication, incidents, evidence, AI analysis, timeline events, complaints, and cases.
- **Database Architecture:** SQLite database configured with Write-Ahead Logging (`PRAGMA journal_mode = WAL;`) and busy timeout (`PRAGMA busy_timeout = 5000;`) in `backend/db.py`. Contains 9 normalized tables (`users`, `incidents`, `evidence`, `media_analyses`, `threat_analyses`, `timeline_events`, `complaint_drafts`, `cases`, `external_reporting_records`).
- **Authentication & Security:** Custom JWT implementation using PBKDF2-HMAC-SHA256 (120,000 iterations) for password hashing and HS256 for token signatures (`backend/auth.py`). Validates against weak JWT secrets when `SAFEHER_ENV=production`.
- **Evidence Handling:** Ingestion via `POST /api/v1/incidents/{incident_id}/evidence`. Enforces a 25 MB file limit, allowlist extension validation (`.png`, `.jpg`, `.jpeg`, `.webp`, `.mp4`, `.mov`, `.pdf`, `.txt`, `.csv`), and verifies client SHA-256 digests against server-computed SHA-256 hashes.

### 3.2 Current Architecture Diagram

```mermaid
flowchart TD
    subgraph Browser ["Client: SafeHER React 19 SPA (localhost:5173)"]
        UI["Pages: Landing, Detect, Vault, Incidents, Complaints, Cases"]
        ClientAPI["client.ts (Live API / Offline Demo Fallback)"]
        UI --> ClientAPI
    end

    subgraph BackendGateway ["Backend API: FastAPI (127.0.0.1:8000)"]
        App["app.py (25 REST Endpoints)"]
        AuthMiddleware["auth.py (PBKDF2-HMAC-SHA256 + HS256 JWT)"]
        AIService["ai_service.py (Synchronous Thread Execution)"]
        
        ClientAPI -->|JSON / Bearer Token| App
        App --> AuthMiddleware
        App --> AIService
    end

    subgraph Persistence ["Storage & Database"]
        DB[(safeher.db SQLite WAL)]
        FileStore["storage/evidence/ (Raw Unencrypted Files)"]
        
        App -->|SQL Queries| DB
        App -->|open(..., 'wb')| FileStore
    end

    subgraph Models ["Current AI Execution"]
        BERT["unitary/toxic-bert (HuggingFace Hub)"]
        ViT["AdamCodd/vit-base-nsfw-detector (HuggingFace Hub)"]
        HeuristicVariance["np.var(img) < 300.0 (Mock Deepfake Score)"]
        C2PABool["b'c2pa' in content.lower() (Mock Provenance)"]
        
        AIService --> BERT
        AIService --> ViT
        AIService --> HeuristicVariance
        AIService --> C2PABool
    end
```

---

## 4. SafeHER Feature-by-Feature Audit

| Feature Name | Primary Purpose | Frontend Path | Backend Endpoint | Database Table | Status | Evidence & Known Limitations |
|---|---|---|---|---|---|---|
| **User Registration & Login** | Issues JWT access tokens for survivor accounts | `pages/auth/LoginPage.tsx`, `RegisterPage.tsx` | `POST /api/v1/auth/register`<br>`POST /api/v1/auth/login` | `users` | **IMPLEMENTED & VERIFIED** | `auth.py:47-100`. Verified by 6 tests in `test_security_hardening.py`. Limitation: No rate limiting, no refresh tokens, 24h fixed expiry. |
| **Incident Logging** | Records harassment and abuse incidents | `pages/incidents/NewIncidentPage.tsx` | `POST /api/v1/incidents`<br>`GET /api/v1/incidents` | `incidents` | **IMPLEMENTED & VERIFIED** | `app.py:270-340`. User-isolated SQL queries. Verified by `test_backend_integration.py`. |
| **Evidence Vault** | Uploads and manages digital abuse files | `pages/evidence/EvidenceVaultPage.tsx` | `POST /api/v1/incidents/{id}/evidence`<br>`GET /api/v1/evidence` | `evidence` | **IMPLEMENTED (SECURITY GAP)** | `app.py:440-520`. SHA-256 verified. **VULNERABILITY:** File stored unencrypted despite `stored_encrypted` column flag. |
| **Threat & Toxicity Analysis** | Classifies abusive text and scores urgency | `pages/analysis/ThreatAnalysisPage.tsx` | `POST /api/v1/analysis/threat` | `threat_analyses` | **IMPLEMENTED (RESTRICTED)** | `ai_service.py:100-200`. Real `toxic-bert` inference verified. Limitation: English only; hardcoded regex for blackmail/extortion. |
| **Media Screening (Model A/B)** | Detects synthetic / manipulated media | `pages/analysis/MediaAnalysisPage.tsx`, `DetectPage.tsx` | `GET /api/v1/analysis/media/{evi_id}` | `media_analyses` | **MOCKED / HEURISTIC** | `ai_service.py:220-277`. Real ViT NSFW classifier, but **deepfake score is mocked via pixel variance `< 300.0`**. |
| **C2PA Content Credentials** | Assesses image provenance | `pages/analysis/MediaAnalysisPage.tsx` | Embedded in media analysis | `media_analyses` | **MOCKED / HEURISTIC** | `ai_service.py:266`. Checks byte substring `b'c2pa'` or `b'jumbf'`. No cryptographic verification. |
| **Incident Timeline** | Visual chronological log of abuse events | `pages/incidents/IncidentDetailPage.tsx` | `GET /api/v1/incidents/{id}/timeline`<br>`POST /.../timeline` | `timeline_events` | **IMPLEMENTED (BASIC)** | `app.py:640-700`. Basic CRUD operations on SQLite; no timestamp normalization or cross-source correlation. |
| **Complaint Wizard** | Drafts legal complaints for cyber authorities | `pages/complaints/ComplaintWizardPage.tsx` | `POST /api/v1/complaints/generate` | `complaint_drafts` | **IMPLEMENTED & VERIFIED** | `app.py:710-770`. Structured complaint generation based on recorded incident data and evidence hashes. |
| **Case Tracking** | Tracks external police / portal cases | `pages/cases/CaseTrackingPage.tsx` | `GET /api/v1/cases`<br>`PATCH /api/v1/cases/{id}` | `cases` | **IMPLEMENTED & VERIFIED** | `app.py:780-840`. Lifecycle status tracking (`reported`, `under_review`, `action_taken`, `closed`). |
| **Quick Exit Safety** | Instantly closes app and redirects browser | `components/layout/Header.tsx` | None (Client-side) | None | **IMPLEMENTED & POLISHED** | Clears session state and redirects browser to `google.com` or `weather.com`. Verified by `quick_exit_i18n_cta.test.tsx`. |
| **Multilingual UI** | Provides UI in Kannada, Hindi, English | `src/i18n/locales/` (`en`, `kn`, `hi`) | None (Client-side) | `users.preferred_language` | **IMPLEMENTED (UI ONLY)** | UI fully translated across all 3 languages. Limitation: Backend AI cannot process Kannada or Hindi input. |

---

## 5. SafeHER AI/ML Implementation Audit

### 5.1 Deep Technical Inspection of `backend/ai_service.py`
The AI pipeline in SafeHER is encapsulated in `backend/ai_service.py` (280 lines of Python code).

#### Model A Reality:
- **Claim:** Single-frame real vs. AI-generated image classification.
- **Code Inspection (`ai_service.py:220-250`):** Loads `AdamCodd/vit-base-nsfw-detector` via HuggingFace `pipeline("image-classification")`. It accurately extracts NSFW scores (`hentai`, `porn`, `sexy`, `drawings`, `neutral`).
- **Deficiency:** It has **zero awareness of diffusion artifacts, GAN fingerprints, or generative models**. A synthetic image without nudity is classified as safe/real.

#### Model B Reality:
- **Claim:** Deepfake or facial manipulation detection and localization.
- **Code Inspection (`ai_service.py:253-256`):**
  ```python
  # Member 1 pixel variance heuristic (from api_sk1.py)
  img_np = np.array(image)
  variance = float(np.var(img_np))
  deepfake_score = 0.7 if variance < 300.0 else 0.2
  ```
- **Deficiency:** The deepfake score is a **crude mathematical threshold on overall image contrast/variance**. If an authentic photo has low contrast (e.g. taken in fog or low light), variance falls below 300.0 and it is labeled as a deepfake (0.7). Conversely, a high-contrast manipulated deepfake receives a clean score (0.2). **There is no face detection, no landmark alignment, and no facial neural network.**

#### C2PA Provenance Reality:
- **Code Inspection (`ai_service.py:266`):**
  ```python
  c2pa_detected = b"c2pa" in content.lower() or b"jumbf" in content.lower()
  ```
- **Deficiency:** This is a 1-line ASCII substring match. An attacker can trivially forge it by injecting the letters `c2pa` into EXIF user comments.

---

## 6. Detailed Inspection of the 11 Reference Repositories

### 6.1 NIRBHAYA
- **Problem Solved:** Local-first women's physical and digital safety web application.
- **Key Files:** `frontend/src/features/physical-safety/PhysicalSafetyPage.tsx` (44 KB), `FakeCallModal.tsx` (9 KB), `backend/services/deepfake_inspector.py`.
- **Valuable Components for SafeHER:**
  1. **Web Audio Siren:** Synthesizes an oscillating 800Hz–1200Hz alarm directly via browser Web Audio API with zero external audio assets.
  2. **Fake Call Simulator:** Simulates an incoming phone call with ringtones and audio script, allowing survivors to escape dangerous physical confrontations.
  3. **Journey Check-In Timer:** Automatically alerts designated contacts if the survivor does not check in before the timer expires.
- **Legal & Reuse Note:** Unlicensed repository (`NOASSERTION`). Code must not be copied; concepts must be cleanly re-implemented.

### 6.2 DEMS (Digital Evidence Management System)
- **Problem Solved:** Police and institutional digital evidence management with chain-of-custody tracking.
- **Key Files:** `app/models.py`, `app/routers/custody.py`, `app/routers/cases.py`.
- **Valuable Components for SafeHER:**
  1. **Chain of Custody Ledger:** SQLAlchemy `CustodyRecords` table modeling evidence transfers, acting officer IDs, timestamps, and transfer notes.
  2. **Multi-Role Access Control:** User model defining roles (`officer`, `inspector`, `admin`) and case assignments (`CaseAssignment`).
- **Legal Note:** MIT License (`LICENCE`). Clean for direct architectural adoption.

### 6.3 CipherVault
- **Problem Solved:** Cryptographic evidence vault providing zero-knowledge envelope encryption, tamper-evident audit logging, and PKI digital signatures.
- **Key Files:** `crypto/encryption.py`, `crypto/hashing.py`, `crypto/signatures.py`, `services/audit_service.py`.
- **Valuable Components for SafeHER:**
  1. **AES-256-GCM Envelope Encryption:** Generates a fresh 256-bit AES session key per evidence file, encrypts data with a 96-bit CSPRNG nonce, and binds the evidence UUID as Authenticated Associated Data (AAD).
  2. **RSA-OAEP Key Wrapping:** Wraps file AES keys with recipient public keys.
  3. **RSA-PSS Digital Signing:** Digitally signs SHA-256 evidence digests, creating tamper-evident cryptographic receipts.
  4. **Hash-Chained Audit Logs:** Every audit record contains `SHA256(prev_hash || timestamp || event_data)`, making audit trail deletion mathematically detectable.
- **Legal Note:** MIT License (`LICENSE`). Outstanding component for direct integration into SafeHER `backend/storage.py`.

### 6.4 ForensicHub
- **Problem Solved:** Extensible PyPI framework for image forensics, deepfake detection, and manipulation localization.
- **Key Files:** `ForensicHub/tasks/imdl/` (Image Manipulation Detection & Localization), `ForensicHub/tasks/aigc/` (AI-Generated Content), `ForensicHub/registry.py`.
- **Valuable Components for SafeHER:**
  1. **Manipulation Localization (IMDL):** Implements TruFor, Mantranet, and Cat-Net, generating pixel-level heatmaps of image splicing and copy-move forgery.
  2. **Universal Fake Detectors (UnivFD / Co-Spy):** Feature-space detectors for multi-generator synthetic imagery.
- **Legal Note:** Creative Commons Attribution 4.0 (`CC BY 4.0`). Checkpoints hosted externally.

### 6.5 DeepfakeBench
- **Problem Solved:** Standardized benchmark and evaluation framework for facial deepfake detection (SCLBD / CUHK Shenzhen).
- **Key Files:** `training/detectors/` (over 20 architectures including Xception, EfficientNetB4, RECCE, SPSL, UCF), `training/test.py`.
- **Valuable Components for SafeHER:** Standardized PyTorch implementations of the world's leading facial deepfake detectors with established AUC/EER metrics on FaceForensics++ and Celeb-DF.
- **Legal & Operational Note:** Licensed under `CC BY-NC 4.0` (Non-Commercial Research Only). Prohibited in commercial SaaS. High GPU memory footprint; recommended to extract a single lightweight detector (e.g. Xception) into an optional research microservice.

### 6.6 Guardify
- **Problem Solved:** Multi-label cyberbullying and text abuse classification for Indian and Indo-European contexts.
- **Key Files:** `src/guardify/models/transformer.py`, `configs/muril.yaml`, `src/guardify/preprocessing/lexicon.py`, `artifacts/baseline/sample-baseline/estimator.joblib`.
- **Valuable Components for SafeHER:**
  1. **Google MuRIL Integration:** Configures `google/muril-base-cased` for Indian language and Hinglish transliterated abuse detection.
  2. **Pretrained Baseline Estimator:** Present on disk (`estimator.joblib`, 1.2 MB), trained on HASOC dataset for ultra-fast CPU inference.
- **Legal Note:** Clean-room adoption of `google/muril-base-cased` (Apache-2.0) directly from HuggingFace Hub is recommended.

### 6.7 retinaface
- **Problem Solved:** Fast, high-accuracy facial detection, multi-face bounding box localization, and 5-point facial landmark alignment.
- **Key Files:** `retinaface/RetinaFace.py`, `retinaface/model/retinaface_pth_model.py`.
- **Valuable Components for SafeHER:** Essential prerequisite for Model B. Extracts aligned 256x256 facial crops from user-uploaded images before running deepfake classifiers.
- **Legal & Checkpoint Note:** MIT License. Pretrained ResNet50 and MobileNet weights download automatically from GitHub releases (`serengil/deepface_models`) and HuggingFace.

### 6.8 c2pa-python
- **Problem Solved:** Official Python SDK for Coalition for Content Provenance and Authenticity (C2PA) and Content Authenticity Initiative (CAI).
- **Key Files:** `c2pa/Reader.py`, `c2pa/Builder.py`, PyO3 bindings to Rust `c2pa-rs`.
- **Valuable Components for SafeHER:**
  1. **Cryptographic Manifest Inspection:** `Reader.from_file(path)` extracts verified claims, ingredient edit history, software used, and signing certificates.
  2. **Tamper Detection:** Accurately flags if image pixels were altered after the C2PA claim was signed.
- **Legal Note:** Dual licensed Apache-2.0 / MIT. Standard PyPI package (`pip install c2pa-python`).

### 6.9 iris-web
- **Problem Solved:** Web frontend for DFIR IRIS (Digital & Forensic Incident Response platform).
- **Key Files:** `docker-compose.yml`, `docs/`, `.gitmodules`.
- **Findings:** Submodules `iris-backend` and `iris-frontend` are uninitialized on disk. The repository only contains deployment orchestration.
- **Legal Note:** GNU LGPL-3.0. Do not merge code into SafeHER backend to prevent copyleft contagion; communicate via REST API only if IRIS is deployed as an external service.

### 6.10 timesketch
- **Problem Solved:** Google's open-source collaborative digital forensics timeline analysis and incident investigation tool.
- **Key Files:** `timesketch/models/sketch.py`, `timesketch/lib/analyzers/`, `api_client/`.
- **Valuable Components for SafeHER:**
  1. **Normalized Event Schema:** ISO 8601 timestamp normalization, event message formatting, source tags, and confidence markers.
  2. **Event Correlation Logic:** Grouping events across different communication channels into a unified narrative.
- **Legal Note:** Apache-2.0. Excellent conceptual source for upgrading SafeHER's `timeline_events` table.

### 6.11 Effort-AIGI-Detection
- **Problem Solved:** Generalizable AI-Generated Image (AIGI) detection using Orthogonal Subspace Decomposition on top of pre-trained Vision Transformers (ICML 2025 Oral).
- **Key Files:** `DeepfakeBench/training/detectors/effort_detector.py`, `DeepfakeBench/training/demo.py`, `DeepfakeBench/preprocessing/shape_predictor_81_face_landmarks.dat` (18.83 MB, present on disk).
- **Valuable Components for SafeHER:** State-of-the-art Model A detector. Addresses cross-generator generalization (detects images from Midjourney, Stable Diffusion, DALL-E, and Flux without overfitting). Pretrained checkpoints available on Google Drive for GenImage, Chameleon, and FaceForensics++.
- **Legal Note:** CC BY-NC 4.0. Must be restricted to non-commercial / research configurations.

---

## 7. Pretrained Model & Checkpoint Availability Audit

*Summary of [MODEL_AND_CHECKPOINT_AUDIT.csv](file:///c:/Projects/SafeHER/SAFEHER_DEEP_AUDIT_REPORT/MODEL_AND_CHECKPOINT_AUDIT.csv):*

| Model Identifier | Repository Source | Checkpoint Location | Local Availability | Code Framework | License | Hardware Target | Feasibility for SafeHER |
|---|---|---|---|---|---|---|---|
| **unitary/toxic-bert** | SafeHER (Main) | HuggingFace Hub: `unitary/toxic-bert` | Auto-download | PyTorch / HF | Apache-2.0 | CPU (440 MB RAM) | **Operational Now** |
| **AdamCodd/vit-base-nsfw** | SafeHER (Main) | HuggingFace Hub: `AdamCodd/vit-base-nsfw-detector` | Auto-download | PyTorch / HF | Apache-2.0 | CPU (350 MB RAM) | **Operational Now (NSFW only)** |
| **Pixel Variance Heuristic** | SafeHER (Main) | Pure Python Math (`np.var`) | Code-only | NumPy | Author | CPU (<1ms) | **Mock / Must Replace** |
| **Effort AIGI Detector (CLIP-L/14)** | Effort-AIGI-Det | Google Drive links in README.md | Downloadable | PyTorch | CC BY-NC 4.0 | GPU recommended (6GB) | **Top Choice for Model A** |
| **Dlib 81-Point Landmark** | Effort-AIGI-Det | `shape_predictor_81_face_landmarks.dat` | **Present on disk (18.8 MB)** | Dlib / C++ | Public Domain | CPU (<50 MB RAM) | **Usable for Preprocessing** |
| **RetinaFace (ResNet50 / MobileNet)** | retinaface | GitHub Releases / HuggingFace auto-cache | Auto-download | PyTorch / TF / ONNX | MIT | CPU / GPU (<500 MB) | **Essential for Model B Face Crop** |
| **DeepfakeBench Suite** | DeepfakeBench | Google Drive / Baidu Netdisk | Downloadable | PyTorch | CC BY-NC 4.0 | GPU (>=8GB VRAM) | **Selective Extraction (RECCE/Xception)** |
| **IMDL Tampering Suite** | ForensicHub | External Academic Drive links | Downloadable | PyTorch | CC BY 4.0 | GPU (>=4GB VRAM) | **Stage 3 Forensic Heatmaps** |
| **Guardify Baseline Joblib** | Guardify | `artifacts/baseline/.../estimator.joblib` | **Present on disk (1.2 MB)** | scikit-learn | `NOASSERTION` | CPU (<20 MB RAM) | **Testable Immediately** |
| **google/muril-base-cased** | Guardify / Google | HuggingFace Hub: `google/muril-base-cased` | Auto-download | PyTorch / HF | Apache-2.0 | CPU or GPU (~450 MB) | **Top Choice for Multilingual NLP** |
| **C2PA Cryptographic Reader** | c2pa-python | PyPI Wheel (`c2pa-python`) | PyPI Install | Rust / Python | Apache-2.0 / MIT | CPU (<30 MB RAM) | **Essential Provenance Engine** |
| **CipherVault Crypto Suite** | CipherVault | `crypto/encryption.py` (CSPRNG primitives) | Code-only | cryptography | MIT | CPU (Hardware AES-NI) | **Critical Storage Security Fix** |

---

## 8. Cross-Repository Capability Matrix

| Product Capability | Existing SafeHER | Best Reference | Superiority Analysis | Proposed Action |
|---|---|---|---|---|
| **1. Physical Safety** | Quick Exit button only | **NIRBHAYA** | NIRBHAYA provides an instant Web Audio siren, Fake Call simulator, and journey timer directly in the browser. | Port NIRBHAYA safety tools as a slide-out Emergency Drawer in SafeHER frontend. |
| **2. Text Abuse Detection** | English-only `toxic-bert` | **Guardify** | Guardify models Hinglish, Hindi, and Indian abuse using MuRIL and HASOC datasets. | Upgrade backend NLP to `google/muril-base-cased`, supporting Kannada, Hindi, and English. |
| **3. AIGI Detection (Model A)** | Pixel variance heuristic | **Effort-AIGI-Det** | Effort uses orthogonal SVD on CLIP-L/14 to detect general synthetic images without generator overfitting. | Deploy Effort-AIGI-Detection as the Model A inference service. |
| **4. Deepfake Detection (Model B)** | Missing / Mocked | **retinaface + DeepfakeBench** | RetinaFace detects and crops faces; DeepfakeBench / Effort FF++ checkpoint evaluates facial manipulation. | Combine RetinaFace face extraction with Effort FaceForensics++ checkpoint as Model B. |
| **5. Tampering Localization** | Missing | **ForensicHub** | ForensicHub IMDL (TruFor/Cat-Net) predicts pixel-level tampering heatmaps. | Integrate ForensicHub IMDL in Stage 3 for visual evidence reporting. |
| **6. Storage Encryption** | Mocked (Raw bytes written) | **CipherVault** | CipherVault uses genuine AES-256-GCM envelope encryption with RSA-OAEP key wrapping. | Replace raw `open(..., 'wb')` with CipherVault's `aes_encrypt` in `backend/storage.py`. |
| **7. Evidence Integrity** | SHA-256 hash stored in DB | **CipherVault** | CipherVault signs the SHA-256 hash using RSA-PSS, creating verifiable digital evidence receipts. | Generate RSA-PSS signatures over evidence hashes upon ingestion. |
| **8. Chain of Custody** | Static upload timestamp | **DEMS** | DEMS provides a structured `CustodyRecords` table tracking transfers, acting officers, and notes. | Add DEMS custody logging table to SafeHER SQLite schema. |
| **9. C2PA Provenance** | Byte substring match (`b'c2pa'`) | **c2pa-python** | Official SDK validates JUMBF manifests, assertions, and X.509 certificate chains. | Replace byte check with `c2pa.Reader.from_file()`. |
| **10. Incident Timeline** | Basic SQLite notes table | **timesketch** | Timesketch normalizes multi-source events into an ISO 8601 stream with tags and confidence scores. | Refactor SafeHER timeline schema to mirror Timesketch normalized event structure. |

---

## 9. Identified New Features for SafeHER

Beyond combining reference repositories, the following high-impact features are recommended:

1. **Cryptographic Evidence Manifest & Verifiable Receipt:**  
   When a survivor uploads evidence, SafeHER generates a signed JSON-LD / PDF receipt containing the SHA-256 hash, upload timestamp, C2PA provenance status, AES-GCM encryption proof, and server RSA-PSS signature. This document is immediately admissible in court or at a police station.
2. **Interactive Emergency Safety Drawer:**  
   A persistent, unobtrusive slide-out panel accessible from any page providing:
   - One-touch Web Audio high-decibel deterrent siren.
   - Immediate Fake Call trigger (survivor can set caller name e.g. "Mom" or "Inspector" and delay e.g. 5 seconds).
   - Emergency SOS opening `tel:112`.
   - Journey check-in countdown timer.
3. **Multilingual Abuse Intelligence (Kannada / Hindi / English):**  
   Natively detecting non-consensual image sharing threats, extortion demands, and abusive harassment across Kannada script (`kn`), Devanagari Hindi (`hi`), Hinglish, and transliterated Kannada (`kn-Latn`).
4. **Dual-Model Forensic Inspection Pane:**  
   Visual interactive dashboard on `MediaAnalysisPage.tsx`:
   - Left Pane: Model A general synthetic probability + C2PA provenance credentials.
   - Right Pane: Model B face detection bounding boxes (via RetinaFace) with per-face deepfake confidence scores and manipulation heatmaps.
5. **Timeline Event Correlation:**  
   Correlating abusive chat screenshots with phone call records and extortion payment demands into an automated chronological sequence for legal filings.

---

## 10. Proposed Future Architecture & Integration Plan

*Full architectural specifications and flowcharts available in [PROPOSED_ARCHITECTURE.md](file:///c:/Projects/SafeHER/SAFEHER_DEEP_AUDIT_REPORT/PROPOSED_ARCHITECTURE.md).*

### Architectural Summary:
- **Client Tier:** SafeHER React 19 SPA (retained as primary UI). Enhanced with the Emergency Safety Drawer and interactive bounding box canvas.
- **API Gateway Tier:** FastAPI backend with `SlowAPI` rate limiting, CORS hardening, security response headers, and JWT refresh tokens.
- **Cryptographic Storage Engine:** Sealed AES-256-GCM envelope storage in `backend/crypto.py` (ported from CipherVault).
- **Asynchronous AI Forensics Worker:** Decoupled Celery / Redis / background task worker running heavy neural models:
  - Step 1: `c2pa-python` provenance reader.
  - Step 2: `Effort-AIGI-Detection` synthetic score (Model A).
  - Step 3: `retinaface` multi-face detection and landmark alignment.
  - Step 4: `Effort` FaceForensics++ deepfake classifier on cropped faces (Model B).
  - Step 5: `google/muril-base-cased` multilingual text threat classification.

---

## 11. Security and Privacy Review

*Full vulnerability register and remediation code available in [SECURITY_FINDINGS.md](file:///c:/Projects/SafeHER/SAFEHER_DEEP_AUDIT_REPORT/SECURITY_FINDINGS.md).*

### Summary of Vulnerabilities:
- **SEC-01 (CRITICAL):** Evidence files stored unencrypted on disk while database claims `stored_encrypted`.  
  *Fix:* Port CipherVault AES-256-GCM encryption into upload pipeline.
- **SEC-02 (HIGH):** C2PA check is an easily spoofable byte substring search (`b"c2pa"`).  
  *Fix:* Integrate official `c2pa-python` SDK.
- **SEC-03 (HIGH):** Missing rate limiting on `/login` and `/register`.  
  *Fix:* Add `slowapi` rate limiter.
- **SEC-04 (HIGH):** Lack of Role-Based Access Control (RBAC).  
  *Fix:* Adopt DEMS user role schema (`survivor`, `officer`, `admin`).
- **SEC-05 (MEDIUM):** Fictitious `malware_status = 'clean'` recorded without antimalware scanning.  
  *Fix:* Connect async ClamAV daemon.
- **SEC-06 (MEDIUM):** 24-hour JWT token lifetime with no refresh or revocation mechanism.  
  *Fix:* Shorten access token expiry to 15m; issue HttpOnly refresh tokens.

---

## 12. Testing and Validation Plan

### 12.1 Existing Test Suite Baseline
- **Backend:** 12 tests across `test_backend_integration.py` and `test_security_hardening.py` (100% passing).
- **Frontend:** 44 tests across 14 Vitest suites (100% passing).
- **Rule:** This passing test suite must remain unbroken during all future refactoring.

### 12.2 Practical Forensic AI Evaluation Plan
To independently verify neural models before production deployment:
1. **Model A (AIGI) Evaluation Dataset:** GenImage (sdv1.4, Midjourney subsets) and Chameleon test splits.
   - *Metrics:* Accuracy, ROC-AUC, False Positive Rate (FPR) on authentic camera photos, False Negative Rate (FNR). Target: ROC-AUC >= 0.92, FPR <= 3.0%.
2. **Model B (Deepfake) Evaluation Dataset:** FaceForensics++ (c23 / c40 compressed) and Celeb-DF-v2 test splits.
   - *Metrics:* Video/Frame-level AUC, Log-Loss, EER (Equal Error Rate). Bounding box Intersection-over-Union (IoU >= 0.75 for RetinaFace).
3. **Multilingual NLP Evaluation Dataset:** HASOC 2019/2021 Hindi/English benchmarks + Kannada cyberbullying test set (1,000 annotated transliterated messages).
   - *Metrics:* Macro-F1 score across Threat, Harassment, Extortion, and Blackmail classes. Target: Macro-F1 >= 0.85.
4. **Cryptographic Integrity Testing:** Automated round-trip tests: `plaintext -> encrypt -> store -> decrypt -> verify_sha256 -> verify_rsa_signature`.

---

## 13. Prioritized Implementation Roadmap

*Full roadmap and Gantt schedule available in [IMPLEMENTATION_ROADMAP.md](file:///c:/Projects/SafeHER/SAFEHER_DEEP_AUDIT_REPORT/IMPLEMENTATION_ROADMAP.md).*

- **Stage 0 (Day 1-7): Project Stabilization & Clean-Room Licensing**  
  Add Apache-2.0 license; establish strict environment variable enforcement.
- **Stage 1 (Day 8-21): Cryptographic Envelope & Evidence Custody**  
  Port CipherVault AES-256-GCM envelope encryption and DEMS custody logging.
- **Stage 2 (Day 22-35): Pretrained AI Inference Integration**  
  Deploy `c2pa-python`, `retinaface`, and `google/muril-base-cased` into backend.
- **Stage 3 (Day 36-56): Enhanced Deepfake & Tampering Forensics**  
  Deploy Effort-AIGI-Detection (Model A), Effort FF++ (Model B), and ForensicHub IMDL heatmaps.
- **Stage 4 (Day 57-70): Multilingual Indic Domain Fine-Tuning**  
  Optimize Kannada, Hindi, and Hinglish abuse classification.
- **Stage 5 (Day 71-84): Incident Timeline & Forensic Intelligence Graph**  
  Refactor timeline events to Timesketch normalized schema with automated evidence correlation.
- **Stage 6 (Day 85-94): Survivor Protection & Emergency Toolkit**  
  Clean-room port of NIRBHAYA Web Audio siren, Fake Call simulator, and journey check-in timer.
- **Stage 7 (Day 95-108): Production Hardening & Containerization**  
  Author production `docker-compose.yml`, integrate ClamAV scanning, and execute security fuzz tests.

---

## 14. Risks, Limitations & Unresolved Questions

1. **Academic Non-Commercial License Trap (`CC BY-NC 4.0`):** Both `DeepfakeBench` and `Effort-AIGI-Detection` are licensed under CC BY-NC 4.0. If SafeHER is deployed as a commercial service or paid law-enforcement tool, these models cannot be used directly without written permission. SafeHER must support a modular plugin architecture where CC BY-NC models are isolated research extensions.
2. **GPU VRAM Limitations:** Running CLIP-L/14 (Effort) and MuRIL concurrently requires ~6–8 GB of GPU VRAM. On CPU workstations, inference latency will increase to 3–5 seconds per image.
3. **Social Media Metadata Stripping:** Over 90% of images shared via WhatsApp, Instagram, or Telegram have all EXIF and C2PA metadata stripped during compression. SafeHER's UI must clearly educate survivors that missing C2PA credentials do NOT prove manipulation.

---

## 15. Final Recommendations

1. **Retain SafeHER's Core:** Keep SafeHER's React 19 frontend and FastAPI backend as the permanent host platform. Do not discard or rewrite the foundation.
2. **Execute Stage 1 Immediately:** Close the critical security gap (`SEC-01`) by adopting CipherVault's AES-256-GCM envelope encryption before adding new features.
3. **Integrate Permissive Building Blocks First:** Adopt MIT/Apache-2.0 libraries (`CipherVault`, `c2pa-python`, `retinaface`, `google/muril-base-cased`) before tackling heavy research models.
4. **Clean-Room Nirvana:** Re-implement NIRBHAYA's Web Audio siren and Fake Call modal clean-room in TypeScript to avoid copyright risks.
5. **Decouple Neural Inference:** Never run heavy PyTorch models inside the main FastAPI threadpool; deploy them as asynchronous workers communicating over a task queue.
