# 13 — UI/UX and Accessibility Report

- **Core Workflow**: **DOCUMENT → PROTECT → RESPOND** across 17+ React routes (`LandingPage`, `DashboardPage`, `IncidentListPage`, `NewIncidentPage`, `EvidenceVaultPage`, `MediaAnalysisPage`, `ThreatAnalysisPage`, `CaseWorkspacePage`, `EvidenceGraphPage`, `NormalizedTimelinePage`, `TamperingAnalysisPage`, `ComplaintWizardPage`, `ReportingAssistantPage`, `PrivacySettingsPage`, `RealityTrustCenterPage`, `KnowledgeHubPage`, `DetectPage`).
- **Two-Level Information**: Everyday user controls are separated from technical forensic details (SHA-256, C2PA validation, and the new **Inspect Forensic Metadata** panel in `EvidenceVaultPage.tsx` Custody Inspector).
- **Survivor Safety**: Quick Exit clears `sessionStorage`/`localStorage` tokens and redirects; Fake Call and Siren are clearly local browser tools.
- **Localization**: `en`, `hi`, and `kn` locale files present (`frontend/src/i18n/locales/`).
- **Note**: Automated unit/component tests (`58 passed`) verified rendering and interactions; no external human usability study or automated `axe-core` browser E2E run was performed in this environment.
