# SafeHER: Cross-Stage End-to-End Integration Report

**Document ID:** `SAFEHER-AUDIT-CROSS-STAGE-INTEGRATION`  
**Location:** `C:\Projects\SafeHER\SAFEHER_FINAL_7_STAGE_AUDIT\CROSS_STAGE_INTEGRATION_REPORT.md`  
**Audit Scope:** End-to-end dataflow, inter-module interfaces, and cross-stage lifecycle verification across Stages 1 through 7.

---

## 1. End-to-End Platform Architecture & Dataflow

The SafeHER platform unites cryptographic security, artificial intelligence, digital forensics, and survivor safety into a cohesive multi-tiered architecture. The diagram below illustrates the complete lifecycle of evidence and survivor interactions:

```
[ SURVIVOR / INVESTIGATOR ]
            │
            ▼
┌────────────────────────────────────────────────────────────────────────┐
│                      EDGE GATEWAY & PRESENTATION                       │
│  - Nginx Reverse Proxy (TLS 1.3, CSP, HSTS, Rate Limiting)             │
│  - React 18 / Vite SPA (Tailwind CSS, Web Audio Deterrent, Quick Exit)  │
└────────────────────────────────────────────────────────────────────────┘
            │
            ▼ (Encrypted HTTPS / JWT Bearer)
┌────────────────────────────────────────────────────────────────────────┐
│                        FASTAPI INGESTION & GATE                        │
│  1. JWT Auth Verification & Revocation Blacklist Check (Stage 7)       │
│  2. Tenant & Incident Authorization Gate                               │
│  3. Anti-Malware Hybrid Scanner (Heuristics, EICAR, SVG Scripts)       │
└────────────────────────────────────────────────────────────────────────┘
            │
            ▼ (Clean File Stream in RAM)
┌────────────────────────────────────────────────────────────────────────┐
│                  STAGE 1: CRYPTOGRAPHIC VAULT STORAGE                  │
│  - Generate 256-bit CSPRNG DEK                                         │
│  - Wrap DEK with Master KEK using AES-256-GCM                          │
│  - Encrypt Payload with AES-256-GCM (AAD: evidence_id, user_id)        │
│  - Sign SHA-256 Digest using RSA-PSS (2048-bit)                        │
│  - Persist Atomically to Disk as '{evidence_id}.enc' (0600)            │
└────────────────────────────────────────────────────────────────────────┘
            │
            ▼ (Decrypted In-Memory Stream for Analysis)
┌────────────────────────────────────────────────────────────────────────┐
│                STAGE 2: PROVENANCE & FACE LOCALIZATION                 │
│  - C2PA SDK In-Memory Stream Manifest Inspection (5-State Status)      │
│  - RetinaFace PyTorch ResNet-50 Localization (BBoxes, 5 Landmarks)     │
└────────────────────────────────────────────────────────────────────────┘
            │
            ▼ (Decrypted Buffer + Face BBoxes)
┌────────────────────────────────────────────────────────────────────────┐
│               STAGE 3: ISOLATED AI INFERENCE PIPELINE                  │
│  - InferenceQueue Job Submission (UUID, Asynchronous Status)           │
│  - InferenceWorker Subprocess:                                         │
│      * Model A (Effort-AIGI Detection): Frequency & Spatial Artifacts  │
│      * Model B (DeepfakeBench MesoInception): Multi-Face Crops         │
│  - Aggregated Confidence Scoring & Honest Status Reporting             │
└────────────────────────────────────────────────────────────────────────┘
            │
            ▼ (Metadata, Threat Scores & Text Payloads)
┌────────────────────────────────────────────────────────────────────────┐
│                  STAGE 4: MULTILINGUAL NLP PIPELINE                    │
│  - Script Identification (Devanagari, Kannada, Latin)                  │
│  - Text Normalization & Leet Deobfuscation                             │
│  - Phonetic Transliteration (Hinglish/Kanglish)                        │
│  - MuRIL / IndicBERT Threat Classification                             │
│  - Urgency Matrix Mapping (URGENT_REVIEW, HIGH, MEDIUM, LOW)           │
└────────────────────────────────────────────────────────────────────────┘
            │
            ▼
┌────────────────────────────────────────────────────────────────────────┐
│               STAGE 5: FORENSIC WORKSPACE & CORRELATION                │
│  - Forensic Correlation Graph: Entities (Nodes) & Interactions (Edges)  │
│  - Timeline Normalization: UTC ISO-8601, Precision Flags, Revisions    │
│  - Case Workspace: Chain of Custody Audit Log, Encrypted Case Notes    │
│  - Tampering Localization Heatmap (TruFor/CatNet Architecture)         │
└────────────────────────────────────────────────────────────────────────┘
            │
            ▼
┌────────────────────────────────────────────────────────────────────────┐
│               STAGE 6 & 7: LIFELINE & PRODUCTION OPERATIONS            │
│  - Survivor Safety: Global Emergency Drawer, Siren, Fake Call (440/480)│
│  - Live Hot Backup: sqlite3.backup() + Evidence Storage Manifest       │
│  - Verified Disaster Recovery: Decryption & Checksum Roundtrip         │
└────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Deep Dive: Cross-Stage Lifecycle Integration

### Phase 1: Upload Ingestion to Cryptographic Vault (Stages 7 & 1)
1. **Malware Pre-screening:** Uploaded evidence is received as an HTTP multipart stream. Before persistence, `backend/security/malware_scanner.py` inspects the stream's first 512 bytes for executable magic numbers (`MZ`, `\x7fELF`), scans for EICAR test signatures, and sanitizes SVG files for embedded script vectors.
2. **Envelope Encryption:** Once validated, `backend/security/evidence_storage.py` invokes `crypto.encrypt_evidence_payload()`. A unique 32-byte DEK is generated in RAM. The file is encrypted using AES-256-GCM with the `evidence_id` and `user_id` bound as AAD. The DEK is encrypted using the Master KEK.
3. **Atomic Persistence:** The encrypted blob is flushed to a temporary file and atomically renamed to `{evidence_id}.enc`. Metadata (wrapped DEK, wrapping nonce, data nonce, SHA-256 hash, and storage status `stored_encrypted`) are recorded in SQLite.

### Phase 2: In-Memory Decryption to Evidence Analysis (Stages 1 & 2)
1. **Zero Plaintext Disk Exposure:** When forensic analysis is requested, `retrieve_and_decrypt_evidence()` retrieves the encrypted `.enc` file, unwraps the DEK in RAM, verifies the GCM authentication tag, and checks the decrypted bytes against the recorded SHA-256 digest.
2. **C2PA Provenance:** The decrypted in-memory byte buffer is wrapped in an io.BytesIO stream and passed to `backend/ai/c2pa_service.py`. The official C2PA SDK parses Content Credentials without ever creating a temporary file on disk.
3. **RetinaFace Localization:** Concurrently, the byte buffer is converted to an RGB array. `backend/ai/face_detection.py` executes the ResNet-50 PyTorch model to identify face boundaries and 5-point facial landmarks.

### Phase 3: Face Localization to AI Model Inference (Stages 2 & 3)
1. **Queue Dispatch:** Face coordinates identified by RetinaFace are packaged alongside the decrypted image buffer into an asynchronous inference job submitted to `InferenceQueue`.
2. **Worker Isolation:** The job is consumed by `InferenceWorker` running in a separate operating system process.
3. **Model A:** Evaluates global frequency and spatial features to compute AI-generated probability.
4. **Model B:** Crops each face detected by RetinaFace with an adaptive bounding margin and feeds the standardized facial crops into MesoInception. A composite deepfake confidence score is returned to the queue.

### Phase 4: Text Threat Correlation to Forensic Graph (Stages 4 & 5)
1. **Multilingual NLP:** Associated chat transcripts or threat text undergo script identification and transliteration. The normalized text is classified by the MuRIL/IndicBERT pipeline.
2. **Graph Ingestion:** Entities extracted from the analysis (suspect usernames, phone numbers, threat classifications) are inserted into `graph_nodes` via `backend/forensics/graph_service.py`.
3. **Cross-Case Correlation:** If the same phone number or social handle appears across incidents filed by different victims, a directed edge is established in `graph_edges`, exposing serial harassers while maintaining strict multi-tenant privacy boundaries.

### Phase 5: Timeline Reconstruction to Case Workspace (Stage 5)
1. **Timestamp Extraction:** Timestamps from EXIF data, SMS logs, and upload events are parsed by `backend/forensics/timeline_service.py`.
2. **UTC Standardization:** All events are converted to ISO-8601 UTC with explicit precision tags (`exact`, `approximate`). Any subsequent edit creates a revision record in the database rather than an in-place overwrite.
3. **Investigative Workspace:** In `frontend/src/pages/cases/CaseWorkspacePage.tsx`, investigators can view the interactive graph, scrub through the chronological timeline, and export digitally signed evidence packages.

### Phase 6: Survivor Protection & Disaster Recovery (Stages 6 & 7)
1. **Emergency Interventions:** At any stage of interaction, the survivor can trigger the `EmergencyDrawer` to launch an acoustic siren or simulate an incoming call to escape immediate danger.
2. **Automated Live Backup:** System administrators can execute `backend/scripts/backup_database.py` while the system is under live traffic. The utility creates an online SQLite snapshot and bundles all `.enc` evidence files with a cryptographic manifest.
3. **Verified Restoration:** `backend/scripts/restore_database.py` restores the database and confirms that every restored encrypted evidence file successfully decrypts in memory and matches its original SHA-256 hash.

---

## 3. Integration Verification Results

| Pipeline Transition | Components Integrated | Data Passed | Result |
|---|---|---|---|
| Ingest -> Anti-Malware | `app.py` -> `malware_scanner.py` | Multipart stream | **PASSED** (Rejects malicious payloads) |
| Ingest -> Crypto Vault | `app.py` -> `evidence_storage.py` | Validated bytes | **PASSED** (AES-256-GCM envelope stored) |
| Crypto Vault -> C2PA | `evidence_storage.py` -> `c2pa_service.py` | In-memory decrypted buffer | **PASSED** (Manifest parsed without disk write) |
| Crypto Vault -> RetinaFace | `evidence_storage.py` -> `face_detection.py` | In-memory decrypted buffer | **PASSED** (Faces & landmarks extracted) |
| RetinaFace -> Model B | `face_detection.py` -> `model_b.py` | Face bounding boxes | **PASSED** (Multi-face crops classified) |
| Queue -> Worker | `inference_queue.py` -> `inference_worker.py` | IPC Job Payload | **PASSED** (Subprocess isolation verified) |
| Text -> NLP Pipeline | `app.py` -> `nlp/threat_classifier.py` | Threat text string | **PASSED** (Multilingual classification verified) |
| Metadata -> Graph | `app.py` -> `forensics/graph_service.py` | Entities & Links | **PASSED** (Relational graph nodes persisted) |
| UI -> Emergency Controls | `EmergencyDrawer.tsx` -> `audioAlert.ts` | Web Audio Context | **PASSED** (Acoustic sweep generated cleanly) |
| DB -> Backup/Restore | `backup_database.py` -> `restore_database.py` | Hot SQLite DB & `.enc` files | **PASSED** (Cryptographic roundtrip verified) |

---

*Verified by Principal Systems Architect, November 27, 2026.*
