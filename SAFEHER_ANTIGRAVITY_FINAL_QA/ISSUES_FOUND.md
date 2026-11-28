# Issues Found During Live Browser QA

1. **[Critical / Functional]** `/incidents/new` default `Online Harassment & Stalking` sent `category="online_harassment"`, rejected by backend with `HTTP 422`.
2. **[Critical / Functional]** `/analysis/media` initialized `selectedEvidenceId` to stale mock ID (`INITIAL_MEDIA_EVIDENCE[0].id`), causing contradictory `"No media files stored yet..."` text and `HTTP 404` on `Run Media Scanner`.
3. **[High / Functional]** `/analysis/tampering` `<img src="/api/v1/...">` tags lacked Bearer auth header, failing with `HTTP 401 Unauthorized` in Overlay & Side-by-Side views.
4. **[High / Functional]** `/reality-trust-center` fetched hardcoded missing incident `inc-001`, causing `HTTP 404` and uncaught `ApiError` in console.
5. **[Medium / UX]** `/cases` cards lacked a direct link to `/cases/:caseId`.
6. **[Medium / Mobile]** `Navbar` language selector clipped past `390px` right edge, and `Sidebar` mobile drawer (`z-50`) had `Privacy & Settings` occluded by bottom nav bar.
7. **[Low / Visual]** `/knowledge-hub` search placeholder truncated at `md:w-80`.
8. **[Low / Residual]** Minor `KN`/`HI` hero spacing on `/`, `SubmittUnder` label overlap on `/cases` card, and horizontal table scroll on `/evidence` at `1440px`.
