# AI and Forensics Verification

| Component | Checkpoint & SHA-256 | License | Measured CPU Latency | Verified Output |
|---|---|---|---|---|
| **C2PA** (`c2pa-python 0.39.0`) | N/A | Apache-2.0 / MIT | `1.21 ms` | `credentials_not_present` on plain PNG |
| **RetinaFace** (`retina-face 0.0.19`) | `retinaface.pth` | MIT | `2331.68 ms` (cold) | Face localization only (`face_count: 0`) |
| **Model A** (`Effort-AIGI-Detection`) | `effort_clip_l14_genimage.pth` (`7c32ceb4...`) | CC BY-NC 4.0 | `1724.34 ms` | `status: complete` |
| **Model B** (`DeepfakeBench-Xception`) | `xception_best.pth` (`dd61186f...`) | CC BY-NC 4.0 | `1806.93 ms` | `no_faces` when 0 faces |
| **TruFor** (`IMDLBenCo 0.1.45`) | `trufor.pth.tar` (`ac1d90e3...`) | GRIP-UNINA Non-Profit | `4692.23 ms` (cold) | `analysis_status: completed`, `localization_available: True` |
