# Test Execution Results

- **Date:** 2026-11-27
- **Environment:** Windows, Python 3.10.11 (`pytest 8.4.2`, `-p no:asyncio`), Node.js `v24.22.3`, npm `11.19.1`.

## 1. Backend Full Test Suite
- **Command:** `python -m pytest -p no:asyncio -q` (in `C:\Projects\SafeHER\VSB\SafeHER\backend`)
- **Result:** **126 passed, 2 skipped, 0 failed** (209.96s)
- **20-Step E2E Test:** `python -m pytest -p no:asyncio test_e2e_complete_workflow.py -v` -> **1 passed** (34.79s)

## 2. Frontend Test Suite & Build
- **Typecheck (`npx tsc --noEmit`):** **0 errors (passed)**
- **Unit/Integration Tests (`npm test -- --run`):** **17/17 files, 56/56 tests passed** (7.09s)
- **Production Build (`npm run build`):** **Passed** (`vite build` 2.87s)

## 3. Multilingual NLP Evaluation
- **Command:** `python SAFEHER_MULTILINGUAL_DATASET\evaluate_safeher_stage4.py`
- **Result:** 120/120 evaluated; Binary Accuracy `1.0`, Macro-F1 `1.0`, Primary Category Recall `0.9417`, Any-Label Overlap `0.9917`, Language ID Accuracy `0.9583`, Avg Latency `197.46 ms`.

## 4. Security Static Scans
- `python -m flake8 --select=E9,F63,F7,F82 .` -> **0 errors**
- `python -m bandit -r . -lll -q` -> **0 High findings**
- `npm audit --omit=dev --json` -> **0 critical, 2 high**
