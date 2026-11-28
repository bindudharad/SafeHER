# Release Readiness Checklist

- [x] Core application regression-tested (backend + frontend + live `uvicorn` RC startup)
- [x] Cloud KMS (`AwsKmsKeyProvider`) + legacy compatibility + migration script sandbox-verified
- [x] C2PA & RetinaFace verified with real outputs and limitations
- [x] TruFor (`trufor.pth.tar` + `IMDLBenCo`) real CPU inference + Side-by-Side UI verified
- [x] Multilingual NLP quantitatively evaluated (120 samples, 0.9750 lang ID, 1.0 binary F1)
- [x] Evidence graph, cases, and `tampering_analyses` FK persistence verified
- [x] Survivor safety, OTP verification, durable SMS worker & Twilio adapter sandbox-verified
- [x] `flake8` (0), `bandit -lll` (0 High), `npm audit --omit=dev` (0 critical), HSTS/CSP/CORS verified
- [x] Frontend `React.lazy()` bundle optimization (69.5% entry chunk reduction) verified
- [x] Git safety check (0 committed secrets, `.env`, `.key`, `.pem`, or `safeher.db`)
- [ ] Live AWS KMS CMK & IAM provisioning (**Pending Owner Action**)
- [ ] Live Twilio credentials & approved test number (**Pending Owner Action**)
- [ ] Live Docker host (`clamav/clamav:1.4`) & public domain ACME TLS (**Pending Owner Action**)
- [ ] Live volunteer human-usability sessions (**Pending Owner Action**)

## Proposed Clean Release Commit Commands (Do Not Auto-Push)
```powershell
cd C:\Projects\SafeHER\VSB\SafeHER
git status -sb
git add backend/ frontend/ caddy/ docker-compose.prod.yml .env.example
git commit -m "feat: complete SafeHER Cloud KMS, TruFor IMDL, Twilio SMS worker, Caddy TLS, ClamAV, and React.lazy optimization"
```
