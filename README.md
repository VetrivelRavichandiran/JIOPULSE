::: {align="center"}
# JioPulse

### Network Experience Intelligence Platform

**Measure. Diagnose. Understand. Improve.**

A unified web platform for browser-to-server network testing, personal
performance analytics, rule-based diagnostics, and moderated community
network reports.

[![React](https://img.shields.io/badge/Frontend-React_19-149eca?logo=react&logoColor=white)](https://react.dev/)
[![FastAPI](https://img.shields.io/badge/Backend-FastAPI-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Vite](https://img.shields.io/badge/Build-Vite-646CFF?logo=vite&logoColor=white)](https://vite.dev/)
[![API](https://img.shields.io/badge/API-REST%20%2F%20JSON-64748b)](#api-overview)
:::

------------------------------------------------------------------------

> **What JioPulse does:** It brings individual network measurements,
> understandable diagnostic guidance, historical trends, and
> community-submitted connectivity reports into one interface. It is
> designed to help users explore their network experience---not to
> certify ISP performance or represent an official telecom-operator
> support channel.

## At a glance

  -----------------------------------------------------------------------
  Capability                          What it provides
  ----------------------------------- -----------------------------------
  Network testing                     Browser-based ping, download, and
                                      upload probes against the
                                      configured API server

  Personal analytics                  Private real-test history,
                                      summaries, trends, and
                                      ISP/server-label comparisons

  Diagnostics                         Rule-based interpretation of saved
                                      test measurements

  Community intelligence              Moderated reports with coarse
                                      location context and map
                                      visualisation

  Report snapshots                    Saved diagnostic report snapshots
                                      linked to a user's network test

  Private support cases               In-app case tracking for the
                                      signed-in user; not a Jio operator
                                      ticket

  Administration                      Moderation queues and case-status
                                      management for administrators
  -----------------------------------------------------------------------

## Product architecture

JioPulse uses a React single-page application (SPA) that communicates
with a FastAPI REST backend. The frontend uses same-origin `/api`
requests in the standard local setup; Vite proxies those requests to the
backend during development.

``` mermaid
flowchart TB
    U["User / Browser"]
    subgraph FE["Frontend · React 19 + Vite"]
        UI["SPA · TanStack Router"]
        TEST["Network test interface"]
        ANALYTICS["History & analytics"]
        COMMUNITY["Community map & reports"]
        REPORTS["Diagnostic report views"]
        UI --> TEST
        UI --> ANALYTICS
        UI --> COMMUNITY
        UI --> REPORTS
    end
    subgraph BE["Backend · FastAPI"]
        API["REST API · /api/v1"]
        NET["Probe endpoints · /api/net"]
        AUTH["JWT authentication"]
        SVC["Diagnosis & quality services"]
        ADMIN["Admin moderation services"]
    end
    DB[("SQLAlchemy database<br/>SQLite for local development")]
    U --> UI
    TEST -->|Ping / download / upload| NET
    ANALYTICS --> API
    COMMUNITY --> API
    REPORTS --> API
    API --> AUTH
    API --> SVC
    API --> ADMIN
    API --> DB
    NET --> DB
```

### Request and diagnostic lifecycle

``` mermaid
sequenceDiagram
    autonumber
    actor User
    participant Web as React SPA
    participant API as FastAPI
    participant DB as Database
    participant Engine as Diagnosis service

    User->>Web: Start a network test
    Web->>API: GET /api/net/ping, download; POST /api/net/upload
    API-->>Web: Probe responses
    Web->>API: Save test through /api/v1/network-tests
    API->>DB: Store user-associated measurement
    User->>Web: Request diagnosis
    Web->>API: POST /api/v1/diagnosis
    API->>Engine: Evaluate measurement using rules
    Engine-->>API: Diagnostic result
    API-->>Web: Diagnosis response
    User->>Web: Generate report snapshot
    Web->>API: POST /api/v1/reports/generate
    API->>DB: Save snapshot linked to test
    API-->>Web: Saved report details
```

### Technology stack

  -----------------------------------------------------------------------
  Layer                   Technology              Responsibility
  ----------------------- ----------------------- -----------------------
  Frontend                React 19                Interactive single-page
                                                  application

  Routing                 TanStack Router         Client-side page and
                                                  route management

  Frontend tooling        Vite                    Development server,
                                                  proxy, and production
                                                  build

  Backend                 FastAPI                 REST API and
                                                  application services

  ORM                     SQLAlchemy              Database models and
                                                  persistence

  Local database          SQLite                  Lightweight local
                                                  development database

  Authentication          JWT, PyJWT, bcrypt      Token-based
                                                  authentication and
                                                  password hashing

  API style               REST / JSON             Frontend-to-backend
                                                  communication
  -----------------------------------------------------------------------

## Core capabilities

### 1. Browser-based network probes

-   Ping endpoint for request/response timing.
-   Download endpoint for browser-observed download throughput.
-   Upload endpoint for browser-observed upload throughput.
-   Failed measurements are not saved as valid results.

**Measurement boundary:** the probes measure the path between the
browser and the configured API server. They do not directly measure the
user's complete ISP line speed. A server on the same computer or LAN can
produce results far above the internet connection's throughput.

### 2. Personal analytics

-   Paginated, private real-test history.
-   Latest test retrieval.
-   Per-user summaries and trends.
-   Comparisons grouped by ISP/server labels---not by geographic area.
-   Demo-seeded records are labelled and excluded from measured
    analytics.

### 3. Rule-based diagnosis

JioPulse evaluates available measurements using its diagnosis service
and returns a diagnostic result. The diagnosis is **rules-based**, not
an AI assessment, operator-side network diagnosis, or medical-style
expert determination.

### 4. Community reports

-   Users can submit reports for moderation.
-   Public community feeds expose approved/resolved reports.
-   Admin users can review and update moderation decisions.
-   Public report locations use coarse coordinates.
-   Map clusters require at least three visible reports in a coarse
    cell.

**Privacy note:** coarse coordinates and cluster suppression reduce
location precision, but do not guarantee anonymity. Public descriptions
and individual report points may still reveal context.

### 5. Report snapshots

-   A real-test diagnostic report can be saved as a server-side
    snapshot.
-   Saved snapshots can be listed and retrieved by the owning user.
-   Re-downloaded snapshots represent stored facts from the saved
    report.
-   PDFs without a diagnosis and demo PDFs remain local-only.
-   Optional community context can be added to a PDF; it is not added to
    the saved report snapshot.

### 6. Private in-app support cases

JioCare-style cases are stored in this application's backend and are
visible to the associated account. They are **not submitted to Jio**, do
not create an operator ticket, and are not assigned a Jio operator
reference. Earlier browser-only notes are not imported automatically.

------------------------------------------------------------------------

## Get started locally

### Prerequisites

-   Python 3.10+
-   Node.js 20+ (Node.js 22 recommended for the included Vite toolchain)
-   npm

### 1. Start the backend

``` bash
cd backend
pip install -r requirements.txt

# Optional: create local demo accounts/data.
# Never run this on a public or production database.
python scripts/seed_demo.py

python -m uvicorn app.main:app --host 0.0.0.0 --port 8000
```

Backend: - API base: `http://localhost:8000` - Interactive API
documentation: `http://localhost:8000/docs`

### 2. Start the frontend

Open a second terminal:

``` bash
cd frontend
npm ci
npm run dev -- --host 0.0.0.0
```

Frontend: `http://localhost:5173`

The Vite development server proxies `/api` requests to `127.0.0.1:8000`.

**Testing from another device on the same LAN:** open
`http://<server-LAN-IP>:5173`. Both the frontend and backend processes
must be running on the server machine. The browser calls same-origin
`/api/v1` and `/api/net`; do not set `VITE_API_URL` to `localhost` for
remote visitors.

If the backend runs on a different machine, set this before starting
Vite:

``` bash
API_PROXY_TARGET=http://<backend-address>:8000
```

`npm run preview` also proxies `/api` for local evaluation, but it is
not a production web server.

### 3. Build the frontend

``` bash
cd frontend
npm run build
npm run preview
```

The production build is generated in `frontend/dist/`.

## Application structure

``` text
JIOPULSE_UNIFIED/
├── backend/
│   ├── app/
│   │   ├── api/             # REST API endpoints
│   │   ├── core/            # Security, configuration, dependencies
│   │   ├── database/        # SQLAlchemy models and connection
│   │   ├── services/        # Diagnosis engine and quality scoring
│   │   └── main.py          # FastAPI application entry point
│   ├── scripts/
│   │   └── seed_demo.py     # Optional local demo data seeder
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── api/             # REST client modules
│   │   ├── components/      # Reusable UI components
│   │   ├── lib/             # Utilities, hooks, and data helpers
│   │   ├── routes/          # TanStack Router route definitions
│   │   └── main.jsx         # Frontend entry point
│   ├── index.html
│   ├── vite.config.js
│   └── package.json
├── docs/
│   ├── STEP4_ACCEPTANCE.md
│   ├── STEP6_RELEASE_ACCEPTANCE.md
│   ├── DEPLOYMENT_BLOCKERS.md
│   └── STAGE5_OPERATIONS.md
├── deploy/
│   └── nginx.conf.example
└── README.md
```

## API overview

Base application API: `/api/v1`\
Network probe API: `/api/net`

  -------------------------------------------------------------------------------------
  Method                  Endpoint                              Purpose
  ----------------------- ------------------------------------- -----------------------
  `POST`                  `/api/v1/auth/register`               Register an account

  `POST`                  `/api/v1/auth/login`                  Authenticate and return
                                                                a JWT

  `GET`                   `/api/v1/auth/me`                     Retrieve the current
                                                                user profile

  `GET`                   `/api/v1/network-tests`               List network tests

  `POST`                  `/api/v1/network-tests`               Create a network test

  `GET`                   `/api/v1/network-tests/latest`        Retrieve the latest
                                                                test

  `GET`                   `/api/v1/analytics/history`           Paginated private
                                                                real-test history
                                                                (`limit`, `offset`,
                                                                optional `days`)

  `GET`                   `/api/v1/analytics/summary`           Per-user real-test
                                                                summary

  `GET`                   `/api/v1/analytics/trends`            Per-user real-test
                                                                trends

  `GET`                   `/api/v1/analytics/area-comparison`   Comparison grouped by
                                                                ISP/server labels, not
                                                                geographic areas

  `POST`                  `/api/v1/diagnosis`                   Generate a rules-based
                                                                diagnosis

  `GET`                   `/api/v1/community/reports`           List approved/resolved
                                                                community reports

  `POST`                  `/api/v1/community/reports`           Submit a report for
                                                                moderation

  `POST`                  `/api/v1/reports/generate`            Save a diagnostic
                                                                report snapshot for one
                                                                of the user's tests

  `GET`                   `/api/v1/reports`                     List the current user's
                                                                saved snapshots

  `GET`                   `/api/v1/reports/{id}`                Read a saved report
                                                                snapshot

  `POST`                  `/api/v1/support/complaint`           Create a private in-app
                                                                case

  `GET`                   `/api/v1/support/complaints`          List the user's private
                                                                cases and statuses

  `GET`                   `/api/v1/admin/stats`                 Retrieve admin
                                                                statistics

  `GET` / `PUT`           `/api/v1/admin/reports` and           Review and moderate
                          `/api/v1/admin/reports/{id}`          community reports

  `GET` / `PUT`           `/api/v1/admin/cases` and             Review cases and update
                          `/api/v1/admin/cases/{id}`            their status

  `GET`                   `/api/net/ping`                       Network ping probe

  `GET`                   `/api/net/download`                   Network download probe

  `POST`                  `/api/net/upload`                     Network upload probe
  -------------------------------------------------------------------------------------

Interactive endpoint documentation is available at
`http://localhost:8000/docs` when the backend is running.

## Data flow and trust boundaries

``` mermaid
flowchart LR
    B["Browser measurements<br/>self-reported"] -->|submitted metrics| API["FastAPI API"]
    API --> STORE[("Database")]
    STORE --> PERSONAL["Private user history"]
    STORE --> DIAG["Rules-based diagnosis"]
    STORE --> SNAP["Saved report snapshots"]
    SUB["Community report submission"] --> MOD["Admin moderation"]
    MOD -->|approved / resolved| PUBLIC["Public community feed"]
    PUBLIC --> MAP["Map & coarse-location clusters"]
    DEMO["Seeded demo records"] -.->|labelled separately| STORE
    DEMO -.->|excluded from measured analytics| PERSONAL
```

Important interpretation: - Browser-submitted metrics are self-reported
and cannot be independently certified by this API. - Browsers cannot
measure true packet loss through this implementation. - Community
submissions are not public until approved/resolved. - Public map
summaries describe the visible, capped feed---not an unrestricted
all-time population. - Demo records are not evidence of real network
measurements.

## Configuration and deployment

### Local and remote access

For same-origin production hosting, use a reverse proxy that forwards
both `/api/v1/` and `/api/net/` to FastAPI while serving the SPA for
application routes. The example Nginx configuration is at
`deploy/nginx.conf.example`.

For a separately hosted API: 1. Set `VITE_API_URL` to the complete
public HTTPS `/api/v1` base **before building** the frontend. 2. Set
`BACKEND_CORS_ORIGINS` to the exact frontend origin. 3. Separately proxy
`/api/net` on the frontend origin. 4. Use HTTPS for remote credentials
and browser geolocation.

Same-origin `/api` requests do not require CORS. Wildcard CORS origins
are rejected.

### Production configuration essentials

-   Set `APP_ENV=production`.
-   Generate a unique random `SECRET_KEY` of at least 32 characters.
-   Use PostgreSQL with a restricted database user for a production
    deployment.
-   Keep `.env`, database files, TLS private keys, and other secrets out
    of version control and release archives.
-   Keep the API port private behind the HTTPS reverse proxy.
-   Configure monitoring, backups, proxy rate/bandwidth limits, and a
    tested schema migration process.
-   Do not expose the Vite development or preview server as the public
    frontend.

Example environment values are documented in `backend/env.example`.
Never place secrets in `VITE_*` variables; Vite embeds build-time values
in public frontend assets.

### Deployment readiness: not production-approved

```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}Current release status and required acceptance
work`</strong>`{=html}
```{=html}
</summary>
```
The repository's Step 6 release acceptance record is **OPEN / HOLD**.
The repository does not establish a successful live staging acceptance
or production promotion.

Before release, an authorized release owner must record evidence for: -
Deployed HTTPS staging. - Manual keyboard and screen-reader review. -
Real Wi-Fi and mobile-browser probes. - Shared-traffic, byte-limit, and
failure drills. - SMTP/alert behaviour. - PostgreSQL migration and
isolated backup restore.

Review these documents together: - `docs/STEP6_RELEASE_ACCEPTANCE.md` -
`docs/DEPLOYMENT_BLOCKERS.md` - `docs/STEP4_ACCEPTANCE.md` -
`docs/STAGE5_OPERATIONS.md`

The example Nginx configuration is a deployment example, not a deployed
service. No Docker runtime/build or live deployment is provided or
claimed.

```{=html}
</details>
```
### Important database and release cautions

-   The local `backend/jiopulse.db` already contains known demo
    accounts. Never deploy, publish, or distribute it.
-   Do not run `backend/scripts/seed_demo.py` against a public or
    production database.
-   `backend/scripts/check_release.py --database /absolute/path/to/candidate.db`
    can detect known demo identities without changing the database; a
    pass is not a security certification.
-   Development startup uses SQLAlchemy `create_all`, which does not
    alter existing tables. Production startup does not create tables.
-   There is no general migration framework or tested upgrade/rollback
    process yet.
-   For an existing PostgreSQL database, review and back up the
    database, then apply `backend/migrations/phase2_report_links.sql`
    once before deploying the report-link changes. It covers only the
    two new report-link columns; it is not a general migration or
    rollback framework.
-   Existing SQLite databases also require a reviewed schema upgrade or
    a fresh disposable database. `create_all` does not alter existing
    tables.
-   The readiness check validates database connectivity, not full schema
    compatibility.

### Example host preparation

The included Nginx file is a single-origin HTTPS example, not a turnkey
production deployment. Before using it: 1. Provision a Linux host with
Python 3.10+, Node.js 20+ (Node.js 22 recommended), Nginx, persistent
storage, DNS, and ports 80/443. 2. Obtain and configure a valid TLS
certificate before enabling the HTTPS server block. Protect the private
key and arrange certificate renewal. 3. Build the frontend with
`npm ci && npm run build`; deploy `frontend/dist` to the configured
Nginx root. Leave `VITE_API_URL` unset for the same-origin setup. 4.
Create a dedicated Python virtual environment and install backend
dependencies. Configure production environment values and provision the
database schema before starting FastAPI. 5. Run FastAPI on a private
interface such as `127.0.0.1:8000`, supervise it with a service manager,
and collect logs. 6. Update the Nginx hostname, certificate paths, and
frontend root. Validate with `nginx -t` before reloading. 7. Verify
HTTPS, API routing, SPA refreshes, registration, a real browser test,
explicit save, history, diagnosis, and PDF export on staging.

The example Nginx download-throughput cap deliberately limits measured
speeds. Per-IP limits can also affect users sharing an address, such as
carrier NAT. Tune capacity controls before relying on speed results;
proxy limits are not a substitute for monitoring or network-level
capacity planning.

## Testing

Run the backend unit tests:

``` bash
cd backend
python -m unittest discover -s tests -v
```

Run frontend API/library tests, lint, and production build:

``` bash
cd frontend
node --test src/api/*.test.js src/lib/*.test.js
npx eslint src --quiet
npm run build
```

These are backend unit and frontend Node-level regression checks. They
are **not** a deployed HTTPS browser end-to-end acceptance suite.
Complete the staging and browser checks listed in the release acceptance
documents before launch.

## Known limitations and honest measurement notes

  -----------------------------------------------------------------------
  Area                                Current boundary
  ----------------------------------- -----------------------------------
  Speed-test meaning                  Browser-to-configured-API-server
                                      path, not a certified ISP
                                      line-speed test

  Packet loss                         True packet loss cannot be measured
                                      by browsers in this implementation

  Measurement provenance              Browser-submitted metrics are
                                      self-reported; server assigns test
                                      provenance and demo rows only
                                      originate from seeding

  Diagnosis                           Rules-based; not an AI or
                                      operator-side assessment

  Community visibility                Only approved/resolved reports
                                      appear publicly

  Location privacy                    Coarse coordinates and cluster
                                      suppression do not guarantee
                                      anonymity

  Community analytics                 Counts/filters represent the
                                      visible, capped feed

  Support cases                       Private cases in this app; not
                                      submitted to Jio or assigned an
                                      operator reference

  Password reset                      Email delivery is not configured;
                                      endpoints return an unavailable
                                      error rather than claiming an email
                                      was sent

  Production database                 SQLite is for local development;
                                      PostgreSQL deployment requires
                                      reviewed schema provisioning

  Release status                      Step 6 acceptance remains
                                      open/HOLD; no production approval
                                      is claimed
  -----------------------------------------------------------------------

## Project principles

-   **Transparency over inflated claims:** explain what each measurement
    can and cannot establish.
-   **Separation of demo and real data:** demo records are labelled and
    excluded from measured analytics.
-   **Moderation before publication:** community reports enter a review
    queue before public visibility.
-   **Private account data:** personal history, saved report snapshots,
    and in-app cases are account-scoped.
-   **Release evidence matters:** local tests and sample configuration
    do not equal production readiness.

------------------------------------------------------------------------

::: {align="center"}
**JioPulse --- Understand the network experience, one measurement at a
time.**

`<sub>`{=html}Built with React, FastAPI, and a focus on transparent
network-experience insights.`</sub>`{=html}
:::
