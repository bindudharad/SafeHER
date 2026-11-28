# Issues Fixed

1. **`RealityTrustCenterPage.tsx`:** Removed hardcoded `inc-001` fetch; fetches timeline for `incData[0]?.id` with graceful `.catch(() => [])`.
2. **`NewIncidentPage.tsx` & `types/index.ts`:** Aligned `IncidentCategory` and default state (`'harassment'`, `'blackmail_extortion'`, `'non_consensual_imagery'`) with `backend/schemas.py`.
3. **`MediaAnalysisPage.tsx`:** Removed `INITIAL_MEDIA_EVIDENCE` mock ID initialization; syncs `selectedEvidenceId` directly to real backend `mediaFiles`.
4. **`TamperingAnalysisPage.tsx`:** Implemented authenticated `fetch` with `Authorization: Bearer` -> `URL.createObjectURL(blob)` (with cleanup) for original evidence, heatmap, and mask images.
5. **`CaseTrackingPage.tsx`:** Added `Open Workspace` button linking directly to `/cases/${c.id}`.
6. **`Navbar.tsx` & `Sidebar.tsx`:** Adjusted mobile language selector (`max-w-[78px] sm:max-w-none`) and mobile drawer (`z-[60]` + `pb-24`).
7. **`KnowledgeHubPage.tsx`:** Widened search input (`md:w-96 shrink-0`).
