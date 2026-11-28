# Final Repository Structure (`C:\Projects\SafeHER\VSB\SafeHER`)

```text
SafeHER/
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── scorecard.yml
├── backend/
│   ├── ai/                  # C2PA, RetinaFace, Effort-AIGI, Xception, Multilingual NLP, Workers
│   ├── forensics/           # Case service, timeline service, graph service, metadata service
│   ├── scripts/             # Backup/recovery, CycloneDX SBOM generator
│   ├── security/            # AES-256-GCM crypto engine, key manager, malware & header hardening
│   ├── app.py               # FastAPI production server
│   ├── auth.py              # PBKDF2-HMAC-SHA256 + HS256 JWT
│   ├── db.py                # SQLite WAL schema
│   ├── schemas.py           # Pydantic v2 schemas
│   ├── Dockerfile           # Multi-stage hardened container
│   ├── requirements.txt     # Cleaned UTF-8 Python dependencies
│   └── test_*.py            # Backend unit, stage, security & integration tests
├── docs/                    # Engineering, architecture, API, and frontend documentation
├── frontend/
│   ├── public/              # Static assets (no external zsure_preview.html)
│   ├── src/                 # React 19 + TypeScript + WebGPU + Three.js application
│   ├── package.json
│   ├── package-lock.json
│   └── vite.config.ts
├── models/
│   └── README.md            # Model setup & SHA-256 verification guide (.pth weights gitignored)
├── nginx/                   # Reverse proxy configuration
├── SAFEHER_MULTILINGUAL_DATASET/  # Clean-room synthetic CC0-1.0 Stage 4 evaluation benchmark
├── .env.example
├── .gitignore
├── DEPLOYMENT.md
├── docker-compose.prod.yml
├── MODEL_PROVENANCE.md
├── README.md
└── THIRD_PARTY_NOTICES.md
```
