# 05 — End-to-End User Workflow (Verified Synthetic Walkthrough)

Verified directly by `backend/test_e2e_complete_workflow.py::test_complete_20_step_user_journey` (**PASSED in 57.04s**):

1. **Register & Login** (`POST /api/v1/auth/register`, `POST /api/v1/auth/login`) -> `users` table, PBKDF2-HMAC-SHA256 hash, HS256 JWT returned.
2. **Create Incident & Case** (`POST /api/v1/incidents`, `POST /api/v1/cases`) -> `incidents` & `cases` tables.
3. **Upload & Encrypt Evidence** (`POST /api/v1/incidents/{id}/evidence`) -> `malware_scanner.py` -> AES-256-GCM `.enc` file + `evidence` & `custody_records` tables.
4. **Verify Integrity & Forensic Metadata** (`GET /api/v1/evidence/{id}/receipt`, `GET /api/v1/evidence/{id}/metadata`) -> in-memory decryption, SHA-256 match, magic-byte MIME, EXIF, and `pHash`.
5. **Run Media & NLP Analysis** (`POST /api/v1/analysis/media`, `POST /api/v1/analysis/threat`) -> C2PA, RetinaFace, Effort-AIGI/Xception, MuRIL/Toxic-BERT -> `media_analyses` & `threat_analyses` tables.
6. **Graph, Timeline, Notes & Custody** (`POST /api/v1/graph/incidents/{id}/sync`, `POST /api/v1/incidents/{id}/timeline/reconstruct`, `POST /api/v1/cases/{id}/notes`, `GET /api/v1/evidence/{id}/custody/verify`, `GET /api/v1/cases/{id}/investigation-summary`).
7. **Access Control & Token Revocation** -> Cross-user requests return `403`/`404`; `POST /api/v1/auth/logout` blacklists JWT in `revoked_tokens`, causing subsequent `GET /api/v1/auth/me` to return `401`.
