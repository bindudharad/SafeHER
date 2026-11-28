# Selected Open-Source Repositories & Integrations

1. **`h2non/filetype.py` (MIT)** — Integrated into `backend/forensics/metadata_service.py` (`filetype==1.2.0`) for magic-byte file format verification and extension/MIME spoofing detection.
2. **`ianare/exif-py` (BSD-3-Clause)** — Integrated into `backend/forensics/metadata_service.py` (`ExifRead==3.5.1`) for in-memory EXIF/TIFF/GPS metadata extraction.
3. **`JohannesBuchner/imagehash` (BSD-2-Clause)** — Integrated into `backend/forensics/metadata_service.py` (`ImageHash==4.3.2`) for pHash/dHash/aHash perceptual hashing and near-duplicate evidence correlation.
4. **`c2pa-org/public-testfiles` (CC BY-SA 4.0, test-only)** — Integrated into `backend/test_forensic_metadata_and_c2pa_fixtures.py` for real-world C2PA valid/tampered manifest verification. Testing with this repo uncovered and fixed a critical `reader.is_valid()` bound-method bug in `backend/ai/c2pa_service.py`.
5. **`aquasecurity/trivy` (Apache-2.0)** — Integrated into `.github/workflows/ci.yml` for automated filesystem vulnerability, secret, and misconfiguration scanning.
6. **`anchore/syft` (Apache-2.0)** — Integrated into `.github/workflows/ci.yml` for CycloneDX SBOM generation alongside `backend/scripts/generate_sbom.py`.
7. **`ossf/scorecard` (Apache-2.0)** — Integrated into `.github/workflows/scorecard.yml` for automated supply-chain security posture checks.
