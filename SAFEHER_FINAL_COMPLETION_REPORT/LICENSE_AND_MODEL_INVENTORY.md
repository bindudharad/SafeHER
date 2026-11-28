# License and Model Inventory

## Newly Acquired Models, Checkpoints & Dependencies

| Component | Source | Exact Version / Hash | License | Commercial Use | Redistribution / Attribution |
|---|---|---|---|---|---|
| **TruFor Checkpoint (`trufor.pth.tar`)** | `https://www.grip.unina.it/download/prog/TruFor/TruFor_weights.zip` (GRIP-UNINA) | 281,496,429 bytes; SHA-256: `ac1d90e329a72e0d66e8665e123a19e94bfae3209c3ef8a4f9ca3b91578c7844` | GRIP-UNINA Copyright License (Informational & Non-Profit Only) | **No** (Non-commercial only) | Retain GRIP-UNINA copyright notice and non-profit restriction. |
| **IMDLBenCo** | PyPI (`imdlbenco`) / `scu-zjz/IMDLBenCo` | `0.1.45` | CC-BY-4.0 (codebase); individual model weights carry their own licenses | Code: Yes with attribution; Weights: per model | Cite IMDLBenCo (NeurIPS'24) & retain CC-BY-4.0 notice. |
| **boto3 / botocore** | PyPI | `1.35.90` / `1.35.99` | Apache-2.0 | Yes | Standard Apache-2.0 notice. |
| **twilio** | PyPI | `9.13.0` | MIT | Yes | Standard MIT notice. |
| **moto[kms]** (test-only) | PyPI | `5.2.6` | Apache-2.0 | Yes (test dev dependency) | Standard Apache-2.0 notice. |
| **Caddy** (container image) | Docker Hub (`caddy:2.9-alpine`) | `2.9-alpine` | Apache-2.0 | Yes | Standard Apache-2.0 notice. |
| **ClamAV** (container image) | Docker Hub (`clamav/clamav:1.4`) | `1.4` | GPL-2.0 (with engine exception) | Yes (service container) | Open-source antivirus daemon; freshclam signature DB subject to Cisco/Talos terms. |

*Note: Existing Stage 3 checkpoints (`effort_clip_l14_genimage.pth` and `xception_best.pth`) remain CC BY-NC 4.0 and are preserved unchanged.*
