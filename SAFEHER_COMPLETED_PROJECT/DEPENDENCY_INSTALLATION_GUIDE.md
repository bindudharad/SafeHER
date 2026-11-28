# SafeHER Dependency Installation & Developer Setup Guide

## 1. Backend (Python 3.10 / 3.11)
```powershell
cd C:\Projects\SafeHER\VSB\SafeHER\backend
python -m pip install --upgrade pip
pip install -r requirements.txt
uvicorn app:app --reload --port 8000
```

## 2. Frontend (Node.js 20+)
```powershell
cd C:\Projects\SafeHER\VSB\SafeHER\frontend
npm ci
npm run dev
```

## 3. Running Tests & Checks
```powershell
# Backend
cd C:\Projects\SafeHER\VSB\SafeHER\backend
python -m flake8 . --count --select=E9,F63,F7,F82 --show-source --statistics
python -m bandit -r . -lll -x ./test_*,./conftest.py
python -m pytest -p no:asyncio -q

# Frontend
cd C:\Projects\SafeHER\VSB\SafeHER\frontend
npx tsc --noEmit
npm test -- --run
npm run build
```
