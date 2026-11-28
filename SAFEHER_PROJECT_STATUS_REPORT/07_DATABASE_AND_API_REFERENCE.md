# 07 — Database Schema & API Reference

## A. SQLite WAL Database Schema (`backend/db.py`, 29 Tables)
- **Core Auth & Incidents**: `users`, `revoked_tokens`, `incidents`
- **Encrypted Evidence & Malware**: `evidence`, `custody_records`, `malware_scan_logs`
- **AI & NLP Analysis**: `media_analyses`, `analysis_jobs`, `threat_analyses`, `threat_analysis_feedback`
- **Forensic Graph & Timeline**: `evidence_graph_nodes`, `evidence_graph_edges`, `relationship_reviews`, `timeline_events`, `timeline_event_sources`, `timeline_event_relations`, `timeline_event_revisions`
- **Tampering Localization**: `tampering_analyses`, `tampering_artifacts`
- **Case Management & Reporting**: `cases`, `case_evidence_links`, `case_assignments`, `case_notes`, `case_activity`, `complaint_drafts`, `reporting_records`
- **Survivor Safety**: `trusted_contacts`, `journey_checkins`, `user_safety_settings`

All user-owned records enforce `user_id` / `owner_id` scoping in SQL queries and API handlers.

## B. Verified API Endpoints (52 Core `app.py` Routes + Stage 5 Forensics Router)

| Method | Endpoint | Purpose | Auth | Status |
|---|---|---|---|---|
| GET | `/api/v1/health` | Health & DB status | Public | Verified |
| POST | `/api/v1/auth/register`, `/login`, `/logout` | Auth & token revocation | Public / JWT | Verified |
| GET | `/api/v1/auth/me` | Current user profile | JWT | Verified |
| GET/POST | `/api/v1/incidents`, `/api/v1/incidents/{id}` | Incident CRUD | JWT | Verified |
| POST/GET/DELETE | `/api/v1/incidents/{id}/evidence`, `/api/v1/evidence/{id}/download` | Encrypted evidence lifecycle | JWT | Verified |
| GET | `/api/v1/evidence/{id}/custody`, `/receipt`, `/metadata` | Custody, SHA-256 receipt, forensic metadata | JWT | Verified |
| POST/GET | `/api/v1/analysis/media`, `/api/v1/analysis/threat`, `/api/v1/ai/health` | Media & NLP analysis + model health | JWT | Verified |
| GET/POST/PATCH | `/api/v1/cases`, `/api/v1/cases/{id}/workspace`, `/notes`, `/investigation-summary` | Case management & summary | JWT | Verified |
| GET/POST | `/api/v1/graph/incidents/{id}`, `/timeline/normalized`, `/tampering/{id}/analyze` | Graph, timeline, IMDL | JWT | Verified (IMDL `unavailable`) |
| GET/POST/PUT/DELETE | `/api/v1/safety/settings`, `/contacts`, `/journey/*` | Survivor safety tools | JWT | Verified |
| GET | `/api/v1/security/malware/health`, `/evidence/{id}/malware-scan` | Malware scanner status | JWT | Verified |
