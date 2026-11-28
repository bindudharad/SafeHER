# Backend Test Report

- **Command:** `python -m pytest -p no:asyncio -q` (in `C:\Projects\SafeHER\VSB\SafeHER\backend`)
- **Date:** 2026-11-27
- **Environment:** Windows, Python 3.10.11, `pytest 8.4.2` (`-p no:asyncio` due to `pytest_asyncio 0.23.3` incompatibility with `pytest 8.4.2`).
- **Final Post-Edit Result:** **126 passed, 2 skipped, 0 failed in 211.10s (0:03:31)**.
- **Test Suites Included:**
  - `test_cloud_kms.py` (6/6) + `test_stage1_encryption.py` (18/18)
  - `test_tampering_localization_real.py` (3/3) + `test_stage5_forensics.py` (5/5)
  - `test_sms_delivery.py` (5/5) + `test_stage6_survivor_safety.py` (3/3)
  - `test_clamav_and_tls.py` (4/4) + `test_stage7_production_hardening.py` (9/9)
  - `test_stage2_evidence_analysis.py`, `test_stage3_ai_models.py`, `test_stage4_multilingual_nlp.py` (8/8), `test_c2pa_and_forensics.py`, `test_ai_pretrained_models.py`, `test_crypto_vault.py`, `test_backend_integration.py`, `test_forensic_metadata_and_c2pa_fixtures.py`, `test_security_hardening.py`, `test_e2e_complete_workflow.py` (1/1).
- **2 Skipped:** Optional CUDA GPU test and optional external signed C2PA fixture test.
