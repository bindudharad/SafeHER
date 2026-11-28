# 08 — AI Model and NLP Inventory

| Component | Identifier / Checkpoint | Architecture | SHA-256 / Source | License | Runtime Status |
|---|---|---|---|---|---|
| **Face Localization** | `retinaface_resnet50` (`retinaface.pth`) | RetinaFace ResNet-50 FPN | `89a3b1eb...ddbf7` | MIT | **Completed and verified** |
| **Content Credentials** | `c2pa-python` v0.39.0 / `c2pa-rs` | JUMBF + X.509 + `is_valid()` | PyPI `0.39.0` | MIT OR Apache-2.0 | **Completed and verified** |
| **Model A (AIGI)** | `effort_clip_l14_genimage.pth` | CLIP ViT-L/14 + Orthogonal SVD | `7c32ceb4...fb813` | CC BY-NC 4.0 | **Working** (Non-commercial only) |
| **Model B (Deepfake)** | `xception_best.pth` | DeepfakeBench Xception (256×256 crops) | `dd61186f...8ba47` | CC BY-NC 4.0 | **Working** (Non-commercial only) |
| **NSFW Screening** | `AdamCodd/vit-base-nsfw-detector` | ViT-base | HuggingFace Hub | Apache-2.0 | **Working** |
| **Multilingual NLP** | `Hate-speech-CNERG/indic-abusive-allInOne-MuRIL` | MuRIL (236M) | HuggingFace Hub | AFL-3.0 | **Completed and verified** |
| **English NLP** | `unitary/toxic-bert` | BERT-base (110M) | HuggingFace Hub | Apache-2.0 | **Completed and verified** |
| **Kannada NLP** | `Hate-speech-CNERG/deoffxlmr-mono-kannada` | XLM-R-base (278M) | HuggingFace Hub | Apache-2.0 | **Completed and verified** |
| **Tampering (IMDL)** | TruFor / CAT-Net / ManTraNet | Noiseprint++ + CMX | `trufor.pth.tar` absent | Research | **Blocked** (`unavailable`, no fake heatmaps) |
