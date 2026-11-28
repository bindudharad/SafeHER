# Second Review Findings (Cycles 4-8)

During reinspection after Cycle 3, two subtle issues were caught and resolved:
1. **NLP `kn-Latn` vs `kn-en` Threshold Trade-off:** Lowering the `kn-en` code-mix threshold from 3 to 2 English stopwords improved `kn-en` to 1.00 but dropped `kn-Latn` from 1.00 to 0.70 due to borrowed English nouns (`photos`, `video`, `account`). Restoring `len(en_hits) >= 3` while retaining the expanded English function/verb vocabulary achieved **`kn-en = 1.00`**, **`kn-Latn = 0.90`**, and **`0.9750` overall language ID accuracy**.
2. **Accessibility Labels:** Added `role="status"` / `aria-live="polite"` to dynamic SMS status announcements and `aria-label` to OTP verification input in `EmergencyDrawer.tsx`.
3. **Live Release-Candidate Startup:** Booted `uvicorn app:app --port 8011` and verified HTTP 200 on `/api/v1/health`, `/api/v1/auth/login`, `/api/v1/security/operational/health`, `/api/v1/safety/sms/health` (`worker_running: True`), `/api/v1/ai/health`, and HTTP 401 on unauthenticated requests.
