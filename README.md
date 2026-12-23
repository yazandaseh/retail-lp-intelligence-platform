# Retail Loss Prevention Intelligence Platform

A full-stack portfolio project for tracking retail loss prevention incidents and
reviewing basic incident analytics in a web dashboard. A FastAPI backend stores
incidents in SQLite, scores each incident's risk when it is created, and serves
summary statistics; a React frontend provides the login screen, dashboard,
charts, and incident entry form.

> **Scope note:** This is a self-built portfolio/learning project, not a
> production system. It runs locally (directly or with Docker Compose) and uses
> a local SQLite database that is created empty at first run.

## Features

- **JWT authentication** — Register/login endpoints issue JSON Web Tokens
  (python-jose, HS256, 60-minute expiry) carrying the user's name and role.
  Passwords are hashed with bcrypt via passlib. All incident and stats
  endpoints require a valid token.
- **Role-gated incident creation** — Creating an incident requires the
  `admin` or `investigator` role, enforced with a FastAPI dependency
  (`require_roles`). Honest limitation: the register endpoint currently assigns
  every new account the default `investigator` role — there is no admin UI or
  endpoint for creating `admin`/`viewer` accounts.
- **Rule-based risk scoring** — Each incident is scored 0–100 when created,
  based on estimated loss (≥$1,000: +40, ≥$500: +25, ≥$100: +10), incident type
  (high-risk types such as Organized Retail Crime, Internal Theft, Fraud, and
  Repeat Shoplifting: +35; other types: +15), and repeat-offender status (+25).
  Scores are banded in the UI as Low (<40), Medium (40–69), and High (≥70).
- **Incident analytics dashboard** — Stat cards for total incidents, total
  estimated loss, open cases, and high-risk cases (risk score ≥ 70), plus
  Recharts bar charts showing incident-type distribution and loss & risk by
  merchandise category, and a risk-color-coded incident table.
- **Plain-text report export** — The dashboard can download a plain-text
  incident report (`incident_report.txt`) generated in the browser. (There is
  no PDF export.)

## Tech stack

- **Frontend:** React 18, Vite 5, Recharts 3, axios
- **Backend:** FastAPI, SQLAlchemy 2, SQLite, python-jose, passlib (bcrypt),
  uvicorn, pydantic
- **Packaging:** Docker + Docker Compose (backend on port 8000, frontend dev
  server on port 5173)

## Configuration

The backend reads one environment variable:

| Variable         | Purpose                                             |
| ---------------- | --------------------------------------------------- |
| `JWT_SECRET_KEY` | Secret used to sign JWTs. See `backend/.env.example`. |

If `JWT_SECRET_KEY` is not set, the backend falls back to a clearly marked
development-only placeholder. Always set a real secret outside local
development.

## Running it

### With Docker Compose

```sh
docker compose up --build
```

- Frontend: http://localhost:5173
- Backend API: http://localhost:8000 (interactive docs at `/docs`)

### Without Docker

Backend:

```sh
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
export JWT_SECRET_KEY="your-secret-here"
uvicorn app.main:app --reload --port 8000
```

Frontend (in a second terminal):

```sh
cd frontend
npm install
npm run dev
```

Then open http://localhost:5173, register an account, and log in. The SQLite
database file (`lp_intelligence.db`) is created automatically on first run.

## Project structure

```
.
├── docker-compose.yml
├── backend/
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── .env.example
│   └── app/
│       ├── main.py       # FastAPI app: /, POST/GET /incidents, GET /stats
│       ├── auth.py       # /register and /login routes
│       ├── security.py   # JWT creation/verification, bcrypt, role guard
│       ├── models.py     # SQLAlchemy models (Incident, User)
│       ├── schemas.py    # Pydantic request/response schemas
│       ├── database.py   # SQLite engine/session setup
│       └── risk.py       # Rule-based risk scoring
└── frontend/
    ├── Dockerfile
    ├── package.json
    └── src/
        ├── App.jsx       # Login, dashboard, charts, incident form/table
        └── main.jsx
```

## API summary

| Method | Route       | Auth                       | Description                          |
| ------ | ----------- | -------------------------- | ------------------------------------ |
| GET    | `/`         | None                       | Health/status message                |
| POST   | `/register` | None                       | Create an account (default role: investigator) |
| POST   | `/login`    | None                       | Log in and receive a JWT             |
| POST   | `/incidents`| JWT + admin/investigator   | Create an incident (risk score computed server-side) |
| GET    | `/incidents`| JWT                        | List incidents, newest first         |
| GET    | `/stats`    | JWT                        | Totals: incidents, loss, open cases, high-risk cases |
