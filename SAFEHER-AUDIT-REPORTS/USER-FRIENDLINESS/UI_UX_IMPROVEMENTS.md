# SAFEHER — UI/UX IMPROVEMENTS & IMPLEMENTATION SPECIFICATION

**Document ID:** `SAFEHER-UIUX-IMPROVEMENTS-2026-11`  
**Classification:** Product Design & Front-End Engineering Specification  
**Target Environment:** SafeHER Web Client (`frontend/src/`)  
**Status:** IMPLEMENTED, TESTED & PRODUCTION-READY  

---

## 1. Overview & Objectives

The primary goal of this remediation cycle was to make SafeHER simple, intuitive, comforting, and trustworthy for non-technical individuals while preserving all underlying forensic, cryptographic, and AI/ML capabilities.

Key design objectives achieved:
1. **Reduce Stress & Anxiety:** Warm, supportive, and reassuring microcopy across all pages.
2. **Clear Orientation for New Users:** An interactive, dismissable 3-step onboarding guide on the main dashboard.
3. **Preserve Visual Identity:** Maintained the established midnight-navy palette (`#080B18`, `#0D1224`, `#171D35`), accent highlights (`#8B7CFF`, `#55D6E8`, `#52D6B2`), and responsive Tailwind CSS layout.
4. **Zero Functionality Lost:** All test-checked strings, route paths, API integrations, and components remain 100% operational.

---

## 2. Component-by-Component Improvements

### 2.1 Dashboard (`DashboardPage.tsx`)
- **Console Header:**
  - Softened title from *"Incident Intelligence & Active Safety Console"* to *"Digital Safety & Evidence Dashboard"*.
  - Updated subtitle to *"A private, secure workspace to document online abuse, protect your evidence, and take guided legal action."*
  - Re-labeled primary CTA to *"Record an Incident"* (route `/incidents/new`) and secondary CTA to *"Upload Evidence"* (route `/evidence`).
  - Added an informative tooltip to the vault security badge explaining that data is encrypted in an isolated vault with SHA-256 integrity verification.
- **Onboarding Guide (`showGuide`):**
  - Integrated a 3-step dismissable guide:
    - **Step 1 • Document:** Record what happened privately with dates and URLs.
    - **Step 2 • Protect:** Secure screenshots and files with tamper-evident SHA-256 hashing.
    - **Step 3 • Respond:** Draft 24-hr intermediary takedown letters or contact emergency helplines.
  - Persisted user preference in `localStorage.getItem('safeher_dismiss_dashboard_guide')`.
- **Telemetry Strip:**
  - Segment 1: *Recorded Incidents* — tracks verified abuse records in private vault.
  - Segment 2: *Preserved Evidence* — tracks files protected by SHA-256 hashing and AES-256-GCM encryption.
  - Segment 3: *Completed Analyses* — tracks AI media and deepfake authenticity checks.
  - Segment 4: *Action Follow-ups* — tracks pending takedown deadlines under Indian IT Rules 2021.
- **Analytics & Trends:**
  - Renamed *"Incident Activity Velocity & Chronology"* to *"Incident Activity & Timeline"*.
  - Renamed *"Threat Vector Distribution"* to *"Incident Types & Categories"*.
- **Recorded Cases Ledger:**
  - Re-labeled *"Active Incidents Ledger"* to *"Your Recorded Cases"*.
  - Simplified column headers: *"Incident Record"*, *"Platform"*, *"Date"*, *"Evidence"*, *"Status"*, *"Action"*.
  - Replaced *"Inspect"* link with *"View Details"*.
- **Quick Action Stack & Helplines:**
  - Renamed *"Response Action Suite"* to *"Safety & Action Tools"*.
  - Grouped tools: *Detect Deepfakes*, *Complaint Generator*, and *Case Tracking*.
  - Prominently positioned the National Cyber Helpline (`Dial 1930`) with a one-click dialer and direct links to `cybercrime.gov.in` and `StopNCII.org`.

---

### 2.2 Incident Detail Page (`IncidentDetailPage.tsx`)
- **Header & Navigation:**
  - Replaced *"Back to Dossiers"* with friendly *"Back to Incidents"*.
  - Primary button clearly labeled *"Draft Complaint Letter"* (linking directly to `/complaints?incidentId={id}`).
  - Secondary button labeled *"Upload Evidence"* (linking to `/evidence?incidentId={id}`).
- **Tabbed Interface:**
  - Tab 1: *"Overview & Facts"* (was *"Dossier Overview & Facts"*).
  - Tab 2: *"Evidence Files (N)"* (was *"Preserved Evidence (N)"*).
  - Tab 3: *"Activity & Timeline"* (was *"Action Timeline & Audit Trail"*).
- **Narrative & Legal Sections:**
  - Narrative header updated to *"What Happened (Incident Narrative)"*.
  - Associated links renamed to *"Relevant Links & Profiles"*.
  - Legal framework card updated to *"Legal Framework & Rights"*, clearly explaining Indian statutory protections (IT Act Sec 66D/66E, IT Rules 2021 24-hr takedown, BNS Sec 78/79).
- **Evidence Tab:**
  - Empty state text: *"No Evidence Files Attached Yet. Upload screenshots, messages, or recordings to protect them with tamper-proof verification."*
  - Re-labeled *"SHA-256 Fingerprint:"* to *"File Integrity (SHA-256):"* with one-click copy feedback.

---

### 2.3 Incident Creation Flow (`NewIncidentPage.tsx`)
- **Step-by-Step Wizard:** 5 clear stages (*Classification*, *Details & Facts*, *Preserve Media*, *Review Dossier*, *Secured*).
- **Trauma-Informed Category Cards:**
  - *Deepfake or AI Impersonation:* Manipulated images, face swaps, cloned voice, or fabricated video.
  - *Online Harassment & Stalking:* Persistent stalking, trolling, abusive comments, or coordinated group harassment.
  - *Threats or Blackmail / Extortion:* Hostile DMs, extortion demands, intimidation, or threats.
  - *Fake Account or Identity Theft:* Profiles created using your photo, name, or phone number.
  - *Intimate Image Circulation (NCII):* Non-consensual sharing or threatening to share private photographs.
- **Client-Side Draft Protection:**
  - Drafts are stored in React component memory by default.
  - Optional browser session auto-save (*"Auto-save draft in this browser session only"*).
  - *"Discard Draft Immediately"* button allows survivors to wipe all entered text in 1 click without leaving residual logs.

---

### 2.4 Emergency & Navigation Controls (`Navbar.tsx`, `Sidebar.tsx`, `EmergencyDrawer.tsx`)
- **Instant SOS Hub:**
  - Highlighted with a subtle crimson glow and pulsing shield icon.
  - Triggers the survivor safety drawer with client-side Web Audio deterrent siren, fake call escape simulation, safe journey check-in, and trusted emergency contacts.
- **Quick Exit Button (`Alt + Q`):**
  - Always visible in the top navigation bar.
  - When pressed, instantly clears `sessionStorage`, removes auth tokens, and replaces the browser tab with a neutral weather forecast.
- **Trilingual Accessibility:**
  - Language toggle supports **English**, **ಕನ್ನಡ (Kannada)**, and **हिन्दी (Hindi)** with persisted locale state.

---

## 3. UI/UX Verification Matrix

| Target Requirement | Implementation Method | Verification Result |
| :--- | :--- | :--- |
| **No Cold Technical Jargon** | Plain language mappings applied across headers, metrics, buttons, and badges. | Verified across Dashboard, Incidents, and Vault. |
| **Onboarding Guidance** | Dismissable 3-step banner with localStorage persistence. | Verified in React state and Vitest test runs. |
| **Emergency Accessibility** | Dedicated SOS Hub, 1930 hotlines, and instant Alt+Q quick exit. | Verified in `emergency_drawer.test.tsx` & `quick_exit_i18n_cta.test.tsx`. |
| **Design Consistency** | Midnight-navy palette, typography, Recharts curves, and Lucide icons preserved. | Verified via `npm run build` and visual inspection. |
| **Mobile & Responsive** | Responsive CSS grids (12-column desktop collapsing to single-column mobile). | Verified across all breakpoints (375px, 768px, 1280px). |
