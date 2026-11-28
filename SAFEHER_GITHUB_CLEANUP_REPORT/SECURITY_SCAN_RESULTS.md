# Security Scan Results

- **Flake8 (`flake8 backend --count --select=E9,F63,F7,F82`):** **0 errors**.
- **Bandit (`bandit -r backend/ -ll -x backend/test_*`):** Scanned 11,842 lines of Python code.
  - **High Severity:** 0
  - **Medium Severity:** 7 (parameterized SQL `IN ({placeholders})` false positives in `graph_service.py` / `case_service.py`)
  - **Low Severity:** 10
- **Secret Scan (`git grep`):** 0 matches.
- **CycloneDX SBOM (`backend/scripts/generate_sbom.py`):** Generated `C:\Projects\SafeHER\SAFEHER_GITHUB_CLEANUP_REPORT\sbom.json` with **82 components** (55 Python, 27 npm).
