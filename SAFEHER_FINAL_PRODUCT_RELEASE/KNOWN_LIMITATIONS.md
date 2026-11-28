# Known Limitations

1. **Non-Commercial AI Weights:** `trufor.pth.tar`, `effort_clip_l14_genimage.pth`, and `xception_best.pth` are restricted to non-commercial/non-profit use.
2. **NLP Evaluation Corpus:** `safeher_eval_v1.jsonl` is a 120-sample synthetic benchmark; real-world survivor/social-media corpora with sarcasm/evolving slang are not yet evaluated.
3. **SQLite Concurrency:** Suitable for single-node NGO/pilot deployments; multi-worker high-concurrency SaaS requires PostgreSQL migration.
4. **Windows Dev Host:** Docker is not installed on this Windows host; `clamav/clamav:1.4` and Caddy ACME TLS were verified via in-process TCP `clamd` and config/HSTS tests rather than live containers.
5. **GPU / CUDA:** No CUDA GPU on this host; CPU inference is verified, GPU path is runtime-detected but unexecuted locally.
6. **Human Usability:** Live volunteer participant sessions have not been conducted yet.
