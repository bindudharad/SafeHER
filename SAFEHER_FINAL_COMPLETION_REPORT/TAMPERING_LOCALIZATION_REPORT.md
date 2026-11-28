# Image Tampering Localization Report (Blocker 2)

## 1. Model & Checkpoint Provenance
- **Runtime Package:** `imdlbenco==0.1.45` (`IMDLBenCo.model_zoo.trufor.cmx.builder_np_conf.myEncoderDecoder`)
- **Model Architecture:** TruFor (Noiseprint++ DnCNN + CMX SegFormer-B2 RGB-Noise Fusion + Confidence/Detection Heads)
- **Checkpoint File:** `C:\Projects\SafeHER\VSB\SafeHER\models\trufor.pth.tar`
- **Source:** Official GRIP-UNINA distribution (`https://www.grip.unina.it/download/prog/TruFor/TruFor_weights.zip`)
- **File Size:** 281,496,429 bytes (~268.46 MB)
- **Verified SHA-256:** `ac1d90e329a72e0d66e8665e123a19e94bfae3209c3ef8a4f9ca3b91578c7844`
- **License:** GRIP-UNINA Copyright License — **Informational and Non-Profit Use Only** (not licensed for commercial SaaS without separate permission).

## 2. Implementation Details
- **Backend:** [tampering_localization.py](file:///C:/Projects/SafeHER/VSB/SafeHER/backend/ai/tampering_localization.py)
  - Verifies checkpoint SHA-256 before loading (`verify_checkpoint_integrity()`).
  - Loads all 952 state_dict tensors with `strict=True` into a thread-safe singleton `_MODEL_CACHE`.
  - Automatically detects `cuda` vs `cpu` at runtime.
  - Enforces image format validation (`JPEG`, `PNG`, `WEBP`, `TIFF`, `BMP`), max pixel limits (`4096x4096`), and max inference side (`1024px`, divisible by 32).
  - Feeds `[0.0, 1.0]` RGB tensors (matching `builder_np_conf.py`'s internal Noiseprint++ -> `preprc_imagenet_torch` pipeline).
  - Rescales probability map back to exact original image dimensions (`orig_w x orig_h`), generates RGBA heatmap + grayscale mask PNGs, and extracts connected-component `suspicious_regions` with bounding boxes, area %, and peak probabilities.
- **Frontend:** [TamperingAnalysisPage.tsx](file:///C:/Projects/SafeHER/VSB/SafeHER/frontend/src/pages/forensics/TamperingAnalysisPage.tsx)
  - Overlay view with opacity slider + toggle, **Side-by-Side** comparison view, `suspicious_regions` list, checkpoint SHA-256 provenance, spatial confidence, and inconclusive score warnings.

## 3. Verification & Limitations
- **Test File:** [test_tampering_localization_real.py](file:///C:/Projects/SafeHER/VSB/SafeHER/backend/test_tampering_localization_real.py)
- **Verified Results (CPU):** 3/3 tests passed (checkpoint SHA-256 verification, real TruFor inference on spliced 333x251 image with exact dimensional alignment, authentic image, and safe handling of empty/corrupt/GIF inputs).
- **GPU Verification:** Not run (no CUDA GPU on this Windows host; CPU path verified).
- **Forensic Evaluation Limitations:** No external labelled forensic benchmark dataset (e.g., CASIAv2, Columbia, Coverage) was bundled or evaluated in this repository; therefore no claim of benchmark F1/AUC accuracy is made. Heavy JPEG recompression, resizing, and screenshots can degrade localization accuracy.
