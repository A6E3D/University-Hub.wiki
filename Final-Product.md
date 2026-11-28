---
title: Final Product
---
# Final Product

**University Hub** · CMPT 370 · Group \[#\] · _Everything on campus. One map._

| Member | NSID |
|--------|------|
| Mir Shabab Hasnat | pnh498 |
| Borhan Uddin | hvr193 |
| Muhammad Abeed Hassan | gva135 |
| Harris Massroor | bgl742 |

| Part | Where |
|------|-------|
| 1\. Final product and detailed test plan | Code on `main` in this repository; test plan below and in `docs/qa-plan.md` |
| 2\. Final presentation | `[Group #].pdf` on Canvas (also linked here: [slides](link)) |
| 3\. Product installation | [Installation guide](#3-product-installation) below |
| 4\. Contributions | [Section 4](#4-contributions) below |

---

## 1. Final product

All four epics are implemented and merged to `main`.

| Epic | Status |
|------|--------|
| **E1A Campus events**: browse, filter, sign up, manage | Done |
| **E2A Community incidents**: report, heat map, voting, moderation | Done |
| **E3 Clubs**: create, approve, portfolio, join / leave | Done |
| **E4 Campus map**: event pins, pin placement, live dashboard | Done |

### 1.1 User stories implemented

| Story | What it does | Owner |
|-------|--------------|-------|
| #26 Sign up and roles | Google sign-in, 3-step setup wizard, admin bootstrap | Shabab |
| US-1.1A Browse events | List with poster, time, cost, attendees, "Happening now" badge | Borhan |
| US-1.2A Free / paid filter | All / Free / Paid with counts, search by name, filters kept in the URL | Borhan |
| US-1.3A Sign up for an event | "I'm Going" and My Events: upcoming, past, cancelled | Harris |
| Event management | Executives draft, publish, edit and cancel events (backend: Borhan; pages: Abeed) | Borhan, Abeed |
| US-2.1A Incident report | Validated form with location, `INC-` reference, My reports | Shabab |
| US-2.2A Heat map | Filters, votes move severity at ±5, moderation, status tracking | Shabab |
| US-2.3A Unique reporters | "N reports from M people"; reporters stay anonymous | Shabab |
| US-3.4 Create a club | Request with founding executives; admin approves | Abeed |
| US-3.6 Club portfolio | Description, executives, members, events; join / leave | Harris |
| US-4.1A Campus map | Pins for live and upcoming events, date filter, legend | Borhan |
| US-4.2A Event pins | Click a pin for details; events in the same building fan out | Borhan |
| US-4.2 Advertise with a pin | Place or move a pin, snap to a building, stay on campus | Abeed |

**Added beyond the backlog:** map dashboard (signed-in home), "Incident now" and "Activity now" one-tap signals (12 h on the map, 10-minute cooldown, per-building counts), club pages with photo galleries, building search with outlines, user profiles, and a landing page.

---

## 2. Detailed test plan

The full plan (strategy, scope, tools, rules, bug reporting, every test case) is in [`docs/qa-plan.md`](../blob/main/docs/qa-plan.md). Summary:

| Strategy | Type | Tools | When |
|----------|------|-------|------|
| Static checks | Prevent | ESLint, TypeScript build | Before every merge |
| Code review | Prevent | GitLab merge requests | Before every merge |
| Inspection | Prevent | Group checklist + LLM, a peer's code | Once per milestone |
| Unit tests | Detect | pytest | While coding |
| Integration tests | Detect | pytest + httpx, in-memory SQLite | Before opening an MR |
| Acceptance tests | Detect | D1 acceptance tests by hand, in the browser | Before the demo |
| Regression | Detect | All of the above, again | After the last merge |

**Evidence:** \[175\] automated backend tests in \[12\] test files, all passing on `main`. Run them with:

```bash
cd backend
poetry run pytest -v
```

### 2.1 Test suites (one feature per member)

| Member | Feature | Test files | Test cases |
|--------|---------|------------|------------|
| Mir Shabab Hasnat | Incidents (E2A), roles, signals | `test_users_api.py`, `test_incidents_api.py`, `test_signals_api.py` | [qa-plan §5.1](../blob/main/docs/qa-plan.md) |
| **Borhan Uddin** | **Campus events and map (E1A, E4)** | `test_events_api.py`, `test_map_api.py` | [Section 2.2](#22-borhan-uddin-campus-events-and-map) below |
| Muhammad Abeed Hassan | Clubs and admin review (E3), pin placement | `test_clubs_api.py`, `test_clubs_models.py` | [qa-plan §5.3](../blob/main/docs/qa-plan.md) |
| Harris Massroor | Club portfolio, event RSVP | `test_club_portfolio_api.py`, `test_event_signups_api.py` | [qa-plan §5.4](../blob/main/docs/qa-plan.md) |

### 2.2 Borhan Uddin: Campus events and map

**Feature:** finding an event and getting to it (US-1.1A, US-1.2A, US-4.1A, US-4.2A, event management backend). **Code under test:** `services/events.py`, `api_types/events.py`, `routers/events.py`, `routers/map.py`, `api_types/map.py`. **Approach:** unit tests call the business rules and Pydantic models directly with a fixed clock (`2026-10-20 12:00 UTC`); integration tests call the real endpoints through `httpx.AsyncClient` on an in-memory SQLite database with signed-in test users (normal user, executive of club A, executive of club B). Each test builds its own data, so tests never depend on each other or on today's date.

#### Automated tests (`backend/tests/test_events_api.py`, `test_map_api.py`)

| ID | Story | Unit / endpoint | Test data | Expected result | Result |
|----|-------|-----------------|-----------|-----------------|--------|
| UT-B1 | US-1.2A | `is_free` | cost = 0, 0.00, `None` | `True` | Pass |
| UT-B2 | US-1.2A | `is_free` | cost = 0.01, 25 | `False` | Pass |
| UT-B3 | US-1.1A | `is_happening_now` | start = NOW − 30 min, end = NOW + 1 h | `True` | Pass |
| UT-B4 | US-1.1A | `is_happening_now` | start = NOW / end = NOW (boundaries) | `True` / `False` | Pass |
| UT-B5 | Manage events | `EventWrite` | `end_time = start_time` | rejected: "End time must be after the start time" | Pass |
| UT-B6 | Manage events | `EventWrite` | cost = −5 | rejected on `cost` | Pass |
| UT-B7 | Manage events | `EventWrite` | `title = "   "` | rejected on `title` | Pass |
| UT-B8 | Manage events | `EventWrite` | `poster_url = "ftp://x"` | rejected: "Poster URL must start with http:// or https://" | Pass |
| UT-B9 | US-1.2A | `_escape_like` | `q = "50%_off"` | `%` and `_` escaped, match literally | Pass |
| IT-B1 | US-1.1A | `GET /events` | 1 published future, 1 draft, 1 ended, 1 cancelled | only the published future event | Pass |
| IT-B2 | US-1.2A | `GET /events?cost=free` / `paid` | 3 free, 2 paid | exactly 3 / exactly 2 | Pass |
| IT-B3 | US-1.2A | `GET /events?q=CHESS` | "Chess Lessons", "Board Games" | only "Chess Lessons" (case-insensitive) | Pass |
| IT-B4 | US-1.1A | `GET /events/{id}` as a normal user | a draft event | 404 | Pass |
| IT-B5 | Manage events | `POST /events` as a normal user | valid body | 403 | Pass |
| IT-B6 | Manage events | `POST /events` as a club executive | valid body | 201, `status = "draft"` | Pass |
| IT-B7 | Manage events | publish, then cancel | the executive's draft | published, then cancelled and gone from `GET /events` | Pass |
| IT-B8 | Manage events | `PUT /events/{id}` as another club's executive | valid body | 403 | Pass |
| IT-B9 | Manage events | `GET /events/managed` | executive of club A; events in clubs A and B | only club A's events, all statuses | Pass |
| IT-B10 | US-4.1A | `GET /map/events` | own coordinates / building only / neither | first two returned (second at the building); third left out | Pass |
| IT-B11 | US-4.1A | `GET /map/events` | draft, cancelled, ended, published future | only the published future event | Pass |
| IT-B12 | US-4.1A | `GET /map/events?from=…&to=…` | event started before `from`, still running | included (overlap, not containment) | Pass |
| IT-B13 | US-4.1A | `GET /map/events?from=X&to=X` | `to` equal to `from` | 422 "'to' must be after 'from'" | Pass |
| IT-B14 | US-4.2A | `GET /map/events` | executive of the event's club / normal user | `can_manage = true` / `false` | Pass |

**Result:** 23 test cases (26 pytest runs: UT-B1 and UT-B2 run once per value), all passing.

_\[Screenshot of `poetry run pytest -v tests/test_events_api.py tests/test_map_api.py`\]_

![image.png](uploads/2821c8e795a7ffcc9d2935032584c0b3/image.png){width="900" height="587"}

#### Manual acceptance tests (the full flow, in the browser)

Test data: `poetry run python -m backend.seed` (13 buildings, demo clubs, \~28 events re-timed relative to now: free and paid, with and without posters, some live).

| ID | Story | Steps | Expected result | Result |
|----|-------|-------|-----------------|--------|
| AT-1.1A-1 | US-1.1A | Sign in, open **Events** | Only published, upcoming events, soonest first; poster or placeholder; live events show "Happening now" | \[Pass\] |
| AT-1.1A-2 | US-1.1A | Click an event | Detail page: title, host club, time, location, cost; empty fields hidden | \[Pass\] |
| AT-1.2A-1 | US-1.2A | Click **Free**, then **Paid**, then **All** | Only free / only paid / all; the counts on the buttons match | \[Pass\] |
| AT-1.2A-2 | US-1.2A | Search `chess`, then `CHESS` | Only chess events both times | \[Pass\] |
| AT-1.2A-3 | US-1.2A | Search `zzzz` | "No event found" with **Clear filters**; clicking it restores the list | \[Pass\] |
| AT-1.2A-4 | US-1.2A | Pick **Free**, refresh the page | Filter still applied (kept in the URL) | \[Pass\] |
| AT-4.1A-1 | US-4.1A | Open the map | Mint pins for live events, pink for upcoming, each at its building | \[Pass\] |
| AT-4.1A-2 | US-4.1A | **Today / This week / All upcoming** on `/map` | Pins and counts change; refresh keeps the choice | \[Pass\] |
| AT-4.2A-1 | US-4.2A | Click a pin | Pin turns yellow; side panel with details and **View details** | \[Pass\] |
| AT-4.2A-2 | US-4.2A | Event page → **View on map** | Map zooms to that event and opens its panel | \[Pass\] |
| AT-4.2A-3 | US-4.2A | As a club executive: **Move pin**, drag, save, refresh | Pin stays at the new spot | \[Pass\] |
| AT-4.2A-4 | US-4.2A | As a normal user, open the same pin | No **Move pin** button | \[Pass\] |

#### Defects found and resolved

| \# | Defect | Found by | Severity | Resolution |
|----|--------|----------|----------|------------|
| 1 | 10 of 13 seeded buildings were 100–726 m from the real building (Engineering was south of College Drive), so every event and pin in them was misplaced | Code review against OpenStreetMap outlines | medium | Fixed: coordinates from OpenStreetMap, plus `backend/sql/2026-11-10-borhan-building-coordinates.sql` to move existing events without touching hand-placed pins |
| 2 | `GET /map/events` was empty and `/map` was a placeholder, so a pin saved with "Place a pin" vanished | Manual testing (reported by Abeed) | high | Fixed: B5–B7 implemented; the page refetches after a save |
| 3 | `/map?event=ID` deep-link code could never run, because `/map?event=` redirects to the dashboard | Code review of the `feat/map` MR | low | Fixed: dead code removed |
| 4 | The building-coordinates SQL file started with a hidden UTF-8 byte-order mark, which `psql` can reject | Code review | low | Fixed: BOM removed (`a2c4884`) |
| 5 | Testing mode places the user at an outdated Place Riel coordinate (`lib/campus.ts`), next to PAC, so test signals land on PAC | Manual testing of Activity now | low | \[Fixed / Open: update `PLACE_RIEL` to `[52.13080, -106.63619]`\] |

**Test environment note:** the in-memory SQLite test database drops time zones from stored dates, while Postgres keeps them. The test fixtures put UTC back on event times; no application code was changed. Postgres-specific behaviour is covered by the manual acceptance tests.

### 2.3 Activity now (added this milestone)

| ID | Type | Steps / test data | Expected result | Result |
|----|------|-------------------|-----------------|--------|
| IT-ACT-1 | Automated | `POST /signals` `{kind: "activity"}` on campus | 201, `kind = "activity"`, `building_id` = nearest building; shown in `GET /signals?kind=activity` | Pass |
| IT-ACT-2 | Automated | one activity and one incident signal; `?kind=` each way | each filter returns only its kind | Pass |
| IT-ACT-3 | Automated | activity signal created 13 h ago | not returned (12 h window) | Pass |
| AT-ACT-1 | Manual | Dashboard → **Activity now** → confirm | Toast "Activity shared near …"; mint heat spot; building label "1 active" | \[Pass\] |
| AT-ACT-2 | Manual | Press **Activity now** again within 10 min | Button disabled with a countdown; **Incident now** still works | \[Pass\] |

---

## 3. Product installation

> \[Abeed / Shabab: if `docker compose up` is ready, put those steps first and keep the manual setup below as the alternative.\]

### 3.1 Prerequisites

| Tool | Version | Check with |
|------|---------|------------|
| Python | 3.14 | `py -3.14 --version` (Windows) / `python3.14 --version` |
| Poetry | \[2.x\] | `poetry --version` |
| Node.js | \[20.19+ or 22.12+\] | `node -v` |
| npm | \[11.x\] | `npm -v` |
| Git | any recent | `git --version` |
| Supabase project | free tier | supabase.com |
| \[Docker Desktop\] | \[version\] | `docker --version` |

Main libraries (installed automatically): FastAPI, SQLAlchemy (async) + asyncpg, Pydantic, pytest; React, TypeScript, Vite, Tailwind CSS, shadcn/ui, Leaflet / react-leaflet, Supabase JS.

### 3.2 Get the code

```bash
git clone https://git.cs.usask.ca/cmpt370-group/cmpt370-project.git
cd cmpt370-project
```

### 3.3 Configure

1. **Supabase:** create a project, enable **Google** under Authentication → Providers, and add `http://localhost:5173` as a redirect URL.
2. **Backend:** copy `backend/.env.example` to `backend/.env` and fill in:
   - `DATABASE_URL`: Supabase → Connect → **Session pooler**, with `postgresql+asyncpg://` at the start
   - `SUPABASE_URL`: your project URL
   - `ADMIN_EMAILS`: your email, to become a general admin
3. **Frontend:** copy `frontend/.env.example` to `frontend/.env` and fill in `VITE_API_URL=http://localhost:8000`, `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`. Optional: `VITE_TESTING_MODE=true` places you on campus without GPS.
4. **Database:** run each file in `backend/sql/` once, in date order, in the Supabase SQL Editor.

### 3.4 Install and run

```bash
# Backend (terminal 1)
cd backend
poetry install
poetry run uvicorn backend.backend_api:app --reload --port 8000

# Frontend (terminal 2)
cd frontend
npm ci
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) and sign in with Google once. Then load the demo data:

```bash
cd backend
poetry run python -m backend.seed
```

On Windows, if `poetry` isn't on your PATH, use `py -3.14 -m poetry` instead. If the backend fails with `No time zone found with key America/Regina`, run `poetry run pip install tzdata`.

### 3.5 Run the tests

```bash
cd backend && poetry run pytest -v      # backend tests
cd frontend && npm run lint && npm run build   # static checks
```

### 3.6 Using the product

| Role | How to get it | What you can do |
|------|---------------|-----------------|
| Normal user | Sign in with Google | Browse and filter events, RSVP, campus map, join clubs, report and vote on incidents, Incident / Activity now |
| Club executive | Be a founding executive of an approved club | Create, publish, edit and cancel the club's events; place and move pins; edit the club page |
| General admin | Email in `ADMIN_EMAILS` | Approve or reject clubs, moderate incident reports, update incident status |

---

## 4. Contributions

| Member | Contributions to the final product | % |
|--------|------------------------------------|---|
| Mir Shabab Hasnat | \[Shabab to fill\] | [ ] |
| Borhan Uddin | Campus events: backend (list, detail, create, edit, publish, cancel), events list and detail pages, Free / Paid filter and search (US-1.1A, US-1.2A). Campus map: `GET /map/events`, the `/map` page with pins, side panel, date filter and Refresh, Move pin wired to Abeed's tool (US-4.1A, US-4.2A). Corrected all 13 building coordinates from OpenStreetMap, with a SQL fix for existing events. **Activity now**: shared one-tap signal button, mint activity heat layer, per-building "N active · N incident" badges, and activity signal tests. QA: 23 automated tests for events and map, the full-flow acceptance tests above, and an LLM-assisted code review of Shabab's code. Final wiki page. | [ ] |
| Muhammad Abeed Hassan | \[Abeed to fill\] | [ ] |
| Harris Massroor | I worked on the campus Map, Event notifactions, Club Portfolio, Club Events, Club Memebrs List, Club Admin List, Club Main Page, App Admin Email log in, Admin Login , Add/Remove Events on Map, Highlight Buildings on the Map When Clicked, List/Dictionairy of all the Buildings/Labs on Campus so events can be assigned there. | [ ] |

_Percentages agreed by the whole team (total 100%)._

### Optional: updated previous deliverables

Product vision, architecture (component diagram), personas and epics are updated in the final presentation slides (slides 3–9).