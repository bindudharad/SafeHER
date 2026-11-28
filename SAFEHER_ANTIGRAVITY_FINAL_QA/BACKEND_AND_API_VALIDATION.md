# Backend and API Validation

- **Live FastAPI Server (`127.0.0.1:8000` & `127.0.0.1:8011`):**
  - Verified live HTTP 200 on `/api/v1/health`, `/api/v1/auth/login`, `/api/v1/security/operational/health`, `/api/v1/security/kms/health`, `/api/v1/safety/sms/health` (`worker_running: True`), `/api/v1/security/malware/health`, `/api/v1/ai/health`.
  - Verified live HTTP 201 on `POST /api/v1/incidents` (`QA Browser Test Incident`, `QA Retest Harassment Incident`), `POST /api/v1/evidence` (`qa_synthetic_evidence.png`), `POST /api/v1/analysis/threat`, `POST /api/v1/analysis/media`, and `POST /api/v1/tampering/{id}/analyze`.
  - Verified live HTTP 401 on unauthenticated access and invalid login.
- **Full Pytest Suite:** **126 passed, 2 skipped, 0 failed**.
