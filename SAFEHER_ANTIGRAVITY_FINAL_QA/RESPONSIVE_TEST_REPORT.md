# Responsive Test Report

- **Desktop (`1440x900`):** All 22+ public and authenticated routes tested; layout, charts, tables, and modals function cleanly.
- **Mobile (`390x844`):** Tested `/`, `/dashboard`, `/evidence`, `/settings`, and mobile navigation drawer:
  - **Header:** Fixed `max-w-[78px]` language selector so right edge (`380.55px`) stays cleanly inside `390px` viewport without horizontal clipping.
  - **Mobile Navigation Drawer:** Raised to `z-[60]` with `pb-24` so scrolling reveals `Privacy & Settings` cleanly above the bottom `Mobile Navigation` bar and navigates to `/settings` with 0 failed requests.
