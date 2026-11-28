# User Experience & Accessibility Report

- **Two-Tier Information Architecture**: SafeHER separates everyday survivor actions (Upload Evidence, Record an Incident, Analyse a Message, Check Content Credentials, View My Cases, Get Safety Guidance, Privacy Settings) from technical forensic views (Evidence Intelligence Graph, Normalized Timeline, Image Tampering Localization, Cryptographic Custody Receipts).
- **Honest AI & Safety Boundaries**:
  - Tampering localization (`TamperingAnalysisPage.tsx`) honestly displays unavailability when `trufor.pth.tar` / `IMDLBenCo` is absent rather than showing fabricated heatmaps.
  - Quick Exit (`QuickExitButton.tsx`) clears `sessionStorage` and JWT tokens in `localStorage` and redirects immediately, without falsely claiming to erase browser history.
  - Local Fake Call (`FakeCallModal.tsx`), browser siren, and Journey Check-In timers accurately reflect their client/polling behavior.
- **Responsive & Test Coverage**: Verified via Vitest (`17 test files, 58 tests passed`) and Vite production build (`dist/` built in 4.56s).
- **Future Accessibility Enhancement**: Integrate `dequelabs/axe-core` (MPL-2.0) into browser E2E tests for automated WCAG 2.1 AA regression checks.
