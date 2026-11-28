# GitHub Research & New Repository Integration Report

## 1. Existing 11 Research Repositories (`C:\Projects\SafeHER\SafeHER-Research`)
- **Integrated**: `c2pa-python` (Apache-2.0/MIT), `retinaface` (MIT), `CipherVault` (MIT, adapted in `security/crypto.py`), `DeepfakeBench` (CC BY-NC 4.0, `model_b.py`), `Effort-AIGI-Detection` (README CC BY-NC 4.0, `model_a.py`), `timesketch` (Apache-2.0, timeline concepts), `DEMS` (MIT, case/custody concepts), `ForensicHub` (CC BY 4.0, IMDL interface), `NIRBHAYA` (Stage 6 safety concepts).
- **Excluded**: `iris-web` (LGPL-3.0/GPL-3.0, uninitialized submodules), `Guardify` (NOASSERTION license, strips Kannada Unicode, 0.1667 macro-F1).

## 2. Newly Researched & Selected Repositories
- **`h2non/filetype.py` (MIT)** -> `backend/forensics/metadata_service.py` (`filetype==1.2.0`)
- **`ianare/exif-py` (BSD-3-Clause)** -> `backend/forensics/metadata_service.py` (`ExifRead==3.5.1`)
- **`JohannesBuchner/imagehash` (BSD-2-Clause)** -> `backend/forensics/metadata_service.py` (`ImageHash==4.3.2`)
- **`c2pa-org/public-testfiles` (CC BY-SA 4.0, test-only)** -> `backend/test_forensic_metadata_and_c2pa_fixtures.py` (uncovered & fixed `reader.is_valid()` bug)
- **`aquasecurity/trivy` (Apache-2.0)** -> `.github/workflows/ci.yml`
- **`anchore/syft` (Apache-2.0)** -> `.github/workflows/ci.yml`
- **`ossf/scorecard` (Apache-2.0)** -> `.github/workflows/scorecard.yml`
