# Multilingual NLP Evaluation

- **Benchmark:** `SAFEHER_MULTILINGUAL_DATASET/safeher_eval_v1.jsonl` (120 synthetic samples, CC0-1.0, 20 each in `kn`, `kn-Latn`, `kn-en`, `hi`, `hi-Latn`, `en`).
- **Measured Results (after Cycle 5 `kn-en` / `kn-Latn` threshold refinement):**
  - **Binary Accuracy / Precision / Recall / Macro-F1:** `1.0` (`TN=24, FP=0, FN=0, TP=96, FPR=0.0, FNR=0.0`)
  - **Primary Category Recall:** `0.9417` (7 primary-category misses, all 7 detected as abusive)
  - **Any-Label Overlap:** `0.9917`
  - **Language ID Accuracy:** **`0.9750`** (`kn`: `1.0`, `kn-Latn`: `0.90`, `kn-en`: `1.0`, `hi`: `1.0`, `hi-Latn`: `1.0`, `en`: `0.95`)
  - **Average Latency:** `183.74 ms` / message
- **Limitations:** Synthetic benchmark only (`is_synthetic: true`); real-world survivor/social-media corpora require consent-based human annotation before claiming production forensic reliability.
