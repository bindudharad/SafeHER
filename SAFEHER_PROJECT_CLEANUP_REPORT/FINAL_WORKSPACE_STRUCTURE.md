# SafeHER — Final Workspace Structure

> Generated: 2026-11-27 09:57 IST  
> After cleanup and reorganization

---

```
C:\Projects\SafeHER\                          ← WORKSPACE ROOT
│
├── VSB\                                      ← Original VSB folder
│   ├── SafeHER\                              ← ★ AUTHORITATIVE APPLICATION ★
│   │   ├── .git\                             ← Git repository
│   │   ├── .github\                          ← GitHub workflows
│   │   ├── backend\                          ← FastAPI Python backend
│   │   │   ├── ai\                           ← AI inference modules
│   │   │   │   ├── models\                   ← Model loading code
│   │   │   │   ├── nlp\                      ← NLP modules
│   │   │   │   └── workers\                  ← Inference workers
│   │   │   ├── forensics\                    ← Digital forensics module
│   │   │   ├── scripts\                      ← Backend utility scripts
│   │   │   ├── security\                     ← Security/encryption module
│   │   │   ├── storage\                      ← Evidence vault
│   │   │   │   ├── evidence\                 ← 15 encrypted evidence files
│   │   │   │   │   └── quarantine\           ← Malware-quarantined test files
│   │   │   │   └── keys\                     ← 3 encryption keys (KEK + RSA pair)
│   │   │   ├── app.py                        ← Main FastAPI application
│   │   │   ├── ai_service.py                 ← AI service coordinator
│   │   │   ├── auth.py                       ← Authentication module
│   │   │   ├── db.py                         ← Database module
│   │   │   ├── schemas.py                    ← Pydantic schemas
│   │   │   ├── conftest.py                   ← Test configuration
│   │   │   ├── requirements.txt              ← Python dependencies
│   │   │   ├── safeher.db                    ← SQLite database (416 KB)
│   │   │   ├── Dockerfile                    ← Backend Docker image
│   │   │   └── test_stage[1-7]_*.py          ← Stage test suites
│   │   ├── frontend\                         ← React/TypeScript/Vite
│   │   │   ├── src\
│   │   │   │   ├── animations\               ← GSAP animations
│   │   │   │   ├── app\                      ← App.tsx, router.tsx
│   │   │   │   ├── assets\                   ← Static assets
│   │   │   │   ├── components\               ← UI components
│   │   │   │   │   ├── 3d\                   ← WebGPU/Three.js components
│   │   │   │   │   ├── common\               ← Shared components
│   │   │   │   │   └── layout\               ← Layout (Navbar, Sidebar, etc.)
│   │   │   │   ├── contexts\                 ← React contexts
│   │   │   │   ├── data\                     ← Static data
│   │   │   │   ├── hooks\                    ← Custom hooks
│   │   │   │   ├── i18n\                     ← Internationalization
│   │   │   │   ├── pages\                    ← All pages
│   │   │   │   │   ├── analysis\             ← Media & threat analysis
│   │   │   │   │   ├── auth\                 ← Login, signup
│   │   │   │   │   ├── cases\                ← Case workspace
│   │   │   │   │   ├── complaints\           ← Complaint filing
│   │   │   │   │   ├── dashboard\            ← Main dashboard
│   │   │   │   │   ├── evidence\             ← Evidence vault
│   │   │   │   │   ├── forensics\            ← Forensic analysis
│   │   │   │   │   ├── incidents\            ← Incident management
│   │   │   │   │   ├── knowledge\            ← Knowledge hub
│   │   │   │   │   ├── landing\              ← Landing page
│   │   │   │   │   ├── reporting\            ← Reporting assistant
│   │   │   │   │   ├── settings\             ← Privacy settings
│   │   │   │   │   └── trust\                ← Trust center
│   │   │   │   ├── services\api\             ← API client & mock data
│   │   │   │   ├── tests\                    ← 17 test suites (58 tests)
│   │   │   │   ├── types\                    ← TypeScript types
│   │   │   │   └── utils\                    ← Utility functions
│   │   │   ├── public\                       ← Static public assets
│   │   │   ├── node_modules\                 ← Installed npm packages
│   │   │   ├── package.json
│   │   │   ├── package-lock.json
│   │   │   ├── Dockerfile
│   │   │   ├── nginx.conf
│   │   │   ├── vite.config.ts
│   │   │   └── tailwind.config.js
│   │   ├── models\                           ← AI model weights
│   │   │   ├── effort_clip_l14_genimage.pth  ← 1.21 GB (CLIP ViT-L/14)
│   │   │   ├── xception_best.pth            ← 87.8 MB (Xception)
│   │   │   └── README.md
│   │   ├── docs\                             ← 36 project documentation files
│   │   │   ├── 01-16 (project docs)
│   │   │   ├── member-3\ (20 frontend docs)
│   │   │   ├── releases\
│   │   │   └── workflows\
│   │   ├── reports\final-project-audit\      ← Audit evidence & reports
│   │   ├── holographic-card\                 ← WebGPU holographic card
│   │   ├── spiral-galaxy\                    ← WebGPU galaxy animation
│   │   ├── triangle-led-front\               ← WebGPU LED triangle
│   │   ├── zsure_reference\                  ← Reference design assets
│   │   ├── nginx\                            ← Nginx proxy config
│   │   ├── SAFEHER_STAGE1_REPORT\            ← Stage 1 implementation report
│   │   ├── SAFEHER_STAGE2_REPORT\            ← Stage 2 implementation report
│   │   ├── SAFEHER_STAGE3_REPORT\            ← Stage 3 implementation report
│   │   ├── SAFEHER_STAGE4_REPORT\            ← Stage 4 implementation report
│   │   ├── SAFEHER_STAGE5_REPORT\            ← Stage 5 implementation report
│   │   ├── SAFEHER_STAGE6_STAGE7_REPORT\     ← Stage 6-7 implementation report
│   │   ├── SAFEHER_IMPLEMENTATION_REPORT\    ← Initial implementation report
│   │   ├── SAFEHER_PRETRAINED_AI_REPORT\     ← AI model report
│   │   ├── SAFEHER_MULTILINGUAL_DATASET\     ← Multilingual NLP dataset
│   │   ├── C2PA_LICENSE_COMPLIANCE.md
│   │   ├── MODEL_PROVENANCE.md
│   │   ├── THIRD_PARTY_NOTICES.md
│   │   ├── FORENSIC_LICENSE_COMPLIANCE.md
│   │   ├── FORENSIC_MODEL_PROVENANCE.md
│   │   ├── SAFEHER_PRETRAINED_MODEL_CATALOG.md
│   │   ├── DEPLOYMENT.md
│   │   ├── README.md
│   │   ├── .gitignore
│   │   └── docker-compose.prod.yml
│   │
│   ├── complete_requirements.txt             ← Combined requirements reference
│   ├── master_blueprint.txt                  ← Project blueprint
│   ├── team_work_distribution.txt            ← Team assignments
│   ├── tech_adaptation.txt                   ← Tech adaptation notes
│   ├── SafeHER_WIE_CODE_Abstract_and_PPT_Content.docx
│   ├── Markdown to PDF (5).pdf               ← Exported documents
│   ├── Markdown to PDF (6).pdf
│   ├── Markdown to PDF (7).pdf
│   ├── Markdown to PDF (9).pdf
│   ├── SafeHER (2).zip                       ← Project archive (112 MB)
│   └── SafeHER.zip                           ← Small archive (5.6 KB)
│
├── SafeHER-Research\                         ← RESEARCH REFERENCES (11 repos)
│   ├── c2pa-python\                          ← C2PA SDK
│   ├── CipherVault\                          ← Encryption vault reference
│   ├── DeepfakeBench\                        ← Deepfake detection benchmark
│   ├── DEMS-DIGITAL_EVIDENCE_MANAGEMENT_SYSTEM\
│   ├── Effort-AIGI-Detection\                ← AI image detection
│   ├── ForensicHub\                          ← Forensic analysis
│   ├── Guardify\                             ← Security platform
│   ├── iris-web\                             ← Incident response
│   ├── NIRBHAYA\                             ← Women's safety reference
│   ├── retinaface\                           ← Face detection model
│   └── timesketch\                           ← Timeline analysis
│
├── SAFEHER-AUDIT-REPORTS\                    ← CONSOLIDATED AUDIT REPORTS
│   ├── DEEP-AUDIT\                           ← 9 files
│   ├── FINAL-7-STAGE-AUDIT\                  ← 10 files
│   ├── REMEDIATION-FINAL-REPORT\             ← 12 files
│   └── USER-FRIENDLINESS\                    ← 6 files
│
├── SAFEHER-BACKUPS\                          ← RECOVERY POINTS
│   ├── STAGE0-BASELINE\                      ← Full backup + baseline reports
│   │   ├── BACKUP_2026-11-27_0047\
│   │   │   ├── git_recovery\                 ← (bundle quarantined — duplicate)
│   │   │   └── project_filesystem\           ← Full filesystem snapshot
│   │   └── *.md                              ← 9 baseline reports
│   └── REMEDIATION-BACKUP\                   ← Pre-remediation snapshot
│       └── BACKUP_PRE_REMEDIATION_2026-11-27\
│           ├── repo_history.bundle           ← Git bundle (16.5 MB)
│           └── source_snapshot\              ← Full source snapshot
│
├── SAFEHER-DOCUMENTATION\                    ← (Reserved for standalone docs)
│
├── SAFEHER_DUPLICATE_QUARANTINE\             ← QUARANTINED DUPLICATES
│   └── CLEANUP_2026-11-27_0952\
│       ├── DOCS_FROM_ROOT\                   ← 3 duplicate doc files
│       ├── STAGE_REPORTS_FROM_ROOT\          ← 4 duplicate stage report folders
│       ├── GIT_BUNDLE_DUPLICATE\             ← 1 duplicate git bundle
│       ├── PYTEST_CACHE_ROOT\                ← 1 orphaned pytest cache
│       └── STAGE0_NODE_MODULES\              ← 1 redundant node_modules (~404 MB)
│
└── SAFEHER_PROJECT_CLEANUP_REPORT\           ← THIS CLEANUP REPORT SET
    ├── MASTER_PROJECT_INVENTORY.md
    ├── DUPLICATE_FILE_REPORT.csv
    ├── DUPLICATE_FOLDER_REPORT.csv
    ├── REPOSITORY_COMPARISON.md
    ├── FINAL_WORKSPACE_STRUCTURE.md
    ├── PROTECTED_FILES_AND_BACKUPS.md
    ├── QUARANTINE_MANIFEST.csv
    ├── POST_CLEANUP_TEST_REPORT.md
    ├── CLEANUP_SUMMARY.md
    └── FINAL_PROJECT_STATUS.md
```
