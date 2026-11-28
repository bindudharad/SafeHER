# AI and Forensics Validation

- **Live Browser + Backend Verification:**
  - `/detect`: Staged `manipulated_portrait_profile.jpg`, computed client-side SHA-256 (`5eb326e1...`).
  - `/analysis/threat`: Analyzed `"Ninna photos leak madtini if you do not pay"` -> `Kannada-English (Romanized)`, `HARASSMENT (96%)`, `HIGH URGENCY`.
  - `/analysis/media`: Analyzed `qa_synthetic_evidence.png` -> `HTTP 201`, `SIGNAL: LOW ANOMALY`, C2PA verified.
  - `/analysis/tampering`: Ran real TruFor (`trufor.pth.tar`, SHA-256 `ac1d90e3...`) -> score `0.4148`, spatial confidence `0.8471`, Overlay & Side-by-Side images loaded with HTTP 200.
  - `/forensics/graph`: `Sync & Suggest Links` -> 8 nodes, 9 edges.
- **Automated NLP Benchmark:** 120 samples -> Binary F1 `1.0`, Language ID `0.9750`, Avg Latency `183.74 ms`.
