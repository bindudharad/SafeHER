# Evidence Graph and Cases Report

- **Backend Services:** `backend/forensics/graph_service.py`, `case_service.py`, `timeline_service.py`, `metadata_service.py`, `router.py`.
- **Frontend Modules:** `EvidenceGraphPage.tsx`, `CaseWorkspacePage.tsx`, `CaseTrackingPage.tsx`, `NormalizedTimelinePage.tsx`.
- **Verified Capabilities:**
  - Evidence-to-case linkage, duplicate perceptual-hash/SHA-256 detection, normalized timeline revisions, RBAC collaborator isolation, and cryptographic chain-of-custody verification.
  - **Defect Fixed:** Fixed `tampering_analyses` / `tampering_artifacts` foreign-key insertion order in `forensics/router.py` so real TruFor heatmap/mask artifacts persist and decrypt cleanly.
- **Verification:** `test_stage5_forensics.py` (5/5 passed) and `frontend/src/tests/stage5_forensics.test.tsx` passed.
