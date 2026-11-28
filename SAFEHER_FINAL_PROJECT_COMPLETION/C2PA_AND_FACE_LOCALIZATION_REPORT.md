# C2PA and Face Localization Report

## C2PA (`backend/ai/c2pa_service.py`)
- Uses `c2pa-python` (`inspect_content_credentials`, `read_active_manifest`, `validate_manifest_signature`).
- Clearly distinguishes cryptographic signature validity from signer trust and content truthfulness (never claims C2PA proves content is unedited or truthful).
- Measured latency on synthetic 320x240 PNG: `1.21 ms` (`credentials_not_present`).

## RetinaFace (`backend/ai/face_detection.py`)
- Uses `RetinaFace-ResNet50` (`retina-face v0.0.19`, checkpoint `retinaface.pth`).
- Strictly scoped to **face localization** (bounding boxes & facial landmarks) as a preprocessing stage for Model B — never advertised as a deepfake classifier.
- Measured cold-load + inference latency on synthetic 320x240 PNG: `2331.68 ms` (`face_count: 0`, `status: no_faces`).
- **Verification:** `test_c2pa_and_forensics.py` & `test_stage2_evidence_analysis.py` passed (`test_c2pa_manifest_fixture_verification` skipped where optional signed fixture is absent).
