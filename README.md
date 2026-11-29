# SafeHER

**AI-Assisted Digital Forensics, Encrypted Evidence Preservation, and Survivor Safety Platform**

[![FastAPI](https://img.shields.io/badge/Backend-FastAPI%200.135-009688?logo=fastapi&logoColor=white)](backend/app.py)
[![React](https://img.shields.io/badge/Frontend-React%2019%20%2B%20Vite%208-61DAFB?logo=react&logoColor=black)](frontend/package.json)
[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](backend/requirements.txt)
[![TypeScript](https://img.shields.io/badge/TypeScript-7.x-3178C6?logo=typescript&logoColor=white)](frontend/tsconfig.json)
[![PyTorch](https://img.shields.io/badge/AI%2FML-PyTorch%20%2B%20Transformers-EE4C2C?logo=pytorch&logoColor=white)](MODEL_PROVENANCE.md)
[![Docker](https://img.shields.io/badge/Deploy-Docker%20Compose%20%2B%20Caddy-2496ED?logo=docker&logoColor=white)](docker-compose.prod.yml)

SafeHER is a full-stack web platform designed to help survivors of digital abuse, image-based harassment, and online threats securely preserve tamper-evident evidence, analyze suspicious media and messages with pretrained AI/ML and forensic pipelines, reconstruct incident timelines, generate structured legal complaints, and trigger discreet emergency safety workflows.

---

## Table of Contents

- [1. Project Overview](#1-project-overview)
- [2. Key Features](#2-key-features)
- [3. System Architecture](#3-system-architecture)
- [4. Technology Stack](#4-technology-stack)
- [5. Project Folder Structure](#5-project-folder-structure)
- [6. Installation and Setup](#6-installation-and-setup)
- [7. Environment Variables](#7-environment-variables)
- [8. Application Screenshots](#8-application-screenshots)
- [9. Workflow](#9-workflow)
- [10. API Documentation](#10-api-documentation)
- [11. AI/ML Implementation](#11-aiml-implementation)
- [12. Security](#12-security)
- [13. Testing](#13-testing)
- [14. Deployment](#14-deployment)
- [15. Future Enhancements](#15-future-enhancements)
- [16. Contributors](#16-contributors)
- [17. License](#17-license)
- [18. Contact](#18-contact)

---

## 1. Project Overview

### What SafeHER Is
SafeHER is an end-to-end digital safety, forensic analysis, and evidence management platform. It combines an encrypted evidence vault, pretrained AI media and multilingual text analysis, cryptographic Content Credentials (C2PA) and EXIF inspection, forensic investigation workspaces, and survivor safety tools into a unified web application.

### The Problem It Addresses
Survivors of cyberstalking, non-consensual synthetic media (deepfakes), online harassment, and digital blackmail often face critical barriers:
- **Evidence fragility:** Screenshots and downloaded files lose metadata or lack verifiable chain-of-custody when needed for legal or institutional reporting.
- **Multilingual abuse:** Threats frequently occur in English, regional Indian languages (Hindi, Kannada), or transliterated/code-mixed scripts that standard English-only filters miss.
- **Urgency and safety risks:** Survivors need rapid triage, discreet navigation (including a Quick Exit mechanism), and reliable emergency check-in alerts without exposing sensitive case details.

### Intended Users and Use Cases
- **Survivors & Individuals:** Securely store evidence, check suspicious images or threatening messages, track incidents, and send discreet emergency SMS alerts to trusted contacts.
- **Legal Aid & Case Investigators:** Review chain-of-custody logs, EXIF/C2PA metadata, normalized incident timelines, evidence relationship graphs, and exportable complaint records.
- **Safety & Institutional Responders:** Triage severity levels, inspect forensic findings, and coordinate case workflows.

---

## 2. Key Features

- **Encrypted Evidence Vault:** Upload and store evidence files encrypted at rest using **AES-256-GCM** with 96-bit CSPRNG nonces, Authenticated Associated Data (AAD), and envelope key wrapping (Local KEK or AWS KMS). Computes SHA-256 integrity digests and maintains an append-only chain-of-custody ledger with downloadable custody receipts.
- **Malware & Upload Safety Screening:** Inspects uploaded files via **ClamAV** (`INSTREAM` protocol) with a local heuristic fallback (detecting EICAR signatures, disguised PE/ELF/Mach-O binaries, dangerous PDF/SVG/HTML script tags, and archive decompression bombs).
- **AI-Generated & Deepfake Image Screening:** Runs pretrained **Effort-AIGI** (CLIP ViT-L/14 + Orthogonal SVD), **RetinaFace** (ResNet-50 face localization & alignment), **DeepfakeBench Xception** (facial deepfake classification), and **ViT-base NSFW** content screening.
- **Cryptographic Content Credentials (C2PA) & EXIF Forensics:** Extracts JUMBF manifests, validates digital signatures and X.509 certificate chains via `c2pa-python`, inspects EXIF/camera metadata (`ExifRead`), and computes perceptual hashes (`ImageHash`).
- **Image Tampering Localization (IMDL):** Integrates `IMDLBenCo` (**TruFor** / CAT-Net / ManTra-Net) to produce pixel-level manipulation heatmaps when verified checkpoints (e.g., `models/trufor.pth.tar`) are present; explicitly reports `unavailable` rather than fabricating heatmaps if checkpoints are absent.
- **Multilingual Threat & Abuse NLP:** Analyzes threatening or abusive text across English, Hindi, Kannada, and code-mixed/transliterated inputs using `Hate-speech-CNERG/indic-abusive-allInOne-MuRIL`, `unitary/toxic-bert`, and `Hate-speech-CNERG/deoffxlmr-mono-kannada`, with language detection, text normalization, transliteration, and severity assessment.
- **Stage 5 Forensic Investigation Suite:** Includes an interactive **Evidence Relationship Graph**, **Normalized Timeline Reconstruction** (with JSON/CSV export), **Collaborative Case Workspaces** (notes, collaborators, state transitions), and human-in-the-loop review endpoints.
- **Survivor Safety & Emergency SMS:** Configurable safety settings, E.164 trusted emergency contacts with verification codes, **Journey Check-In** timers, and an asynchronous **Twilio SMS** worker with delivery webhook tracking.
- **Complaint Generation & Reporting:** Generates structured legal/platform complaint drafts (`POST /api/v1/complaints/generate`), tracks reporting destinations, and supports client-side PDF export (`jspdf`).
- **Multilingual UI & Quick Exit:** React 19 interface with English (`en`), Hindi (`hi`), and Kannada (`kn`) localization, a persistent **Quick Exit** control, WebGPU/Three.js visual accents with CSS/SVG fallbacks, and lazy-loaded route bundles.

---

## 3. System Architecture

SafeHER follows a modular client-server architecture with a React/Vite single-page frontend, a FastAPI backend orchestrating security, forensics, AI/ML inference, and safety workers, and a containerized production edge powered by Caddy and ClamAV.

```mermaid
flowchart TB
    User["Survivor / Investigator Browser"] -->|HTTPS / TLS| Caddy["Caddy 2.9 Reverse Proxy"]
    Caddy -->|Static Assets| Frontend["React 19 + TypeScript + Vite 8 UI"]
    Caddy -->|/api/v1/*| Backend["FastAPI Backend (Uvicorn)"]

    subgraph BackendCore["Backend Services"]
        Auth["PBKDF2-SHA256 + HS256 JWT Auth"]
        Vault["Evidence Vault (AES-256-GCM + SHA-256 Custody)"]
        Malware["Malware Scanner (ClamAV / Heuristics)"]
        Forensics["Forensics Router (Graph, Timeline, Cases, C2PA, EXIF)"]
        AICoord["AI Inference Coordinator & Queue"]
        Safety["Safety & Twilio SMS Worker"]
    end

    Backend --> Auth
    Backend --> Vault
    Backend --> Malware
    Backend --> Forensics
    Backend --> AICoord
    Backend --> Safety

    Vault -->|Wrap / Unwrap DEK| KMS["Local KEK or AWS KMS"]
    Vault -->|Ciphertext Blobs| Storage["Encrypted Evidence Storage"]
    Malware -->|INSTREAM TCP 3310| ClamAV["ClamAV Daemon"]
    AICoord -->|PyTorch / HF| Models["Pretrained CV, IMDL & NLP Models"]
    Safety -->|REST API| Twilio["Twilio SMS Gateway"]
    Backend -->|WAL Mode / SQL| DB[("SQLite / DATABASE_URL")]
```

---

## 4. Technology Stack

| Category | Technologies Used |
| :--- | :--- |
| **Frontend** | React 19, TypeScript, Vite 8 (`@vitejs/plugin-react`), Tailwind CSS 3, React Router v7, Recharts, Three.js, `vgpu` (WebGPU), GSAP, Lenis, Lucide React, `jspdf` |
| **Backend** | Python 3.11+, FastAPI 0.135, Uvicorn, Pydantic v2, Starlette, `python-multipart`, SlowAPI (rate limiting) |
| **AI / ML** | PyTorch, TorchVision, HuggingFace `transformers`, `huggingface_hub`, `safetensors`, `tokenizers`, OpenCV (`opencv-python-headless`), `retina-face`, `imdlbenco`, SciPy, PyWavelets |
| **Digital Forensics** | `c2pa-python` (C2PA Content Credentials), `ExifRead`, `ImageHash`, `filetype`, NetworkX (evidence graphs) |
| **Database** | SQLite (WAL mode for local/single-node dev; `SAFEHER_DB_PATH`) with backup/restore scripts and configurable `DATABASE_URL` |
| **APIs & Integrations** | Twilio REST API (`twilio`), AWS KMS (`boto3`), HuggingFace Hub, ClamAV Network Daemon |
| **Security & Cryptography** | `cryptography` (AES-256-GCM, RSA-OAEP, RSA-PSS), `PyJWT` (HS256), PBKDF2-SHA256 password hashing, ClamAV + heuristic malware scanning |
| **DevOps & Deployment** | Docker, Docker Compose (`docker-compose.prod.yml`), Caddy 2.9 (automatic Let's Encrypt TLS), Nginx, GitHub Actions CI (`flake8`, `bandit`, `pytest`, `vitest`, CycloneDX SBOM, Trivy) |

---

## 5. Project Folder Structure

```text
SafeHER/
├── .env.example                 # Environment variable template
├── .github/workflows/           # CI/CD (ci.yml) and security scorecard workflows
├── DEPLOYMENT.md                # Setup, backup, and deployment notes
├── MODEL_PROVENANCE.md          # Pretrained AI/ML model checksums, sources, and licenses
├── THIRD_PARTY_NOTICES.md       # Third-party attribution notices
├── docker-compose.prod.yml      # Production stack: ClamAV, FastAPI, Frontend, Caddy
├── caddy/                       # Caddyfile and staging reverse-proxy configs
├── nginx/                       # Nginx configuration
├── models/                      # Pretrained model weights directory & README
├── SAFEHER_MULTILINGUAL_DATASET/# Evaluation dataset, annotation guide, and NLP benchmarks
├── docs/                        # Detailed engineering reference docs (01–16)
├── backend/
│   ├── app.py                   # Main FastAPI application and core API routes
│   ├── auth.py                  # PBKDF2-SHA256 hashing and HS256 JWT authentication
│   ├── db.py                    # SQLite schema initialization, WAL setup, and queries
│   ├── schemas.py               # Pydantic request/response schemas
│   ├── ai_service.py            # High-level AI analysis orchestration
│   ├── ai/                      # Pretrained CV, IMDL, C2PA, NLP, and worker modules
│   │   ├── c2pa_service.py      # C2PA manifest and signature verification
│   │   ├── deepfake_detection.py# DeepfakeBench Xception pipeline
│   │   ├── face_detection.py    # RetinaFace ResNet-50 localization & alignment
│   │   ├── image_authenticity.py# Image authenticity & EXIF checks
│   │   ├── tampering_localization.py # IMDLBenCo TruFor / CAT-Net / ManTra-Net
│   │   ├── multilingual_nlp.py  # Multilingual NLP orchestration
│   │   ├── models/              # Model A (Effort-AIGI) and Model B wrappers
│   │   ├── nlp/                 # Language detection, normalization, transliteration, MuRIL/toxic-bert
│   │   └── workers/             # Background inference queue worker
│   ├── forensics/               # Stage 5 forensic router, graph, timeline, metadata, cases
│   ├── safety/                  # Emergency SMS provider (Twilio) and async SMS worker
│   ├── security/                # AES-256-GCM crypto, KMS key providers, ClamAV scanner, custody
│   ├── scripts/                 # DB backup/restore, KMS migration, SBOM generator
│   ├── requirements.txt         # Python dependencies
│   ├── Dockerfile               # Backend container image definition
│   └── test_*.py                # Unit, stage, integration, and E2E pytest suites
└── frontend/
    ├── package.json             # Node.js scripts and dependencies
    ├── vite.config.ts           # Vite 8 + WGSL plugin configuration
    ├── tailwind.config.js       # Tailwind CSS theme configuration
    ├── public/                  # Static icons and brand assets
    └── src/
        ├── app/                 # App router and lazy-loaded route definitions
        ├── pages/               # Landing, Auth, Dashboard, Incidents, Evidence, Detect, Forensics, Cases, Complaints, Reporting, Knowledge, Settings
        ├── components/          # UI components, 3D/WebGPU visuals, common layout, Quick Exit
        ├── contexts/            # Auth, language/i18n, and safety contexts
        ├── hooks/               # Custom React hooks
        ├── i18n/                # Translations for English (en), Hindi (hi), Kannada (kn)
        ├── services/            # Typed backend API client services
        └── tests/               # Vitest + React Testing Library suites
```

---

## 6. Installation and Setup

### Prerequisites
- **Python:** 3.11 or higher
- **Node.js:** 20.x or higher (with `npm`)
- **Git:** 2.x+
- **Optional (Production / Full Stack):** Docker & Docker Compose, ClamAV daemon, AWS KMS credentials, Twilio account

### 1. Clone the Repository
```bash
git clone https://github.com/bindudharad/SafeHER.git
cd SafeHER
```

### 2. Configure Environment Variables
```bash
cp .env.example .env
```
Generate a local 32-byte Key Encryption Key (KEK) and JWT secret for local development:
```bash
python -c "import secrets, base64; print('SAFEHER_KEK_B64=' + base64.b64encode(secrets.token_bytes(32)).decode())"
python -c "import secrets; print('SAFEHER_JWT_SECRET_KEY=' + secrets.token_urlsafe(48))"
```
Add these values to your `.env` file (see [Environment Variables](#7-environment-variables)).

### 3. Backend Setup & Database Initialization
```bash
python -m venv .venv
# Linux/macOS: source .venv/bin/activate
# Windows PowerShell: .\.venv\Scripts\Activate.ps1

pip install -r backend/requirements.txt
```
The SQLite database (`backend/safeher.db` by default) is initialized automatically on backend startup via FastAPI's `lifespan` handler in `backend/app.py`.

### 4. AI/ML Setup
- **HuggingFace Models:** `unitary/toxic-bert`, `AdamCodd/vit-base-nsfw-detector`, `Hate-speech-CNERG/indic-abusive-allInOne-MuRIL`, and `Hate-speech-CNERG/deoffxlmr-mono-kannada` download automatically on first inference and cache in the HuggingFace cache directory.
- **RetinaFace:** `retinaface.pth` downloads automatically via `retina-face` to `~/.deepface/weights/retinaface.pth`.
- **Local Checkpoints:** Place `effort_clip_l14_genimage.pth`, `xception_best.pth`, and (optionally) `trufor.pth.tar` in `models/`. See [`MODEL_PROVENANCE.md`](MODEL_PROVENANCE.md) for verified SHA-256 checksums and non-commercial licensing notes.

### 5. Frontend Setup
```bash
npm --prefix frontend install
```

### 6. Run the Complete Application (Development)
Start the backend API server (Terminal 1):
```bash
python -m uvicorn app:app --app-dir backend --host 127.0.0.1 --port 8000 --reload
```
Start the frontend dev server (Terminal 2):
```bash
npm --prefix frontend run dev
```
Access the UI at `http://localhost:5173` and the interactive API docs (in development mode) at `http://127.0.0.1:8000/docs`.

---

## 7. Environment Variables

Reference template: [`.env.example`](.env.example). Never commit `.env` or real credentials.

| Variable | Default / Example | Required | Description |
| :--- | :--- | :---: | :--- |
| `SAFEHER_ENV` | `development` | Yes | Runtime mode: `development`, `staging`, or `production`. |
| `SAFEHER_DOMAIN` | `localhost` | Prod | Public domain used for CORS and Caddy ACME TLS certificates. |
| `SAFEHER_ACME_EMAIL` | `ops@example.org` | Prod | Email for Let's Encrypt certificate notifications. |
| `SAFEHER_CORS_ORIGINS` | `http://localhost:5173` | Yes | Comma-separated allowed CORS origins. |
| `SAFEHER_TRUSTED_PROXIES` | `127.0.0.1,172.16.0.0/12` | Prod | Trusted reverse proxy IPs/CIDRs for forwarded headers. |
| `SAFEHER_DB_PATH` | `backend/safeher.db` | Yes | SQLite database file path. |
| `SAFEHER_STORAGE_DIR` | `backend/storage/evidence` | Yes | Directory for AES-256-GCM encrypted evidence blobs. |
| `SAFEHER_KEY_DIR` | `backend/storage/keys` | Local | Directory for local key material if applicable. |
| `SAFEHER_JWT_SECRET_KEY` | *(random >= 32 bytes)* | Yes (Prod) | Secret key for signing HS256 JWT tokens. |
| `SAFEHER_KMS_PROVIDER` | `local` | Yes | Envelope encryption provider: `local`, `aws`, `azure`, or `gcp`. |
| `SAFEHER_KEK_B64` | *(base64 32-byte key)* | If `local` | Base64-encoded 256-bit Master Key Encryption Key. |
| `SAFEHER_KMS_KEY_ARN` | — | If `aws` | AWS KMS Key ARN for envelope DEK wrapping. |
| `AWS_REGION` | `ap-south-1` | If `aws` | AWS region for KMS calls. |
| `SAFEHER_TAMPERING_CHECKPOINT` | `models/trufor.pth.tar` | Optional | Path to verified TruFor IMDL checkpoint. |
| `SAFEHER_SMS_PROVIDER` | `unconfigured` | Optional | Emergency SMS gateway: `unconfigured` or `twilio`. |
| `SAFEHER_SMS_SANDBOX_MODE` | `false` | Optional | Enables Twilio test/sandbox behavior. |
| `TWILIO_ACCOUNT_SID` | — | If `twilio` | Twilio Account SID. |
| `TWILIO_AUTH_TOKEN` | — | If `twilio` | Twilio Auth Token (also used to verify webhook signatures). |
| `TWILIO_FROM_NUMBER` | — | If `twilio` | E.164 sender phone number. |
| `SAFEHER_ENABLE_CLAMAV` | `false` | Optional | Enable ClamAV daemon scanning on evidence upload. |
| `SAFEHER_REQUIRE_CLAMAV` | `false` | Prod | Fail closed if ClamAV daemon is unreachable. |
| `SAFEHER_CLAMAV_HOST` | `127.0.0.1` | If ClamAV | Hostname of `clamd` service (`clamav` in Docker Compose). |
| `SAFEHER_CLAMAV_PORT` | `3310` | If ClamAV | TCP port for ClamAV `INSTREAM` protocol. |
| `SAFEHER_ENABLE_NONCOMMERCIAL_RESEARCH_MODELS` | `true` | Optional | Set `false` in commercial deployments to disable CC BY-NC 4.0 weights. |

---

## 8. Application Screenshots

> [!NOTE]
> UI screenshots are not yet committed to the repository. Once captured from a live local or staging session, add them under `docs/screenshots/` and reference them below using relative paths.

- **Landing & Quick Exit Experience:** *Placeholder — add screenshot of the landing page and Quick Exit bar.*
- **Encrypted Evidence Vault & Custody Ledger:** *Placeholder — add screenshot of evidence upload, malware scan status, and custody receipt.*
- **AI Media & Tampering Forensics:** *Placeholder — add screenshot of deepfake/AIGI scoring, C2PA verification, and IMDL heatmap viewer.*
- **Multilingual Threat Analyzer & Case Workspace:** *Placeholder — add screenshot of NLP threat scoring, incident timeline, and evidence graph.*

---

## 9. Workflow

```mermaid
sequenceDiagram
    actor User as Survivor / Investigator
    participant UI as React Frontend
    participant API as FastAPI Backend
    participant Scan as Malware Scanner
    participant Vault as Crypto Vault & KMS
    participant AI as AI & Forensics Pipeline
    participant Safety as SMS Worker (Twilio)

    User->>UI: 1. Authenticate & Create Incident
    UI->>API: POST /api/v1/auth/login & /api/v1/incidents
    User->>UI: 2. Upload Evidence File
    UI->>API: POST /api/v1/incidents/{id}/evidence
    API->>Scan: Scan bytes (ClamAV / Heuristics)
    Scan-->>API: Clean / Quarantined
    API->>Vault: Compute SHA-256, generate DEK, wrap via KMS, AES-256-GCM encrypt
    Vault-->>API: Encrypted blob + Custody Ledger entry
    User->>UI: 3. Run AI / Forensic / NLP Analysis
    UI->>API: POST /api/v1/analysis/media | /threat | /tampering/{id}/analyze
    API->>AI: Execute RetinaFace, Model A/B, C2PA, TruFor, or MuRIL/toxic-bert
    AI-->>API: Structured scores, metadata, and limitations
    User->>UI: 4. Generate Complaint or Trigger Safety Alert
    UI->>API: POST /api/v1/complaints/generate | /safety/emergency/notify
    API->>Safety: Queue discreet E.164 SMS (no PII/case details)
    Safety-->>User: Delivery status tracked via webhook
```

---

## 10. API Documentation

All API endpoints (except health, registration, login, and Twilio webhook) require a Bearer JWT token (`Authorization: Bearer <token>`).

### Core & Authentication
| Method | Endpoint | Purpose | Required Parameters / Body |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/health` | Service health check | — |
| `POST` | `/api/v1/auth/register` | Register a new user account | `email`, `password`, `full_name` |
| `POST` | `/api/v1/auth/login` | Authenticate and obtain JWT | `email`, `password` |
| `POST` | `/api/v1/auth/logout` | Revoke current session token | Bearer JWT |
| `GET` | `/api/v1/auth/me` | Retrieve current user profile | Bearer JWT |

### Incidents & Encrypted Evidence Vault
| Method | Endpoint | Purpose | Required Parameters / Body |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/incidents` | List user incidents | Bearer JWT |
| `POST` | `/api/v1/incidents` | Create a new incident record | `title`, `description`, `category`, `occurred_at` |
| `GET` | `/api/v1/incidents/{incident_id}` | Get incident details | `incident_id` |
| `POST` | `/api/v1/incidents/{incident_id}/evidence` | Malware-scan, encrypt, and store evidence | Multipart `file`, optional `notes` |
| `GET` | `/api/v1/evidence/{evidence_id}/download` | Decrypt and stream evidence | `evidence_id` |
| `GET` | `/api/v1/evidence/{evidence_id}/custody` | View chain-of-custody log | `evidence_id` |
| `GET` | `/api/v1/evidence/{evidence_id}/receipt` | Generate cryptographic custody receipt | `evidence_id` |
| `GET` | `/api/v1/evidence/{evidence_id}/malware-scan` | Retrieve malware scan report | `evidence_id` |
| `DELETE` | `/api/v1/evidence/{evidence_id}` | Delete evidence record | `evidence_id` |

### AI/ML Analysis & Asynchronous Jobs
| Method | Endpoint | Purpose | Required Parameters / Body |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/analysis/threat` | Analyze multilingual threatening text | `text`, optional `incident_id`, `language` |
| `POST` | `/api/v1/analysis/threat/{analysis_id}/feedback` | Submit analyst feedback on NLP output | `is_accurate`, optional `notes` |
| `POST` | `/api/v1/analysis/media` | Run AI/deepfake/NSFW/C2PA/EXIF analysis | `evidence_id` or uploaded file |
| `GET` | `/api/v1/analysis/media/{evidence_id}` | Fetch saved media analysis results | `evidence_id` |
| `POST` | `/api/v1/evidence/{evidence_id}/jobs` | Enqueue async AI inference job | `evidence_id`, `job_type` |
| `GET` | `/api/v1/evidence/{evidence_id}/jobs/{job_id}` | Poll async job status | `evidence_id`, `job_id` |
| `GET` | `/api/v1/ai/health` | Check AI model availability & policy status | — |

### Stage 5 Forensics, Cases, Complaints & Reporting
| Method | Endpoint | Purpose | Required Parameters / Body |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/graph/incidents/{incident_id}/sync` | Build/sync evidence relationship graph | `incident_id` |
| `GET` | `/api/v1/graph/incidents/{incident_id}` | Retrieve incident graph nodes & edges | `incident_id` |
| `POST` | `/api/v1/incidents/{incident_id}/timeline/reconstruct` | Reconstruct normalized incident timeline | `incident_id` |
| `GET` | `/api/v1/incidents/{incident_id}/timeline/export` | Export timeline (JSON/CSV) | `incident_id`, `format` |
| `POST` | `/api/v1/tampering/{evidence_id}/analyze` | Run IMDL tampering localization | `evidence_id` |
| `GET` | `/api/v1/evidence/{evidence_id}/metadata` | Inspect EXIF & C2PA forensic metadata | `evidence_id` |
| `POST` | `/api/v1/cases` | Create forensic case workspace | `title`, `incident_id` |
| `PATCH` | `/api/v1/cases/{case_id}/transition` | Transition case workflow state | `case_id`, `status` |
| `POST` | `/api/v1/complaints/generate` | Generate structured legal complaint | `incident_id`, `authority_type` |
| `POST` | `/api/v1/reporting/records` | Log external reporting submission | `incident_id`, `destination_id` |

### Survivor Safety, Emergency SMS & Security Health
| Method | Endpoint | Purpose | Required Parameters / Body |
| :--- | :--- | :--- | :--- |
| `GET` / `PUT` | `/api/v1/safety/settings` | Manage survivor safety preferences | Safety settings payload |
| `GET` / `POST` | `/api/v1/safety/contacts` | List or add E.164 emergency contacts | `name`, `phone_number`, `relationship` |
| `POST` | `/api/v1/safety/journey/start` | Start a timed safety journey check-in | `duration_minutes`, `destination` |
| `POST` | `/api/v1/safety/emergency/notify` | Queue discreet emergency SMS alerts | `message_type` / `journey_id` |
| `POST` | `/api/v1/safety/sms/webhook` | Twilio delivery status callback | Twilio form payload + signature |
| `GET` | `/api/v1/security/operational/health` | Combined KMS, ClamAV, and SMS health | Bearer JWT |

#### Example: Multilingual Threat Analysis
```bash
curl -X POST http://127.0.0.1:8000/api/v1/analysis/threat \
  -H "Authorization: Bearer <YOUR_JWT_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"text": "If you do not pay today, I will share these photos everywhere."}'
```

---

## 11. AI/ML Implementation

SafeHER uses **only authentic pretrained checkpoints** with cryptographic SHA-256 verification and refuses to fabricate or mock predictions when a model or checkpoint is unavailable. Full provenance details are maintained in [`MODEL_PROVENANCE.md`](MODEL_PROVENANCE.md).

| Pipeline | Model / Architecture | Input & Output | License |
| :--- | :--- | :--- | :--- |
| **Model A (AIGI Detection)** | Effort-AIGI (`CLIP ViT-L/14` + Orthogonal SVD, `effort_clip_l14_genimage.pth`) | Image -> AI-generated probability & confidence | CC BY-NC 4.0 |
| **Face Localization** | RetinaFace (`ResNet-50`, `retinaface.pth`) | Image -> Bounding boxes, 5-point landmarks, 256×256 aligned crops | MIT |
| **Model B (Facial Deepfake)** | DeepfakeBench Xception (`xception_best.pth`) | 256×256 aligned face crops -> Manipulation probability | CC BY-NC 4.0 |
| **NSFW Screening** | `AdamCodd/vit-base-nsfw-detector` (ViT-base) | Image -> Explicit/NSFW classification score | Apache-2.0 |
| **Tampering Localization (IMDL)** | TruFor (`Noiseprint++` + CMX SegFormer-B2 via `IMDLBenCo`) | Image -> Pixel-level manipulation heatmap & confidence (`unavailable` if `trufor.pth.tar` absent) | Non-Profit / Informational |
| **Multilingual Threat NLP** | `Hate-speech-CNERG/indic-abusive-allInOne-MuRIL`, `unitary/toxic-bert`, `Hate-speech-CNERG/deoffxlmr-mono-kannada` | Text (EN/HI/KN/transliterated) -> Threat categories, severity score, language tags | AFL-3.0 / Apache-2.0 |
| **Content Credentials** | `c2pa-python` v0.39.0 / `c2pa-rs` | Image -> JUMBF manifest, X.509 signature status, edit action history | Apache-2.0 / MIT |

### Important Limitations
- **Analytical Signals, Not Legal Proof:** AI scores and IMDL heatmaps are probabilistic signals. Heavy JPEG recompression, social media resizing, or screenshots can obscure forensic traces or trigger false positives.
- **Commercial Licensing:** `effort_clip_l14_genimage.pth`, `xception_best.pth`, and `trufor.pth.tar` carry non-commercial research licenses. Set `SAFEHER_ENABLE_NONCOMMERCIAL_RESEARCH_MODELS=false` for commercial deployments.
- **Scope:** Current release supports single-frame image analysis and text NLP; multi-frame video deepfake detection and audio voice-cloning detection are not yet implemented.

---

## 12. Security

- **Authenticated Encryption at Rest:** Evidence files and derived forensic heatmaps are encrypted with **AES-256-GCM** using 96-bit CSPRNG nonces and Authenticated Associated Data (AAD) binding to evidence ID, owner ID, and key version (`backend/security/crypto.py`).
- **Envelope Key Management:** Data Encryption Keys (DEKs) are wrapped per-object via `LocalEnvKEKProvider` (32-byte `SAFEHER_KEK_B64`) or `AwsKmsKeyProvider` (`boto3`). The provider layer refuses to silently downgrade from Cloud KMS to local keys if KMS is unreachable.
- **Authentication & Rate Limiting:** Passwords are hashed with **PBKDF2-SHA256**; API sessions use **HS256 JWT** tokens with token revocation on logout; endpoints are protected by **SlowAPI** rate limiting.
- **Malware & Polyglot Defense:** Uploads pass through **ClamAV** (`INSTREAM` TCP) and/or SafeHER's local heuristic inspector (EICAR, PE/ELF/Mach-O headers, embedded scripts in PDF/SVG/HTML, archive bombs) with quarantine isolation.
- **Chain of Custody:** Every upload, access, analysis, and export appends a SHA-256-linked custody event verifiable via `/api/v1/evidence/{evidence_id}/custody/verify`.
- **Survivor Privacy in SMS:** Emergency SMS payloads never log raw phone numbers, auth tokens, survivor names, or case details.
- **Quick Exit:** Frontend provides an immediate Quick Exit button/shortcut to redirect away from sensitive screens.

---

## 13. Testing

### Backend Test Suite (`pytest`)
Run the core CI verification suite from `backend/`:
```bash
cd backend
python -m pytest test_stage1_encryption.py test_stage2_evidence_analysis.py test_stage3_ai_models.py test_crypto_vault.py test_security_hardening.py test_stage6_survivor_safety.py test_stage7_production_hardening.py -v
```
Additional targeted test suites in `backend/` include:
- `test_backend_integration.py`
- `test_stage4_multilingual_nlp.py`
- `test_stage5_forensics.py`
- `test_c2pa_and_forensics.py`
- `test_clamav_and_tls.py`
- `test_cloud_kms.py`
- `test_sms_delivery.py`
- `test_tampering_localization_real.py`
- `test_e2e_complete_workflow.py`

### Backend Linting & Security Analysis
```bash
flake8 backend --count --select=E9,F63,F7,F82 --show-source --statistics
bandit -r backend/ -ll -x backend/tests,backend/test_*
```

### Frontend Tests, Lint & Build
```bash
npm --prefix frontend test -- --run
npm --prefix frontend run lint
npm --prefix frontend run build
```

---

## 14. Deployment

SafeHER ships with a hardened multi-container production configuration in [`docker-compose.prod.yml`](docker-compose.prod.yml) and [`caddy/Caddyfile`](caddy/Caddyfile).

### Production Containers
1. **`clamav` (`clamav/clamav:1.4`):** Internal antivirus daemon with `freshclam` signature updates.
2. **`backend` (`backend/Dockerfile`):** Hardened FastAPI service on `safeher-internal` network with KMS, TruFor IMDL, SMS worker, and ClamAV client.
3. **`frontend` (`frontend/Dockerfile`):** Non-root static UI container.
4. **`gateway` (`caddy:2.9-alpine`):** Edge reverse proxy on ports `80`/`443` with automatic Let's Encrypt TLS.

### Deploy with Docker Compose
```bash
cp .env.example .env
# Populate SAFEHER_DOMAIN, SAFEHER_ACME_EMAIL, SAFEHER_JWT_SECRET_KEY,
# KMS credentials, and Twilio credentials in .env

docker compose -f docker-compose.prod.yml up -d --build
```

### Database Backup & Restore
```bash
python backend/scripts/backup_database.py
python backend/scripts/restore_database.py
```

---

## 15. Future Enhancements

- **Multi-Frame Video & Audio Deepfake Detection:** Extend AI analysis beyond single-frame images to temporal video deepfakes and synthetic voice-cloning detection.
- **Managed PostgreSQL Migration:** Complete multi-worker PostgreSQL deployment support via `DATABASE_URL` for horizontal scaling.
- **Additional Cloud KMS Adapters:** Native implementations for Azure Key Vault and Google Cloud KMS alongside AWS KMS.
- **Commercially Licensed Model Weights:** Swap non-commercial research checkpoints (`CC BY-NC 4.0`) with commercially cleared Apache-2.0 / MIT weights for SaaS distribution.

---

## 16. Contributors

- **bindudharad** (`bindudharad@gmail.com`) — Project Author & Maintainer

---

## 17. License

A repository-wide `LICENSE` file has not yet been specified in this repository.

Third-party libraries and pretrained AI/ML models used by SafeHER remain subject to their respective licenses (including MIT, Apache-2.0, AFL-3.0, and CC BY-NC 4.0 for research checkpoints). See [`MODEL_PROVENANCE.md`](MODEL_PROVENANCE.md) and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) for details.

---

## 18. Contact

- **Maintainer:** bindudharad
- **Email:** bindudharad@gmail.com
- **GitHub Repository:** [https://github.com/bindudharad/SafeHER](https://github.com/bindudharad/SafeHER)
