# Visual Review Report

- **Consistent Dark-Surface Design System:** `#070908` / `#0d1110` / `#111716` surfaces with `#d5ff54` lime accents and `#ff927e` coral safety alerts remain visually cohesive across landing, workspace, forensics, and safety views.
- **Visual Fixes Applied:**
  - Widened `/knowledge-hub` search input (`md:w-96`) so placeholder no longer truncates.
  - Added `Open Workspace` primary CTA on `/cases` cards.
  - Raised mobile drawer `z-[60]` and added `pb-24` so bottom bar does not occlude `Privacy & Settings` when scrolled.
- **Minor Residual Visual Notes (Non-Blocking):**
  - Landing page in `KN`/`HI` modes has tight hero heading spacing near the right-side 3D HUD card, and the fixed bottom-right scroll indicator can overlap `#capabilities` `LAYER / 01` at certain scroll offsets.
  - On `/cases` cards, `Submitted` and `Under Review` timeline labels sit close together (`SubmittUnder`).
  - On `/evidence`, the Vault table scrolls horizontally on `1440px` for rightmost `Actions` column.
  - On mobile `390x844`, the `78px` language `<select>` fits inside `390px` (`380.55px`) with its caret slightly close to the right border.
