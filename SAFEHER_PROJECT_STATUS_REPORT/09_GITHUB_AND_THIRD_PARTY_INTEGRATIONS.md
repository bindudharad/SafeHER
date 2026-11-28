# 09 — GitHub and Third-Party Integrations

## 11 Baseline Research Repositories (`SafeHER-Research`)
- **Directly Integrated**: `c2pa-python` (Apache-2.0/MIT), `retinaface` (MIT), `DeepfakeBench` (CC BY-NC 4.0), `Effort-AIGI-Detection` (README CC BY-NC 4.0).
- **Adapted / Concept Reference**: `CipherVault` (MIT -> `crypto.py`), `timesketch` (Apache-2.0 -> `timeline_service.py`), `DEMS` (MIT -> `case_service.py`), `ForensicHub` (CC BY 4.0 -> `tampering_localization.py`), `NIRBHAYA` (Stage 6 safety concepts).
- **Excluded**: `iris-web` (LGPL-3.0/GPL-3.0, uninitialized submodules), `Guardify` (NOASSERTION license, strips Kannada Unicode, 0.1667 macro-F1).

## Newly Cloned & Integrated Repositories (`additional-repositories/`)
- `h2non/filetype.py` (`3eae5ce`, MIT) -> `backend/forensics/metadata_service.py` (`filetype==1.2.0`)
- `ianare/exif-py` (`a69bf74`, BSD-3-Clause) -> `backend/forensics/metadata_service.py` (`ExifRead==3.5.1`)
- `JohannesBuchner/imagehash` (`c1be9f4`, BSD-2-Clause) -> `backend/forensics/metadata_service.py` (`ImageHash==4.3.2`)
- `c2pa-org/public-testfiles` (`22beccc`, CC BY-SA 4.0, test-only) -> `backend/test_forensic_metadata_and_c2pa_fixtures.py`
- CI/CD Only: `aquasecurity/trivy`, `anchore/syft`, `ossf/scorecard` (Apache-2.0) in `.github/workflows/`.
