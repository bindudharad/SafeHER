# 06 — System Architecture & Data-Flow Diagrams

## A. System Architecture
```mermaid
flowchart LR
  UI["React 19 + TS + Vite 8 Frontend"] -->|HTTPS / REST + JWT| API["FastAPI Backend (app.py + forensics/router.py)"]
  API --> Auth["Auth & JWT Revocation (auth.py)"]
  API --> DB["SQLite WAL DB (db.py, 29 tables)"]
  API --> Sec["Security & AES-256-GCM Storage (security/)"]
  API --> AI["AI Coordinator & Workers (ai/)"]
  API --> NLP["Multilingual NLP Pipeline (ai/nlp/)"]
  API --> For["Forensics: Graph, Timeline, Cases, Metadata (forensics/)"]
  Sec --> EncFiles["Encrypted .enc Vault (storage/evidence/)"]
  Sec -.->|Optional TCP 3310| ClamAV["ClamAV Daemon"]
```

## B. Evidence Upload & Encryption Sequence
```mermaid
sequenceDiagram
  participant U as Survivor / Browser
  participant F as FastAPI (/incidents/{id}/evidence)
  participant M as Malware Scanner
  participant C as AES-256-GCM + KEK
  participant D as SQLite DB & .enc Disk
  U->>F: POST multipart file + JWT
  F->>M: scan_file_content(bytes)
  M-->>F: clean / infected (quarantine)
  F->>C: Generate 256-bit DEK, encrypt with AAD, wrap DEK with KEK
  C-->>F: ciphertext + nonces + wrapped_dek
  F->>D: Write .enc file + INSERT evidence & custody_records
  F-->>U: 201 Created (sha256_hash, storage_status='stored_encrypted')
```

## C. AI Analysis & Forensics Sequence
```mermaid
sequenceDiagram
  participant U as Browser
  participant F as FastAPI (/analysis/media)
  participant S as Encrypted Storage
  participant A as C2PA + RetinaFace + Model A/B
  U->>F: POST evidence_id + JWT
  F->>S: retrieve_and_decrypt_evidence(in-memory)
  F->>A: Run C2PA -> RetinaFace -> Effort-AIGI & Xception
  A-->>F: Structured results + limitations
  F-->>U: 201 Created (persisted in media_analyses)
```
