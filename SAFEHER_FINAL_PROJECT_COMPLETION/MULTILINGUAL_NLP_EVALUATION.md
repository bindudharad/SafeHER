# Multilingual NLP Evaluation Report

- **Evaluation Script:** `SAFEHER_MULTILINGUAL_DATASET/evaluate_safeher_stage4.py`
- **Dataset:** `safeher_eval_v1.jsonl` (120 synthetic samples, CC0-1.0, `is_synthetic: true`, `contains_real_survivor_data: false`, 20 per language: `kn`, `kn-Latn`, `kn-en`, `hi`, `hi-Latn`, `en`).
- **Measured Results (2026-11-27, CPU):**
  - **Binary Accuracy / Precision / Recall / Macro-F1:** `1.0` (`TN=24, FP=0, FN=0, TP=96, FPR=0.0, FNR=0.0`)
  - **Primary Category Recall:** `0.9417` (7 primary-category misses, mostly `COERCION` overlapping with `SEXUAL_HARASSMENT`/`NON_CONSENSUAL_IMAGE_THREAT`, all 7 still detected as abusive)
  - **Any-Label Overlap:** `0.9917`
  - **Language ID Accuracy:** `0.9583` (`kn`: 1.0, `kn-Latn`: 1.0, `kn-en`: 0.80, `hi`: 1.0, `hi-Latn`: 1.0, `en`: 0.95)
  - **Average Latency:** `197.46 ms` per message
- **Limitations:** Synthetic benchmark only; `kn-en` code-mixed language ID is 0.80; real-world survivor/social-media corpora with sarcasm and evolving slang require consent-based human annotation before claiming production forensic reliability.
