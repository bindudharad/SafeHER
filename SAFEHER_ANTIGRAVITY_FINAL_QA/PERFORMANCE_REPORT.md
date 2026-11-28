# Performance Report

- **Frontend Bundle (`React.lazy()` + `Suspense` in `router.tsx`):** Reduced main entry chunk by **69.5% raw / 68.2% gzip** (`1,102.58 kB` -> `338.47 kB` raw; `282.70 kB` -> `90.65 kB` gzip). `tsc -b && vite build` completed in `3.02s`.
- **Backend & AI Latencies (CPU):** 1 MB AES-256-GCM Encrypt+Sign+Verify `75.51 ms`, Decrypt+Verify `2.61 ms`, C2PA `1.21 ms`, NLP avg `183.74 ms`, Model A `1724.34 ms`, Model B `1806.93 ms`, RetinaFace `2331.68 ms` (cold), TruFor `4692.23 ms` (cold), 20-step E2E `34.79 s`.
