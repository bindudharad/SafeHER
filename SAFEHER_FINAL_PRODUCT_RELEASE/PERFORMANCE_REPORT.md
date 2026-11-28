# Performance Report

- **Frontend Bundle Optimization (`React.lazy()` + `Suspense` in `router.tsx`):**
  - **Before:** `index-*.js` = `1,102.58 kB` raw (`282.70 kB` gzip)
  - **After:** `index-*.js` = `335.78 kB` raw (`89.84 kB` gzip) — **69.5% raw / 68.2% gzip reduction**.
- **Backend & AI Measured Latencies (CPU, Windows, Python 3.10.11):**
  - 1 MB AES-256-GCM Encrypt+Sign+Verify: `75.51 ms` | Decrypt+Verify: `2.61 ms`
  - C2PA Inspection: `1.21 ms`
  - Multilingual NLP Avg: `183.74 ms` / message
  - Model A: `1724.34 ms` | Model B: `1806.93 ms`
  - RetinaFace (cold): `2331.68 ms` | TruFor (cold): `4692.23 ms` (cached via `_MODEL_CACHE` thereafter)
  - 20-Step E2E Journey: `34.79 s`
