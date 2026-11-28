# Dependency and License Inventory

## Newly Added Runtime & Test Dependencies
| Component | Version / Hash | Source | License | Commercial Use |
|---|---|---|---|---|
| `trufor.pth.tar` | 281,496,429 B; SHA-256 `ac1d90e329a72e0d66e8665e123a19e94bfae3209c3ef8a4f9ca3b91578c7844` | `https://www.grip.unina.it/download/prog/TruFor/TruFor_weights.zip` | GRIP-UNINA Non-Profit / Informational | **No** |
| `imdlbenco` | `0.1.45` | PyPI (`scu-zjz/IMDLBenCo`) | CC-BY-4.0 (code) | Yes (code) |
| `boto3` / `botocore` | `1.35.90` / `1.35.99` | PyPI | Apache-2.0 | Yes |
| `twilio` | `9.13.0` | PyPI | MIT | Yes |
| `moto[kms]` (test-only) | `5.2.6` | PyPI | Apache-2.0 | Yes (dev/test) |
| `caddy:2.9-alpine` | `2.9-alpine` | Docker Hub | Apache-2.0 | Yes |
| `clamav/clamav:1.4` | `1.4` | Docker Hub | GPL-2.0 | Yes (service) |

## Existing Restricted Checkpoints (Preserved)
- `effort_clip_l14_genimage.pth` (`7c32ceb4...`): **CC BY-NC 4.0** (Non-Commercial only).
- `xception_best.pth` (`dd61186f...`): **CC BY-NC 4.0** (Non-Commercial only).
- **Frontend Audit (`npm audit --omit=dev`):** 0 critical, 2 high transitive advisories.
