# SafeHER Strategic Implementation & Integration Roadmap

**Document ID:** SH-ROADMAP-2026-V1  
**Target:** SafeHER AI-Powered Digital Safety & Forensics Platform  
**Date:** November 26, 2026  
**Auditor:** Principal Enterprise Architect & Lead AI/ML Research Engineer  

---

## 1. Prioritization Matrix

Every proposed feature and integration candidate has been evaluated and categorized into four strict priority tiers based on security criticality, survivor benefit, legal compliance, and engineering complexity.

### Priority 1: Essential (Security & Forensic Foundation)
*Features that resolve critical vulnerabilities, prevent data leaks, or establish legally defensible evidence integrity.*
1. **CipherVault AES-256-GCM Envelope Encryption:** Eliminate plaintext evidence disk writes (`backend/app.py:501`). Seal all evidence with unique 256-bit AES keys wrapped with RSA-OAEP.
2. **CipherVault RSA-PSS Digital Signatures:** Generate verifiable cryptographic receipts binding the client SHA-256 hash to a server timestamp and signature.
3. **Official `c2pa-python` Integration:** Replace the vulnerable byte substring check (`b'c2pa'`) with Adobe's cryptographic C2PA Reader for genuine Content Credentials validation.
4. **DEMS Chain-of-Custody & Audit Trails:** Implement tamper-evident custody transfer logging (`CustodyRecords`) to ensure evidence admissibility.
5. **SlowAPI Rate Limiting & Auth Hardening:** Protect `/login` and `/register` against credential stuffing and brute-force attacks.

### Priority 2: High Value (Core AI & Multilingual Intelligence)
*Capabilities that elevate SafeHER from a prototype to a genuine forensic and safety powerhouse.*
1. **RetinaFace Face Localization:** Integrate `retinaface` (MIT) for robust multi-face detection, bounding boxes, and landmark alignment.
2. **Google MuRIL Multilingual Abuse Engine:** Deploy `google/muril-base-cased` (Apache-2.0, from Guardify) to detect digital abuse across Kannada, Hindi, Hinglish, and English.
3. **Model A: Effort-AIGI-Detection:** Deploy ICML 2025 Effort architecture (CLIP-L/14 with orthogonal SVD) for universal synthetic image detection.
4. **Model B: Facial Deepfake Detector:** Deploy Effort's FaceForensics++ checkpoint on RetinaFace-cropped facial regions.
5. **NIRBHAYA Emergency Safety Suite:** Port Web Audio siren, Fake Call simulator, and journey check-in timer into SafeHER's frontend.

### Priority 3: Advanced (Intelligence & Forensics Expansion)
*Features that provide enhanced investigative depth once core stability is established.*
1. **Timesketch-Inspired Incident Timeline:** Normalize multi-platform evidence (WhatsApp, Instagram, Telegram) into a unified chronological event stream.
2. **ForensicHub Tampering Localization (IMDL):** Generate pixel-level heatmaps highlighting spliced or cloned regions using TruFor or Cat-Net.
3. **Automated Cybercrime Complaint Generator:** Auto-format formal police complaints tailored to Indian Cyber Crime Reporting Portal (`cybercrime.gov.in`) guidelines.
4. **Multi-Role RBAC (DEMS Architecture):** Implement distinct portals for Survivors, Investigating Officers, and Legal Counsel.

### Priority 4: Not Recommended / Avoid
*Features that are redundant, legally hazardous, excessively heavy, or counterproductive.*
1. **Direct Copy-Pasting from NIRBHAYA or Guardify:** Both repositories lack license files. Direct code reuse incurs copyright risk. Re-implement clean-room only.
2. **Embedding Full Timesketch or IRIS-Web Stacks:** Timesketch requires OpenSearch, Celery, Redis, and Elasticsearch; IRIS requires full Django backend and has uninitialized submodules. Embedding either full stack would bloat SafeHER excessively. Adopt schemas and APIs only.
3. **Commercial Deployment of DeepfakeBench or Effort Code without Permission:** Both use `CC BY-NC 4.0`. Must remain strictly non-commercial or be replaced with MIT/Apache-2.0 alternatives for commercial SaaS.
4. **Single-File Monolithic Inference in FastAPI Main Thread:** Running heavy PyTorch models synchronously in FastAPI threadpool will block the API and trigger HTTP 504 timeouts.

---

## 2. Staged Future Implementation Roadmap

```mermaid
gantt
    title SafeHER Phased Engineering Roadmap (2026 - 2027)
    dateFormat  YYYY-MM-DD
    section Stage 0
    Project Stabilization & Clean-Room Licensing       :s0, 2026-12-01, 7d
    section Stage 1
    Cryptographic Envelope & Evidence Custody          :s1, 2026-12-08, 14d
    section Stage 2
    Pretrained Vision & NLP Integration               :s2, 2026-12-22, 14d
    section Stage 3
    Advanced Deepfake & Tampering Localization         :s3, 2027-01-05, 21d
    section Stage 4
    Multilingual Indic Domain Fine-Tuning             :s4, 2027-01-26, 14d
    section Stage 5
    Incident Timeline & Forensic Intelligence Graph   :s5, 2027-02-09, 14d
    section Stage 6
    Survivor Protection & Emergency Toolkit            :s6, 2027-02-23, 10d
    section Stage 7
    Production Hardening & Forensic Certification     :s7, 2027-03-05, 14d
```

---

### Detailed Stage Breakdown

#### Stage 0: Existing Project Stabilization & Legal Setup
- Add official `LICENSE` (Apache-2.0) and `THIRD_PARTY_NOTICES.md` to SafeHER.
- Maintain existing 12 backend pytest tests and 44 frontend Vitest tests as the unbroken continuous integration baseline.
- Audit environment variables: enforce `SAFEHER_ENV=production` checks and strict JWT configuration.

#### Stage 1: Cryptographic Envelope & Custody Foundation
- **Tasks:**
  1. Create `backend/crypto.py` adapting CipherVault's AES-256-GCM envelope encryption.
  2. Modify `backend/app.py:upload_evidence` to encrypt file streams before writing `.enc` blobs to disk.
  3. Generate RSA-2048 keypair on installation; sign evidence SHA-256 digests with RSA-PSS.
  4. Extend `backend/db.py` with `custody_records` table (from DEMS) tracking every evidence download, verification, and handoff.
- **Deliverables:** Zero plaintext bytes on disk; cryptographically verifiable evidence receipts.

#### Stage 2: Pretrained AI Inference Integration
- **Tasks:**
  1. Replace byte search with `c2pa-python` (`Reader.from_file()`) in `backend/ai_service.py`.
  2. Install `retinaface` PyPI package; implement `extract_faces(image)` returning bounding boxes and landmarks.
  3. Deploy `google/muril-base-cased` using HuggingFace `transformers` for multilingual sequence classification.
  4. Expand SafeHER threat schemas to report per-language confidence across Kannada, Hindi, and English.
- **Deliverables:** Genuine C2PA provenance; multi-face detection; multilingual threat intelligence.

#### Stage 3: Enhanced Image & Deepfake Forensics
- **Tasks:**
  1. Deploy Effort-AIGI-Detection as an asynchronous forensic worker for Model A.
  2. Implement Model B facial manipulation classifier on RetinaFace aligned crops using Effort's FaceForensics++ checkpoint.
  3. Integrate ForensicHub's TruFor / Cat-Net pipeline to generate manipulation localization heatmaps.
  4. Update frontend `MediaAnalysisPage.tsx` to render interactive bounding boxes and pixel tampering masks.
- **Deliverables:** Dual operational neural models (A & B) with visual tampering localization.

#### Stage 4: Multilingual Digital Abuse Intelligence
- **Tasks:**
  1. Ingest HASOC (Indo-European) and Indian cyberbullying datasets (from Guardify).
  2. Construct Kannada transliteration lexicon mapping abusive colloquial slang (`kn-Latn`) to abuse markers.
  3. Fine-tune MuRIL head specifically on digital extortion, non-consensual sharing threats, and blackmail phrases.
- **Deliverables:** High-precision threat detection for Kannada, Hindi, Hinglish, and English messages.

#### Stage 5: Evidence Intelligence Graph & Incident Timeline
- **Tasks:**
  1. Refactor `timeline_events` schema to mirror Timesketch's ISO 8601 normalized event model.
  2. Implement multi-evidence correlation (linking threatening text timestamps with uploaded screenshot timestamps).
  3. Provide an interactive visual timeline on `IncidentDetailPage.tsx` with event tags and source indicators.
- **Deliverables:** Court-ready visual incident chronological report.

#### Stage 6: Survivor Protection & Emergency Toolkit
- **Tasks:**
  1. Clean-room port of NIRBHAYA's Web Audio API siren into a slide-out Emergency Drawer.
  2. Clean-room implementation of `FakeCallModal.tsx` allowing survivors to simulate incoming calls.
  3. Implement journey countdown timer alerting designated emergency contacts if not dismissed.
- **Deliverables:** Immediate physical empowerment tools directly accessible inside the SafeHER browser UI.

#### Stage 7: Independent Testing & Production Hardening
- **Tasks:**
  1. Build multi-stage `Dockerfile` and `docker-compose.yml` (FastAPI backend, PostgreSQL, Nginx React frontend, Redis worker).
  2. Integrate ClamAV antimalware scanning container into evidence upload pipeline.
  3. Execute automated fuzz testing on upload endpoints and file parsers.
  4. Perform blind evaluation on synthetic benchmark datasets (FaceForensics++, GenImage, HASOC).
- **Deliverables:** Production-ready containerized SafeHER distribution with verified security accreditation.
