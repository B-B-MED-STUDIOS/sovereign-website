# BUILTBY M.E.D Studios — Sovereign Website
Multi-page sovereign systems studio website with live interactive demos
(EPIC Console, WORLDVIEW geospatial, S.A.G.E audit ledger, multi-LLM Sovereign Agent).

## Stack
- Frontend: React 19 + Tailwind CSS + CRACO + React Router
- Backend:  FastAPI (Python 3.11+) + Motor (MongoDB)
- LLM:      Emergent Universal Key (multi-provider: OpenAI, Anthropic, Gemini)

## Prerequisites
- Node.js 18+ and Yarn   (DO NOT use npm)
- Python 3.11+
- MongoDB 6+ running locally on mongodb://localhost:27017
  (macOS: `brew install mongodb-community && brew services start mongodb-community`)
  (Ubuntu: see https://www.mongodb.com/docs/manual/installation/)

## 1. Backend
```
cd backend
python3 -m venv .venv
source .venv/bin/activate         # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env              # then edit .env
# Put your Emergent Universal Key (sk-emergent-...) into EMERGENT_LLM_KEY
uvicorn server:app --host 0.0.0.0 --port 8001 --reload
```
Backend will be available at http://localhost:8001/api/

## 2. Frontend
```
cd frontend
yarn install
cp .env.example .env
yarn start
```
Frontend will be available at http://localhost:3000

## 3. Verify
Open http://localhost:3000 in your browser. Navigate to "Live Demos" — the
EPIC console, WORLDVIEW map, S.A.G.E audit ledger and Sovereign Agent chat
should all be live against your local backend.

## 4. Deploy to production
- Easiest:    Use Emergent's one-click Deploy from inside the workspace.
- Self-host:  Build with `yarn build` (frontend), serve the static files
              behind nginx/Caddy; run uvicorn behind gunicorn or systemd;
              point to a managed MongoDB (Atlas).

## File layout
backend/
  server.py            All /api/* endpoints
  requirements.txt
  .env                 (you create this from .env.example)

frontend/
  src/
    App.js             Router
    index.css          Theme + Tailwind config
    components/
      layout/          Navbar, Footer, Layout
      demos/           EpicConsole, Worldview, AuditLog, AgentChat
      ui-custom/       SectionHeader
      ui/              Shadcn primitives (Toaster etc.)
    pages/             Home, Founder, Platforms, Demos, Dossier, Pilot
    lib/               api.js (axios + MODELS), assets.js

## Customization quick-reference
- Colours / fonts:   frontend/tailwind.config.js + src/index.css (look for `bbm-` tokens)
- LLM models list:   frontend/src/lib/api.js  (MODELS array)
- Platform copy:     backend/server.py  -> /api/platforms route
- Pilot intake DB:   MongoDB collection `pilot_intake`
- Audit ledger:      backend/server.py  -> _build_audit_seed()
- Map nodes:         backend/server.py  -> /api/worldview/nodes
