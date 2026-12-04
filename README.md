# Northbound

Northbound is a small job aggregator. A FastAPI backend pulls listings from three public job APIs that need no key. It cleans each listing into one common shape and stores it in PostgreSQL, deduplicated per source, and marks a listing inactive once it has been missing from its feed for a week. A React 19 and TypeScript frontend lets you search the listings and filter them by contract type, work mode, department, country, seniority and whether a salary is published.

Correction to the earlier README: it described Northbound as a board for 'senior design and engineering roles at European studios'. The code does not do that. The feeds are general remote and tech job feeds (see Data sources). The code does not filter by seniority, region or employer type when it fetches listings. Seniority and department are worked out later from keywords and offered as filters.

## Key features

- **Fetching from 3 sources** (`backend/sources.py`):
  - Each source has its own fetcher, with a retry, HTML stripping and normalisation of contract type and department.
  - In `refresh_all()`, one failing source is reported in the results without stopping the others.
- **Storage with deduplication and expiry** (`backend/db.py`):
  - A unique key on `(source, ext_id)` means an upsert either inserts a new listing or refreshes `last_seen` on an existing one.
  - `expire_missing()` marks a listing inactive only after it has been off its feed for `GRACE_DAYS = 7`.
- **Derived fields** (`derive_country`, `derive_work`, `derive_level`, `backfill_derived` in `backend/db.py`): country, work mode (Remote, Hybrid or On-site) and level (Junior, Mid, Senior or Lead), worked out from the location, title and description.
- **Search and filters** (`db.query`, `GET /api/jobs`):
  - Keyword search: every word must match the title, company, location or tags. Matching is case-insensitive and uses `LIKE` with parameterised SQL.
  - Filters for type, work mode, department, country and level, plus a salary-only toggle.
  - Pagination, from 10 to 200 results per page, with the newest listings first.
- **Filter counts** (`GET /api/filters`): returns the filter options that exist in the data, with a count for each.
- **Frontend** (`frontend/src/App.tsx`): a list of job rows that expand, a filter bar, a light or dark theme, an adjustable number of jobs per page and loading more results. Every listing links back to the original post.

## Data sources

| Source | Endpoint used | What it returns |
|---|---|---|
| Remotive | `remotive.com/api/remote-jobs?limit=50` | Up to 50 remote jobs from all categories |
| Arbeitnow | `arbeitnow.com/api/job-board-api` | Arbeitnow's public job board feed |
| Jobicy | `jobicy.com/api/v2/remote-jobs?count=50&industry=dev` | Up to 50 remote jobs in software development |

Department is assigned by keyword:
- Design: the title or description includes words such as 'design', 'ux' or 'brand'.
- Product: product manager or product owner titles.
- Engineering: everything else.

Salaries are shown as the source publishes them. Listings without one show 'Not listed'.

## Architecture

```
Remotive / Arbeitnow / Jobicy  --(POST /api/jobs/refresh)-->  sources.py  -->  db.py  -->  PostgreSQL (jobs table)
                                                                                   ^
React 19 SPA (Vite)  --  GET /api/jobs, /api/filters, /api/jobs/{id}  --  main.py (FastAPI)
```

When `frontend/dist` exists, the backend also serves the built frontend at `/`.

## Tech stack (as used in the code)

- **Backend**: Python 3.12+, FastAPI, uvicorn, psycopg 3, PostgreSQL 16. It uses raw SQL with no ORM, and creates the schema in code (`db.init()`).
- **Frontend**: React 19, TypeScript, Vite 6, lucide-react, plain CSS.

## Verified numbers

| Item | Count |
|---|---|
| API endpoints | 4 (`GET /api/jobs`, `GET /api/filters`, `GET /api/jobs/{job_id}`, `POST /api/jobs/refresh`), plus the route that serves the static index |
| Database tables | 1 (`jobs`) |
| External data sources | 3 |
| Frontend pages | 1 (a single-page job list) |
| Automated tests | 0 |
| Lines of code | About 1,200 (backend 536, frontend `src` 671) |

## Setup and running locally

Backend (Python 3.12+, PostgreSQL 16 on localhost):

    cd backend
    python3 -m venv .venv
    .venv/bin/pip install -r requirements.txt
    # set PGHOST, PGPORT, PGUSER, PGDATABASE and PGPASSWORD in backend/.env
    .venv/bin/uvicorn main:app --port 8734

The `jobs` table is created on startup. To load listings, call `POST /api/jobs/refresh` once:

    curl -X POST http://127.0.0.1:8734/api/jobs/refresh

Frontend (Node 22+):

    cd frontend
    npm install
    npm run dev        # dev server on 5173, proxies /api to the backend
    npm run build      # production build in dist/, served by the backend

If the table is empty on startup, the backend tries to seed it from `backend/jobs.json`. That file is not in the repository.

## Tests

There are no automated tests yet (see the roadmap).

## Deployment (as found)

- `frontend/vercel.json` is set up to host the frontend on Vercel. It rewrites `/api/*` to a temporary `trycloudflare.com` tunnel, so the backend was a local process exposed through a Cloudflare quick tunnel.
- Quick tunnel addresses change every time the tunnel restarts, so the hosted frontend only works while that tunnel is running.
- The PostgreSQL 16 database runs in a Docker container (`northbound-pg`) on a self-managed Ubuntu VPS, bound to localhost only (checked on the server, 4 December 2026).
- There is no CI workflow and no permanent backend host.

## Limitations and roadmap

- `POST /api/jobs/refresh` has no authentication, rate limit or scheduler. Anyone who can reach the API can start a refresh, and nothing runs it automatically. Planned: protect it with a secret or admin authentication, and run it on a schedule (cron or a background job).
- No tests. Planned: unit tests for the source normalisers and derivation helpers, and API tests for search and filters.
- CORS only allows `localhost:5173` and `127.0.0.1:5173`.
- Department, level and country come from keyword rules, so some listings will be misclassified.
- Each refresh only fetches the first page of each feed (50 items for Remotive and Jobicy).
- The deployment relies on a temporary tunnel. Planned: host the backend on a stable service and point `vercel.json` at it.
