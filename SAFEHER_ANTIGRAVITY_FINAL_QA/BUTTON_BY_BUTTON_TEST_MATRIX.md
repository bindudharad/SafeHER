# Button-by-Button Test Matrix

| Page | Button / Control | Expected Action | Result |
|---|---|---|---|
| `/` | Language Selector (`EN/KN/HI`) | Translates page & persists | **PASSED** |
| `/` | Gallery Prev/Next & Cards | Switches feature card & CTA | **PASSED** |
| `/` | Capability Layer 01–05 | Updates `aria-pressed` & detail panel | **PASSED** |
| `/` | `Start journey` / `Check in ✓` | Updates demo session state | **PASSED** |
| `/` | `Run SOS demo` -> `Run simulation` | Opens modal, runs simulation, closes | **PASSED** |
| `/` | `SOS 112` / `Close Emergency Hub` | Opens & closes EmergencyDrawer | **PASSED** |
| `/detect` | Sample `manipulated_portrait_profile.jpg` | Stages image & computes SHA-256 | **PASSED** |
| `/knowledge-hub` | Category Tabs & Search | Filters articles & shows empty state | **FIXED — RETESTED** |
| `/login` | `Sign In Safely` (invalid / valid) | Shows 401 error / logs in to `/dashboard` | **PASSED** |
| `/dashboard` | `Dismiss guide` & `Filter cases` | Dismisses banner & filters table | **PASSED** |
| `/incidents/new` | `Confirm & Save Incident to Vault` | Creates incident (HTTP 201) -> `/incidents/:id` | **FIXED — RETESTED** |
| `/evidence` | Upload PNG, Table/Grid, Custody, Metadata | Uploads (HTTP 201), inspects metadata | **PASSED** |
| `/analysis/threat` | `Analyze Threat` | Classifies `kn-en` text (`HARASSMENT 96%`) | **PASSED** |
| `/analysis/media` | `Run Media Scanner` | Runs analysis (HTTP 201, `SAFE`) | **FIXED — RETESTED** |
| `/analysis/tampering` | `Run Localization`, `Side-by-Side`, `Hide Overlay`, `Opacity` | Runs TruFor & renders HTTP 200 images | **FIXED — RETESTED** |
| `/cases` | `Update Status` & `Open Workspace` | Opens modal / navigates to `/cases/:caseId` | **FIXED — RETESTED** |
| `/cases/:caseId` | All 5 tabs + `Verify Custody Chain` | Switches tabs & verifies chain | **PASSED** |
| `/forensics/graph` | `Sync & Suggest Links` | Builds 8 nodes, 9 edges | **PASSED** |
| `/forensics/timeline` | `Reconstruct Timeline` | Reconstructs normalized events | **PASSED** |
| `/complaints` | `Generate Complaint Draft` | Generates Section 65B draft | **PASSED** |
| `/reporting` | Channel filter tabs | Filters reporting channels | **PASSED** |
| Mobile `390x844` | Drawer toggle & `Privacy & Settings` | Opens drawer & navigates to `/settings` | **FIXED — RETESTED** |
