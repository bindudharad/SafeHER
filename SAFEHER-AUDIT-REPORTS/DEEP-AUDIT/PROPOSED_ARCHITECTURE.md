# SafeHER Technical Audit: Current vs. Proposed Architecture

**Document ID:** SH-ARCH-2026-V1  
**Target:** SafeHER AI-Powered Digital Safety & Forensics Platform  
**Date:** November 26, 2026  
**Auditor:** Principal Enterprise Architect & AI/ML Systems Engineer  

---

## 1. Architectural Evolution Overview

The primary objective of this audit is to preserve the exceptional foundation already built in **SafeHER** (React 19 + TypeScript + Vite 8 frontend, FastAPI REST API, and SQLite WAL database) while upgrading its security, forensics, AI detection, and evidence custody capabilities using proven components from the 11 audited reference repositories.

### Key Architectural Shifts:
1. **From Synchronous Monolith to Decoupled Asynchronous Workers:** Heavy neural network inference (CLIP-L/14, MuRIL, RetinaFace) is decoupled from the user-facing FastAPI threadpool into background task workers.
2. **From Plaintext Disk Writes to Cryptographic Envelope Storage:** Replacing raw disk writes with NIST-approved AES-256-GCM envelope encryption and RSA-PSS evidence signing (from CipherVault).
3. **From Heuristic Pixel Variance to Dual Pretrained Neural Models:**
   - **Model A (AIGI Detection):** Effort-AIGI-Detection (CLIP-L/14 with Orthogonal Subspace Decomposition).
   - **Model B (Deepfake Detection):** RetinaFace face extraction + DeepfakeBench / Effort FaceForensics++ detector.
4. **From Byte Search to True C2PA Provenance:** Integrating the official Adobe `c2pa-python` SDK.
5. **From English-Only Text Regex to Multilingual Indic NLP:** Adopting Google's `google/muril-base-cased` (from Guardify) to natively understand Kannada, Hindi, Hinglish, and English abuse.
6. **From Single-User Flat Model to Enterprise Role-Based Access Control (RBAC):** Adopting DEMS multi-role architecture (Survivor, Investigator, Legal Advocate, Administrator).

---

## 2. Architecture Diagrams

### 2.1 Current SafeHER Architecture

```mermaid
flowchart TD
    subgraph Client ["Frontend: React 19 + Vite + Three.js"]
        UI["SPA Routes: Landing, Detect, Vault, Complaints, Cases"]
        APIClient["client.ts (Dual-Mode: Live / Offline Demo)"]
        UI --> APIClient
    end

    subgraph Server ["FastAPI Backend (app.py)"]
        Auth["auth.py (PBKDF2 + Custom HS256 JWT)"]
        Endpoints["FastAPI Endpoints (25 Routes)"]
        AIService["ai_service.py (Synchronous Thread Execution)"]
        
        APIClient -->|HTTP / JSON| Endpoints
        Endpoints --> Auth
        Endpoints --> AIService
    end

    subgraph StorageLayer ["Local Storage & Database"]
        DB[(safeher.db SQLite WAL)]
        DiskPlain["storage/evidence/ (Plaintext Raw Files)"]
        
        Endpoints -->|Read/Write| DB
        Endpoints -->|Raw write| DiskPlain
    end

    subgraph AIModels ["Bundled / Runtime HuggingFace Models"]
        ToxicBERT["unitary/toxic-bert (English Text)"]
        ViTNSFW["AdamCodd/vit-base-nsfw-detector"]
        VarianceHeuristic["Pixel Variance Heuristic (Deepfake Score Mock)"]
        ByteCheck["b'c2pa' Byte Substring Search"]
        
        AIService --> ToxicBERT
        AIService --> ViTNSFW
        AIService --> VarianceHeuristic
        AIService --> ByteCheck
    end
```

---

### 2.2 Proposed Target Architecture

```mermaid
flowchart TD
    subgraph Frontend ["Client Tier: SafeHER React 19 SPA"]
        Views["Survivor & Case Views (React 19, Tailwind)"]
        EmergDrawer["Emergency Safety Drawer (Siren, SOS, Fake Call)"]
        ClientHash["Client-Side SHA-256 Pre-Hashing"]
        API["Hardened apiClient (JWT + Refresh Tokens)"]
        Views --> API
        EmergDrawer --> Views
        ClientHash --> API
    end

    subgraph Gateway ["API Gateway Tier: FastAPI REST Services"]
        Router["FastAPI Application (Async Lifespan)"]
        RateLimit["SlowAPI Rate Limiter (Redis/Memory)"]
        RBAC["RBAC Engine (Survivor, Officer, Legal, Admin)"]
        AuditMiddleware["Tamper-Evident Audit Logger (CipherVault Hash-Chain)"]
        
        API -->|HTTPS / Bearer Token| Router
        Router --> RateLimit
        Router --> RBAC
        Router --> AuditMiddleware
    end

    subgraph CoreServices ["Core Business & Forensic Services"]
        CaseMgr["Case & Incident Manager (DEMS Architecture)"]
        TimelineEngine["Incident Timeline Normalizer (Timesketch Model)"]
        CustodyService["Chain of Custody Ledger"]
        CryptoVault["Cryptographic Storage Engine (CipherVault AES-256-GCM)"]
        
        Router --> CaseMgr
        Router --> TimelineEngine
        Router --> CustodyService
        Router --> CryptoVault
    end

    subgraph AsyncWorker ["Asynchronous AI & Forensics Worker (Celery / Background Tasks)"]
        JobQueue["Job Queue (Redis / SQLite Task Queue)"]
        Worker["Forensic Analysis Pipeline"]
        
        C2PAWorker["C2PA Provenance Engine (c2pa-python)"]
        FaceDetector["RetinaFace Face Localization & Alignment"]
        ModelA["Model A: Effort-AIGI-Detection (CLIP-L/14)"]
        ModelB["Model B: Deepfake Forensics (FF++ Checkpoint)"]
        MultilingualNLP["Multilingual Abuse Classifier (Google MuRIL kn/hi/en)"]
        
        Router -.->|Enqueue Task| JobQueue
        JobQueue --> Worker
        Worker --> C2PAWorker
        Worker --> FaceDetector
        Worker --> ModelA
        Worker --> ModelB
        Worker --> MultilingualNLP
    end

    subgraph SecureStorage ["Persistence Tier"]
        SQLDB[(PostgreSQL / SQLite WAL Engine)]
        EncryptedStore["Encrypted Evidence Store (AES-256-GCM Blobs)"]
        KeyStore["Master Key Vault / RSA Key Store"]
        
        CaseMgr --> SQLDB
        TimelineEngine --> SQLDB
        CustodyService --> SQLDB
        AuditMiddleware --> SQLDB
        Worker -->|Update Analysis Results| SQLDB
        CryptoVault --> EncryptedStore
        CryptoVault --> KeyStore
    end
```

---

## 3. End-to-End Forensic Evidence Ingestion Flowchart

```mermaid
sequenceDiagram
    autonumber
    actor Survivor as Survivor / Officer
    participant UI as SafeHER Frontend
    participant API as FastAPI Backend
    participant Crypto as CipherVault CryptoEngine
    participant Storage as Encrypted Storage
    participant Queue as AI Worker Queue
    participant AI as Forensic AI Pipeline
    participant DB as SQLite / PostgreSQL

    Survivor->>UI: Uploads Evidence File (Image / Document)
    UI->>UI: Computes Client SHA-256 Digest
    UI->>API: POST /api/v1/evidence (File + Client SHA-256 + Metadata)
    
    API->>API: Verifies MIME Type, Extension & File Size (<25 MB)
    API->>API: Computes Server SHA-256 & Matches Client Digest
    
    API->>Crypto: aes_encrypt(key, raw_bytes, evidence_id)
    Crypto->>Crypto: Generates 256-bit AES Key & 96-bit Nonce
    Crypto->>Crypto: Encrypts with AES-256-GCM + Evidence ID as AAD
    Crypto->>Crypto: Wraps AES Key with RSA-OAEP Public Key
    Crypto->>Crypto: Signs SHA-256 with RSA-PSS Private Key
    Crypto-->>API: Returns (Nonce + Ciphertext, WrappedKey, Signature)
    
    API->>Storage: Writes {evidence_id}.enc to Encrypted Volume
    API->>DB: Inserts Evidence Record (Hash, WrappedKey, Signature, 'stored_encrypted')
    API->>DB: Appends Hash-Chained Audit Record (Upload Event)
    
    API->>Queue: Enqueue Forensic Analysis Job (evidence_id)
    API-->>UI: 201 Created (Evidence ID, SHA-256, Integrity Receipt)
    
    Queue->>AI: Trigger Asynchronous Forensic Pipeline
    AI->>Crypto: Unwraps Key & Decrypts Temp Memory Buffer
    AI->>AI: 1. c2pa-python reads Content Credentials manifest
    AI->>AI: 2. Effort-AIGI-Detection evaluates synthetic probability (Model A)
    AI->>AI: 3. RetinaFace detects faces & bounding boxes
    AI->>AI: 4. Model B deepfake detector scores facial manipulations
    AI->>DB: Persists media_analyses Record (Scores, Bounding Boxes, Provenance)
    AI->>UI: WebSockets / Polling Notification: "Analysis Complete"
```

---

## 4. Proposed AI/ML Inference Pipeline

```mermaid
flowchart TD
    Start["Ingested Media File (Decrypted into Memory Buffer)"] --> Branch{"Media Type?"}

    Branch -->|Text / Message| TextPipeline
    Branch -->|Image / Document| ImagePipeline

    subgraph TextPipeline ["Multilingual Digital Abuse Pipeline"]
        TextClean["Text Sanitization & Unicode Normalization"]
        MuRIL["google/muril-base-cased Tokenizer & Embedding"]
        AbuseHead["Multi-Label Abuse Head (Threat, Harassment, Blackmail, Extortion)"]
        IndicLexicon["Guardify Hinglish & Indic Lexicon Scoring"]
        
        TextClean --> MuRIL --> AbuseHead --> IndicLexicon
    end

    subgraph ImagePipeline ["Forensic Vision Pipeline"]
        C2PA["c2pa-python: JUMBF Manifest & Digital Signature Validation"]
        ModelA["Model A: Effort-AIGI-Detection (CLIP-L/14 Residual SVD)"]
        FaceDetect["retinaface: Multi-Face Detection & 5-Point Landmarks"]
        FaceCrop["Facial Region Alignment & 256x256 Crop"]
        ModelB["Model B: Deepfake Forensics (Effort FF++ / DeepfakeBench)"]
        Localization["ForensicHub IMDL / Cat-Net Manipulation Mask"]
        
        C2PA --> ModelA
        ModelA --> FaceDetect
        FaceDetect -->|Face Present| FaceCrop --> ModelB
        FaceDetect -->|No Face| Localization
    end

    TextPipeline --> Consolidate["Consolidated Forensic Intelligence Report"]
    ImagePipeline --> Consolidate
    Consolidate --> Explainability["Explainable Confidence, Artifact Summary & Legal Guidance"]
```

---

## 5. Technical Compatibility Matrix

| Dependency Domain | SafeHER Existing | Proposed Reference Component | Compatibility Status | Notes |
|---|---|---|---|---|
| **Python Version** | Python 3.10 / 3.11 / 3.12 | Python 3.10+ (RetinaFace, c2pa-python, CipherVault) | **COMPATIBLE** | DeepfakeBench was tested on PyTorch 1.11 / Python 3.7. Must be run in dedicated Python 3.10+ virtualenv. |
| **Node.js / React** | React 19 + Vite 8 | React 18 (NIRBHAYA) / React 18 (DEMS) | **COMPATIBLE** | SafeHER retains its React 19 host. NIRBHAYA components (Siren, FakeCall) are ported cleanly into SafeHER. |
| **Deep Learning Framework** | PyTorch 2.x (Transformers) | PyTorch 2.x (RetinaFace, Effort, MuRIL) | **COMPATIBLE** | Effort and MuRIL run natively on PyTorch 2.x. ONNX Runtime provides fast CPU fallback. |
| **Hardware & GPU** | CPU (current dev) | GPU (Recommended: NVIDIA 6GB+ VRAM for CLIP-L/14) | **ADAPTED** | Provide CPU quantizations (INT8 ONNX) for local workstation evaluation; CUDA for server. |
| **Operating System** | Windows 11 (Developer Host) | Windows / Linux / Docker | **COMPATIBLE** | All proposed libraries (`cryptography`, `c2pa-python`, `retinaface`, `transformers`) provide native Windows x64 binary wheels. |
| **Database** | SQLite WAL / PostgreSQL config | SQLite / PostgreSQL (DEMS, Timesketch) | **COMPATIBLE** | SQLAlchemy / SQLite WAL schema cleanly accommodates DEMS custody tables and Timesketch event models. |
