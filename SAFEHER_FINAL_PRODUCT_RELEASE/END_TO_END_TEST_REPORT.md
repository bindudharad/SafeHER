# End-to-End Test Report

- **Command:** `python -m pytest -p no:asyncio test_e2e_complete_workflow.py -v`
- **Result:** `test_complete_20_step_user_journey` **PASSED in 34.79s**.
- **Covered Flow:** Registration -> Login -> Incident creation -> Evidence upload -> Malware scan -> AES-256-GCM encryption & receipt -> Integrity verification -> C2PA/Face/AI analysis -> Threat NLP analysis -> Case & Custody -> Logout & post-logout 401 rejection.
- **Additional E2E API Flows Verified:**
  - `test_stage5_forensics.py`: Encrypted TruFor heatmap persistence and authenticated PNG artifact retrieval (`/api/v1/tampering/{evidence_id}/analyze` -> `GET /api/v1/tampering/artifacts/{id}`).
  - Live `uvicorn` HTTP startup verification (`task-465`): `/api/v1/health`, `/api/v1/auth/login`, `/api/v1/security/operational/health`, `/api/v1/safety/sms/health`, `/api/v1/ai/health`.
