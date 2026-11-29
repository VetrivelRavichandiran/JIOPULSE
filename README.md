# JIOPULSE — Unified Platform

Network experience intelligence platform combining a FastAPI backend with a React SPA frontend. This unified project replaces the original Base44 SDK integration with a direct REST API client.

## Architecture

- **Backend**: FastAPI + SQLAlchemy + SQLite, REST API at `/api/v1`
- **Frontend**: React 19 + TanStack Router + Vite SPA, served on port 5173
- **Auth**: JWT-based authentication (PyJWT + bcrypt)

## Quick Start

### Prerequisites

- Python 3.10+
- Node.js 20+ (Node 22 recommended for the included Vite toolchain)

### Backend

```bash
cd backend
pip3 install -r requirements.txt
# Optional local-only demo accounts: python3 scripts/seed_demo.py
python3 -m uvicorn app.main:app --host 0.0.0.0 --port 8000
```

Backend runs at `http://localhost:8000`. API docs at `http://localhost:8000/docs`.

### Frontend

```bash
cd frontend
npm ci
npm run dev -- --host 0.0.0.0
```

Frontend runs at `http://localhost:5173` and proxies `/api` requests to the backend on `127.0.0.1:8000`. For another device on the same network, open `http://<server-LAN-IP>:5173` (both processes must run on the **server**). The browser calls same-origin `/api/v1` and `/api/net`; **do not set `VITE_API_URL` to localhost for remote visitors**. If the backend is on a different machine, set `API_PROXY_TARGET=http://<backend-address>:8000` before starting Vite. `npm run preview` also proxies `/api` for local evaluation, but it is not a production server. Use a single-origin reverse proxy forwarding both `/api/v1` and `/api/net` in production. Alternatively, host the API at a public HTTPS origin, set `VITE_API_URL` to its complete `/api/v1` base before building, configure `BACKEND_CORS_ORIGINS` to the exact frontend origin, and separately proxy `/api/net` on the frontend origin. HTTPS is required for safe remote credentials and browser geolocation.

### Production Build

```bash
cd frontend
npm run build    # outputs to dist/
npm run preview  # preview the production build
```

## Demo accounts

The optional `scripts/seed_demo.py` command creates demo accounts with known credentials. **The local `backend/jiopulse.db` in this working directory already contains those accounts**; never deploy or distribute that database. Run `cd backend && python3 scripts/check_release.py --database /absolute/path/to/candidate.db` to detect these known identities without changing the database; a pass is not a security certification. Do **not** run the seeder on a public deployment. Register a fresh account for actual use, and never publish a demo admin account. Release ZIPs must exclude all databases and environment secrets.

## Project Structure

```
JIOPULSE_UNIFIED/
├── backend/                # FastAPI backend
│   ├── app/
│   │   ├── api/            # REST endpoints
│   │   ├── core/           # security, config, deps
│   │   ├── database/       # models, connection
│   │   ├── services/       # diagnosis engine, quality scoring
│   │   └── main.py         # app entry point
│   ├── scripts/
│   │   └── seed_demo.py    # demo data seeder
│   └── requirements.txt
├── frontend/               # React frontend
│   ├── src/
│   │   ├── api/            # REST client modules
│   │   ├── components/     # UI components
│   │   ├── lib/            # utilities, hooks, data
│   │   ├── routes/         # TanStack Router routes
│   │   └── main.jsx        # app entry
│   ├── index.html
│   ├── vite.config.js
│   └── package.json
└── README.md
```

## API Endpoints

| Method | Path                     | Description              |
|--------|--------------------------|--------------------------|
| POST   | /api/v1/auth/register    | Register a new user      |
| POST   | /api/v1/auth/login       | Login (returns JWT)      |
| GET    | /api/v1/auth/me          | Current user profile     |
| GET    | /api/v1/network-tests    | List network tests       |
| POST   | /api/v1/network-tests    | Create a network test    |
| GET    | /api/v1/network-tests/latest | Latest test result   |
| GET    | /api/v1/analytics/history | Paginated private real-test history (`limit`, `offset`, optional `days`) |
| GET    | /api/v1/analytics/summary, /trends, /area-comparison | Real-only per-user statistics; comparison groups ISP/server labels, not geographic areas |
| POST   | /api/v1/diagnosis        | Generate a diagnosis     |
| GET    | /api/v1/community/reports| List approved/resolved community reports   |
| POST   | /api/v1/community/reports| Submit a report for moderation |
| POST   | /api/v1/reports/generate | Save a diagnostic report snapshot for one of your tests |
| GET    | /api/v1/reports, /reports/{id} | List/read your saved snapshots |
| POST   | /api/v1/support/complaint | Log a private in-app case, not an operator complaint |
| GET    | /api/v1/support/complaints | List your private cases and statuses |
| GET    | /api/v1/admin/stats      | Admin statistics         |
| GET, PUT | /api/v1/admin/reports, /admin/reports/{id} | Admin moderation queue and decision |
| GET, PUT | /api/v1/admin/cases, /admin/cases/{id} | Admin case queue and status update |
| GET    | /api/net/ping            | Speed test ping endpoint |
| GET    | /api/net/download        | Speed test download      |
| POST   | /api/net/upload          | Speed test upload        |

## Release acceptance (Step 6 — not signed off)

The [Step 6 acceptance record](docs/STEP6_RELEASE_ACCEPTANCE.md) is **open/HOLD**: it specifies evidence required for deployed HTTPS staging, manual keyboard and screen-reader review, real Wi-Fi/mobile browser probes, shared traffic/byte-limit and failure drills, SMTP/alerts, PostgreSQL migration and isolated backup restore. No such staging pass or production promotion is established by this repository. Use [deployment blockers](docs/DEPLOYMENT_BLOCKERS.md), [Step 4 workflow acceptance](docs/STEP4_ACCEPTANCE.md), and [Stage 5 operations](docs/STAGE5_OPERATIONS.md) together with that record; local/CI tests and sample configs do not certify a live release. An authorized release owner must record observed pass/fail evidence and resolve blockers before promotion.

## Notes

- The speed test measures the browser-to-configured-API-server path, **not ISP line speed**. If the API runs on the same computer or LAN, its throughput can be much higher than the internet connection. Host a capable remote server if you need internet-path measurements. Results vary with server load and proxy buffering; failed measurements are not saved as valid results. Browsers cannot measure true packet loss.
- Demo data is labelled and excluded from measured analytics; community submissions require moderation. Test provenance is server-assigned (demo rows can only come from seeding), but browser-submitted metrics remain self-reported and cannot be independently certified by this API. Public approved reports include coarse coordinates and descriptions; cluster suppression does not anonymize individual reports.
- Same-origin `/api` needs no CORS. For a separately hosted API, configure exact origins in `backend/.env` using `backend/env.example`; wildcard origins are rejected. Set `APP_ENV=production` and a unique random `SECRET_KEY` of at least 32 characters for deployment. Public deployment additionally requires HTTPS, reverse-proxy rate/bandwidth limits on `/api/net`, monitoring, and a schema migration strategy. Development startup `create_all` does not upgrade tables; production startup does not create them. An example reverse-proxy configuration is included, but migrations and monitoring are not.
- Tests: `cd backend && python3 -m unittest discover -s tests -v`; `cd frontend && node --test src/api/*.test.js src/lib/*.test.js && npx eslint src --quiet && npm run build`. These are API and Node-level regression tests, not a deployed HTTPS browser end-to-end suite; complete a staging/browser acceptance test before launch.
- Phase 2 schema rollout: a **new** development database gets the report linkage columns through `create_all`; for an **existing PostgreSQL** database, review/back up and apply `backend/migrations/phase2_report_links.sql` once before deploying the new API. That script covers only the two new report-link columns; it is not a general migration/rollback or backup framework. Existing SQLite databases also need a reviewed schema upgrade or fresh disposable database; `create_all` will not alter an existing table. The readiness check only validates connectivity, not schema compatibility.
- JioCare private cases are synchronized to this app's backend per account; they are **not** submitted to Jio or assigned an operator reference. Previous browser-only notes are not imported automatically. Real-test diagnostic reports with diagnosis are saved as server snapshots and can be re-downloaded from those stored facts. PDFs without diagnosis and demo PDFs remain local-only; optional community context is added to a PDF, not its saved report snapshot. Community reports are queued for admin review and public views show only approved/resolved reports, with optional separately labelled simulated data. Public map clusters require at least three visible reports in a coarse cell; filters and count summaries describe the visible, capped feed, not an unrestricted all-time population. The diagnosis is rules-based, not an AI medical/operator assessment. Password-reset email delivery is **not configured**; those endpoints return a clear unavailable error rather than falsely claiming to send mail.

## Phase 1 deployment packaging (example; not a deployed service)

`deploy/nginx.conf.example` is a single-origin Nginx HTTPS example: `/api/v1/` and `/api/net/` forward to FastAPI on `127.0.0.1:8000` without rewriting paths; other `/api/` requests return 404; SPA routes fall back to `index.html`. It provides basic rate, concurrency, upload, and download-throughput limits for public speed probes. The download-throughput cap deliberately limits measured speeds; tune or replace it with capacity-based controls before relying on speed results. Per-IP limits also affect users sharing an address (e.g. carrier NAT). These limits are not a substitute for monitoring, network-level bandwidth controls, or production capacity planning. No Docker runtime/build or live deployment is provided or claimed.

Example host preparation (replace all sample paths, hostname and service management to match your host):

1. Provision a Linux host with Python 3.10+, Node.js 20+ (Node 22 recommended), Nginx, persistent storage, DNS A/AAAA for your hostname, and ports 80/443 open. **Provision a valid TLS certificate and private key before enabling the HTTPS example** (e.g. ACME after DNS and port-80 challenge access are ready); keep the private key restricted and arrange automatic renewal. Do not activate the sample with placeholder paths or an unissued certificate. If the certificate tool manages port 80, coordinate its challenge/redirect configuration with the HTTP server block.
2. Install pinned frontend dependencies and build the SPA: `cd frontend && npm ci && npm run build`. The output is `frontend/dist`; deploy it to the Nginx `root` shown in the example (`/srv/jiopulse/frontend/dist`) or edit that root to the absolute path of your build. Ensure the Nginx user can read the files. Leave `VITE_API_URL` **unset** when building for this same-origin setup; Vite embeds build-time variables in public assets, so never put secrets in `VITE_*` values.
3. Use a dedicated Python virtual environment and install backend dependencies (`cd backend && python3 -m venv .venv && .venv/bin/pip install -r requirements.txt`). Configure `backend/.env` from `backend/env.example` or supply equivalent environment variables: set `APP_ENV=production`, a **unique, randomly generated** `SECRET_KEY` of at least 32 characters, a PostgreSQL `DATABASE_URL` with its own restricted database user, and `BACKEND_CORS_ORIGINS=` for same-origin access. Protect `.env` (e.g. `chmod 600 backend/.env`); never commit it. Install the PostgreSQL driver separately for your selected SQLAlchemy URL scheme (for example `psycopg[binary]` with `postgresql+psycopg://…`), and provision the schema before starting the app. There is **no migration system yet**, so this example is not a turn-key production deployment. The SQLite default is only for local development; do not ship or reuse `backend/jiopulse.db`.
4. Run the API from `backend/` with its virtualenv, for example `.venv/bin/python -m uvicorn app.main:app --host 127.0.0.1 --port 8000`; supervise it with your host's service manager, restricted service account, restart policy and log collection. Do not use the Vite dev/preview server as the public frontend. Install the example Nginx config only after updating `server_name`, certificate paths and `root`; validate with `nginx -t` before reloading Nginx. Keep API port 8000 private, allowing external traffic only through HTTPS.
5. Verify on your own host after setup: request `https://YOUR_HOST/api/net/ping` (expect `pong`), check an API route such as `https://YOUR_HOST/api/v1/auth/me` (an unauthenticated status is expected), and load a nested SPA URL on refresh. Probe backend `/ready` from the private host (do not expose it in this Nginx example); it must return 200 after schema provisioning and 503 when database connectivity fails. Confirm responses are served via HTTPS and `/api/...` never returns `index.html`. Exercise registration, a real browser test, explicit save, history, diagnosis, and PDF export on staging. These are instructions, not claims that the deployment was performed.

**Data and rollout safety:** Never run `backend/scripts/seed_demo.py` on a public or production database: it creates known demo credentials. Development startup calls SQLAlchemy `create_all`; production startup deliberately does not. Neither mode migrates existing tables. No migration framework or tested upgrade/rollback process is included. Before deploying, provision and version the schema and test upgrades and restores against staging backups. Review registration, public community data, proxy limits, monitoring and backups for your specific threat model before public exposure.
