---
title: Deliverable 3
---
---
title: Deliverable 3
---

# Deliverable 3: Quality Assurance and Product (Version 2)

**Team:** Mir Shabab Hasnat (pnh498) · Borhan Uddin (hvr193) · Muhammad Abeed Hassan (gva135) · Harris Massroor (\[NSID\])

| \# | Section | Type | Status |
|----|---------|------|--------|
| 1 | [Product Version 2 and backlog](#1-product-version-2-and-backlog) | Individual | :white_check_mark: All four |
| 2 | [Test / QA Plan](#2-test--qa-plan) | Group | :white_check_mark: |
| 3 | [Unit testing evidence](#3-unit-testing-evidence) | Individual | Shabab :white_check_mark: · Borhan:white_check_mark:, Abeed, Harris: test cases planned, results :hourglass_flowing_sand: |
| 4 | [Inspection: group checklist](#4-inspection-group-checklist) | Group | :white_check_mark: |
| 5 | [Inspection: individual code review reports](#5-inspection-individual-code-review-reports) | Individual | Shabab :white_check_mark: · Borhan :white_check_mark: · Abeed :hourglass_flowing_sand: · Harris :hourglass_flowing_sand: |
| 6 | [Contributions and action plan](#6-contributions-and-action-plan) | Group | Contributions :white_check_mark: · percentages and others' action plans :hourglass_flowing_sand: |

---

## 1. Product Version 2 and backlog

### 1.1 What Version 2 adds

|  | Version 1 (Deliverable 2) | Version 2 (this deliverable) |
|--|---------------------------|------------------------------|
| **Epics implemented** | E1A Campus Events (browse and filter), E2A Community Incident Reporting, E3 club portfolio | **New epics: E4 Campus Map** (campus map, interactable event pins, pin placement) and **E3 Clubs Coordination and Management** (club creation, ratification and general admin controls). **Completed:** E1A Campus Events (event management, RSVP, event lifecycle) and E2A Community Incident Reporting (resolution tracking, instant signals) |
| **Stories** | US-1.1A Browse upcoming events · US-1.2A Filter by free / paid + search · US-2.1A Structured incident report · US-2.2A Incident heat map with filters, voting and moderation · US-2.3A Unique reporters vs total reports · US-3.6 Club portfolio | US-4.1A Campus map · US-4.2A Interactable event pins · US-4.2 Advertise an event with a pin · US-3.4 Create a club and add founding executives (+ general admin approve / reject) · US-1.3A Sign up for an event (without reminders) · event management for club executives · join / leave a club · #26 setup wizard and roles · map dashboard, instant signals and building search (new features) |

- **Source code:** all code is on `main` in GitLab: https://git.cs.usask.ca/cmpt370-group/cmpt370-project
- **Backlog:** \[link to the GitLab issue board\]. Stories are kept in To Do / Doing / Test / Done.
- **How to run:** see the repository `README.md` (backend: `poetry run uvicorn backend.backend_api:app --reload`; frontend: `npm run dev`).

### 1.2 Implementation status by member

#### Mir Shabab Hasnat

| Feature / story | Version 2 work | Status |
|-----------------|----------------|--------|
| US-2.1A Structured incident report | Report form with validation, `INC-…` references, My reports page | :white_check_mark: Done |
| US-2.2A Incident heat map | Heat layer with category, severity and date filters; community voting that moves severity at ±5 net votes; admin moderation (approve / delete) | :white_check_mark: Done |
| US-2.2A Resolution tracking (new) | Admins move approved reports through Submitted → In progress → Resolved (`PATCH /admin/incidents/{id}/status`, Track status view) | :white_check_mark: Done |
| US-2.3A Unique reporters vs total reports | Building summary ("N reports from M unique reporters") without revealing reporters | :white_check_mark: Done |
| "Incident now" instant signals (new) | One-tap signal shown on the heat map for 12 h, 10-minute cooldown per kind, campus-only | :white_check_mark: Done |
| Map dashboard (new) | Signed-in home is a full campus map: event and incident pins, activity list, search, filter chips, heat toggle, follow-me location and Re-center | :white_check_mark: Done |
| Community incidents table (new) | `/incidents` table of approved reports with the same filters as the heat map | :white_check_mark: Done |
| #26 Sign up and roles | Three-step setup wizard (name and pronouns, campus role and program, interests); `ADMIN_EMAILS` admin bootstrap; sign-in fixes for deleted accounts and account switching | :white_check_mark: Done |
| Shared foundation (P0) | App shell, design system, shared models, role checks, seed data, routes for every feature | :white_check_mark: Done (Version 1, maintained) |
| QA (this deliverable) | Test setup (pytest dev dependencies), QA plan, my test files, reviews of MR !13 and the `feat/map` MR | :white_check_mark: Done |

#### Borhan Uddin

| Feature / story | Version 2 work | Status |
|-----------------|----------------|--------|
| US-1.1A Browse upcoming events | Events table (poster or placeholder, date and time, location, cost, attendee count, club link, "Happening now" pill) and the full event detail page | :white_check_mark: Done |
| US-1.2A Filter by free / paid + search | Free / Paid / All toggle with counts, case-insensitive search by name, filters kept in the URL | :white_check_mark: Done |
| Event management backend | Create (as a draft), edit, publish and cancel events, with checks that only the club's executives (or an admin) can do it | :white_check_mark: Done |
| Map backend (B5) | `GET /map/events`: published events that haven't ended, using the event's own pin or else its building's coordinates, with a `from` / `to` date window | :white_check_mark: Done |
| US-4.1A Campus map (B6) | `/map` page: pins in the design colours (mint live, pink upcoming, yellow selected), sidebar list with Live now / Upcoming counts, Today / This week / All upcoming filter, legend, "No events available" state | :white_check_mark: Done |
| US-4.2A Interactable event pins (B7) | Click a pin for the side panel with event details and "View details"; Refresh button and refresh when the tab regains focus; events sharing a building fanned out so none hide each other | :white_check_mark: Done |
| Move pin integration | "Move pin" for club executives, wired to Abeed's pin placement tool; pins are refetched after a save (fixed pins vanishing after "Place a pin") | :white_check_mark: Done |
| Building coordinates | All 13 buildings corrected from OpenStreetMap (most were 100–726 m off), plus a one-off SQL to move existing events without touching hand-placed pins | :white_check_mark: Done |

#### Muhammad Abeed Hassan

| Feature / story | Version 2 work | Status |
|-----------------|----------------|--------|
| US-3.4 Create a club and add founding executives | Club request form (name, category, description, founding executives by email with titles); checks for unknown or repeated emails and taken names; the requester is added as Founder; a rejected request can be fixed and resubmitted | :white_check_mark: Done |
| US-3.4 My club requests | The requester sees each request's status (pending / approved / rejected) and the rejection reason | :white_check_mark: Done |
| General admin: club review | Review queue (oldest pending first), approve (records the ratification date and reviewer) or reject with a required reason; admin overview stats | :white_check_mark: Done |
| General admin: user directory | Read-only search of users with their role and the approved clubs they run | :white_check_mark: Done |
| Club roles | Removed the separate "club admin" flag: executives of an approved club manage it | :white_check_mark: Done |
| Club directory | Approved clubs with search, category filter, result count and "clear filters" | :white_check_mark: Done |
| Event management pages | Create / edit event form and the manage-events panel for club executives (drafts, publish, cancel); Events tab on the admin page | :white_check_mark: Done |
| US-4.2 Advertise an event with a pin | "Place a pin" / "Move pin" tool on the campus map: pick an event, drag the pin or snap to a building, kept inside campus, only for the executive's own clubs | :white_check_mark: Done |

#### Harris Massroor

| Feature / story | Version 2 work | Status |
|-----------------|----------------|--------|
| US-3.6 Club portfolio | Portfolio page with the club's description, executives, member count, and upcoming and past events; pending clubs hidden except from their requester and admins | :white_check_mark: Done |
| Join / leave a club (stretch) | Members can join and leave approved clubs; executives can't leave this way; admins can remove a member | :white_check_mark: Done |
| US-1.3A Sign up for an event (without reminders) | "I'm Going" button with live attendee count; My Events page grouped into Upcoming, Past and Cancelled | :white_check_mark: Done |
| Event lifecycle | Ended events drop off the events list and map automatically and can't be edited; cancelled events show a cancellation notice and stay visible to the people who signed up | :white_check_mark: Done |
| Building labels and search | Building names with icons in event and incident lists; building search results on the dashboard map (Enter or click to select) | :white_check_mark: Done |
| Building outlines | Selected buildings are outlined on the dashboard map and the incident location picker, from OpenStreetMap outlines stored in the repo | :white_check_mark: Done |

---

## 2. Test / QA Plan

> The full plan, with every test case, is in the repository at [`docs/qa-plan.md`](https://git.cs.usask.ca/cmpt370-group/cmpt370-project/-/blob/main/docs/qa-plan.md). This section summarises it.

### 2.1 Introduction: quality assurance strategies

University Hub is a FastAPI backend and a React frontend that share one Supabase (Postgres) database. We combine **preventive** checks, which stop problems before code reaches `main`, with **detective** checks, which find problems in code that's already written:

| Strategy | Type | What we do |
|----------|------|------------|
| Static checks | Preventive | `npm run lint` (ESLint) and `npm run build` (TypeScript) must pass, and the backend must start, before any merge request is merged. |
| Unit testing | Detective | Automated pytest tests call business rules and request validation directly with fixed inputs. |
| Integration testing | Detective | Automated pytest tests call each endpoint through the real FastAPI app, checking routing, role checks, database queries and response shape together. |
| Code review and inspection | Preventive | Every merge request is reviewed by a teammate before merging; each person also inspects another person's code with an LLM and our checklist (sections 4 and 5). |
| Acceptance testing | Detective | The D1 acceptance tests (AT-x.x) are run by hand in the browser on the merged `main`, with pass/fail recorded. |
| Regression testing | Detective | All of the above re-run on `main` after the last merge and before the demo. |

Everyone tests the features they wrote, because the author knows the rules best, and a different person inspects that code.

### 2.2 Scope

**In scope: functional**

| Story / feature | Owner | Test levels |
|-----------------|-------|-------------|
| #26 Sign up, roles and setup wizard | Shabab | Unit, Integration, Acceptance |
| US-2.1A Structured incident report | Shabab | Unit, Integration, Acceptance |
| US-2.2A Heat map, filters, voting, moderation, resolution status | Shabab | Unit, Integration, Acceptance |
| US-2.3A Unique reporters vs total reports | Shabab | Integration, Acceptance |
| "Incident now" instant signals; map dashboard | Shabab | Integration, Acceptance |
| US-1.1A Browse upcoming events; US-1.2A Free / paid filter and search | Borhan | Unit, Integration, Acceptance |
| Event management backend (create, publish, edit, cancel) | Borhan | Unit, Integration |
| US-4.1A Campus map; US-4.2A Interactable event pins; building coordinates | Borhan | Integration, Acceptance |
| US-3.4 Create a club and add founding executives | Abeed | Unit, Integration, Acceptance |
| General admin: club review queue, approve / reject, user directory | Abeed | Integration, System |
| Event create / edit / manage pages; US-4.2 Advertise an event with a pin | Abeed | Integration, Acceptance |
| US-3.6 Club portfolio; join / leave a club | Harris | Integration, Acceptance |
| US-1.3A Event RSVP and My Events; event lifecycle (ended / cancelled) | Harris | Unit, Integration, Acceptance |
| Building labels, building search and outlines | Harris | Acceptance |

**In scope: non-functional**

| Requirement | How it is checked |
|-------------|-------------------|
| Authentication: every endpoint except `/health` needs a valid bearer token and a profile | Integration: no profile gives 403; a deleted Supabase user gives 401, not 500 |
| Authorization: normal user, club executive, general admin (team plan §2) | Integration: a normal user calling an admin or club-manager endpoint gets 403 |
| Privacy: incident responses never reveal the reporter | Integration test on every incident endpoint |
| Validation: bad input gives 422 naming the field | Unit tests on each request model |
| Performance: lists load in under 2 s with seed data | Manual: Chrome DevTools Network tab |
| Usability: loading, empty, error and data states; works at 375 px | Manual: DevTools device mode |
| Maintainability: lint and type checks pass | `npm run lint`, `npm run build` |

**Out of scope**

- Google sign-in and Supabase themselves (third-party). We only test that our API rejects requests without a valid session.
- Features out of scope for the product: reminders and notifications, room bookings, budgets, expenses, elections, poster upload.
- Automated frontend tests: no frontend test runner is installed, and the team agreed not to add packages. The frontend is covered by lint, build and manual acceptance tests.
- Load testing, mobile apps and older browsers (we test in current Chrome and Edge).
- Postgres-specific behaviour in automated tests, which run on an in-memory SQLite database. This is covered by the manual tests on Supabase.

### 2.3 Test methodology

**Deliverables:** this QA plan; the automated test files in `backend/tests/`; unit testing evidence per person (section 3); acceptance test results (pass/fail per AT); bug reports as GitLab issues; the group inspection checklist (section 4) and individual code review reports (section 5).

**Strategies / approach**

| Level | What it checks | How | When |
|-------|----------------|-----|------|
| Unit | Pure rules and request validation (`is_free`, `severity_from_votes`, "end time after start time", "at least one executive") | pytest, calling the function or Pydantic model directly | While coding |
| Integration | One endpoint end to end: route, role check, query, response shape | pytest + `httpx.AsyncClient` on the real FastAPI app, in-memory database, signed-in user swapped in | Before opening a merge request |
| System | A flow across features: an admin approves a club, its executive publishes an event, the event appears on the map | Manual, browser + seed data | After merging to `main` |
| Acceptance | Each D1 acceptance test, pass/fail recorded | Manual script, demoed to the TA | Before the demo |
| Regression | Everything above again | pytest + lint/build + the end-to-end script | After the last merge and before the demo |

**Test case design:** for each rule we test a normal value, a boundary value and an invalid value (equivalence partitioning and boundary value analysis). For each endpoint we test the success case, every role that must be refused, and a missing id. Black-box cases come from the API contracts and the D1 acceptance tests; white-box cases come from each `if` that raises an error in the service code.

**Test data:** every automated test builds its own in-memory SQLite database and adds just the users, clubs, events and reports it needs, so tests never touch the shared Supabase data or each other. Time-based tests use fixed times or wide margins, so results don't depend on the day they run. Manual tests use the seed data (`poetry run python -m backend.seed`).

**Bug reporting:** every bug is a GitLab issue labelled `bug` plus a severity (`sev::critical` = role check bypassed or data lost; `sev::high` = a Must story's acceptance test fails; `sev::medium` = wrong in some cases; `sev::low` = cosmetic), assigned to the file's owner. Each issue has steps to reproduce, expected result, actual result, a screenshot or error output, and who found it. It moves To Do → Doing (fixed, with a test that fails without the fix) → Test (merged with `Closes #n`) → Done (re-tested by the finder). A bug in someone else's code is reported to them, never fixed by the finder.

**Test tools**

| Purpose | Tool |
|---------|------|
| Backend unit and integration tests | pytest, pytest-asyncio, httpx, aiosqlite |
| Frontend static checks | ESLint, TypeScript (`npm run build`) |
| Manual API testing | Swagger UI at `http://localhost:8000/docs` |
| Manual UI testing | Chrome DevTools (device mode, Network, Console) |
| Database checks | Supabase SQL Editor |
| Bug tracking | GitLab Issues and board |
| Code review | GitLab merge requests; Claude Code for the LLM-assisted inspection |

### 2.4 Who tests what

| Person | Features tested | Test files (`backend/tests/`) | Inspects the code of |
|--------|-----------------|-------------------------------|----------------------|
| Mir Shabab Hasnat | Roles and setup wizard, incidents (E2A), signals, map dashboard | `test_users_api.py`, `test_incidents_api.py`, `test_signals_api.py` | Muhammad Abeed Hassan |
| Borhan Uddin | Events (E1A) and event management backend, campus map core (E4) | `test_events_api.py`, `test_map_api.py` | Mir Shabab Hasnat |
| Muhammad Abeed Hassan | Clubs (E3), general admin, event management pages, pin placement | `test_clubs_api.py` | Harris Massroor |
| Harris Massroor | Club portfolio, join / leave, RSVP and event lifecycle, building search | `test_club_portfolio_api.py`, `test_event_signups_api.py` | Borhan Uddin |

---

## 3. Unit testing evidence

Each member lists their unit test approach, test cases and test data, proof of success, and defects found and resolved. The full case tables are in `docs/qa-plan.md` §5.

### 3.1 Mir Shabab Hasnat: roles, setup wizard, incidents (E2A), signals

**Code under test:** `deps.py`, `routers/users.py`, `api_types/users.py`, `routers/incidents.py`, `services/incidents.py`, `api_types/incidents.py`, `routers/signals.py`, `services/signals.py`. **Test files:** `backend/tests/test_users_api.py`, `test_incidents_api.py`, `test_signals_api.py`.

**Approach.** Automated pytest tests at two levels. **Unit tests** call the rule or Pydantic model directly (`incident_reference`, `severity_from_votes`, `HEAT_WEIGHT`, `IncidentCreate`, `VoteIn`, `UserCreate`). **Integration tests** call each endpoint through the real FastAPI app with `httpx.AsyncClient`, against a fresh in-memory SQLite database per test, with the signed-in user swapped in so no Google sign-in is needed. Cases were chosen by equivalence partitioning and boundary value analysis (for example, 9 vs 10 description characters, and net votes +4 vs +5), plus a refusal test for every role that must be blocked. Each test is named after its case ID (for example `test_it_s13_no_response_reveals_who_reported`).

**Test data.** Each test creates its own rows: an admin (Ada), two normal users (Sam, Kai), two buildings (Place Riel, Arts Building), two categories (Maintenance, Safety), and reports built by a helper with chosen severity, moderation status, building and age. Larger scenarios are built in the test: 5 voters for IT-S11, and 25 reports from one user plus 5 from five others for IT-S12. `ADMIN_EMAILS` is set per test by overriding the settings.

**Test cases**

| ID | What is tested | Inputs (test data) | Expected result | Why it's tested | Result |
|----|----------------|--------------------|-----------------|-----------------|--------|
| UT-S1 | `POST /users/me`, listed admin email | email in `ADMIN_EMAILS` (different letter case) | `role = admin` | The first admin can only be created this way; case must not matter | Pass |
| UT-S2 | `POST /users/me`, unlisted email | email not listed | `role = user` | Nobody else may become admin by signing up | Pass |
| UT-S3 | Profile required for feature endpoints | valid token, no profile row | 403 "Complete onboarding first" | Users must finish setup before using features (role checks need the profile) | Pass |
| UT-S4 | Admin promotion on `GET /users/me` | email added to the list, then removed | promoted; never demoted | Existing accounts can be promoted later; removal mustn't silently lock an admin out | Pass |
| UT-S5 | Year of study only for students | staff / student with year "2" | cleared / kept | Non-students have no year of study | Pass |
| UT-S6 | Interests validation | `["Sports", "Juggling"]` | 422 "Unknown interest: Juggling" | Only the listed interests can be stored; the message names the bad one | Pass |
| IT-S1 | Setup wizard for a new account | name with spaces, repeated interest | 201, trimmed, de-duplicated, `onboarded_at` set | Finishing the wizard is what lets a new user in | Pass |
| IT-S2 | Setup wizard for an existing profile | `onboarded_at = null` | set once | Accounts from before the wizard are sent through it once | Pass |
| IT-S2b | Wizard validation | blank name, bad role, bad interest, year "9" | 422 each; name only gives 201 | Bad input is rejected, but every step except the name can be skipped | Pass |
| IT-S3 | Second profile for the same account | profile exists | 409 | One profile per account | Pass |
| UT-S7 | Reference format | id 123, id 1 | `INC-000123`, `INC-000001` | Users quote this reference, so it must be stable and padded | Pass |
| UT-S8 | Description length (boundary) | 9 chars, 9 chars + spaces, 10 chars | 422, 422, accepted | Boundary value: padding with spaces mustn't get around the 10-character minimum | Pass |
| UT-S9 | No future incident times | tomorrow / now + 4 min | 422 / accepted | Future reports make no sense, but slightly-off phone clocks must still work | Pass |
| UT-S10 | Location must be on campus (boundary) | 0.03° off, 0.019° off | 422 / accepted | The app only covers campus; tests both sides of the edge | Pass |
| UT-S11 | Severity from net votes (7 cases) | medium +5/+4/−5/−4, high +7, low −9, low +12 | high, medium, low, medium, high, low, medium | Core community rule: tests both ±5 boundaries, clamping and one-level-only | Pass |
| UT-S12 | Heat weights | low / medium / high | 0.4 / 0.7 / 1.0 | The heat map's intensity depends on these exact values | Pass |
| UT-S13 | Vote values | −1, 0, 1 / 2, −2 | accepted / 422 | A vote can't count more than once | Pass |
| IT-S4 | Create a report | valid report | 201, pending, reference matches id | Form reports must wait for admin approval | Pass |
| IT-S5 | Unknown category | `category_id = 999` | 422 on `category_id` | The form can highlight the exact field | Pass |
| IT-S6 | My reports | 2 mine, 1 someone else's | only mine, newest first | Users see only their own reports, in a stable order | Pass (after fixing defect 5) |
| IT-S7 | Heat map shows approved only | 1 approved, 1 pending | 1 point, weight 1.0 | Unreviewed reports must not appear publicly | Pass |
| IT-S8 | Filters combine with AND | 3 reports, each matching a different subset | only the one matching both | AT-2.2A: filters narrow results together | Pass |
| IT-S9 | Date range | 2- and 20-day-old reports; reversed range | only the recent one; 422 | Date filter is inclusive and rejects impossible ranges | Pass |
| IT-S10 | One vote per user | +1, +1, −1, 0 | score 1, 1, −1, 0 | One person can't inflate a report's severity | Pass |
| IT-S11 | Votes raise severity | 5 users vote +1 on medium | high at the 5th vote | End-to-end check of the voting rule through the API | Pass |
| IT-S12 | Building summary (US-2.3A) | 25 + 5 reports, plus 1 elsewhere and 1 pending | 30 reports, 6 unique reporters | AT-2.3A: shows whether one person or many report a problem | Pass |
| IT-S13 | Privacy | report by Sam, viewed by Kai, 4 endpoints | no reporter id, name or email anywhere | Reporters must stay anonymous to other users | Pass |
| IT-S14 | Moderation is admin-only | normal user / admin | 403 ×3 / approve 200 | Only general admins may approve or delete reports | Pass |
| IT-S15 | Status tracking | pending / approved / `"closed"` | 409 / 200 / 422 | Only approved reports can be tracked, with the three allowed statuses | Pass |
| IT-S16 | Delete a report | admin deletes twice | 204, gone from map and detail, then 404 | Deleted reports must disappear everywhere | Pass |
| IT-S17 | Instant signal shown for 12 h | on-campus signal | visible now, gone after 12 h | "Incident now" shows what's happening right now, then expires | Pass |
| IT-S18 | Signal cooldown | same kind / other kind within 10 min | 429 with `retry_after` / 201 | Stops one person flooding the heat map | Pass |
| IT-S19 | Signals only on campus | off-campus point | 422 | Signals outside campus are meaningless | Pass |

**Proof of success.** 40 tests, **40 passed** in 1.4 s.

```
$ cd backend && poetry run pytest -v tests/test_users_api.py tests/test_incidents_api.py tests/test_signals_api.py
...
tests/test_incidents_api.py::test_it_s12_summary_counts_reports_and_unique_reporters PASSED [ 80%]
tests/test_incidents_api.py::test_it_s13_no_response_reveals_who_reported PASSED [ 82%]
...
============================== 40 passed in 1.39s ==============================
```

\[Screenshot: paste the screenshot of the full `pytest -v` run here\]

Generated report and full output in the repo: `docs/qa/shabab-results.xml` (JUnit XML) and `docs/qa/shabab-pytest-output.txt`. The frontend `npm run lint` and `npm run build` also pass on the same commit.

**Defects found and resolved**

| \# | Defect | Found by | Severity | Resolution |
|----|--------|----------|----------|------------|
| 1 | Creating a profile for a Supabase user that had been deleted crashed with 500 | Manual testing | high | Returns 401 instead (commit 82f426e) |
| 2 | A stored session for a deleted Supabase user stayed signed in and every request failed | Manual testing | high | The session is signed out (300d90e) |
| 3 | The `INITIAL_SESSION` auth event let an unchecked session through before verification | Code review | medium | Only the verified session is used (c8b8b57) |
| 4 | Google sign-in reused the last account, so you couldn't switch accounts | Manual testing | low | The account picker is always shown (d1e9769) |
| 5 | Reports created at the same moment came back in a random order (My reports, heat map, incident list, moderation queue), for example all seeded reports | Unit test IT-S6 (failed with `[1, 2] != [2, 1]`) | low | Newest id breaks ties in all four queries; IT-S6 passes (6a07e17) |

### 3.2 Borhan Uddin: events (E1A), event management backend, campus map (E4)

**Borhan Uddin: run these tests and fill in the Result column, proof of success and defects.** Full cases: `docs/qa-plan.md`.

**Code under test:** `services/events.py`, `api_types/events.py`, `routers/events.py`, `routers/map.py`, `api_types/map.py`. **Test files:** `backend/tests/test_events_api.py`, `backend/tests/test_map_api.py`.

**Approach.** Automated pytest tests: **unit tests** call the rule or Pydantic model directly; **integration tests** call each endpoint through the real FastAPI app with `httpx.AsyncClient`, against a fresh in-memory SQLite database per test with the signed-in user swapped in. Cases use equivalence partitioning and boundary value analysis, plus a refusal test for every role that must be blocked. Time rules use a fixed clock (`NOW = 2026-10-20 12:00 UTC`) so results never depend on today's date.

**Test data.** A normal user; an executive of an approved club A; an executive of a second club B; one building. Events are created per test with chosen status (draft / published / cancelled), cost (0, 0.01, 25), times relative to now (ended, live, future) and location (own pin, building only, none).

**Test cases**

| ID | What is tested | Inputs (test data) | Expected result | Why it's tested | Result |
|----|----------------|--------------------|-----------------|-----------------|--------|
| UT-B1 | `is_free` | cost 0, 0.00, none | `True` | "Free" must include every way of storing zero (US-1.2A) | Pass |
| UT-B2 | `is_free` | cost 0.01, 25 | `False` | Boundary: one cent is already paid | Pass |
| UT-B3 | `is_happening_now` | start 30 min ago, end in 1 h | `True` | Drives the "Happening now" pill and live pins | Pass |
| UT-B4 | `is_happening_now` (boundaries) | start = now / end = now | `True` / `False` | An event is live from its start until, but not at, its end | Pass |
| UT-B5 | `EventWrite` model | end time = start time | 422 "End time must be after the start time" | Boundary value for the time rule | Pass |
| UT-B6 | `EventWrite` model | cost = −5 | 422 on `cost` | Negative prices are invalid | Pass |
| UT-B7 | `EventWrite` model | title of only spaces | 422 on `title` | Blank titles must not slip through after trimming | Pass |
| UT-B8 | `EventWrite` model | poster URL `ftp://x` | 422 "Poster URL must start with http:// or https://" | Only web images can be shown safely | Pass |
| UT-B9 | `_escape_like` | search `50%_off` | `%` and `_` escaped | Wildcards typed by users must match literally, not everything | Pass |
| IT-B1 | `GET /events` | 1 published future, 1 draft, 1 ended, 1 cancelled event | only the published future event | AT-1.1A: only upcoming, public events are listed | Pass |
| IT-B2 | `GET /events?cost=free` / `paid` | 3 free and 2 paid events | exactly 3 / exactly 2 | AT-1.2A: the filter must never mix free and paid | Pass |
| IT-B3 | `GET /events?q=CHESS` | "Chess Lessons", "Board Games" | only "Chess Lessons" | Search is case-insensitive | Pass |
| IT-B4 | `GET /events/{id}` as a normal user | a draft event | 404 | Drafts stay private to their club | Pass |
| IT-B5 | `POST /events` as a normal user | valid event | 403 | Only club executives can create events | Pass |
| IT-B6 | `POST /events` as a club executive | valid event | 201, status draft | New events start as drafts | Pass |
| IT-B7 | Publish then cancel | the executive's draft | published, then cancelled; gone from `GET /events` | The event lifecycle works end to end | Pass |
| IT-B8 | `PUT /events/{id}` by another club's executive | valid body | 403 | Executives can't edit other clubs' events | Pass |
| IT-B9 | `GET /events/managed` | executive of club A; events in A and B | only club A's events, all statuses | The manage page shows exactly your clubs' events | Pass |
| IT-B10 | `GET /map/events` | event with its own pin, event with only a building, event with neither | first two shown (second at the building); third left out | Pins fall back to the building and never appear at a random spot | Pass |
| IT-B11 | `GET /map/events` | draft, cancelled, ended and published future events | only the published future event | The map shows only what's on | Pass |
| IT-B12 | `GET /map/events?from=…&to=…` | event that started before `from` and is still running | included | "Today" must include events already in progress | Pass |
| IT-B13 | `GET /map/events` | `to` equal to `from` | 422 | Impossible date windows are rejected | Pass |
| IT-B14 | `GET /map/events` `can_manage` | the club's executive / a normal user | `true` / `false` | Only executives see "Move pin" | Pass |

**Proof of success.** 26 testcases passed in 0.74s.

![370-tests.png](uploads/be914a44ca466bcdf0475063158b44c1/370-tests.png){width="900" height="374"}

**Defects found and resolved**

| Defect | Found by | Severity | Resolution |
|--------|----------|----------|------------|
| 10 of 13 seeded buildings were 100–726 m from the real building (Engineering was south of College Drive), so every event and pin in them was misplaced | Code review against the OpenStreetMap outlines | medium | Fixed: coordinates from OpenStreetMap, plus a one-off SQL to move existing events without touching hand-placed pins |
| `GET /map/events` was empty and the `/map` page was a placeholder, so a pin saved with “Place a pin” vanished | Manual testing (reported by Abeed) | high | Fixed: B5–B7 implemented; the page refetches after a save |
| `/map?event=ID` deep-link code could never run, because `/map?event=` redirects to the dashboard | Code review of the `feat/map` MR -done by Shabab | low | Fixed: dead code removed |
| The building-coordinates SQL file started with a hidden UTF-8 byte-order mark, which `psql` can reject | Code review | low | Fixed: BOM removed (on `test/borhan`) |

### 3.3 Muhammad Abeed Hassan: clubs (E3), general admin, pin placement

**Code under test:** `api_types/clubs.py`, `routers/clubs.py`, `services/clubs.py`, `routers/admin_users.py`, `routers/map_pins.py`, `api_types/map_pins.py`.
**Test files:** `backend/tests/test_clubs_models.py` (unit tests UT-A1–A3) and `backend/tests/test_clubs_api.py` (integration tests: the 10 existing ones cover IT-A1–A5, IT-A7, IT-A9 and IT-A10; Deliverable 3 adds IT-A6, IT-A8 and IT-A11–A14). 20 tests in total, the new ones named by case ID.

**Approach.** Automated pytest tests at two levels. **Unit tests** construct the `ClubRequestCreate` Pydantic model directly (no HTTP, no database) and assert which field the `ValidationError` names, because that field name is what the frontend uses to highlight the input. **Integration tests** call each endpoint through the real FastAPI app with `httpx.AsyncClient`, against a fresh in-memory SQLite database per test, with the signed-in user swapped in (`get_current_user` override) so no Google sign-in is needed. Cases use equivalence partitioning and boundary value analysis (20 vs 21 executives; a 3-character name after trimming; a pin 0.019° vs 0.021° from the campus centre), plus a refusal test for every role that must be blocked (normal user, and a club executive who is not a general admin). Write tests read the result back through a *different* endpoint (for example `GET /map/events/placeable` after a `PATCH`), so they prove the change was committed and not just echoed back.

**Test data.** Built per test by the `env` fixture: an admin (Ada), normal users (Sam, Fran), an executive of the approved Chess Club (Cleo, President), a second approved club (Other Club) owned by Fran, one building (Thorvaldson), and one upcoming published event per club. Tests add what they need on top: club requests with valid and invalid names, categories and executive lists (none, 20, 21, an unregistered email, a repeated email in different case); a pending "Chess Openings" request; a cancelled event and an already-ended event for IT-A14.

**Test cases**

| ID | What is tested | Inputs (test data) | Expected result | Why it's tested | Test | Result |
|---|---|---|---|---|---|---|
| UT-A1 | `ClubRequestCreate` model | no executives | 422 on `executives` | A club needs at least one founding executive (US-3.4) | `test_ut_a1_request_needs_at_least_one_executive` | Pass |
| UT-A2 | `ClubRequestCreate` model | `""`, `"   "`; boundary `"  Ski  "` | 422 on `name`; `"Ski"` accepted | Every club needs a name; spaces can't fake one | `test_ut_a2_blank_name_rejected_after_trimming` | Pass |
| UT-A3 | `ClubRequestCreate` model | 20 / 21 executives | accepted / 422 on `executives` | Boundary: maximum 20 executives | `test_ut_a3_executive_list_boundary_20_ok_21_rejected` | Pass |
| IT-A1 | `POST /clubs` | valid request | 201, pending, requester added as "Founder" | AT-3.4: requests wait for approval; the founder runs the club | `test_create_request_pending_with_requester_as_founder` | Pass |
| IT-A2 | `POST /clubs` | unregistered executive email; same email twice | 422 at `executives[0].email` naming the email; 422 | The form shows exactly which email is wrong | `test_validation_and_unknown_email` | Pass |
| IT-A3 | `POST /clubs` | taken name in different case; resubmit after rejection | 409; 201 with same id, reason cleared | No duplicate clubs, but a rejected request can be fixed | `test_duplicate_name_409_and_resubmit_after_reject` | Pass |
| IT-A4 | `POST /admin/clubs/{id}/approve` | pending club; approve twice; id 9999 | approved with reviewer and time; 409; 404 | Ratification is recorded; wrong-state actions refused | `test_admin_review_flow_and_roles` | Pass |
| IT-A5 | `POST /admin/clubs/{id}/reject` | blank reason / a reason | 422 / reason shown in "My requests"; club not in directory | Rejections must be explained | `test_reject_stores_reason_for_requester`, `test_admin_review_flow_and_roles` | Pass |
| IT-A6 | `GET /admin/clubs` (with and without `?status=pending`) | as a normal user; as a club executive | 403 / 403 | Only general admins review clubs; being an executive is not enough | `test_it_a6_admin_club_queue_is_admin_only[student/clubby]` | Pass |
| IT-A7 | `GET /admin/users` | as admin, search "cle" | Cleo with `executive_of = ["Chess Club"]`; no edit route | Admins can find users without being able to edit them | `test_admin_users_directory_is_read_only` | Pass |
| IT-A8 | `GET /clubs?category=…&q=…` | approved Chess Club + pending Chess Openings (same category) | only Chess Club; no match when category differs | The public directory hides pending clubs; filters combine with AND | `test_it_a8_directory_hides_pending_clubs_and_combines_filters`, `test_directory_filters` | Pass |
| IT-A9 | `GET /users/me` `manages_clubs` | executive of a pending club, then after approval | false, then true | Management rights only once the club is approved | `test_me_reports_whether_the_user_manages_a_club`, `test_executive_manages_club_once_it_is_approved` | Pass |
| IT-A10 | `PATCH /map/events/{id}/location` | another club's executive | 403 | Executives can't move other clubs' pins | `test_pin_placement_permissions_and_validation` | Pass |
| IT-A11 | `PATCH /map/events/{id}/location` | the event's executive, point on campus | 200; coordinates read back from `/map/events/placeable` | US-4.2: the pin is saved where it was placed | `test_it_a11_executive_pin_is_saved_where_placed` | Pass (after fixing defect 2) |
| IT-A12 | `PATCH /map/events/{id}/location` | 0.019° inside / 0.021° outside the campus box; building 999 | 200 / 422 / 422; rejected requests don't move the pin | Pins stay on campus and on real buildings | `test_it_a12_pin_off_campus_or_unknown_building_rejected` | Pass |
| IT-A13 | `GET /map/events/placeable` | as a normal user | 403 "Club executives only" | The pin tool is only for executives | `test_it_a13_placeable_list_is_executives_only` | Pass |
| IT-A14 *(new)* | `PATCH /map/events/{id}/location` | a cancelled event; an ended event; a live event | 409 / 409 / 200 | Lifecycle rule (checklist A5): pins of events not on the map can't be moved | `test_it_a14_pin_of_cancelled_or_ended_event_cannot_move` | Pass (after fixing defect 1) |

**Proof of success.** 20 tests, **20 passed**, no warnings. The whole backend suite (27 tests, including Shabab's) also passes on the same branch.

```
$ cd backend && poetry run pytest -v tests/test_clubs_models.py tests/test_clubs_api.py
tests/test_clubs_models.py::test_ut_a1_request_needs_at_least_one_executive PASSED [  5%]
...
tests/test_clubs_api.py::test_it_a14_pin_of_cancelled_or_ended_event_cannot_move PASSED [ 95%]
tests/test_clubs_api.py::test_it_a8_directory_hides_pending_clubs_and_combines_filters PASSED [100%]
============================== 20 passed in 5.17s ==============================
```

[Screenshot: full `poetry run pytest -v tests/test_clubs_models.py tests/test_clubs_api.py` run]

Report and full output can be found in the repo: `docs/qa/abeed-results.xml` (JUnit XML) and `docs/qa/abeed-pytest-output.txt`.

**Defects found and resolved**

| # | Defect | Found by | Severity | Resolution |
|---|---|---|---|---|
| 1 | `PATCH /map/events/{id}/location` moved the pin of a cancelled or ended event (200). The placeable list hides those events, so the API contradicted itself and the event lifecycle (checklist A5) | Shabab's code review (finding L2), reproduced by new test IT-A14 (failed with `assert 200 == 409`) | medium | Returns 409 "This event is cancelled or has ended". The check runs *after* the permission check, so a non-manager still gets 403 and learns nothing about the event's state (`routers/map_pins.py`, commit [hash]) |
| 2 | The first version of fix 1 crashed with 500 (`TypeError: can't compare offset-naive and offset-aware datetimes`): SQLite returns `end_time` without a time zone, while Postgres keeps it | IT-A11, IT-A12, IT-A14 and the existing pin test failed after fix 1 | medium | `end_time` is treated as UTC when the zone is missing, the same way `services/signals.py` does (commit [hash]) |
| 3 | IT-A8 wasn't actually covered: the existing directory test seeded only approved clubs, so it couldn't show that pending clubs are hidden | Reviewing which test covers each case ID | low (test gap) | Added `test_it_a8_directory_hides_pending_clubs_and_combines_filters` |
| 4 | The unit tests produced 3 pytest warnings: `test_clubs_api.py` marks every test as asyncio, but unit tests are plain functions | Test run on Windows | low (test hygiene) | Moved UT-A1–A3 to `test_clubs_models.py`; the run is now warning-free |

**Known open defects (from Shabab's review, planned for the next milestone):** club deletion cascades from the founder's account (L1, high); approve/reject race (M1, medium); `ratified_on` uses the server date, not America/Regina (L3, low); field-shaped 422s in `map_pins.py` (L5, low).

### 3.4 Harris Massroor: club portfolio (US-3.6), join / leave, RSVP and event lifecycle

> :hourglass_flowing_sand: **Harris Massroor: run these tests and fill in the Result column, proof of success and defects.** Full cases: `docs/qa-plan.md`.

**Code under test:** `routers/club_portfolio.py`, `api_types/club_portfolio.py`, and the RSVP / lifecycle code in `routers/events.py` and `services/events.py` (`sign_up`, `is_signed_up`, `list_my_events`, the ended-event edit check, cancelled-event visibility). **Test files:** `backend/tests/test_club_portfolio_api.py`, `backend/tests/test_event_signups_api.py`.

**Approach.** Automated pytest tests: **unit tests** call the rule or Pydantic model directly; **integration tests** call each endpoint through the real FastAPI app with `httpx.AsyncClient`, against a fresh in-memory SQLite database per test with the signed-in user swapped in. Cases use equivalence partitioning and boundary value analysis, plus a refusal test for every role that must be blocked.

**Test data.** An approved club with 3 executives and 4 members; a pending club and its requester; a normal user and an admin; published (future and past), draft, cancelled and ended events for the club.

**Test cases**

| ID | What is tested | Inputs (test data) | Expected result | Why it's tested | Result |
|----|----------------|--------------------|-----------------|-----------------|--------|
| IT-H1 | `GET /clubs/{id}` | approved club with 3 executives | portfolio lists the 3 executives | AT-3.6: the Union sees who runs the club |  |
| IT-H2 | `GET /clubs/{id}` as a normal user | pending club | 404 | Unapproved clubs aren't public |  |
| IT-H3 | `GET /clubs/{id}` as the requester / admin | own pending club | 200 / 200 | The requester and admins can still see it |  |
| IT-H4 | `member_count` | 3 executives + 4 members | 7 | Executives count as members |  |
| IT-H5 | Upcoming / past events | 2 future, 5 past published, 1 draft | 2 upcoming; 5 past newest first; draft hidden | AT-3.6: activity history is shown correctly |  |
| IT-H6 | `GET /clubs/9999` | id that doesn't exist | 404 | Missing clubs fail cleanly |  |
| IT-H7 | `POST /clubs/{id}/join` | approved club / pending club / already a member | 200 / 404 / 409 | You can only join approved clubs, once |  |
| IT-H8 | `DELETE /clubs/{id}/join` | member / executive / not a member | 200 / 400 / 409 | Executives can't abandon a club this way |  |
| IT-H9 | `DELETE /clubs/{id}/members/{user}` | admin removes a member / an executive; normal user tries | 200 / 400 / 403 | Only admins remove members, never executives |  |
| IT-H10 | `POST /events/{id}/signup` | published future event | attendee count + 1; signup status true | AT-1.3A: "I'm Going" registers you |  |
| IT-H11 | `POST /events/{id}/signup` twice | same user | counted once | Repeated clicks can't inflate attendance |  |
| IT-H12 | `POST /events/{id}/signup` | draft / cancelled / ended event | 404 / 409 / 409 | You can't sign up for events that aren't on |  |
| IT-H13 | `GET /events/mine` | signed up for an upcoming, an ended and a cancelled event | all 3, newest first | My Events keeps your full history |  |
| IT-H14 | `PUT /events/{id}` | an event that has ended | 409 | Ended events can't be edited |  |
| IT-H15 | `GET /events/{id}` | cancelled event, as an attendee / non-attendee / executive | 200 / 404 / 200 | Attendees see the cancellation notice; others don't see cancelled events |  |

**Proof of success.** \[screenshot of `poetry run pytest -v` for the test files above\]![Deliverable_3_Test_output](uploads/046ba97748e57309c600d60cdf89cb91/Deliverable_3_Test_output.png){width=900 height=381}

**Defects found and resolved**

| \# | Defect | Found by | Severity | Resolution |
|----|--------|----------|----------|------------|
|  |  |  |  |  |

---

## 4. Inspection: group checklist

We started from the lecture's code inspection checklist and adapted it to University Hub. We removed items that don't apply to our stack and added items for our own risks: role checks on every endpoint, reporter privacy, the frozen database schema, campus time zones, our design system and file ownership. Each item has an ID so reviewers and the LLM can cite it. Every reviewer marks each item **Pass**, **Fail** (with file:line) or **N/A**.

**A. Requirements and correctness**

| ID | Check |
|----|-------|
| A1 | The code does what the user story and its D1 acceptance test (AT-x.x) say, including the negative and edge cases. |
| A2 | Every endpoint matches its API contract in the team plan §5: path, method, fields, status codes. Fields consumed by others are never renamed or removed. |
| A3 | Boundary values are handled deliberately: empty strings, zero cost, start = end time, coordinates on the campus edge, maximum list lengths. |
| A4 | Times are stored in UTC, and "today" and day boundaries use the campus time zone (America/Regina), not the server's. |
| A5 | State changes follow the allowed lifecycle (club pending → approved / rejected; event draft → published → cancelled; incident pending → approved), and actions on the wrong state are refused with 409. |

**B. Security, authorization and privacy**

| ID | Check |
|----|-------|
| B1 | Every feature endpoint depends on `get_current_profile` (signed in and onboarded), never only `get_current_user`. |
| B2 | Admin-only routes use `require_admin`; club-managed actions use `ensure_can_manage_club` / `get_managed_club_ids`. A normal user gets 403. |
| B3 | User identity (id, email) comes from the verified token, never from the request body or query. |
| B4 | Incident reporters are never exposed: no reporter id, name or email in any response, including anonymous reports and summaries. |
| B5 | User text used in `LIKE` / `ILIKE` searches is escaped (`autoescape=True` or `_escape_like`), so `%` and `_` match literally. |
| B6 | No secrets, tokens or personal data are committed (`.env` stays ignored), and frontend checks are only for UX, not security. |

**C. Data and database**

| ID | Check |
|----|-------|
| C1 | No column changes are made to existing tables in `models/`; they go in `backend/sql/<date>-<name>-<what>.sql` (`create_all` never alters tables). |
| C2 | Each foreign key's `ondelete` (CASCADE / SET NULL) is a deliberate choice: deleting a user or club never silently removes data other people own. |
| C3 | Uniqueness rules (for example case-insensitive club names) are enforced by the database, not only by a check in Python. |
| C4 | List endpoints use a fixed number of queries, not one per row (no N+1). |
| C5 | Concurrent requests can't produce an invalid state: check-then-write sequences use a row lock, a conditional update, or a unique constraint. |
| C6 | Lists have a deterministic order, with a tie-breaker (usually `id`) after any timestamp sort. |

**D. Validation and error handling**

| ID | Check |
|----|-------|
| D1 | All input is validated by a Pydantic model or query type, with limits (lengths, ranges, allowed values). Invalid input gives 422 naming the field. |
| D2 | Errors use one consistent shape, so the frontend can attach them to form fields (FastAPI's `[{loc, msg, type}]` for field errors). |
| D3 | Status codes are correct and consistent: 401 no session, 403 not allowed, 404 not found (or hidden), 409 conflict or wrong state, 422 invalid. |
| D4 | No unhandled exception can produce a 500 for expected situations (missing rows, duplicates, deleted users). |

**E. Frontend and design system**

| ID | Check |
|----|-------|
| E1 | Colours use design tokens (`bg-brand-*`, `text-ink`, CSS variables), never hard-coded hex values. |
| E2 | Every list has loading, empty, error (with Retry) and data states. |
| E3 | The page works at 375 px wide with no horizontal page scroll. |
| E4 | Maps use the shared `<CampusMap>`; shadcn / base-ui components use the `render` prop, not `asChild`. |
| E5 | Forms highlight invalid fields inline and keep the values the user entered. |

**F. Maintainability**

| ID | Check |
|----|-------|
| F1 | The file belongs to its author per team plan §3.3, and its header names the owner. |
| F2 | Imports come from submodules (`backend.api_types.events`), not package re-exports. |
| F3 | No duplicated logic or constants: shared helpers (for example `card_select`, campus bounds, icon tables) are reused. |
| F4 | Names are clear; comments explain _why_, not _what_; there's no dead or unreachable code. |

**G. Testing**

| ID | Check |
|----|-------|
| G1 | Each business rule and endpoint has a test, including every role that must be refused. |
| G2 | Tests are independent of each other and of today's date. |
| G3 | Each fixed bug has a test that would have caught it. |
| G4 | `poetry run pytest`, `npm run lint` and `npm run build` pass. |

---

## 5. Inspection: individual code review reports

Each member used an LLM agent to review another member's code against the group checklist (section 4), then critically assessed the LLM's output. Nobody reviewed their own code.

| Reviewer | Code reviewed (author) |
|----------|------------------------|
| Mir Shabab Hasnat | Muhammad Abeed Hassan |
| Borhan Uddin | Mir Shabab Hasnat |
| Muhammad Abeed Hassan | Harris Massroor |
| Harris Massroor | Borhan Uddin |

### 5.1 Mir Shabab Hasnat reviewing Muhammad Abeed Hassan

#### 1. Code reviewed and its author

**Author:** Muhammad Abeed Hassan. **Feature:** E3 club requests and general admin review (US-3.4), the admin user directory, and event pin placement (US-4.2). **Version reviewed:** `main` at commit `fb9c074`.

| File | Lines | What it does |
|------|-------|--------------|
| `backend/src/backend/api_types/clubs.py` | 80 | Request / response models for club requests and the directory |
| `backend/src/backend/routers/clubs.py` | 72 | `POST /clubs`, `GET /clubs`, `GET /clubs/requests/mine`, `/admin/clubs` list, approve, reject |
| `backend/src/backend/services/clubs.py` | 251 | Club request creation and resubmission, directory query, admin approve / reject |
| `backend/src/backend/routers/admin_users.py` | 60 | `GET /admin/users` read-only user directory |
| `backend/src/backend/routers/map_pins.py` | 99 | `GET /map/events/placeable`, `PATCH /map/events/{id}/location` |
| `backend/src/backend/api_types/map_pins.py` | 29 | Pin placement models |

Related context the LLM was also given: `models/club.py`, `deps.py` (role checks) and `tests/test_clubs_api.py`.

#### 2. Criteria and checklist given to the LLM

**LLM used:** Claude Code (Claude Opus 5.5), run in the repository, so it could open the files above and the related models, role checks and tests.

**Checklist:** the full group checklist in section 4 (items A1–G4), pasted into the prompt.

**Prompt:**

> You are reviewing a teammate's code for a university software engineering project (University Hub: FastAPI + SQLAlchemy async backend, Postgres via Supabase, React frontend). Review only these files, written by Muhammad Abeed Hassan: `api_types/clubs.py`, `routers/clubs.py`, `services/clubs.py`, `routers/admin_users.py`, `routers/map_pins.py`, `api_types/map_pins.py`. You may read `models/club.py`, `models/event.py`, `deps.py` and `tests/test_clubs_api.py` for context. The requirements are user story US-3.4 (any user requests a club with founding executives; a general admin approves or rejects it with a reason) and US-4.2 (a club's executives place and move their events' map pins), and the API contract in `docs/team-plan.md` §5.3 and §5.5.
>
> Check the code against every item of this checklist: \[group checklist A1–G4\]. For each problem, give: the checklist ID, file and line, what is wrong, a concrete scenario where it causes a failure, a severity (high / medium / low), and a recommended fix. Don't report style preferences as defects. Then list the checklist items the code clearly passes.

#### 3. Issues and recommendations identified by the LLM

| \# | Checklist | Location | Issue found by the LLM | LLM recommendation | LLM severity |
|----|-----------|----------|------------------------|--------------------|--------------|
| L1 | C2 | `models/club.py` `requested_by` (used by `services/clubs.py`) | `clubs.requested_by` is `ON DELETE CASCADE`. If the founder's account is deleted, the whole club is deleted, and through `club_members` and `events` (also CASCADE) all its members and events go with it, even for an approved club with other executives. | Use `SET NULL` (make the column nullable) or `RESTRICT`, via a `backend/sql` migration, and show "former member" as the requester. | high |
| L2 | A5, B2 | `routers/map_pins.py:62-85` | `PATCH /map/events/{id}/location` doesn't check the event's status or end time. `GET /map/events/placeable` hides cancelled and ended events, but a direct PATCH can still move their pins. | Return 409 for cancelled or ended events, matching the placeable list. | medium |
| L3 | A4 | `services/clubs.py:234` | `ratified_on = date.today()` uses the server's local date. On a UTC server, a club approved after 6 pm in Saskatoon is recorded as ratified the next day. | Use the campus date: `datetime.now(ZoneInfo("America/Regina")).date()`. | low |
| L4 | C3, C5 | `services/clubs.py:40-45`, `models/club.py` | Name uniqueness is checked case-insensitively in Python, but the database's `UNIQUE(name)` is case-sensitive. Two requests at the same time for "Chess Club" and "chess club" both pass the check and both insert. | Add a unique index on `lower(name)` in a `backend/sql` file; keep the `IntegrityError` → 409 handling. | low |
| L5 | D2 | `routers/map_pins.py:75,77` | The 422 errors use a plain string (`"That location is outside campus"`), while the rest of the API (including `services/clubs.py`) uses the field-shaped `[{loc, msg, type}]`. The frontend can't attach them to a field. | Return field-shaped errors (`loc: ["body", "latitude"]`, `["body", "building_id"]`). | low |
| L6 | F3 | `routers/map_pins.py:16-21` | The campus bounds (centre ± 0.02°) are copied from `api_types/incidents.py` and the frontend's `lib/campus.ts`. If one changes, pins and incidents disagree about what's on campus. | Move the bounds to one shared backend module. | low |
| L7 | A3 | `routers/admin_users.py:52` | The user search is limited to 50 rows with no indication that results were cut off, so an admin can't find user 51 without typing a search. | Return a total count or a "more results" flag, or paginate. | low |
| L8 | D3, B2 | `routers/map_pins.py:69-72` | The 404 check runs before the permission check, so any executive can learn whether an event id exists (including another club's draft) by getting 404 vs 403. | Return 404 for both "doesn't exist" and "not yours". | low |
| L9 | F4 | `routers/clubs.py:21,57-58` | `require_admin` is declared on the admin router and again as a parameter of `approve` and `reject`, so the admin check runs twice. | Remove the router-level dependency, or don't repeat it in the handlers. | low |
| L10 | F4 | `services/clubs.py:28` | `_field_error` uses the literal `422` instead of `status.HTTP_422_UNPROCESSABLE_CONTENT`, unlike the rest of the file. | Use the named constant. | low |

**Items the LLM reported as passing:** A1, A2 (fields match §5.3, with `reviewed_by` / `reviewed_at` added without breaking the contract), B1, B2 (admin routes and pin edits are protected), B3 (the requester always comes from the token), B5 (club and user searches use `autoescape=True`), C4 (`to_request_out` serialises any number of clubs with two queries), C6 (request lists sort by `created_at` then `id`), D1 (executive emails are normalised and validated; 1–20 executives), G1 (the existing tests cover creation, duplicates, resubmission, approve / reject, roles and pin permissions).

#### 4. My assessment of the LLM's feedback

| \# | Agree? | Why |
|----|--------|-----|
| L1 | **Agree, high** | I checked `models/club.py`, `models/event.py` and `club_members`: all three foreign keys are `ON DELETE CASCADE`, and `users.id` itself cascades from Supabase's `auth.users`. So deleting one Supabase account would erase a ratified club, all its memberships and all its events. That's real data loss for other people (checklist C2). The fix needs a SQL migration, because the schema is frozen. |
| L2 | **Agree, medium** | Confirmed: the PATCH handler only checks that the event exists and that the caller manages its club. Moving a cancelled or ended event's pin has no visible effect today (neither is shown on the map), so the impact is small, but the API contradicts its own placeable list and the event lifecycle rule (A5). A 409 check is a two-line fix, so I'd rate it low to medium. |
| L3 | **Agree, low** | Correct: `date.today()` uses the server's time zone, and our incident code already uses `America/Regina` for the same reason. It only affects the displayed ratification date, so it's low severity. |
| L4 | **Partly agree** | The analysis is right: the database constraint is case-sensitive while the check is not. But the race needs two people to request nearly the same name within milliseconds, which is very unlikely for a campus club list. I'd fix it only because the fix (one `lower(name)` unique index) is cheap. |
| L5 | **Agree, low** | Confirmed at lines 75 and 77. Abeed's own club errors use the field shape, so this is an inconsistency in one file. In practice the map tool shows these as a toast, so users still see the message. |
| L6 | **Agree, low** | The same numbers appear in three places. It's a maintainability issue, not a bug today. |
| L7 | **Partly agree** | The limit is a reasonable safeguard, and with our number of users it never triggers. "Showing the first 50 — refine your search" in the UI would be enough; pagination is overkill. |
| L8 | **Disagree** | Event ids are sequential and the 404 / 403 difference only reveals that an id exists, not any of its data. The rest of the codebase (events, incidents) uses the same 404-then-403 pattern, so "fixing" it here alone would make the API less consistent for no real security gain. |
| L9 | **Disagree** | This is a false positive. FastAPI caches a dependency within one request, so `require_admin` runs once. The parameter is there to get the admin `User` object, which approve / reject need to record `reviewed_by`. The code is correct as written. |
| L10 | **Disagree (style only)** | Using `422` directly is a style preference, not a defect, and the prompt asked the LLM not to report style preferences. It doesn't affect behaviour. |

Overall, the LLM found the most important issue (L1), which I would probably have missed because it sits in the model's foreign keys rather than in the service code being reviewed. Two of its findings (L9 and L10) were wrong or not real defects, which shows why its output has to be checked against the code and the framework's behaviour.

#### 5. Additional issues I found that the LLM did not

| \# | Checklist | Location | Issue | Recommendation | Severity |
|----|-----------|----------|-------|----------------|----------|
| M1 | C5, A5 | `services/clubs.py:222-251` | **Approve / reject race.** `_get_pending` reads the club, checks it's pending, then the update is committed without a lock or a conditional `WHERE status = 'pending'`. If two admins act on the same request at the same moment, both pass the check and the last commit wins. A club can end up `rejected` with `ratified_on` already set by the approval, since `reject_request` doesn't clear it. | Lock the row (`db.get(Club, id, with_for_update=True)`) or use `UPDATE … WHERE status = 'pending'` and return 409 when no row changed. | medium |
| M2 | G1 | `tests/test_clubs_api.py` | No test covers moving the pin of a cancelled or ended event (L2), or the resubmission path where the previous request's executives are replaced. | Add tests IT-A11/IT-A12 variants for these cases (QA plan §5.3). | low |

#### 6. Overall assessment of the code quality

Abeed's code is **good quality overall**. It's well structured (thin routers, logic in `services/clubs.py`, separate request / response models), clearly commented where the reasoning isn't obvious (for example why the reviewer can be missing), and careful about performance: request lists serialise with two queries regardless of size. Security basics are solid. Every route requires a profile, admin routes and pin edits are role-checked, the requester always comes from the token, and searches escape `%` and `_`. Validation is thorough, and errors are field-shaped so the form can highlight the exact executive email that's wrong. The existing tests cover the main flows and role refusals.

The main weaknesses are at the **data-integrity edges** rather than in the main flows: the cascade that would delete an approved club with its founder's account (L1), the approve / reject race (M1), and the pin endpoint not enforcing the event lifecycle (L2). L1 and M1 are worth fixing before the final version; the rest are low-severity consistency items.

### 5.2 Borhan Uddin reviewing Mir Shabab Hasnat

#### 1. Code reviewed and its author

**Author:** Mir Shabab Hasnat. **Feature:** E2A Community Incident Reporting (US-2.1A structured report, US-2.2A heat map with filters, voting, moderation and resolution status, US-2.3A unique reporters vs total reports) and the "Incident now" instant signals. **Version reviewed:** `main` at commit `c175002`.

| File | Lines | What it does |
|------|-------|--------------|
| `backend/src/backend/api_types/incidents.py` | 237 | Request / response models, campus and "not in the future" validation, severity-from-votes rule |
| `backend/src/backend/routers/incidents.py` | 153 | `POST /incidents`, `/mine`, `/heatmap`, `/summary`, detail, vote; admin list, approve, status, delete |
| `backend/src/backend/services/incidents.py` | 379 | Report creation, filters (campus-day boundaries), heat map, voting, moderation, building summary |
| `backend/src/backend/api_types/signals.py` | 29 | Instant signal models |
| `backend/src/backend/routers/signals.py` | 37 | `POST /signals`, `GET /signals`, cooldowns |
| `backend/src/backend/services/signals.py` | 104 | 12-hour window, 10-minute cooldown per kind, campus check, nearest building |

Related context the LLM was also given: `models/incident.py`, `models/user.py`, `deps.py`, `auth.py`, `tests/test_signals_api.py`, `tests/test_users_api.py`.

#### 2. Criteria and checklist given to the LLM

**LLM used:** Claude Code (Claude Opus 5.5), run read-only in the repository, so it could open the files above and the related models, role checks and tests.

**Checklist:** the full group checklist in section 4 (items A1–G3; section E marked N/A because this is a backend review), pasted into the prompt.

**Prompt:**

> You are reviewing a teammate's code for a university software engineering project (University Hub: FastAPI + SQLAlchemy async backend, Postgres via Supabase, React frontend). This is a READ-ONLY review. Review only these files, written by Mir Shabab Hasnat: `api_types/incidents.py`, `routers/incidents.py`, `services/incidents.py`, `api_types/signals.py`, `routers/signals.py`, `services/signals.py`. You may read `models/incident.py`, `models/user.py`, `deps.py`, `auth.py` and the signal and user tests for context. The requirements are US-2.1A, US-2.2A, US-2.3A, the "Incident now" instant signals (one tap, shown 12 h, 10-minute cooldown per kind, campus only) and the API contract in `docs/team-plan.md` §5.4.
>
> Check the code against every item of this checklist: \[group checklist A1–G3\]. For each problem give: a number, the checklist ID, file and line, what is wrong, a concrete scenario where it causes a failure, a recommended fix, and a severity (high / medium / low). Don't report style preferences as defects. Then list the checklist items the code clearly passes, with one line of evidence each.

#### 3. Issues and recommendations identified by the LLM

| \# | Checklist | Location | Issue found by the LLM | LLM recommendation | LLM severity |
|----|-----------|----------|------------------------|--------------------|--------------|
| L1 | G1 | `tests/` | Only `PATCH /admin/incidents/{id}/status` has a test; report validation, `/mine`, heat map filters, voting and the ±5 rule, approve / delete, the summary and the 403s are untested. | Add `test_incidents_api.py`, one test per rule and per refused role. | high |
| L2 | A3, D1 | `api_types/incidents.py:65-77`, `services/signals.py:73` | The campus check `abs(v - centre) > 0.02` is false for NaN, so a NaN latitude / longitude is accepted. | `Field(ge=…, le=…, allow_inf_nan=False)` through one shared validator. | high |
| L3 | A4 | `api_types/incidents.py:47-48` | A time without a time zone is treated as UTC, but campus is UTC-6. | Use `AwareDatetime`, or treat naive times as America/Regina. | medium |
| L4 | C5 | `services/signals.py:76-95` | The signal cooldown is check-then-insert with no lock; a double tap can create two signals. | Row lock or `pg_advisory_xact_lock(user, kind)`. | medium |
| L5 | C2 | `models/incident.py:60` | `reporter_id` is `ON DELETE CASCADE`: deleting a user deletes their reports and other people's votes on them. | Nullable + `ON DELETE SET NULL` via a SQL migration. | medium |
| L6 | A5, F4 | `services/incidents.py:329-336`, `routers/incidents.py:126` | `approve` doesn't check the current state, and nothing ever sets `rejected`, although the admin list can filter by it. | Conditional update + 409; add reject or remove the filter. | medium |
| L7 | A5, A2 | `services/incidents.py:339-351` | Any resolution change is allowed (resolved → submitted); the endpoint isn't in the §5.4 contract. | Allowed-transitions map + 409; update §5.4. | medium |
| L8 | A1 | `services/incidents.py:270-293, 198` | Reporters can vote on their own report, and the list shows `reports = 1 + upvotes`. | Refuse self-votes or leave them out of counts. | medium |
| L9 | D2, D1 | `services/signals.py:74` | The signal campus error is a plain string, not the `[{loc, msg, type}]` field shape. | Move the check into `SignalCreate`. | low |
| L10 | F3 | `api_types/incidents.py:12-13`, `services/signals.py:23`, `routers/map_pins.py:17` | The campus box (and the severity list) is copied in three places. | One shared `campus.py`. | low |
| L11 | C6 | `services/incidents.py:85, 141, 184, 303`, `services/signals.py:104` | Lists sort by a timestamp only, with no `id` tie-breaker. | Add `id.desc()` as a second key. | low |
| L12 | A3 | `services/incidents.py:126, 172`, `services/signals.py:100` | Unfiltered `/incidents`, `/heatmap` and `/signals` return everything. | Default date window or a limit. | low |
| L13 | A2 | `api_types/incidents.py:42` | The client can set `report_type`; `GET /incidents`, `PATCH …/status` and `/signals` are missing from §5.4. | Decide on `report_type`; update §5.4. | low |
| L14 | A3 | `api_types/incidents.py:44-51` | `occurred_at` has no lower bound (1900-01-01 is accepted). | Reject times older than e.g. 1 year. | low |
| L15 | F1 | `api_types/signals.py`, `routers/signals.py`, `services/signals.py` | The signals files aren't in the §3.3 ownership table. | Add them to §3.3. | low |
| L16 | F2 | `routers/incidents.py:30`, `services/incidents.py:25`, signals | Models are imported through the `backend.models` re-export. | Import from `backend.models.incident` / `.user`. | low |

**Items the LLM reported as passing:** A1 for US-2.3A (`COUNT(*)` and `COUNT(DISTINCT reporter_id)` on approved reports only) and for signals (one tap, 12 h window, 10-minute cooldown per kind, `Retry-After` in body and header); A4 for the filters (day boundaries built in America/Regina); B1 (`get_current_profile` on both routers); B2 (`require_admin` on the admin router); B3 (reporter and signal owner always come from the token); B4 (no reporter field in any public response; the admin list masks anonymous reporters; pending reports are 404 to other users); B5 N/A (no LIKE queries); B6; C1 (`instant_signals` is a new table; the index went in through a SQL file); C3 (vote uniqueness by primary key + `ON CONFLICT`); C4 (one query per list); C5 for votes (`with_for_update` on the report row); D1 for incidents; D3; D4 (unknown category / building gives 422, not a 500); G2.

#### 4. My assessment of the LLM's feedback

I checked every finding against the code at `c175002`.

| \# | Agree? | Why |
|----|--------|-----|
| L1 | Agree, high, but the cause is process, not missing work | Confirmed: `main` has no `test_incidents_api.py`. However, Shabab's evidence in section 3.1 lists 40 passing tests in that file, and defect 5 there says the tie-breaker was fixed in `6a07e17`. Neither is in `main` at the reviewed commit, so his QA branch hasn't been merged yet. The fix is to merge it before submission (see M1), not to rewrite the tests. |
| L2 | Agree, but medium, not high | Confirmed: `abs(nan - 52.1324) > 0.02` is `False`, so NaN passes both the incident and the signal checks. But the app can't send NaN: `JSON.stringify(NaN)` produces `null`, which Pydantic rejects. It needs a hand-crafted request. Because signals skip moderation, one such request could still break the map for everyone, so medium. `allow_inf_nan=False` is a one-word fix. |
| L3 | Partly agree, low | Correct in the API, but not reachable from our app: `report-incident-page.tsx:160` sends `new Date(...).toISOString()`, which is already UTC with a `Z`. It only affects someone calling the API directly. Rejecting naive times (`AwareDatetime`) would still make the contract clearer. |
| L4 | Agree, low | Confirmed check-then-insert in `create()`. The worst case is two signals from one double tap, which is a small, temporary distortion of the heat map, not data loss. A partial unique index or an advisory lock fixes it, but I'd rate it low rather than medium. |
| L5 | Agree, medium | Confirmed `ondelete="CASCADE"` on `reporter_id` (`models/incident.py:60`), and on `incident_votes`. Deleting one account removes their reports and every other user's votes on them, which changes building summaries. This is the same pattern Shabab found in Abeed's clubs (5.1, L1), so it should be one team decision with one SQL migration. |
| L6 | Agree, medium | Confirmed: `approve()` sets `approved` regardless of state, and nothing in the routers or services ever sets `rejected`, although `GET /admin/incidents?moderation_status=rejected` is offered. Admins can only delete bad reports, so there's no record of a rejection. The double-approve race itself is harmless (both set the same value). |
| L7 | Partly agree, low | The docstring says "in any order, so a mistake can be undone", so this is a deliberate design choice, not a bug. It does conflict with checklist item A5, so the team should either agree on "undo" and document it in §5.4, or add a transitions map. |
| L8 | Agree, medium | Confirmed: `vote()` never compares the voter with `reporter_id`, and `reports=1 + up` at line 198. A reporter can upvote their own report, which shows "2 reports" and counts toward the ±5 severity rule (US-2.2A's community rule). A one-line check fixes it. |
| L9 | Agree, low | Confirmed at `services/signals.py:74`: a plain string detail, while every other 422 uses the field shape. The dashboard shows it as a toast, so users still see the message. |
| L10 | Agree, low | Confirmed: `52.1324, -106.634, 0.02` appears in `api_types/incidents.py`, `services/signals.py` and Abeed's `map_pins.py`. The values match today, so it's maintainability, not a bug. |
| L11 | Agree, low | Confirmed in `main`: all four list queries sort by timestamp only. Shabab's own defect 5 fixed this with an `id` tie-breaker, but that commit isn't merged (same cause as L1). |
| L12 | Partly agree, low | Technically right, but with a course-sized dataset and signals limited to 12 hours, it won't matter. A default window would be sensible for production. |
| L13 | Partly agree, low | `report_type` is meant to be client-set: "quick" comes from the dashboard and "form" from the full page. The real gap is documentation: three endpoints are missing from §5.4. |
| L14 | Disagree | Old incidents are valid input. Someone may report a long-standing problem, and the "not in the future" check already guards the important side. This is a product preference, not a defect. |
| L15 | Agree, low | Documentation only: the signals files were added after the plan was written, and the team plan's ownership table should list them. |
| L16 | Disagree | `models/__init__.py` is designed as the import point ("Importing this package registers every table"). The team plan's rule against re-exports is about `api_types`, and every module in the codebase, mine included, imports models this way. Changing only Shabab's files would make the code less consistent. |

Overall, the LLM's strongest findings were L5, L6 and L8, which are real rule and data-integrity gaps. It overrated L2 and L4 because it didn't consider how the frontend actually calls the API. L14 and L16 were not real defects: one is a product choice and the other misreads the team's import convention.

#### 5. Additional issues I found that the LLM did not

| \# | Checklist | Location | Issue | Recommendation | Severity |
|----|-----------|----------|-------|----------------|----------|
| M1 | G1, G3 | `backend/tests/`, section 3.1 | **The test evidence doesn't match `main`.** Section 3.1 reports 40 passing tests in `test_incidents_api.py` and defect 5 fixed in `6a07e17`, but neither the file nor the fix is in `main` at `c175002`. If the TA checks out `main`, the incident tests are missing and the ordering bug is back. | Merge the QA branch before submission and re-run `pytest -v` on `main`. | medium |
| M2 | C6, A3 | `services/signals.py` | Expired signals are only filtered out when read (`created_at > now - 12h`); nothing ever deletes them, so `instant_signals` grows forever. | A periodic cleanup (or delete rows older than 12 h when a new signal is created). | low |
| M3 | A5 | `models/incident.py`, `services/incidents.py:329-336` | Moderation leaves no audit trail: approving or changing the status records neither who did it nor when. The club review records `reviewed_by` and the ratification date, so the two admin flows are inconsistent. | Add `reviewed_by` / `reviewed_at` through a SQL migration. | low |

#### 6. Overall assessment of the code quality

Shabab's incident and signal code is **good quality overall**. It follows the team's structure (thin routers, logic in services, separate request / response models), and the comments explain the reasoning where it isn't obvious, for example why `Retry-After` is also sent in the body and why votes lock the report row. Security and privacy are handled well: every route requires a profile, admin routes use `require_admin`, identities always come from the token, and no response exposes a reporter, which is the most important rule for this feature (B4). Campus-day filtering correctly uses America/Regina, and the vote upsert with a row lock is careful work.

The weaknesses are in **rules at the edges** rather than the main flows: self-voting inflates reports and severity (L8), there's no reject path (L6), and deleting an account cascades into other people's data (L5). The biggest practical risk for this deliverable is M1: the tests and fix described in the evidence aren't merged, so `main` doesn't yet match what we report. Merging that branch and fixing L8 and L6 would be my priorities before the final version.

### 5.3 Muhammad Abeed Hassan reviewing Harris Massroor

#### 1. Code reviewed and its author

**Author:** Harris Massroor. **Feature:** US-3.6 club portfolio, join / leave a club (stretch H3), US-1.3A event sign-up without reminders, and the event lifecycle rules (ended events can't be edited; cancelled events stay visible to attendees). **Version reviewed:** `main` at commit `13f2c46`.

| File | Lines | What it does |
|---|---|---|
| `backend/src/backend/routers/club_portfolio.py` | 239 | `GET /clubs/{id}` portfolio, `POST`/`DELETE /clubs/{id}/join`, `DELETE /clubs/{id}/members/{user_id}` (admin) |
| `backend/src/backend/api_types/club_portfolio.py` | 48 | Portfolio and membership response models |
| `backend/src/backend/routers/events.py` (Harris's additions, commit `5ece417`) | +17 | `GET /events/mine`, `GET`/`POST /events/{id}/signup` |
| `backend/src/backend/services/events.py` (Harris's additions, commits `5ece417`, `e80f77b`) | +68 | `list_my_events`, `is_signed_up`, `sign_up`, cancelled-event visibility in `get_detail`, ended-event check in `update_event` |
| `frontend/src/features/clubs/pages/club-portfolio-page.tsx` | 551 | Portfolio page with join / leave and member removal |
| `frontend/src/features/events/pages/my-events-page.tsx` | 121 | My Events grouped into Upcoming / Past / Cancelled |

Related context the LLM was also given: `models/club.py`, `models/event.py`, `deps.py` (role checks), and the contracts in `docs/team-plan.md` §5.2, §5.3 and §8 (H1–H3, B8).

#### 2. Criteria and checklist given to the LLM

**LLM used:** Claude (Claude Opus 5.5), run against the repository through the Claude desktop app's linked folder, so it could open the files above, read the related models, role checks and contracts, and run the backend test harness to confirm its findings.

**Checklist:** the full group checklist in section 4 (items A1–G4), pasted into the prompt.

**Prompt:**

> You are reviewing a teammate's code for a university software engineering project (University Hub: FastAPI + SQLAlchemy async backend, Postgres via Supabase, React frontend). Review only code written by Harris Massroor: `routers/club_portfolio.py`, `api_types/club_portfolio.py`, his sign-up and lifecycle additions to `routers/events.py` and `services/events.py` (commits 5ece417 and e80f77b), `features/clubs/pages/club-portfolio-page.tsx` and `features/events/pages/my-events-page.tsx`. You may read `models/club.py`, `models/event.py`, `deps.py` and the backend tests for context. The requirements are US-3.6 (the Union sees a club's description, executives, member count and upcoming / past events; pending clubs are hidden except from the requester and admins), stretch H3 (join / leave approved clubs; executives can't leave this way) and US-1.3A without reminders (sign up, cancel sign-up, My Events), and the API contracts in `docs/team-plan.md` §5.2, §5.3 and §8 (H1–H3, B8).
>
> Check the code against every item of this checklist: [group checklist A1–G4]. For each problem, give: the checklist ID, file and line, what is wrong, a concrete scenario where it causes a failure, a severity (high / medium / low), and a recommended fix. Where you can, confirm the scenario by running it against the in-memory test app. Don't report style preferences as defects. Then list the checklist items the code clearly passes.

#### 3. Issues and recommendations identified by the LLM

| # | Checklist | Location | Issue found by the LLM | LLM recommendation | LLM severity |
|---|---|---|---|---|---|
| H-L1 | B6 (privacy), A2 | `routers/club_portfolio.py:76,120`, `api_types/club_portfolio.py` | `GET /clubs/{id}` returns the full `members` list (user id, full name, role, join date) to **any** signed-in user, including non-members. The contract in §5.3 only exposes `executives` and `member_count`. Any student can list everyone in, for example, a religious or cultural club. Confirmed: a non-member's response contains `members`. | Return `members` only to the club's executives and admins (they need it for the remove action); everyone else gets `executives`, `member_count` and `is_member`. | medium |
| H-L2 | A1, A2 | `routers/events.py` (sign-up routes) | There is no `DELETE /events/{id}/signup`. B8 requires "Cancel sign-up", but a user who clicks "I'm Going" can never undo it, and `attendee_count` can only grow. Confirmed: `DELETE /events/1/signup` gives 405. | Add `DELETE /events/{id}/signup` (204, idempotent) and a Cancel button. | medium |
| H-L3 | G1, G4, D4 | `services/events.py:167` (`sign_up`), and the ended check in `update_event` | `event.end_time <= utc_now()` compares in Python. The SQLite test database returns a naive datetime, so every sign-up raises `TypeError` → 500 under the team's test harness (confirmed, even for a future event). It works on Supabase, but none of the QA plan's IT-H10–H14 cases can pass until it's fixed. | Treat a naive `end_time` as UTC (as `services/signals.py:52` does), or do the comparison in SQL. | medium |
| H-L4 | A2 | `services/events.py` `sign_up`, `list_my_events`; `routers/events.py` | The sign-up API differs from the B8 contract: an ended event gives 409 (contract 400); a duplicate sign-up silently returns 200 (contract 409 "Already signed up"); the response is an `EventCard` with 200 (contract 201 `{attendee_count}`); `/events/mine` is newest first (contract soonest first); and sign-up status is a separate `GET /events/{id}/signup` call instead of `is_signed_up` on `EventDetail`, so the detail page makes two requests. | Either change the code to the contract or update team-plan §5.2 so both agree. | low |
| H-L5 | D3 | `routers/club_portfolio.py:190,227,195,231` | Status codes are inconsistent: "not a member" gives 409 on leave but 404 on admin remove; an executive trying to leave gives 400, while checklist D3 uses 409 for wrong-state actions. Confirmed: 409 vs 404. | Use 409 for both "not a member" cases and for executives (or document why 400). | low |
| H-L6 | A1 | `routers/club_portfolio.py:66-70` | A pending club is visible only to the requester and admins. The other founding executives named on the request get 404 for their own club. Confirmed. | Also allow users with a `club_members` row for that club. | low |
| H-L7 | D3 | `services/events.py` `is_signed_up` | `GET /events/{id}/signup` returns 200 `false` for an event that doesn't exist or is a draft, instead of 404. Confirmed with id 9999. | Reuse the same 404 rule as `get_detail`. | low |
| H-L8 | C6 | `routers/club_portfolio.py:44,89,100` | Lists sort by a timestamp with no unique tie-breaker (`start_time` for events; `joined_on, full_name` for members). Seeded events with the same start time come back in arbitrary order (the same defect Shabab fixed in his queries, his defect 5). | Add `Event.id` / `ClubMember.user_id` as the final sort key. | low |
| H-L9 | A3, C4 | `routers/club_portfolio.py:76,92-102` | `members` and `past_events` are unbounded. A club with years of history returns every past event and every member in one response. | Limit past events (for example the 20 most recent, with a count), or paginate. | low |
| H-L10 | F1 | `routers/events.py`, `services/events.py` | The sign-up code was added to Borhan's files. Team plan §3.3 makes `event_signups` and B8 Borhan's. | Confirm the reassignment with Borhan and update the ownership table and file headers. | low |
| H-L11 | F4 | `api_types/club_portfolio.py:29` | `ClubPortfolioOut` sets `from_attributes=True`, but the model is always built field by field, so the setting does nothing. | Remove it. | low |

**Items the LLM reported as passing:** B1 (the portfolio router depends on `get_current_profile`; the event routes use the `Profile` dependency), B2 (member removal requires `require_admin`), B3 (the user always comes from the token, never the body), C4 (the portfolio uses a fixed four queries regardless of club size; no N+1), C5 (join and sign-up both rely on the primary key and catch `IntegrityError`, so double-clicks can't create duplicates), A5 (ended events can't be edited; sign-up is refused for drafts, cancelled and ended events; cancelled events stay visible to attendees), D1 (path parameters are typed `int` / `UUID`, so bad ids give 422), E1 (no hard-coded hex colours or `asChild` in the reviewed pages), E2 (the portfolio and My Events pages have loading, empty, error-with-Retry and data states).

#### 4. My assessment of the LLM's feedback

| # | Agree? | Why |
|---|---|---|
| H-L1 | **Agree, medium** | I confirmed that a non-member's `GET /clubs/100` returns `members` with user ids and names, and that §5.3 doesn't include this field. Club membership can reveal religion, culture or identity, so this is a real privacy problem. But the LLM's fix is incomplete: the portfolio page uses `members` to show the admin "Remove" button (`club-portfolio-page.tsx:479`), so simply removing the field would break member removal. The fix has to keep `members` for admins and the club's executives, which is what the recommendation says but doesn't explain. |
| H-L2 | **Agree, medium** | Confirmed: `DELETE /events/1/signup` gives 405, and there is no Cancel button. B8 explicitly lists "Cancel sign-up". Without it, attendee counts can only go up, so they become less accurate over time, which undermines the number the Union and executives rely on. |
| H-L3 | **Agree, medium** | I reproduced the `TypeError`. My own pin fix hit exactly the same problem (my §3.3 defect 2), so I know it's real and easy to miss: it never shows on Supabase, only in tests. It matters for this deliverable because Harris's planned tests IT-H10–H14 can't pass until it's fixed. |
| H-L4 | **Partly agree** | Every deviation the LLM listed is real. But I don't think the code is necessarily wrong. Returning 200 for a repeated sign-up (idempotent) is friendlier than a 409 for a double-click, and our QA plan (IT-H11–H13) was already written against the code's behaviour. The actual defect is that the contract in the team plan and the code disagree. I'd update team-plan §5.2 to match the code, except for `is_signed_up`, which I'd still add to `EventDetail` to save a request. |
| H-L5 | **Partly agree** | 409 vs 404 for "not a member" is a real inconsistency. But the 400 for executives leaving is exactly what the H3 prompt in the team plan specified, so it follows the agreed contract and shouldn't be counted as a defect. |
| H-L6 | **Agree, low** | Confirmed: a co-founder named on the request gets 404 on their own pending club. It's low impact because the requester can still see it, but co-founders can't check their own request's status. |
| H-L7 | **Agree, low** | Confirmed: id 9999 returns 200 `false`. It leaks nothing, but it breaks our D3 rule that missing things give 404, and it would hide bugs in the frontend (a wrong id silently shows "not signed up"). |
| H-L8 | **Agree, low** | Confirmed in the code. Seeded events often share start times, so the order can change between page loads. Shabab already found and fixed the same bug in his queries, so this is a known pattern for our team. |
| H-L9 | **Disagree for now** | Technically true, but with our data sizes (a few clubs, tens of events) it can't cause a problem this term, and adding pagination would be extra work for no visible benefit. I'd note it for the future rather than call it a defect. |
| H-L10 | **Disagree** | Deliverable 3 §1.2 assigns US-1.3A to Harris, so the team reassigned this work. Harris didn't break the ownership rule. The ownership table in §3.3 and the file headers are just out of date. |
| H-L11 | **Disagree (style)** | It doesn't change behaviour. The prompt asked the LLM not to report style preferences, so this shouldn't have been listed. |

Overall, the LLM was useful: it confirmed its findings by actually calling the endpoints, and H-L1 to H-L3 are real issues worth fixing. It also showed limits. It recommended removing `members` without noticing that the frontend depends on it (H-L1). It treated contract deviations as defects even where the team's own plan (H3, the QA plan) had accepted them (H-L4, H-L5). And it reported a style issue it was told to skip (H-L11). Its output had to be checked against the team plan and the frontend, not just the backend file.

#### 5. Additional issues I found that the LLM did not

| # | Checklist | Location | Issue | Recommendation | Severity |
|---|---|---|---|---|---|
| M1 | G1, A2 | `routers/club_portfolio.py:134-137` vs `docs/qa-plan.md` IT-H7 | `POST /clubs/{id}/join` returns **201**, but the QA plan's IT-H7 expects **200**. Confirmed with the API (201). Harris's own planned test will fail as written, or the plan is wrong. | Decide which is right (201 fits "creates a membership") and update the QA plan row before writing the test. | low |
| M2 | A1 | `features/clubs/pages/club-portfolio-page.tsx` | Executives viewing their own club's portfolio have no link to create or manage its events. The portfolio is the natural place for it, and the event form already supports `/events/new?club=<id>`. Executives have to go through the Events or My Requests pages instead. | When the viewer is an executive (`isExecutive`, line 250), show "Create event" (`/events/new?club=<id>`) and "Manage events" buttons. | low |
| M3 | F3 | `features/clubs/pages/club-portfolio-page.tsx:131-178` | The page builds its own loading / error / retry state machine with `useEffect`, `requestKey` and an `active` flag, while the shared `features/events/use-request.ts` hook already does exactly this (and Harris's own My Events page uses it). That's about 50 duplicated lines that can drift apart. | Use `useRequest` for the portfolio fetch, as My Events does. | low |
| M4 | A1 (AT-3.6) | `routers/club_portfolio.py:81-102` | Cancelled events are left out of both upcoming and past events. AT-3.6 says the portfolio is how the Union judges a club's activity. A club that cancels most of its events looks the same as one that never planned them, which hides useful information from the Union. | Ask the USSU stakeholder whether cancelled events should appear in the history (for example greyed out with a "Cancelled" label). Until then, the current behaviour is reasonable. | low (question for the stakeholder) |
| M5 | D4 | `routers/club_portfolio.py:62-70` | The fix for H-L1 has an ordering trap: `members` must still be built for admins and executives, but `isExecutive` on the frontend is computed from `executives` (line 250), not `members`. If someone later hides `executives` behind the same check, the Join / Executive badge logic breaks. | When fixing H-L1, add a test that a non-member gets `executives` but no `members`, and an admin gets both. | low |

#### 6. Overall assessment of the code quality

Harris's code is **solid and readable overall**. The endpoints are short, each has a clear 404 rule, and the portfolio is built with a fixed number of queries no matter how large the club is. The join and sign-up endpoints handle double-clicks properly by relying on the primary key and catching `IntegrityError`, which a lot of first versions miss. Role checks are in the right places (`get_current_profile` on every route, `require_admin` on member removal), and identity always comes from the token. On the frontend, both pages have complete loading, empty, error-with-Retry and data states and follow the design tokens.

The main weaknesses are one privacy issue and two gaps. The portfolio exposes every club's member list to any signed-in user (H-L1). There is no way to cancel a sign-up (H-L2). And sign-up crashes on our SQLite test harness (H-L3), which means none of it is automatically tested yet. Beyond that, the problems are consistency issues: the code and the team plan's contract have drifted apart (H-L4, M1), status codes vary between similar actions (H-L5), and some page logic duplicates a shared hook (M3). I'd fix H-L1 to H-L3 before the final version. The rest can be handled by updating the team plan and QA plan to match what was actually built.


### 5.4 Harris Massroor reviewing Borhan Uddin

> :hourglass_flowing_sand: **To be completed by Harris Massroor.** Use the same six parts as 5.1.

---

## 6. Contributions and action plan

### 6.1 Contributions for Deliverable 3

> Percentages to be agreed by the whole team (total 100%).

| Member | Contributions to this milestone | % |
|--------|---------------------------------|---|
| **Mir Shabab Hasnat** | Completed E2A: incident report form, heat map with filters, community voting, admin moderation and resolution tracking, building summary (US-2.1A, 2.2A, 2.3A). Map dashboard (pins, activity list, search, heat toggle, follow-me location) and the community incidents table. "Incident now" instant signals. Three-step setup wizard and sign-in fixes (#26). Shared foundation maintenance (app shell, design system, shared models, role checks, seed data). QA: test setup, the Test / QA Plan, the group inspection checklist, 27 new test cases (33 automated tests) with evidence, and code reviews of MR !13 and the `feat/map` MR. Individual code review of Abeed's code. | 25% |
| **Borhan Uddin** | Events (E1A): events list and detail pages (US-1.1A), free / paid filter and search (US-1.2A), event management backend (create, edit, publish, cancel). Campus map (E4): `GET /map/events` (B5), the `/map` page with pins, sidebar, date filter and legend (US-4.1A), the pin side panel and refresh (US-4.2A), Move pin integration with Abeed's tool. Corrected all 13 building coordinates from OpenStreetMap, with a SQL fix for existing events. Addressed review feedback on the `feat/map` MR. | 25% |
| **Muhammad Abeed Hassan** | Clubs (E3): club request form and My club requests (US-3.4), general admin review queue with approve / reject and admin stats, read-only user directory, club directory search and filters, simplified club roles (executives of approved clubs manage them). Event create / edit / manage pages for club executives and the admin Events tab. Pin placement tool (US-4.2). Backend tests for clubs, admin and pin placement (`test_clubs_api.py`). | \[ \]% |
| **Harris Massroor** | Club portfolio page and API (US-3.6) with join / leave and member removal. Event RSVP ("I'm Going") and My Events (US-1.3A), event lifecycle (ended events leave lists, can't be edited; cancellation notice). Building labels with icons in lists, building search and building outlines on the maps. Split and reworked MR !13 after review. | \[ \]% |

### 6.2 Action plan for the next milestone

| Member | Will work on |
|--------|--------------|
| **Mir Shabab Hasnat** | Run the regression pass and fix the defects it finds in my code; coordinate fixes for the inspection findings (with Abeed: the club cascade (L1) and the approve / reject race (M1)); keep the shared files, seed data and CLAUDE.md up to date; final integration and demo preparation. |
| **Borhan Uddin** | For the final (100%) product: add the **“Activity now”** instant-signal button to the map dashboard, as agreed with Shabab. The backend already supports the activity kind, so this is the frontend button, confirmation and cooldown countdown. Go through **Harris’s code review** of my Events and map code, fix the findings I agree with, and add a test for each fix. Fix any defects found in the regression pass in my files. |
| **Muhammad Abeed Hassan** | Fix the open inspection findings in my code with Shabab: the club cascade on founder deletion (L1, SQL migration), the approve / reject race (M1), the campus-date `ratified_on` (L3) and field-shaped pin errors (L5). Build the user profile page (my info, clubs, events and reports, with editing). Redesign the club portfolio with Harris (banner, logo, colours, social links, meeting info, editable by executives). Add draft saving to the club request form. Re-test pin placement end to end on the merged map. |
| **Harris Massroor** | [ ] |

---

## 7. Optional: updated previous deliverables

\[Link any updated diagrams or documents from Deliverables 1–2 here, or remove this section.\]