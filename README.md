## G-Tewa Astrology Platform

Modern FastAPI backend refactor of the legacy Tkinter astrology application, targeting Python 3.11 with a cloud-first deployment model (Render + Vercel).

### Project Layout

- `app/`
  - `api/` – HTTP routers (`health`, `astrology`, `fortune`)
  - `core/` – configuration and database helpers
  - `db/` – synchronous SQLAlchemy session helpers (for scripts/migrations)
  - `services/` – business logic facade that wraps the legacy `calculations` module
  - `schemas/` – Pydantic request/response models
  - `models/` – placeholder for future ORM models
- `calculations.py` – existing computation engine pending service refactor
- `ephe/` – Swiss Ephemeris data files required by `pyswisseph`

### Local Setup (Python 3.11)

```powershell
cd D:\git\g-tewa
& "C:\Program Files\Python311\python.exe" -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install --upgrade pip
pip install -r requirements.txt
```

Create an `.env` file (next to `requirements.txt`) with local defaults:

```env
ENVIRONMENT=local
DEBUG=true
API_PREFIX=/api
DATABASE_URL=sqlite+aiosqlite:///./app.db
#SYNC_DATABASE_URL=sqlite:///./app.db
BACKEND_CORS_ORIGINS=["http://localhost:3000","http://127.0.0.1:3000","http://localhost:5173","http://127.0.0.1:5173"]
SWISSEPH_EPHE_PATH=./ephe
DOCS_ENABLED=true
```

Launch the API with auto-reload:

```powershell
uvicorn app.main:app --reload
```

or launch both services with the helper:

```powershell
.\start.bat
```

Interactive docs: `http://127.0.0.1:8000/docs`

### Local Database Options

- **SQLite (default):** zero-config, stored as `app.db` in the project root.
- **PostgreSQL (optional):** set `DATABASE_URL=postgresql+asyncpg://postgres:postgres@localhost:5432/gtewa`
  - Quick container: `docker run --name gtewa-postgres -e POSTGRES_PASSWORD=postgres -p 5432:5432 -d postgres:16`
- Alembic migrations will be added once ORM models are defined.
- Ensure the `aiosqlite` package is installed (`pip install aiosqlite`) so the async SQLite driver is available.
- Web crawling helpers use `requests`, `beautifulsoup4`, and `feedparser`; these are installed via `requirements.txt`.
- The fortune service supports additional RSS feeds (Thai PBS, Matichon, Manager, Bangkok Post, Khaosod, Sanook, Post Today) and now scrapes DailyNews / ThaiRath local pages directly (HTML selectors configurable in `app/services/fortune_service.py`; respect robots.txt / usage terms).

### Database Schema

The backend manages a consent/profile table that links user identity, horoscope metadata, and supporter entitlements.

| column          | type        | notes                                                                 |
|-----------------|-------------|-----------------------------------------------------------------------|
| `id`            | integer PK  | Auto-increment                                                       |
| `first_name`    | text        | Thai/English supported                                               |
| `last_name`     | text        |                                                                       |
| `email`         | text        | Acts as unique key together with name                                |
| `phone`         | text        | Optional contact reference                                           |
| `birth_date`    | date        | Always stored in Gregorian calendar (พ.ศ. จะถูกแปลงก่อนบันทึก)        |
| `birth_time`    | time null   | Defaults to 00:00 when userไม่ระบุเวลาเกิด                           |
| `birth_place`   | text        | Province name or free-form when “อื่นๆ” ถูกเลือก                     |
| `sponsor_code`  | text null   | 5-digit supporter / premium identifier                               |
| `sponsor_start` | date null   | Reserved for supporter entitlement start (ไม่แสดงใน UI)                |
| `sponsor_end`   | date null   | Reserved for supporter entitlement end (ไม่แสดงใน UI)                  |
| `created_at`    | timestamp   | UTC                                                                   |
| `updated_at`    | timestamp   | UTC, auto-updated                                                    |

The table (`user_profiles`) is created automatically during application startup. Once additional models are introduced,
use Alembic migrations to version schema changes.

### Frontend (Vite + React)

```powershell
cd D:\git\g-tewa\frontend
copy .env.local.example .env.local
npm install
npm run dev
```

The dev server runs on `http://127.0.0.1:5173` and talks to the backend via `VITE_API_BASE_URL`. Update that variable when pointing at Render.

### Cloud Deployment Plan

- **Backend (Render)**
  - Web Service (Python) running `uvicorn app.main:app --host 0.0.0.0 --port 10000`
  - Env vars: `ENVIRONMENT=production`, `DEBUG=false`, `DATABASE_URL`, `SYNC_DATABASE_URL`, `BACKEND_CORS_ORIGINS=https://<your-vercel-app>.vercel.app`, `SWISSEPH_EPHE_PATH=/opt/render/project/src/ephe`
  - Commit the `ephe/` directory or download it in a Render build script

- **Database (Render Postgres)**
  - Provision a managed instance and paste credentials into backend env vars
  - Run migrations via Render jobs or local tunnel once ORM models exist

- **Frontend (Vercel)**
  - Deploy the Vite app from `frontend/`
  - Define `VITE_API_BASE_URL=https://<render-backend>.onrender.com/api`
  - Ensure the backend CORS list includes the Vercel origin

### API Surface (current placeholders)

- `GET /api/health` – heartbeat
- `POST /api/astrology/natal` – natal chart report (requires `calculations` engine)
- `POST /api/astrology/transits/western` – western transit analysis
- `POST /api/astrology/transits/chinese` – Chinese almanac snippet
- `POST /api/astrology/transits/monthly` – monthly forecast (placeholder)
- `POST /api/astrology/synastry` – synastry comparison
- `POST /api/astrology/composite` – composite report
- `POST /api/astrology/solar-arc` – Solar Arc summary (placeholder)
- `POST /api/astrology/life-graph` – Thai life graph (placeholder)
- `GET /api/fortune/number-now` – prototype lucky-number aggregation from 7-day Thai news (scraper + NLP heuristics)

### Roadmap

- Gradually refactor `calculations.py` into typed service classes.
- Define ORM models and add Alembic migrations targeting PostgreSQL.
- Implement authentication/rate limiting as requirements emerge.
- Scaffold the Next.js 
frontend (`web-app/frontend`) and integrate with the API.
