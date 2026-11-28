# Multilingual NLP Evaluation Report

## 1. Active Pipeline (`backend/ai/nlp/`)
SafeHER does **not** use `google/muril-base-cased` directly as a zero-shot classifier, and explicitly **excludes** `Guardify`'s `estimator.joblib` (no license, strips Kannada Unicode, 0.1667 macro-F1 on Kannada/Hindi).

Active models in `backend/ai/nlp/model_registry.py`:
- **`Hate-speech-CNERG/indic-abusive-allInOne-MuRIL`** (AFL-3.0, 236M params): Primary multilingual Indic abusive-speech classifier (`kn`, `kn-Latn`, `kn-en`, `hi`, `hi-Latn`, `en`).
- **`unitary/toxic-bert`** (Apache-2.0, 110M params): English multi-label toxicity/threat/insult classifier.
- **`Hate-speech-CNERG/deoffxlmr-mono-kannada`** (Apache-2.0, 278M params): Kannada-routed offensive-language specialist.
- **12-Category Context-Aware Threat Taxonomy** (`backend/ai/nlp/threat_classifier.py`): Covers `NON_CONSENSUAL_IMAGE_THREAT`, `FINANCIAL_EXTORTION`, `BLACKMAIL`, `DIRECT_THREAT`, `CYBERSTALKING`, `SEXUAL_HARASSMENT`, `COERCION`, `IMPERSONATION_OR_SOCIAL_ENGINEERING`, `HARASSMENT`, `OTHER_ABUSE`, `INSULT`, and benign-context disambiguation across English, Hindi, Hinglish, Kannada, and Romanized Kannada.

## 2. Future Enhancement Identified
- **`AI4Bharat/IndicXlit`** (MIT License) for neural transliteration of Romanized Kannada/Hindi (`kn-Latn` / `hi-Latn`) into native scripts.
