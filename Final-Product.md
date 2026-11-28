---
title: Final Product
---
# Final Product

**University Hub** · CMPT 370 · Team 23 (Pterodactyl Cyborg) · _Everything on campus. One map._

| Member | NSID |
|--------|------|
| Mir Shabab Hasnat | pnh498 |
| Borhan Uddin | hvr193 |
| Muhammad Abeed Hassan | gva135 |
| Harris Massroor | bgl742 |

| Part | Where |
|------|-------|
| 1\. Final product and detailed test plan | Code on `main` in this repository; test plan below and in `docs/qa-plan.md` |
| 2\. Final presentation | `23.pdf` on Canvas |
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
| Mir Shabab Hasnat | Roles, setup wizard, incidents (E2A), signals | `test_users_api.py`, `test_incidents_api.py`, `test_signals_api.py` | Section 2.4 |
| Borhan Uddin | Campus events and map (E1A, E4), Activity now | `test_events_api.py`, `test_map_api.py` | Sections 2.2, 2.3 |
| Muhammad Abeed Hassan | Clubs (E3), general admin, pin placement | `test_clubs_api.py`, `test_clubs_models.py` | Section 2.5 |
| Harris Massroor | Club portfolio, join / leave, RSVP and event lifecycle | `test_club_portfolio_api.py`, `test_event_signups_api.py` | Section 2.6 |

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

**Result:** all 23 test cases pass (26 pytest runs: UT-B1 and UT-B2 run once per value).

`poetry run pytest -v tests/test_events_api.py tests/test_map_api.py tests/test_signals_api.py` → **41 passed in 8.14 s** (Nov 27, run on Abeed's machine on the latest `main`, because my machine was reset). The 41 include my 26 runs above, the 7 signal tests (3 of them for Activity now, section 2.3) and 8 student-event tests added to `test_events_api.py` by a teammate for their feature.

![image.png](uploads/287861db4672a79c0b1fdbc237017309/image.png){width=900 height=587}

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

### 2.4 Mir Shabab Hasnat: Roles, setup wizard, incidents (E2A), signals

**Code under test:** `deps.py`, `routers/users.py`, `api_types/users.py`, `routers/incidents.py`, `services/incidents.py`, `api_types/incidents.py`, `routers/signals.py`, `services/signals.py`. **Test files:** `test_users_api.py`, `test_incidents_api.py`, `test_signals_api.py`. **Approach:** unit tests call the rule or Pydantic model directly (`incident_reference`, `severity_from_votes`, `HEAT_WEIGHT`, `IncidentCreate`, `VoteIn`, `UserCreate`); integration tests call each endpoint through `httpx.AsyncClient` on a fresh in-memory SQLite database per test, with the signed-in user swapped in. Cases use equivalence partitioning and boundary values (9 vs 10 description characters, net votes +4 vs +5), plus a refusal test for every role that must be blocked. **Test data:** an admin (Ada), two normal users (Sam, Kai), two buildings (Place Riel, Arts Building), two categories (Maintenance, Safety); reports built per test with chosen severity, moderation status, building and age; 5 voters for IT-S11; 25 reports from one user plus 5 from five others for IT-S12. `ADMIN_EMAILS` is set per test.

| ID | Story | Unit / endpoint | Test data | Expected result | Result |
|----|-------|-----------------|-----------|-----------------|--------|
| UT-S1 | #26 | `POST /users/me` | email listed in `ADMIN_EMAILS` (different letter case) | `role = "admin"` | Pass |
| UT-S2 | #26 | `POST /users/me` | email not listed | `role = "user"` | Pass |
| UT-S3 | #26 | `get_current_profile` | valid token, no profile row | 403 "Complete onboarding first" | Pass |
| UT-S4 | #26 | `GET /users/me` | email added to the list, then removed | promoted; never demoted | Pass |
| UT-S5 | #26 | `ProfileFields` | staff / student with year "2" | year cleared / kept | Pass |
| UT-S6 | #26 | `ProfileFields` | `interests = ["Sports", "Juggling"]` | 422 "Unknown interest: Juggling" | Pass |
| IT-S1 | #26 | `POST /users/me` then `GET` | name with spaces, repeated interest | 201, trimmed, de-duplicated, `onboarded_at` set | Pass |
| IT-S2 | #26 | `PATCH /users/me` | `onboarded_at = null` | set once | Pass |
| IT-S2b | #26 | wizard validation | blank name, bad role, bad interest, year "9" | 422 each; name only gives 201 | Pass |
| IT-S3 | #26 | `POST /users/me` | profile already exists | 409 | Pass |
| UT-S7 | US-2.1A | `incident_reference` | id 123, id 1 | `INC-000123`, `INC-000001` | Pass |
| UT-S8 | US-2.1A | `IncidentCreate` | 9 chars, 9 chars + spaces, 10 chars | 422, 422, accepted | Pass |
| UT-S9 | US-2.1A | `IncidentCreate` | tomorrow / now + 4 min | 422 / accepted | Pass |
| UT-S10 | US-2.1A | `IncidentCreate` | 0.03° off / 0.019° off campus | 422 / accepted | Pass |
| UT-S11 | US-2.2A | `severity_from_votes` | medium +5/+4/−5/−4, high +7, low −9, low +12 | high, medium, low, medium, high, low, medium | Pass |
| UT-S12 | US-2.2A | `HEAT_WEIGHT` | low / medium / high | 0.4 / 0.7 / 1.0 | Pass |
| UT-S13 | US-2.2A | `VoteIn` | −1, 0, 1 / 2, −2 | accepted / 422 | Pass |
| IT-S4 | US-2.1A | `POST /incidents` | valid report | 201, pending, reference matches id | Pass |
| IT-S5 | US-2.1A | `POST /incidents` | `category_id = 999` | 422 on `category_id` | Pass |
| IT-S6 | US-2.1A | `GET /incidents/mine` | 2 mine, 1 someone else's | only mine, newest first | Pass |
| IT-S7 | US-2.2A | `GET /incidents/heatmap` | 1 approved, 1 pending | 1 point, weight 1.0 | Pass |
| IT-S8 | US-2.2A | heat map filters | 3 reports, each matching a different subset | only the one matching both (AND) | Pass |
| IT-S9 | US-2.2A | heat map date range | 2- and 20-day-old reports; reversed range | only the recent one; 422 | Pass |
| IT-S10 | US-2.2A | `PUT /incidents/{id}/vote` | +1, +1, −1, 0 | score 1, 1, −1, 0 | Pass |
| IT-S11 | US-2.2A | votes ×5 | 5 users vote +1 on a medium report | high at the 5th vote | Pass |
| IT-S12 | US-2.3A | `GET /incidents/summary` | 25 + 5 reports, plus 1 elsewhere and 1 pending | 30 reports, 6 unique reporters | Pass |
| IT-S13 | Privacy | 4 endpoints | report by Sam, viewed by Kai | no reporter id, name or email anywhere | Pass |
| IT-S14 | Roles | admin approve / delete | normal user / admin | 403 ×3 / approve 200 | Pass |
| IT-S15 | US-2.2A | `PATCH /admin/incidents/{id}/status` | pending / approved / "closed" | 409 / 200 / 422 | Pass |
| IT-S16 | US-2.2A | `DELETE /admin/incidents/{id}` | admin deletes twice | 204, gone from map and detail, then 404 | Pass |
| IT-S17 | Signals | `POST` then `GET /signals` | on-campus signal | visible now, gone after 12 h | Pass |
| IT-S18 | Signals | `POST /signals` twice in 10 min | same kind / other kind | 429 with `retry_after` / 201 | Pass |
| IT-S19 | Signals | `POST /signals` | off-campus point | 422 | Pass |

**Proof of success:** 40 tests, **40 passed** in 1.4 s (`poetry run pytest -v tests/test_users_api.py tests/test_incidents_api.py tests/test_signals_api.py`). Report: `docs/qa/shabab-results.xml`, `docs/qa/shabab-pytest-output.txt`.

**Manual acceptance tests:** AT-S1 (new account → 3-step wizard → dashboard), AT-S2 (`ADMIN_EMAILS` account sees **Admin**), AT-S3 (`/admin` as a normal user is refused), AT-2.1A (report with all fields → `INC-…`, Pending; missing category → inline error, values kept), AT-2.2A (approve → heat map → filters → votes shift severity at ±5), AT-2.3A ("30 reports from 6 unique reporters", no names), AT-S4 (**Incident now** twice → second blocked with a countdown), AT-S5 (dashboard search, filter chips, heat toggle, Re-center). Result: \[confirm\].

| \# | Defect | Found by | Severity | Resolution |
|----|--------|----------|----------|------------|
| 1 | Creating a profile for a deleted Supabase user crashed with 500 | Manual testing | high | Returns 401 (82f426e) |
| 2 | A stored session for a deleted Supabase user stayed signed in and every request failed | Manual testing | high | The session is signed out (300d90e) |
| 3 | The `INITIAL_SESSION` auth event let an unchecked session through before verification | Code review | medium | Only the verified session is used (c8b8b57) |
| 4 | Google sign-in reused the last account, so you couldn't switch accounts | Manual testing | low | Account picker always shown (d1e9769) |
| 5 | Reports created at the same moment came back in a random order | Unit test IT-S6 | low | Newest id breaks ties in all four queries (6a07e17) |

### 2.5 Muhammad Abeed Hassan: Clubs (E3), general admin, pin placement

**Code under test:** `api_types/clubs.py`, `routers/clubs.py`, `services/clubs.py`, `routers/admin_users.py`, `routers/map_pins.py`, `api_types/map_pins.py`. **Test files:** `test_clubs_api.py`, `test_clubs_models.py`. **Approach:** unit tests call the Pydantic models directly; integration tests call each endpoint through `httpx.AsyncClient` on a fresh in-memory SQLite database per test, with the signed-in user swapped in. Equivalence partitioning and boundary values (20 vs 21 executives), plus a refusal test for every role that must be blocked. **Test data:** an admin (Ada), normal users (Sam, Fran), an executive of the approved Chess Club (Cleo), a building, and an upcoming Chess Club event. Club requests are built per test with valid and invalid names, categories and executive lists (none, 21, an unregistered email, a repeated email).

| ID | Story | Unit / endpoint | Test data | Expected result | Result |
|----|-------|-----------------|-----------|-----------------|--------|
| UT-A1 | US-3.4 | `ClubRequestCreate` | no executives | 422 | \[confirm\] |
| UT-A2 | US-3.4 | `ClubRequestCreate` | blank name | 422 on `name` | \[confirm\] |
| UT-A3 | US-3.4 | `ClubRequestCreate` | 21 executives (max 20) | 422 on `executives` | \[confirm\] |
| IT-A1 | US-3.4 | `POST /clubs` | valid request | 201, pending, requester added as executive | \[confirm\] |
| IT-A2 | US-3.4 | `POST /clubs` | executive email nobody registered | 422 naming that email | \[confirm\] |
| IT-A3 | US-3.4 | `POST /clubs` | a taken name (different case); resubmit after rejection | 409; 201 | \[confirm\] |
| IT-A4 | Admin | `POST /admin/clubs/{id}/approve` | pending club | approved, ratification date and reviewer set | \[confirm\] |
| IT-A5 | Admin | `POST /admin/clubs/{id}/reject` | no reason / a reason | 422 / reason shown to the requester | \[confirm\] |
| IT-A6 | Roles | `GET /admin/clubs` | as a normal user | 403 | \[confirm\] |
| IT-A7 | Admin | `GET /admin/users` | as admin | read-only directory | \[confirm\] |
| IT-A8 | US-3.4 | `GET /clubs?category=…&q=…` | approved and pending clubs | only approved clubs matching both | \[confirm\] |
| IT-A9 | Roles | `GET /users/me` `manages_clubs` | executive of a pending, then an approved club | false, then true | \[confirm\] |
| IT-A10 | US-4.2 | `PATCH /map/events/{id}/location` | another club's executive | 403 | \[confirm\] |
| IT-A11 | US-4.2 | `PATCH /map/events/{id}/location` | the event's executive, point on campus | 200, coordinates saved | \[confirm\] |
| IT-A12 | US-4.2 | `PATCH /map/events/{id}/location` | point off campus; unknown building | 422; 422 | \[confirm\] |
| IT-A13 | US-4.2 | `GET /map/events/placeable` | as a normal user | 403 "Club executives only" | \[confirm\] |

**Proof of success:** \[screenshot of `poetry run pytest -v tests/test_clubs_api.py tests/test_clubs_models.py`\]. Report: `docs/qa/abeed-results.xml`, `docs/qa/abeed-pytest-output.txt`.

**Manual acceptance tests:** AT-3.4 (request a club with a founding executive → Pending in My requests; unregistered executive email → inline error naming it), AT-A1 (admin approves one request, rejects one with a reason → club in `/clubs`; requester sees the reason), AT-A2 (admin → Users search → read-only directory with roles), AT-A3 (Events → Manage: draft, edit, publish, cancel → right status each step), AT-A4 (**Place a pin**, then **Move pin**, refresh → the pin stays). Result: \[confirm\].

**Defects found and resolved:** \[Abeed to fill\]

### 2.6 Harris Massroor: Club portfolio (US-3.6), join / leave, RSVP and event lifecycle

**Code under test:** `routers/club_portfolio.py`, `api_types/club_portfolio.py`, and the RSVP / lifecycle code in `routers/events.py` and `services/events.py` (`sign_up`, `is_signed_up`, `list_my_events`, the ended-event edit check, cancelled-event visibility). **Test files:** `test_club_portfolio_api.py`, `test_event_signups_api.py`. **Approach:** integration tests call each endpoint through `httpx.AsyncClient` on a fresh in-memory SQLite database per test, with the signed-in user swapped in, plus a refusal test for every role that must be blocked. **Test data:** an approved club with 3 executives and 4 members; a pending club and its requester; a normal user and an admin; published (future and past), draft, cancelled and ended events for the club.

| ID | Story | Unit / endpoint | Test data | Expected result | Result |
|----|-------|-----------------|-----------|-----------------|--------|
| IT-H1 | US-3.6 | `GET /clubs/{id}` | approved club with 3 executives | portfolio lists the 3 executives | \[confirm\] |
| IT-H2 | US-3.6 | `GET /clubs/{id}` as a normal user | pending club | 404 | \[confirm\] |
| IT-H3 | US-3.6 | `GET /clubs/{id}` as the requester / admin | own pending club | 200 / 200 | \[confirm\] |
| IT-H4 | US-3.6 | `member_count` | 3 executives + 4 members | 7 | \[confirm\] |
| IT-H5 | US-3.6 | upcoming / past events | 2 future, 5 past published, 1 draft | 2 upcoming; 5 past newest first; draft hidden | \[confirm\] |
| IT-H6 | US-3.6 | `GET /clubs/9999` | id that doesn't exist | 404 | \[confirm\] |
| IT-H7 | Join | `POST /clubs/{id}/join` | approved club / pending club / already a member | 200 / 404 / 409 | \[confirm\] |
| IT-H8 | Leave | `DELETE /clubs/{id}/join` | member / executive / not a member | 200 / 400 / 409 | \[confirm\] |
| IT-H9 | Members | `DELETE /clubs/{id}/members/{user}` | admin removes a member / an executive; normal user tries | 200 / 400 / 403 | \[confirm\] |
| IT-H10 | US-1.3A | `POST /events/{id}/signup` | published future event | attendee count + 1; signup status true | \[confirm\] |
| IT-H11 | US-1.3A | `POST /events/{id}/signup` twice | same user | counted once | \[confirm\] |
| IT-H12 | US-1.3A | `POST /events/{id}/signup` | draft / cancelled / ended event | 404 / 409 / 409 | \[confirm\] |
| IT-H13 | US-1.3A | `GET /events/mine` | signed up for an upcoming, an ended and a cancelled event | all 3, newest first | \[confirm\] |
| IT-H14 | Lifecycle | `PUT /events/{id}` | an event that has ended | 409 | \[confirm\] |
| IT-H15 | Lifecycle | `GET /events/{id}` | cancelled event as an attendee / non-attendee / executive | 200 / 404 / 200 | \[confirm\] |

**Proof of success:** \[screenshot of `poetry run pytest -v tests/test_club_portfolio_api.py tests/test_event_signups_api.py`\]. Report: `docs/qa/harris-results.xml`, `docs/qa/harris-runtime-validation-report.md` (with screenshots in `docs/qa/`).

**Manual acceptance tests:** AT-3.6 (seeded portfolio club → 3 executives, member count, 5 past events; new club → empty states), AT-1.3A (**I'm Going** → "You're going", count + 1, listed under Upcoming in My Events), AT-H1 (cancel an event you RSVP'd to → cancelled notice; an ended event moves to Past and can't be edited), AT-H2 (dashboard search "PAC" → building outline highlighted, map flies to it). Result: \[confirm\].

| \# | Defect | Found by | Severity | Resolution |
|----|--------|----------|----------|------------|
| 1 | MR !13 conflicted with `main` and mixed three features in one MR | Code review | high | Rebased and split into three MRs |
| 2 | Building outlines were fetched from Nominatim in each user's browser without an identifying User-Agent, and fuzzy name matching could pick the wrong building | Code review | medium | Outlines checked in as GeoJSON, fetched once by a script with a User-Agent (8a844a2) |
| 3 | Cancelled events became visible to every user | Code review | medium | Visible only to managers and people who signed up (e80f77b) |
| 4 | A duplicate building icon table, hard-coded hex colours, and clicks within 45 m of a building hijacked empty-map clicks | Code review | low | Shared `lib/building-icons.ts`, design tokens, select by label only |
| 5 | The edit form allowed an end time before the start time (only the backend rejected it) | Code review | low | Checked in the form (e80f77b) |

---

## 3. Product installation

### 3.1 Easy setup (recommended for the TA)

These steps are also on their own page: [Product Installation](Product-Installation).

One command runs everything on your computer: the app, a local Supabase (database, sign-in, photo storage), two ready-made accounts and demo data. No `.env` files, Supabase account or Google account needed.

1. Install and start **[Docker Desktop](https://www.docker.com/products/docker-desktop/)** (check with `docker compose version`).
2. Get the code and start it:

   ```bash
   git clone https://git.cs.usask.ca/cmpt370-group/cmpt370-project.git
   cd cmpt370-project
   docker compose up --build
   ```

3. Wait until the output settles (first run: several minutes), then open [http://localhost:5173](http://localhost:5173).
4. Press **Get Started**, then **Demo admin** or **Demo student**, then **Sign in**:

   | Account | Email | Password |
   |---------|-------|----------|
   | Admin (general admin, and runs every demo club) | `admin@example.com` | `admin-password` |
   | Student (has followed clubs, event sign-ups and liked photos) | `student@example.com` | `student-password` |

Notes:

- Stop with `Ctrl+C`. `docker compose up` again keeps the data; `docker compose down -v` wipes it.
- The local copy has no Google sign-in (that needs real Google credentials), so the sign-in page shows email and password. **Create account** makes a new account that goes through the setup wizard.
- "My location" is pinned to campus, so Incident now, Activity now and pin placement work from home.
- Needs internet for the map tiles and demo photos, and ports 5173, 8000 and 54321 free.
- Demo events in the past? `docker compose run --rm setup` re-times them. Something failing? `docker compose logs setup backend`.

### 3.2 Manual setup (alternative, with a hosted Supabase and Google sign-in)

#### Prerequisites

| Tool | Version | Check with |
|------|---------|------------|
| Python | 3.14 | `py -3.14 --version` (Windows) / `python3.14 --version` |
| Poetry | 2.x | `poetry --version` |
| Node.js | 20.19+ or 22.12+ | `node -v` |
| npm | 10+ (tested with 11.19) | `npm -v` |
| Git | any recent | `git --version` |
| Supabase project | free tier | supabase.com |

Main libraries (installed automatically): FastAPI, SQLAlchemy (async) + asyncpg, Pydantic, pytest; React, TypeScript, Vite, Tailwind CSS, shadcn/ui, Leaflet / react-leaflet, Supabase JS.

#### Get the code

```bash
git clone https://git.cs.usask.ca/cmpt370-group/cmpt370-project.git
cd cmpt370-project
```

#### Configure

1. **Supabase:** create a project, enable **Google** under Authentication → Providers, and add `http://localhost:5173/**` as a redirect URL. The full Google OAuth steps are in the README.
2. **Backend:** copy `backend/.env.example` to `backend/.env` and fill in:
   - `DATABASE_URL`: Supabase → Connect → **Session pooler**, with `postgresql+asyncpg://` at the start
   - `SUPABASE_URL`: your project URL
   - `ADMIN_EMAILS`: your email, to become a general admin
3. **Frontend:** copy `frontend/.env.example` to `frontend/.env` and fill in `VITE_API_URL=localhost:8000` (no `http://`, the app adds it), `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`. Optional: `VITE_TESTING_MODE=true` places you on campus without GPS.
4. **Database:** run each file in `backend/sql/` once, in date order, in the Supabase SQL Editor.

#### Install and run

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

### 3.3 Run the tests

```bash
cd backend && poetry run pytest -v      # backend tests
cd frontend && npm run lint && npm run build   # static checks
```

### 3.4 Using the product

| Role | How to get it | What you can do |
|------|---------------|-----------------|
| Normal user | Sign in and finish the setup wizard (easy setup: **Demo student**) | Browse and filter events, RSVP, campus map, join clubs, report and vote on incidents, Incident / Activity now |
| Club executive | Be a founding executive of an approved club (easy setup: **Demo admin**) | Create, publish, edit and cancel the club's events; place and move pins; edit the club page |
| General admin | Email in `ADMIN_EMAILS` (easy setup: **Demo admin**) | Approve or reject clubs, moderate incident reports, update incident status |

---

## 4. Contributions

| Member | Contributions to the final product | % |
|--------|------------------------------------|---|
| Mir Shabab Hasnat | **Project foundation (P0):** database models, role checks (`deps.py`), Supabase JWT auth, app shell and routing, the shared `CampusMap` component, seed modules, and the team plan that set file ownership and API contracts. **Sign up and roles (#26):** Google sign-in, 3-step setup wizard, admin bootstrap. **Community incidents (E2A):** incident report form with location and `INC-` reference, My reports (US-2.1A); heat map with filters, voting that moves severity at ±5, moderation and status tracking (US-2.2A); "N reports from M people" building summary with anonymous reporters (US-2.3A). **Map dashboard:** the signed-in home with pins, activity list, heat toggle, building labels and follow-me location; **Incident now** signals (backend and button); showcase seed data. **QA and coordination:** `docs/qa-plan.md`, test setup, user, incident and signal tests, LLM-assisted code review of Abeed's code, reviewing and merging MRs, the presentation slides. | 28.3 |
| Borhan Uddin | Campus events: backend (list, detail, create, edit, publish, cancel), events list and detail pages, Free / Paid filter and search (US-1.1A, US-1.2A). Campus map: `GET /map/events`, the `/map` page with pins, side panel, date filter and Refresh, Move pin wired to Abeed's tool (US-4.1A, US-4.2A). Corrected all 13 building coordinates from OpenStreetMap, with a SQL fix for existing events. **Activity now**: shared one-tap signal button, mint activity heat layer, per-building "N active · N incident" badges, and activity signal tests. QA: 23 automated tests for events and map, the full-flow acceptance tests above, and an LLM-assisted code review of Shabab's code. Final wiki page. | 28.3 |
| Muhammad Abeed Hassan | **Clubs (E3):** create a club with founding executives (US-3.4), My club requests, clubs page with categories. **General admin:** approve and reject clubs, users tab, admin overview stats; removed the `is_club_admin` flag so any executive of an approved club manages it. **Advertise with a pin (US-4.2):** place or move an event pin, snap to a building, campus-only (`map_pins` API and `PinPlacementControl`). **Event management pages:** shared `EventForm` for New and Edit, managed events panel (draft, publish, edit, cancel). **QA:** club tests (`test_clubs_api.py`, `test_clubs_models.py`), LLM-assisted code review of Harris's code. \[Docker Compose setup for installation, if finished\] | 28.3 |
| Harris Massroor | **Club portfolio (US-3.6):** description, executives, members and the club's events, with join / leave. **Sign up for an event (US-1.3A):** "I'm Going" button and My Events (upcoming, past, cancelled). **Event lifecycle:** ended events leave the map and lists and move to the club's past events, ended events can't be edited, cancelled events show a banner. **Buildings:** building search with outlines on the map (OpenStreetMap footprints), building labels and icons across the app, improved location picker. **QA:** portfolio and RSVP tests (`test_club_portfolio_api.py`, `test_event_signups_api.py`), runtime validation report with screenshots, LLM-assisted code review of Borhan's code. | [15 |

_Percentages agreed by the whole team (total 100%)._

---

## 5. AI use disclosure

We used AI tools throughout this project and disclose that use here. Every member reviewed, tested and is responsible for all code and documents submitted under their name.

**Tools used:** Claude Code (Anthropic) in the repository, and Claude (claude.ai) for planning and writing.

| How AI was used | Details | Human responsibility |
|-----------------|---------|----------------------|
| **Writing code** | Features were implemented with Claude Code from prompts written by the team. The prompts are in `docs/team-plan.md` §8 (P0, B1–B8 and the other members' prompts), and they enforce our file ownership, API contracts and design system. | Each owner reviewed the generated code, ran it, tested it in the browser, and fixed or rejected what was wrong before opening a merge request. Every MR was reviewed by a teammate. |
| **Writing tests** | Most automated tests were generated by Claude Code from the test cases in `docs/qa-plan.md` §8 prompts. | The test cases (IDs, data and expected results) were designed by the team from our user stories and acceptance tests. Each owner ran their tests and checked that every test checks what its ID says. |
| **Code inspection** | Each member used Claude Code as an LLM reviewer of a teammate's code against our group checklist (Deliverable 3). | Each reviewer verified every LLM finding against the code and wrote their own assessment (agree / partly / disagree, with reasons) and the issues the LLM missed. |
| **Debugging and setup** | Claude helped diagnose setup and runtime errors (Python and Poetry setup, time zone data on Windows, database schema changes, git workflow). | We applied and verified each fix ourselves. |
| **Data** | Claude Code looked up building coordinates from OpenStreetMap for the seed data. | Each coordinate was checked against the map, with its OpenStreetMap source noted in `seed/buildings.py`. |
| **Documentation** | Claude helped draft parts of the QA plan, the wiki pages and the presentation text from our own notes, code and test results. | We checked the content against the code and our results and edited it. All results reported (Pass / Fail) come from tests we ran. |

**Limits we noticed:** the AI sometimes produced code that didn't fit our contracts or file ownership, overstated the severity of review findings, or miscounted results. These were caught in review and testing, which is why every change went through an MR, tests and a teammate's review.

### Optional: updated previous deliverables

Product vision, architecture (component diagram), personas and epics are updated in the final presentation slides (slides 3–9).