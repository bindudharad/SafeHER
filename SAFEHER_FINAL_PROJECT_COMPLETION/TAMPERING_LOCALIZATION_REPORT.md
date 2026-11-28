# Tampering Localization Report

- **Model & Checkpoint:** Official GRIP-UNINA `trufor.pth.tar` (`TruFor` Noiseprint++ + CMX SegFormer-B2 via `imdlbenco==0.1.45`), 281,496,429 bytes, SHA-256 `ac1d90e329a72e0d66e8665e123a19e94bfae3209c3ef8a4f9ca3b91578c7844`.
- **Implementation:** [tampering_localization.py](file:///C:/Projects/SafeHER/VSB/SafeHER/backend/ai/tampering_localization.py) & [TamperingAnalysisPage.tsx](file:///C:/Projects/SafeHER/VSB/SafeHER/frontend/src/pages/forensics/TamperingAnalysisPage.tsx).
- **Verified Capabilities:**
  - SHA-256 integrity verification, `strict=True` loading (all 952 tensors), singleton caching, CPU/CUDA detection, `[0,1]` RGB preprocessing, original-dimension heatmap/mask alignment (`orig_w x orig_h`), connected-component `suspicious_regions`, Side-by-Side + Overlay UI, and encrypted artifact storage.
- **Measured Inference:** 3/3 tests in `test_tampering_localization_real.py` passed + end-to-end encrypted API persistence in `test_stage5_forensics.py` passed (`4692.23 ms` cold CPU load + inference).
- **Limitations:** No external ground-truth IMDL benchmark (CASIAv2/Columbia) was evaluated; GRIP-UNINA weights are restricted to non-profit/informational use.
