# Performance and Reliability Report

## Measured Benchmarks (2026-11-27, Windows, Python 3.10.11, CPU-only)
- **1 MB AES-256-GCM Encrypt + RSA-PSS Sign + Self-Verify:** `75.51 ms`
- **1 MB AES-256-GCM Decrypt + SHA-256 Verify:** `2.61 ms`
- **C2PA Inspection (320x240 PNG):** `1.21 ms`
- **Multilingual NLP Average Latency (120 samples):** `197.46 ms` / message
- **Model A (`Effort-AIGI-Detection`):** `1724.34 ms`
- **Model B (`RetinaFace + Xception`):** `1806.93 ms`
- **RetinaFace Cold Load + Inference:** `2331.68 ms`
- **TruFor Cold Load + Inference (320x240 PNG):** `4692.23 ms` (subsequent inferences reuse cached `_MODEL_CACHE`)
- **20-Step E2E User Journey (`test_e2e_complete_workflow.py`):** `34.79 s`
- **Frontend Production Bundle (`vite build`):** Built in `2.87 s` (2825 modules).

## Reliability Safeguards
- Singleton model caching (`_MODEL_CACHE`) prevents duplicate multi-hundred-MB weight loads.
- SQLite-backed `sms_notifications` queue persists across restarts with bounded retries (`max_attempts=3`), exponential backoff, and `dead_letter` state.
- Container healthchecks, `restart: unless-stopped`, memory/CPU limits, and persistent volumes configured in `docker-compose.prod.yml`.
