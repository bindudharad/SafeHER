# 12 — Performance and Environment Report

## Measured Environment
- **OS**: Microsoft Windows 11 Home Single Language (`10.0.26300`)
- **CPU**: AMD Ryzen 7 7435HS (16 logical cores)
- **RAM**: `15.82 GB`
- **Python**: `3.10.11` (`torch 2.5.1+cpu`, `cuda: False`, `transformers 4.48.0`, `c2pa-python 0.39.0`, `retina-face 0.0.19`)
- **Node.js / npm**: `v24.22.3` / `11.19.1`
- **Database**: SQLite WAL mode (`backend/safeher.db`)

## Measured Timings & Bundle Sizes
- **Frontend Bundle (Code-Split via `vite.config.ts`)**:
  - Main app chunk: `1,038.86 kB` (`263.09 kB` gzip — **52% reduction** from `545.19 kB` gzip)
  - `vendor-pdf`: `600.17 kB` (`176.69 kB` gzip)
  - `vendor-three`: `574.22 kB` (`143.83 kB` gzip)
  - `vendor-react`: `311.11 kB` (`98.18 kB` gzip)
  - `vendor-ui`: `137.59 kB` (`52.60 kB` gzip)
- **Frontend Build**: `3.62s` | **Frontend Vitest**: `7.74s` (58 tests)
- **Backend 20-Step E2E Journey (CPU PyTorch/CLIP/Xception/MuRIL)**: `57.04s`
- **Backend Post-Edit 33-Test Regression + E2E**: `77.43s`
