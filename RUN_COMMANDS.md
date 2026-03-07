# BuildWise Run Commands

Run all commands from the repo root: `d:\buildwise\buildwise`.

## 1) One-time setup

```powershell
npm install
python -m venv venv
.\venv\Scripts\python.exe -m pip install -r backend\requirements.txt
```

## 2) Configure AI providers (`.env`)

Set these values before starting backend:

```env
# Gemini
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=gemini-1.5-flash
```

## 3) Start backend (Terminal 1)

```powershell
.\venv\Scripts\python.exe -m uvicorn backend.main:app --host 127.0.0.1 --port 8001 --reload
```

## 4) Start frontend (Terminal 2)

```powershell
npm run dev
```

Frontend URL: `http://127.0.0.1:5175/buildwise`  
Backend health: `http://127.0.0.1:8001/health`  
Gemini health: `http://127.0.0.1:8001/health/gemini`

## 5) Keep it running

Keep both terminals open. If you close a terminal, that service stops.

## 6) Optional background start (PowerShell)

```powershell
New-Item -ItemType Directory -Force .runlogs | Out-Null
$ts = Get-Date -Format 'yyyyMMdd-HHmmss'

Start-Process -FilePath ".\venv\Scripts\python.exe" `
  -ArgumentList "-m uvicorn backend.main:app --host 127.0.0.1 --port 8001 --reload" `
  -RedirectStandardOutput ".runlogs\backend-$ts.out.log" `
  -RedirectStandardError ".runlogs\backend-$ts.err.log"

Start-Process -FilePath "cmd.exe" `
  -ArgumentList "/c npm run dev" `
  -RedirectStandardOutput ".runlogs\frontend-$ts.out.log" `
  -RedirectStandardError ".runlogs\frontend-$ts.err.log"
```

## 7) Verify services

```powershell
Invoke-RestMethod http://127.0.0.1:8001/
Invoke-RestMethod http://127.0.0.1:8001/health
Invoke-RestMethod http://127.0.0.1:8001/health/gemini
```

## 8) Stop both services

```powershell
Get-NetTCPConnection -State Listen -ErrorAction SilentlyContinue |
  Where-Object { $_.LocalPort -in 5175,8001 } |
  Select-Object -ExpandProperty OwningProcess -Unique |
  ForEach-Object { Stop-Process -Id $_ -Force }
```
