# RakshaSafe — AI-Powered Women Safety and Disaster Emergency Response System

## 🔴 LIVE DEMO

| Service | Live URL |
| ------- | -------- |
| **Frontend (web app)** | https://rakshasafe-frontend.pages.dev |
| **Backend REST API** | https://rakshasafe-final-s4fsq.faable.link/api |
| **API health check** | https://rakshasafe-final-s4fsq.faable.link/api/health |

The frontend is served from Cloudflare Pages, the Node.js API from Faable, and
the API is connected to a live MongoDB database (health endpoint reports
`db.connected: true`).

RakshaSafe is a centralized, web-based Women Safety and Disaster Management
System. Users can raise a one-tap SOS with GPS location, view nearby hospitals
and police on a live map, and get an explainable 0–100 risk score. Administrators
monitor incidents on a live MongoDB dashboard, and responders work through
team-scoped assignments.

The repository contains the full working application: React frontend, Node.js
REST API, MongoDB persistence, and a Python FastAPI risk-explanation service.
The requirements baseline is at
[`documentation/REQUIREMENTS_BASELINE.md`](documentation/REQUIREMENTS_BASELINE.md).

## Repository layout

```
Raksha/
├── documentation/        # Final project documents + requirements baseline
├── frontend/             # React + TypeScript + Vite + Tailwind CSS web app
├── backend/              # Node.js + Express.js + MongoDB (Mongoose) REST API
├── ai-service/           # Python + FastAPI AI service (separate layer)
├── .gitignore
└── README.md
```

## Technology stack

| Layer          | Technology                                        |
| -------------- | ------------------------------------------------- |
| Frontend       | React.js, TypeScript, Vite, Tailwind CSS          |
| Backend        | Node.js, Express.js, REST API, TypeScript         |
| Database       | MongoDB, Mongoose ODM                             |
| Authentication | JWT, bcrypt (implemented)                          |
| AI service     | Python, FastAPI — rule-based `raksha-risk-v1`; Gemini explains only |
| Location       | Browser/Device Geolocation API                    |
| Maps           | OpenStreetMap + Leaflet (where configured)        |
| Communication  | In-app notifications (delivered); SMS/Email NOT_CONFIGURED |

## Prerequisites

- Node.js 20+ (LTS) and npm
- Python 3.12+
- MongoDB running locally (`mongodb://127.0.0.1:27017`) or a remote URI

## Running the application

### 1. Frontend (`frontend/`)

```bash
cd frontend
npm install
cp .env.example .env   # adjust if needed
npm run dev            # http://localhost:5173
```

### 2. Backend (`backend/`)

```bash
cd backend
npm install
cp .env.example .env
npm run dev            # http://localhost:5000  (health: /api/health)
```

### 3. AI service (`ai-service/`)

```bash
cd ai-service
python -m venv venv
venv\Scripts\activate          # Windows (POSIX: source venv/bin/activate)
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload  # http://localhost:8000  (docs: /docs)
```

### All-in-one (Windows PowerShell)

From the repository root:

```powershell
.\scripts\start-dev.ps1
```

Starts the AI service, backend, and frontend concurrently and shows a summary.

## Ports

| Service    | Port  | Notes                      |
| ---------- | ----- | -------------------------- |
| Frontend   | 5173  | Vite dev server            |
| Backend    | 5000  | Express REST API           |
| AI service | 8000  | FastAPI                    |

## Configuration

Each service reads a local `.env` file (see the respective `.env.example`).
The frontend dev server proxies `/api` → backend and `/ai` → AI service, so
same-origin URLs work out of the box in development.

## Status

The application is implemented and deployed:

- **Frontend** — React 19 + TypeScript + Vite + Tailwind 4 + Leaflet. Live at
  https://rakshasafe-frontend.pages.dev
- **Backend** — Node.js + Express REST API with JWT auth and MongoDB/Mongoose.
  Live at https://rakshasafe-final-s4fsq.faable.link/api
- **AI service** — Python + FastAPI. Deterministic `raksha-risk-v1` produces the
  0–100 score; Gemini only generates a human-readable explanation and never
  makes the decision.
- **Notifications** — in-app alerts are delivered; SMS and email channels are
  explicitly marked `NOT_CONFIGURED` rather than silently faked.
- **Testing** — 36 unit suites (127 checks), 67 integration cases, 101 live API
  cases across 27 modules, and 16 E2E journeys (15 passed, 1 documented layout
  defect).

See [`documentation/viva-preparation/`](documentation/viva-preparation/) for the
viva preparation guides and [`PROJECT_REFERENCE.md`](PROJECT_REFERENCE.md) for
the detailed project reference.