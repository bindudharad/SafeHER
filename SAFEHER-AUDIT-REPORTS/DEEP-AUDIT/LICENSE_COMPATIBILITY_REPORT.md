# SafeHER Technical Audit: License & Legal Compatibility Report

**Document ID:** SH-LIC-2026-V1  
**Audit Scope:** SafeHER Core and 11 Reference Research Repositories  
**Audit Date:** November 26, 2026  
**Auditor:** Senior Principal Architect, Cybersecurity & Compliance Lead  
**Target Platform:** SafeHER – AI-Powered Digital Safety and Digital Abuse Platform  

---

## 1. Executive Summary & Legal Framework

SafeHER is designed as an enterprise-grade digital safety, digital forensics, and survivor protection platform. Because SafeHER may handle sensitive survivor data, legal evidence, law enforcement submissions, and potentially operate as an institutional platform (for universities, NGOs, cyber cells, or commercial SaaS), its legal licensing posture must be crystal clear.

This audit evaluates:
1. **Source Code Copyright & Licensing:** Can code be reused, adapted, or sublicensed?
2. **Model Weight & Checkpoint Licensing:** Do weights share the same license as the code, or do they carry restrictive non-commercial (NC) riders?
3. **Dataset Restrictions:** Were underlying models trained on datasets that restrict commercial or non-academic use?
4. **Copyleft & Derivative Work Triggers:** Does importing a library or submodule force SafeHER to open-source its proprietary codebase?
5. **Attribution & Notice Requirements:** Exact requirements to preserve original copyrights.

---

## 2. Repository-by-Repository Legal Audit Matrix

| Repository | Declared License | SPDX Identifier | Code Reuse | Weight Reuse | Commercial Status | Key Restrictions & Conditions |
|---|---|---|---|---|---|---|
| **SafeHER (Main)** | None Declared | `NOASSERTION` | Author-Owned | N/A (Downloads HF weights) | Proprietary / Internal | Author (`bindudharad`) owns copyright. Recommend adopting Apache-2.0 or commercial dual-license. |
| **NIRBHAYA** | None Declared | `NOASSERTION` | Clean-Room Only | N/A (No neural models) | Undetermined | No license file present. Under international copyright (Berne Convention), all rights are reserved by authors (`krishnahaima3@gmail.com`). Do not copy code directly; re-implement concepts clean-room. |
| **DEMS** | MIT License | `MIT` | Fully Permitted | N/A (No models) | Permitted | Preserved in `LICENCE` (Copyright 2026 AchyutONLY). Requires copyright notice and disclaimer in redistributed files. |
| **CipherVault** | MIT License | `MIT` | Fully Permitted | N/A (Pure Cryptography) | Permitted | Preserved in `LICENSE` (Copyright 2026 CipherVault Contributors). Excellent for direct cryptographic module reuse. |
| **ForensicHub** | Creative Commons Attribution 4.0 | `CC-BY-4.0` | Permitted with Attribution | Varies by Checkpoint | Permitted | Source code under CC-BY-4.0. Requires credit, copyright notice, license notice, and disclaimer. Individual model checkpoints have separate upstream licenses. |
| **DeepfakeBench** | CC BY-NC 4.0 | `CC-BY-NC-4.0` | Non-Commercial Only | Non-Commercial Only | **PROHIBITED IN COMMERCIAL APPS** | CUHK(SZ) license strictly prohibits commercial advantage or monetary compensation. Derivative works must remain non-commercial. SafeHER must NOT embed this directly if planning commercial deployment. |
| **Guardify** | None Declared | `NOASSERTION` | Clean-Room Only | Baseline joblib unverified | Undetermined | No license file in repository root. Baseline estimator trained on HASOC Indo-European dataset. Recommend clean-room integration of Google's public `google/muril-base-cased` (Apache-2.0). |
| **retinaface** | MIT License | `MIT` | Fully Permitted | Permitted (WIDER FACE) | Permitted | Copyright 2019 Sefik Ilkin Serengil. Code is MIT. Checkpoints trained on WIDER FACE (academic benchmark, freely usable for research/evaluation). |
| **c2pa-python** | Dual: Apache-2.0 / MIT | `Apache-2.0 OR MIT` | Fully Permitted | N/A (W3C / CAI Standard) | Permitted | Copyright 2020 Adobe. Industry standard for Content Authenticity Initiative. Unrestricted commercial reuse under MIT or Apache 2.0. |
| **iris-web** | GNU LGPL v3.0 | `LGPL-3.0` | Dynamic Link Only | N/A | Permitted via API / Microservice | Strong copyleft for modifications to the library itself. SafeHER must NOT statically link or combine LGPL code into proprietary Python modules. SafeHER may communicate with IRIS via REST API. |
| **timesketch** | Apache License 2.0 | `Apache-2.0` | Fully Permitted | N/A | Permitted | Google LLC copyright. Permitted for commercial and private use. Requires attribution, state changes notices, and notice file preservation. |
| **Effort-AIGI-Detection** | CC BY-NC 4.0 | `CC-BY-NC-4.0` | Non-Commercial Only | Non-Commercial Only | **PROHIBITED IN COMMERCIAL APPS** | Accepted at ICML 2025. Code and Google Drive checkpoints are explicitly licensed CC BY-NC 4.0. Can be used for research/evaluation; commercial rollout requires author permission. |

---

## 3. In-Depth Legal & Licensing Analysis

### 3.1 The Creative Commons Non-Commercial (CC BY-NC 4.0) Trap
Both **DeepfakeBench** and **Effort-AIGI-Detection** are governed by `CC BY-NC 4.0`.

#### What CC BY-NC 4.0 Strictly Prohibits:
- Charging subscription fees for SafeHER API access.
- Deploying the models inside a commercial forensics SaaS.
- Selling support contracts or white-labeling the detection engine.
- Deploying the models inside a paid law-enforcement tool without explicit written permission from CUHK(SZ) and the Effort authors.

#### Safe Integration Pattern for SafeHER:
1. **Isolated Microservice Architecture:** Deploy Effort-AIGI-Detection and DeepfakeBench as optional, isolated container services (`safeher-forensic-worker-nc`).
2. **Explicit License Gate in Config:** Provide a feature flag `ENABLE_NONCOMMERCIAL_RESEARCH_MODELS=true`. If enabled, the user acknowledges that results are for non-commercial research, academic, or personal survivor protection under CC BY-NC 4.0.
3. **Commercial Production Alternative:** For commercial production deployments, SafeHER must use Apache-2.0 or MIT-backed models (such as HuggingFace `google/muril-base-cased`, `c2pa-python`, `retinaface`, and MIT-licensed synthetic detectors like `univfd` or custom fine-tuned ViT models).

### 3.2 Repositories with No License (`NOASSERTION`)
Three repositories contain no license files:
1. **SafeHER (Current Main Codebase):** Currently lacks an explicit `LICENSE` file. This means legally, the author retains all rights, but third-party contributors or institutional partners have no defined rights.
2. **NIRBHAYA:** Has no license file. Even though the repository is publicly accessible on GitHub (`Haima18/NIRBHAYA`), copyright law in India and internationally establishes that absence of a license equals "All Rights Reserved."
3. **Guardify:** Has no license file in its root.

#### Recommended Action:
- **Do NOT copy-paste raw source files** from `NIRBHAYA` or `Guardify` directly into SafeHER.
- **Clean-Room Implementation:** SafeHER can observe the public behavioral mechanisms (e.g. Web Audio API siren synthesis, Fake Call modal timing, MuRIL transformer configuration) and write its own clean-room implementation from scratch in TypeScript/Python.
- **SafeHER Licensing:** Create an official `LICENSE` file for SafeHER immediately. We recommend `Apache-2.0` (with patent grant) for an open-source project, or a proprietary EULA for a closed-source product.

### 3.3 GNU LGPL-3.0 Compliance for `iris-web`
`iris-web` is licensed under `LGPL-3.0`.
- If SafeHER merges IRIS Python files directly into `SafeHER/backend/app.py`, the entire SafeHER backend could be legally argued as a derivative work subject to LGPL-3.0, requiring SafeHER to publish its proprietary source code.
- **Architectural Mitigation:** SafeHER must treat IRIS as an external standalone incident management service running in its own Docker container, communicating exclusively over HTTP REST APIs or OpenAPI contracts. SafeHER must never bundle IRIS source files into its own repository.

### 3.4 Permissive MIT and Apache-2.0 Building Blocks
The following repositories are 100% legally clean for unrestricted commercial, educational, and institutional integration:
1. **CipherVault (MIT):** Full permission to adapt `crypto/encryption.py` (AES-256-GCM + RSA-OAEP envelope encryption), `crypto/hashing.py`, and `crypto/signatures.py`.
2. **c2pa-python (Apache-2.0 / MIT):** Full permission to embed Adobe's Content Authenticity Initiative verification engine.
3. **retinaface (MIT):** Full permission to use face detection and alignment.
4. **DEMS (MIT):** Full permission to adapt chain-of-custody and evidence management database schemas.
5. **timesketch (Apache-2.0):** Full permission to adopt timeline event models, timestamp normalization schemas, and event correlation pipelines.

---

## 4. Final Compliance Checklist for SafeHER Development

- [ ] Add an official `LICENSE` file to SafeHER root (recommended: Apache-2.0).
- [ ] Maintain an `ATTRIBUTION.md` or `THIRD_PARTY_NOTICES.md` file crediting CipherVault, c2pa-python, RetinaFace, and DEMS.
- [ ] Isolate CC BY-NC 4.0 models (Effort, DeepfakeBench) into an optional research module disabled by default in commercial builds.
- [ ] Strictly prevent direct code copying from unlicensed repositories (NIRBHAYA, Guardify); use clean-room implementations for Web Audio sirens and MuRIL pipelines.
- [ ] Maintain network-level decoupling from LGPL-3.0 projects (iris-web) to avoid license contagion.
