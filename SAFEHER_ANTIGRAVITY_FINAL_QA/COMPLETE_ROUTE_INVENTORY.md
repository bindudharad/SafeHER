# Complete Route Inventory

| Route | Auth | Browser Status | Notes |
|---|---|---|---|
| `/` | Public | **PASSED** | Hero, `#experience`, `#protection`, `#capabilities`, `#live-demo`, `#system`, Footer, EN/KN/HI switcher, EmergencyDrawer |
| `/detect` | Public | **PASSED** | Benchmark sample staging + SHA-256 + Holographic Scanner |
| `/knowledge-hub` | Public | **FIXED — RETESTED** | Search placeholder truncation fixed (`md:w-96`); category filters & empty state verified |
| `/knowledge-hub/:slug` | Public | **PASSED** | Article body, citations, ToC, Related Research |
| `/reality-trust-center` | Public | **FIXED — RETESTED** | Removed hardcoded `inc-001` 404 fetch; 0 console/network errors |
| `/login` | Public | **PASSED** | Invalid password (401 inline error) & valid demo login -> `/dashboard` |
| `/register` | Public | **LOCALLY VERIFIED** | Covered in `auth.test.tsx` |
| `/dashboard` | Protected | **PASSED** | KPI cards, activity table, filter, dismiss guide |
| `/incidents` | Protected | **PASSED** | Dossier list, filters, navigation |
| `/incidents/new` | Protected | **FIXED — RETESTED** | Aligned default `'harassment'` & `'non_consensual_imagery'` enums; HTTP 201 -> `/incidents/:id` |
| `/incidents/:id` | Protected | **PASSED** | Overview, Evidence Files, Activity & Timeline tabs |
| `/evidence` | Protected | **PASSED** | Upload PNG (`POST` 201), Table/Grid toggle, Custody & Metadata inspectors |
| `/analysis/media` | Protected | **FIXED — RETESTED** | Removed stale mock ID init; `Run Media Scanner` HTTP 201 (`SAFE`) |
| `/analysis/threat` | Protected | **PASSED** | Empty validation + `kn-en` threat analysis (`HARASSMENT 96%`, `HIGH URGENCY`) |
| `/analysis/tampering` | Protected | **FIXED — RETESTED** | Authenticated `fetch` blob URLs load original + TruFor heatmap + mask (0 HTTP 401s) |
| `/cases` | Protected | **FIXED — RETESTED** | Added `Open Workspace` button linking to `/cases/:caseId` |
| `/cases/:caseId` | Protected | **PASSED** | All 5 tabs (`Overview`, `Evidence & Custody`, `Collaborators`, `Notes`, `Forensic Summary`) |
| `/forensics/graph` | Protected | **PASSED** | `Sync & Suggest Links` -> 8 nodes, 9 edges |
| `/forensics/timeline` | Protected | **PASSED** | `Reconstruct Timeline` + search filter |
| `/complaints` | Protected | **PASSED** | `Generate Complaint Draft` -> Section 65B editable draft |
| `/reporting` | Protected | **PASSED** | Channel cards & category filter tabs |
| `/settings` | Protected | **PASSED** | Safety settings + Operational Security & Integration Status card |
