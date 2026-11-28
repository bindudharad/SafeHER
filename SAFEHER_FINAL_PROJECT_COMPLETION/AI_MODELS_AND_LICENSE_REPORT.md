# AI Models and License Report

| Model | Architecture | Checkpoint & Size | SHA-256 | License & Permitted Use | Measured CPU Latency |
|---|---|---|---|---|---|
| **Model A** (`image_authenticity.py`) | Effort CLIP ViT-L/14 | `effort_clip_l14_genimage.pth` (1,213,769,519 B) | `7c32ceb4e66d303050e8fc5dc7543fa347693fb4ee6b5df4d6eaf9f6a92fb813` | **CC BY-NC 4.0** (Non-Commercial only) | `1724.34 ms` |
| **Model B** (`deepfake_detection.py`) | RetinaFace + Xception | `xception_best.pth` (87,763,531 B) | `dd61186f9ac8e99aae85982cae338b555dfaeef042f6b699e5a55cae3998ba47` | **CC BY-NC 4.0** (Non-Commercial only) | `1806.93 ms` |
| **TruFor** (`tampering_localization.py`) | Noiseprint++ + CMX SegFormer-B2 | `trufor.pth.tar` (281,496,429 B) | `ac1d90e329a72e0d66e8665e123a19e94bfae3209c3ef8a4f9ca3b91578c7844` | **GRIP-UNINA Non-Profit / Informational** | `4692.23 ms` (cold) |
| **RetinaFace** (`face_detection.py`) | ResNet50 | `retinaface.pth` | Verified via `retina-face` | MIT (`retina-face`) | `2331.68 ms` (cold) |

- **Commercial Governance:** SafeHER enforces `SAFEHER_ENABLE_NONCOMMERCIAL_RESEARCH_MODELS`. Commercial SaaS deployment requires **Option A** (obtaining commercial licenses) or **Option B** (swapping to Apache-2.0/MIT weights).
