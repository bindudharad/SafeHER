# Human Usability and Accessibility Report

## 1. Expert Heuristic & Accessibility Review
- **Design System Consistency:** Shared dark-surface palette (`#070908`, `#111716`, `#d5ff54` lime accent, `#ff927e` coral alert), typography, and card/button primitives preserved across all 22+ routes.
- **Accessibility Controls Verified:**
  - Multilingual switching (`en`, `hi`, `kn`) with `aria-label` on language selector (`LandingNavbar.tsx`, `quick_exit_i18n_cta.test.tsx`).
  - Reduced-motion hook (`useReducedMotion.ts`) and WebGL/WebGPU graceful SVG fallbacks (`SafeHERLogoLed3D`, `logo_led_3d.test.tsx`).
  - Labeled opacity slider (`<label>Opacity ...</label>`) and clear unavailability/limitation warnings in `TamperingAnalysisPage.tsx`.
  - Clear unconfigured SMS provider notice and OTP confirmation UI in `EmergencyDrawer.tsx`.
  - Explicit Quick Exit availability across landing and workspace layouts (`QuickExitButton.tsx`).

## 2. Human-Participant Usability Testing Protocol
- **Status:** **PENDING OWNER ACTION** (no live human participants were recruited or tested in this automated environment; no participant data or ratings were fabricated).
- **Ready Protocol (10 Synthetic Tasks):**
  1. Register/login with synthetic test account.
  2. Upload synthetic test image to Evidence Vault.
  3. Inspect encrypted storage receipt & malware scan status.
  4. Review C2PA, AI Authenticity, and Deepfake analysis outputs + limitations.
  5. Run TruFor tampering localization & toggle Overlay / Side-by-Side view.
  6. Open Case Workspace, verify Evidence Graph & Normalized Timeline.
  7. Add a synthetic trusted contact & complete OTP verification.
  8. Start/cancel Journey Check-In & inspect notification delivery state.
  9. Locate Privacy & Operational Security settings.
  10. Trigger Quick Exit and confirm immediate redirect.
- **Metrics to Record:** Task completion rate, error count, time-on-task, navigation confusion, assistive-technology compatibility, and perceived safety/clarity.
