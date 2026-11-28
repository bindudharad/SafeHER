# AI Model Verification Report

## 1. Resolution of Previous Model Conflicts

| Model | Previous Contradiction | Verified Ground Truth on Disk & Code | SHA-256 Verified | License |
|---|---|---|---|---|
| **Model A (AIGI)** | `MODEL_PROVENANCE.md` said `not_configured`; `MASTER_REMEDIATION_REPORT.md` cited `Effort_checkpoint.pth` | `backend/ai/models/model_a.py` loads CLIP ViT-L/14 + Orthogonal SVD from `models/effort_clip_l14_genimage.pth` with `weights_only=True` | `7c32ceb4e66d303050e8fc5dc7543fa347693fb4ee6b5df4d6eaf9f6a92fb813` | CC BY-NC 4.0 (Non-Commercial) |
| **Model B (Deepfake)** | Reports disagreed between MesoInception and Xception | `backend/ai/models/model_b.py` loads `DeepfakeXception` from `models/xception_best.pth` on RetinaFace 256×256 aligned face crops with `weights_only=True` | `dd61186f9ac8e99aae85982cae338b555dfaeef042f6b699e5a55cae3998ba47` | CC BY-NC 4.0 (Non-Commercial) |
| **Face Localization** | Occasionally conflated with deepfake detection | `backend/ai/face_detection.py` runs `retinaface_resnet50` (`~/.deepface/weights/retinaface.pth`) strictly for bounding boxes, 5-point landmarks, and alignment | `89a3b1eb5366829ea72e8cd4a935b7131920c65787cef68f19466c2a853ddbf7` | MIT |
| **NSFW Screening** | Separate from AIGI | `backend/ai/image_authenticity.py` runs `AdamCodd/vit-base-nsfw-detector` | HuggingFace Hub | Apache-2.0 |
| **Tampering Localization** | One report claimed heuristic heatmap fallback | `backend/ai/tampering_localization.py` strictly refuses fake heatmaps and returns `analysis_status='unavailable'` when `trufor.pth.tar` / `IMDLBenCo` is absent | N/A (not present) | Research / Academic |

## 2. Commercial Deployment Path
Both Model A and Model B checkpoints carry **CC BY-NC 4.0** non-commercial restrictions. Commercial SaaS deployments must disable non-commercial models (`SAFEHER_ENABLE_NONCOMMERCIAL_RESEARCH_MODELS=false`) and substitute Apache-2.0/MIT models (e.g. `abacusai/Smaug-AI-Image-Detector` or `shivani1511/deepfake-image-detector-new-latest-v2`).
