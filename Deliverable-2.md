---
title: Deliverable 2
---
## UML Class Diagram for Product Design
## University Hub
![university_hub_class_diagram](uploads/459ff5c95ee437f5c8e410ca0247b2c7/university_hub_class_diagram.png){width=900 height=425}

## UML Component Diagram of Software Architecture

![UMLComponentDiagram](uploads/d43c43fd1a20048c2d874c701f83b1da/UMLComponentDiagram.png){width=900 height=425}


## Epic E1: Campus Events (Borhan Uddin)

> **Owner:** Borhan Uddin · **NSID:** hvr193 · **Persona:** Hal Jordan, 4th-year CS student
> **Stories covered:** US-1.1A Browse upcoming events · US-1.2A Filter by free/paid (+ search by name) · US-1.3A Sign up for an event (sign-up only; reminders are out of scope for this deliverable) · club-admin event management
> **Editable sources:** `docs/deliverable-2/borhan/` in the repo (PlantUML `.puml` files and the storyboard `.html`)

### 1. UML Use Case Diagram: Epic E1

![E1_use_case](uploads/f1c09bbd9e2113060db9dcd3a9a746a2/E1_use_case.png){width=399 height=600}

**Actors**
- **Student (Hal Jordan):** browses, searches, filters and views events, signs up, cancels a sign-up, and views *My events*.
- **Admin / Event Organizer:** a club admin, or a general admin, who creates and manages events for their clubs.
- **Supabase Auth** (system actor): verifies the user's Google sign-in.

**Use cases and relationships**
- *Browse Upcoming Events* is extended by *Filter Events by Cost* (generalized into *Show Free Events Only* / *Show Paid Events Only*, and extended by *Show "No event found"* when nothing matches) and by *View Event Details*.
- *View Event Details* includes *Show Poster or Placeholder*, *Show "Happening now" Label* and *Show Food and What to Bring (only if set)*, and is extended by *View Event Location on Map*.
- *Sign Up for Event* includes *Check Event Has Not Ended*, *Check Duplicate Sign-up* and *Update Attendee Count*, and is extended by *Show "Already signed up"*. *Cancel Sign-up* also includes *Update Attendee Count*.
- **Admin controls:** *Create Event* (includes *Enter Title, Time, Place and Cost*; extended by *Upload Poster*, *Set Free Food and What to Bring*, *Save as Draft*), *Edit*, *Publish*, *Unpublish*, *Cancel Event* (includes *Notify Signed-up Students*), *View Attendee List* (extended by *Remove an Attendee*). Every admin use case includes *Check Admin / Organizer Role*.
- *Sign In* is included by sign-up and by the role check, and is connected to Supabase Auth.
- **Privacy rule (note):** students only see the attendee *count*; only the organizer or an admin can see who signed up.

### 2. Design Storyboard: Browse, filter and sign up (US-1.1A, 1.2A, 1.3A)

![E1_storyboard](uploads/0d1ba7a76d5bbd4f0bf462534a2dffa3/E1_storyboard.png){width=738 height=600}

A medium-fidelity, four-frame walkthrough of Hal using the feature. Each frame shows the screen, the user's action, the system's response, and the acceptance test it covers:

1. **Hal finds a free event:** the events list, with poster/placeholder, date, place, cost and attendee count; the Free filter is applied and a search box is available (AT-1.1A, AT-1.2A).
2. **He checks the details and signs up:** the detail page shows free food and what to bring only when they're set, plus a privacy note (AT-1.1A, US-1.3A).
3. **He's signed up and can't sign up twice:** the count goes from 12 to 13, and a duplicate sign-up shows "Already signed up" (AT-1.3A bullets 1–2).
4. **He finds it in My events:** his upcoming and past sign-ups in one place, addressing the persona's frustration that events are scattered across platforms.

### 3. UML Sequence Diagram: Epic E1 (US-1.1A, US-1.2A, US-1.3A)

![E1_sequence](uploads/6425ea00ee2e70fbac220e82f2b61826/E1_sequence.png){width=208 height=600}

Participants: **Admin / Event Organizer**, **Student**, the React pages (**Events Page**, **Event Detail Page**, **My Events Page**), the **Backend (FastAPI events router)** and the **Database (Supabase Postgres)**. The diagram covers, in order:

1. **Admin creates and publishes an event:** `POST /events` creates a draft, after the backend verifies the token and the admin/organizer role (`alt`: 403 not allowed / 422 missing fields / valid), then `POST /events/{id}/publish`.
2. **Browse (US-1.1A):** `GET /events` returns published, upcoming events with the attendee count; a `loop` per event shows the poster or a placeholder, plus "Happening now" (`opt`).
3. **Filter (US-1.2A):** `GET /events?cost=free|paid` (`alt`: "No event found" / matching events), with optional search `?q=`.
4. **View details:** `GET /events/{id}` (`alt`: 404 / found; `opt` free food and what to bring).
5. **Sign up (US-1.3A):** `POST /events/{id}/signup` (`alt`: event ended → 400 / already signed up → 409 / new sign-up → 201 with count + 1).
6. **My events** and **Cancel sign-up**.
7. **Admin controls:** view attendees (403 unless admin/organizer), remove an attendee, edit the event, cancel the event (status → cancelled, signed-up students notified).

### 4. UML Activity Diagram: US-1.1A / US-1.2A Browse, filter and search events

![E1 activity diagram](E1_activity.png)

Two swimlanes, **User** and **System**:
- The user opens the Events page, and the system loads published events that haven't ended.
- **Decision:** if no events match, it shows "No event found"; otherwise it sorts them soonest first and **loops** over each event: poster or placeholder (decision), "Happening now" label (decision), then name, date/time, place, cost and attendee count.
- **Loop:** the user can change the cost filter (All / Free / Paid) or search by name, and the list reloads (Free = cost 0, Paid = cost > 0, search is case-insensitive on the title).
- The user opens an event, and the system shows "Free food provided" and "What to bring" **only if set** (two decisions), then the description, time, place, cost and attendee count.

### Product Version 1: implementation status (E1)

| Prompt | Work | Status |
|---|---|---|
| B1 | Events backend: list, Free/Paid filter, search, detail, create / edit / publish / cancel, role checks | ✅ Done, on branch `feat/events` |
| B2 | US-1.1A events list and detail pages | ⏳ In progress |
| B3 | US-1.2A Free/Paid filter and search UI | ⏳ Planned |
| B5–B7 | Campus map, pins and side panel (US-4.1A, 4.2A) | ⏳ Planned |
| B4 | Event management pages for club admins | ⏳ Planned |
| B8 | Sign-up and My events (stretch) | ⏳ Stretch |

### AI use disclosure (Borhan)

Claude (Anthropic) was used to help draft the UML diagrams (PlantUML sources) and the storyboard mock-up and also drafted the B1 initial events backend code/snippets. All UML outputs and code were reviewed, modified, and tested (the B1 endpoints were verified manually against the seed data) and edited by me.


## Epic E2A: Community Incident Reporting (Mir Shabab Hasnat)

> **Owner:** Mir Shabab Hasnat · **NSID:** pnh498 · **Persona:** Chris Morin, Team Lead, External Communications, University Relations
> **Stories covered:** US-2.1A Structured incident report (quick report + form report) · US-2.2A Incident heat map with filters · US-2.3A Unique reporters vs. total reports · admin review of form reports
> **Design decisions since Deliverable 1:** all incident data is community-reported (nothing is pulled from outside sources and the university does not verify reports); there are **no categories**; **severity is set by community votes**, not chosen by the reporter (net votes under 5 = Low, 5–9 = Medium, 10 or more = High); quick reports appear instantly, while form reports wait for a general admin to approve them.
> **Editable sources:** `docs/deliverable-2/shabab/` in the repo (PlantUML `.puml` files and the storyboard `.html`)

### 1. UML Use Case Diagram: Epic E2A

![E2A_use_case]![image](uploads/799b6de22cf203f91f37f65dc4f5efd5/image.png){width=900 height=551}{width=900 height=551}

**Actors**
- **App User** (students, staff, University Communications): reports incidents, views the heat map and incident list, filters, opens reports and votes.
- **Admin:** a general admin who also has every App User action, plus moderation of form reports.
- **Device GPS**, **Device Camera** and **Supabase Auth** (system actors): current location for quick reports, optional photos, and sign-in.

**Use cases and relationships**
- **Report an incident (US-2.1A):** *Report Incident* is generalized into *Quick Report* (one tap, pin at current location) and *Form Report* (manual details).
  - *Quick Report* includes *Capture Current Location*.
  - *Form Report* includes *Enter Date & Time and Description*, *Pick Location on Map* and *Validate Required Fields*.
  - Both are extended by *Attach Photo (optional)*.
- **View, filter and vote (US-2.2A, US-2.3A):** *View Incident Heat Map* is extended by:
  - *Filter Incidents (severity, date range)*, which is in turn extended by *Clear Filters* and *Show "No incidents match these filters"*;
  - *View Incident Details* [pin selected];
  - *View Area Summary (total reports vs. unique reporters)* [building selected].
- *Upvote / Downvote Incident* extends *View Incident Details* and includes *Update Severity from Net Votes*.
- **Moderate form reports (Admin):** *View Pending Form Reports* is extended by *Approve Form Report* and *Delete Form Report*.
- *Sign In* is included by reporting, voting and moderation, and is connected to Supabase Auth.
- **Notes:**
  - Quick reports have no description and are shown instantly.
  - Severity is set by community votes, one vote per user per report.
  - Only form reports are moderated.

### 2. Design Storyboard: US-2.2A Filterable incident heat map

![E2A_storyboard]![image](uploads/4fdc4bb0a4787ab6e715274387565e16/image.png){width=726 height=600}{width=725 height=600}

A medium-fidelity, four-frame walkthrough of Chris using the feature. Each frame shows the screen, Chris's action, the system's response, and what it covers:

1. **Chris opens the campus heat map:** every community report is drawn as heat spots with the total count underneath, plus *Quick report here* and *Report with form* buttons (sets up AT-2.2A).
2. **He filters to what matters to him:** *High* severity and *Last 7 days*. Only reports matching both filters stay on the map, and the matching count is shown (AT-2.2A).
3. **He opens the hotspot and adds his vote:** the report card shows a photo, the description and the vote counts. His upvote moves the report from 11 to 12 upvotes (net +10), which raises severity from Medium to High. Reporter names are never shown.
4. **Nothing matches, so he clears the filters:** the map shows "No incidents match these filters" instead of a blank map, and *Clear filters* restores the full view (AT-2.2A edge case).

### 3. UML Sequence Diagram: US-2.2A (with admin review)

![E2A_sequence]![image](uploads/212d48a00422c65af72a8abfb0c2226d/image.png){width=226 height=600}{width=226 height=600}

Participants: **User**, **Admin**, **Heat Map Page (React)**, **Backend (FastAPI)** and **Database (Supabase)**. Activation bars show how long each participant is busy handling a call. The diagram covers, in order:

1. **Open the heat map:** the backend loads quick reports plus *approved* form reports and returns incident points and a count.
2. **Filter incidents:** the user picks severity and date range; the backend loads matching reports (`alt`: "No incidents match these filters" / filtered heat map with the number of matches).
3. **View and vote on an incident:** tapping a pin loads the report, its votes and severity. A vote is saved (or updated, one per user), the backend **recalculates severity from net votes**, saves it, and the page shows the new count and severity.
4. **Clear filters:** reloads all quick reports and approved form reports.
5. **Admin reviews form reports:** the backend checks the user is an admin, loads pending form reports, and the admin opens one (`alt`: *Approve* → status set to Approved, and the report now shows on the heat map / *Delete* → report removed).

### 4. UML Activity Diagram: US-2.2A View and filter incidents on the heat map

![E2A_activity]![image](uploads/2e9809b751b05b8a2c62589d07752dca/image.png){width=305 height=600}{width=304 height=600}

- The user opens the heat map and all incidents are shown.
- **Loop:** the user picks severity and date range and clicks *Apply*.
  - **Decision:** if there are matching incidents, show the filtered heat map and the number of matches; otherwise show "No incidents match these filters".
  - **Decision:** if the user taps an incident, show the incident card. A nested **decision** on voting saves the upvote or downvote, recalculates severity from net votes and shows the new vote count and severity.
  - **Decision:** if the user clears the filters, all incidents are shown again.
- The loop repeats while the user filters again; otherwise the activity ends.

### Product Version 1: implementation status (E2A)

| Task | Work | Status |
|---|---|---|
| 1 | Backend core: quick + form report endpoints, photo upload, voting, severity from net votes (US-2.1A) | [update] |
| 2 | Backend: heat map endpoint with severity and date filters, unique-reporter summary, seed data (US-2.2A, US-2.3A) | [update] |
| 3 | Heat map page: filters, "No incidents match" state, incident card, voting (US-2.2A) | [update] |
| 4 | Reporting UI: one-tap quick report and the report form (US-2.1A) | [update] |
| 5 | Admin: review, approve and delete form reports | [update] |
| 6 | Polish: loading states, severity legend, mobile layout | [update] |

### AI use disclosure (Shabab)

Claude (Anthropic) was used to help draft the UML diagrams (PlantUML sources), the storyboard mock-up and the work-split plan and prompts for the team. All outputs were reviewed and edited by me. [Add any code Claude helped write, and how you tested it.]

## Epic E3: Clubs Coordinator and Management (Muhammad Abeed Hassan)

> **Owner:** Muhammad Abeed Hassan · **NSID:** gva135 · **Persona:** Fatima Al-Azaawi, Student Body Executive
> **Stories covered:** US-3.4 Club creation and ratification (focus of this deliverable) · the use case diagram also shows US-3.1 Space bookings, US-3.2 Event reminders, US-3.3 Free food indicator, US-3.5 Election results and US-3.6 Club portfolio


### 1. UML Use Case Diagram: Epic E3

![fatima-use-case-E3](uploads/cbc83f363ef8eea06768cb06c782b36e/fatima-use-case-E3.png){width=719 height=600}

**Actors**
- **User (students, faculty, staff):** uses every everyday feature: creates a club and submits it for approval, views club portfolios, views and requests space bookings, registers for and cancels event registrations, reviews upcoming events, and views club election records.
- **Student Body Executive (Fatima Al-Azaawi):** has all User actions, plus one extra: reviewing pending club applications and ratifying or rejecting them.
- **Supabase Auth** (system actor): verifies the user's Google sign-in.
- **Notification Service** (system actor): sends event reminders and club decisions.

**Use cases and relationships**
- **US-3.4 (highlighted):** *Create Club (submit for approval)* includes *Add Founding Executives* and is extended by *Attach Portfolio (optional)* and by *Highlight Missing Required Fields* [name, category or executive missing].
- *Review Pending Club Applications* (Fatima only) includes *View Club Description and Founding Executives* and *View Club Portfolio* (the portfolio check), and is extended by *Ratify Club* [meets Union requirements] and *Reject Club* [does not meet requirements].
- *Ratify Club* includes *Publish Club in Directory with Executives Listed*. *Reject Club* includes *Enter Rejection Reason*. Both include *Notify Applicant of Decision*.
- **US-3.6 (highlighted):** *View Club Portfolio* includes *View Current Executives*, *View Membership Count* and *View Past Events (chronological)*. *Show "No events recorded yet"* extends *View Past Events* [no logged events].
- **Other stories:** *Request Club Space Booking* includes *Check for Booking Conflicts* (extended by *Show Conflicting Bookings*). *Register for Event* includes *Send Event Reminder*. *Review Upcoming Events by Registration Count* includes *See Free Food Tag*. *Review Club Election Records* is extended by *Flag Tie for Manual Resolution*.
- *Sign In* is required for every use case and is connected to Supabase Auth.

### 2. Design Storyboard: Club creation and ratification (US-3.4)

![US-3.4 Pending_applications](uploads/89fdd5a6fa92b2172fe7b39ece87c46d/US-3.4___1_Pending_applications.png){width=677 height=600}

![US-3.4 Review_the_application](uploads/c0b82bed9427644903c884717fa629af/US-3.4___2_Review_the_application.png){width=677 height=600}

![US-3.4 Confirm_ratification](uploads/7809a1dbe5f09ff64770999aeb52cbec/US-3.4___3_Confirm_ratification.png){width=677 height=600}

![US-3.4 Club_appears_in_the_directory](uploads/cb108b6e02fe420caab3e3133d67c54e/US-3.4___4_Club_appears_in_the_directory.png){width=677 height=600}

![US-3.4 Reject_with_a_reason__negative_case_](uploads/94adf166d4b84631d5fc77d0825f22a6/US-3.4___5_Reject_with_a_reason__negative_case_.png){width=677 height=600}

A medium-fidelity, five-frame walkthrough of Fatima reviewing club applications. Each frame shows the screen, the user's action, the system's response, and the acceptance test it covers:

1. **Fatima checks pending applications:** the Clubs page looks the same for every user, except Fatima also sees a *Pending approval* tab listing submitted applications and whether each includes a portfolio (AT-3.4 Given).
2. **She reviews the application:** the club's description, founding executives and portfolio, with *Reject* and *Ratify club* always in view (AT-3.4 When).
3. **She confirms the ratification:** a dialog restates what will happen and lets her add an optional welcome message, so a club can't be ratified by accident.
4. **The club appears in the directory:** Robotics Club is listed with its executives, the founder is notified, and the pending count drops (AT-3.4 Then).
5. **She rejects an application with a reason:** the application has no portfolio, so the page shows "No portfolio provided". Rejecting requires a reason, which is sent to the applicant (AT-3.4 negative and edge cases).

### 3. UML Sequence Diagram: US-3.4 Club creation and ratification

![fatima-sequence-US-3.4](uploads/33924b4288fa7a1aba4299455e8cfc07/fatima-sequence-US-3.4.png){width=325 height=600}

Participants: **User (club founder)**, **Fatima (student body executive)**, the React pages (**Clubs UI / Club Approval UI**), **clubsApi**, the **clubs router (FastAPI)**, **get_current_user (auth.py)**, **Supabase Postgres** and the **NotificationService**. Execution boxes show when each participant is active. The diagram covers, in order:

1. **A user creates the club:** the page checks the required fields first (`alt`: missing fields highlighted, request not sent / form complete), then `POST /clubs` verifies the token and saves the club with status PENDING (`alt`: 422 missing fields / 201 submitted).
2. **Fatima opens the pending list:** `GET /clubs?status=PENDING` after a role check (`alt`: 403 not a student body executive / list of pending clubs).
3. **Portfolio check:** `GET /clubs/{id}/application` loads the description, executives and portfolio (`alt`: "No portfolio provided" / portfolio items).
4. **Decision** (`alt`):
   - **Ratify:** `POST /clubs/{id}/ratify` (`alt`: 409 already decided / status → RATIFIED). The NotificationService tells the user asynchronously.
   - **Reject:** a reason is required before the request is sent. `POST /clubs/{id}/reject` sets the status to REJECTED and the user is notified with the reason.

### 4. UML Activity Diagram: US-3.4 Club creation and ratification

![3-activity-3.4-flow](uploads/47958dc0025d4c0232c5e276ed395d63/3-activity-3.4-flow.png){width=239 height=600}

The flow begins with the user filling in the *Create club* form, optionally attaching a portfolio, and submitting it. If a required field is missing, the form highlights it and loops back. Otherwise the club is saved as Pending. Fatima then opens *Pending approval*, reviews the description and executives, and checks the portfolio (showing "No portfolio provided" when there isn't one). If the club meets Union requirements she ratifies it: the club is published in the directory and the user is notified. If not, she rejects it with a required reason, and the user is notified with that reason.

### Product Version 1: Muhammad Abeed Hassan (E3)

| Feature | What it does | Who uses it | User story / AT | Components (from the component diagram) |
|---|---|---|---|---|
| **Club creation request** | Any user can request a new club by entering its name, category and description, listing its founding executives, and optionally attaching a portfolio. Missing required fields are highlighted and the request isn't sent. Valid requests are saved with status *Pending*. | Any user (student, faculty, staff) | US-3.4 · AT-3.4 (negative case: required field missing) | Clubs UI (Create club form) → clubsApi → `POST /clubs` → clubs router → ClubService → Supabase Postgres (`clubs`, `club_executives`, `portfolio_items`), Supabase Storage (portfolio files) |
| **Club approval queue** | A general admin sees every pending club request, reviews its description, founding executives and portfolio, then approves it (the club is published in the directory) or rejects it (a reason is required). The person who made the request is notified either way. | General admin (persona: Fatima Al-Azaawi) | US-3.4 · AT-3.4 (main, negative and edge cases) | Club Approval UI → clubsApi → `GET /clubs?status=PENDING`, `GET /clubs/{id}/application`, `POST /clubs/{id}/ratify`, `POST /clubs/{id}/reject` → ClubService → NotificationService |
| **Club admin role assignment** | A general admin can turn on "club admin" for a user, giving them admin controls for that club (for example managing its events). It can be turned off again. | General admin | Supports US-3.4 (an approved club's founding executives become its club admins) and E1 club-admin event management | Admin UI → `PATCH /users/{id}/club-admin` → get_current_user (role check) → Supabase Postgres (user role / club admin link) |
| **Place or move an event on the map** | A club admin can drop a pin for their club's event on the campus map, or drag an existing pin to a new location. Only admins of the event's club can do this. | Club admin | Supports E1 (View Event Location on Map) and the Campus Map use cases (Add Event Pin, Republish Event) | Campus Map UI (uses the Map API through IMapAPI) → eventsApi → `PATCH /events/{id}/location` → events router → get_current_user (club admin check) → EventService → Supabase Postgres |

**Access rules**
- **Any signed-in user** can request a club.
- **General admins** can approve or reject requests and turn club admin on or off for a user.
- **Club admins** can place and move pins only for their own club's events.
- The server checks every role through `get_current_user`, not just the page.

---

### AI Use Disclosure

**Tool used:** Claude (Anthropic), an AI assistant, used through claude.ai.

**What it was used for**
- **UML diagrams:** drafting and revising the E3 use case diagram, the US-3.4 sequence and activity diagrams, and the team component diagram. Claude wrote the diagram source code (Graphviz `.dot` and Mermaid `.mmd`) and rendered it to PNG with Graphviz and the Mermaid CLI.
- **Storyboard:** building the medium-fidelity US-3.4 storyboard frames in Claude's design canvas, using our team's University Hub design system (colours, typography).

**What I did**
- Provided the persona, the epic, the user stories and acceptance tests, and every scope decision. For example: the student body executive / general admin is the only role that approves clubs, any user can request a club, and the diagrams should follow a single-user-plus-admin layout.
- Reviewed every diagram and asked for changes over several rounds: changing the actors, focusing on US-3.4, adding club creation by users, adding execution boxes to the sequence diagram, using ball-and-socket interfaces, and correcting the map component to the third-party Map API we use.
- Checked that the diagrams match our acceptance tests and our planned architecture (React + Vite, FastAPI, Supabase) before submitting.

**Sources used to create the diagrams**
- Our own Deliverable 1 work: the Fatima Al-Azaawi persona, Epic E3, user stories US-3.1 to US-3.6 and acceptance tests AT-3.1 to AT-3.6.
- uml-diagrams.org's sequence diagram reference (the "submit_comments" example), used for the execution-box notation.
- Standard UML 2 notation for use case, sequence, activity and component diagrams. No other outside websites or documents were used.

# DATA DICTIONARY — UNIVERSITY HUB
**Deliverable 2: Software Design & Product (Comprehensive Project-Wide Edition)**  
**Target System:** University Hub  
**Project Context:** Whole Project UML Diagrams — Epic 1 (Events & Reminders), Epic 2A (Community Incident Reporting), Epic 3 (Clubs Management & Ratification), and Persona 4 (Campus Map & Event Pins).

---

## 1. System Architecture & Context

The University Hub data model spans four primary functional modules and architectural tiers as captured across the project UML Class Diagrams, Component Diagrams, Sequence Diagrams, and Use Case specifications:

* **Client Tier:** React + Vite browser application (Events UI, Incidents UI, Heat Map Page, Clubs Directory, Space Booking Calendar, Admin Moderation Queue, and `ReminderWatcher` client poll loop).
* **Application Tier:** FastAPI REST microservices (`events router`, `incidents router`, `clubs router`, `bookings router`, `map router`, `NotificationService`, `EventService`, `ClubService`, `IncidentService`).
* **Data Tier:** Supabase PostgreSQL (relational persistence, foreign keys, constraints), Supabase Auth (Google OAuth, JWT session management, role verification), and Supabase Storage (event posters, incident photos, club portfolio archives).
* **External Services & Hardware:** Map API (Leaflet / Mapbox tile rendering and geocoding), Device GPS, and Device Camera.

---

## 2. Global Enumerations & Value Sets

| Enumeration | Kind | Requirement | Permitted Values | Architectural Role |
| :--- | :--- | :--- | :--- | :--- |
| **`UserRole`** | ENUM | Required | `STUDENT`, `CLUB_EXECUTIVE`, `UNION_ADMIN`, `ADMIN`, `STAFF` | RBAC access levels. `UNION_ADMIN` holds exclusive club ratification authority; `CLUB_EXECUTIVE` manages room bookings and club events. |
| **`EventStatus`** | ENUM | Required | `DRAFT`, `PUBLISHED`, `CANCELLED`, `COMPLETED` | Lifecycle state of events. Only `PUBLISHED` events render on public campus maps and event feeds. |
| **`ClubCategory`** | ENUM | Required | `ACADEMIC`, `GAMES`, `TECHNOLOGY`, `SPORT`, `CULTURE`, `OTHER` | Official student union club classification taxonomy used in directory searches and filtering. |
| **`ClubStatus`** | ENUM | Required | `DRAFT`, `PENDING`, `RATIFIED`, `REJECTED`, `INACTIVE` | Club ratification workflow state under USSU oversight. `PENDING` queues applications for union review. |
| **`BookingStatus`** | ENUM | Required | `PENDING`, `APPROVED`, `REJECTED` | Reservation state for campus rooms requested by student club executives. |
| **`Severity`** | ENUM | Required | `LOW`, `MEDIUM`, `HIGH` | Incident report urgency level. Initially reporter-selected, dynamically adjusted via net community votes. |
| **`ModerationStatus`** | ENUM | Required | `PENDING_REVIEW`, `APPROVED`, `REJECTED` | Moderation gate. Form Reports must be `APPROVED` by Admin before appearing on the public map. |
| **`ResolutionStatus`** | ENUM | Required | `SUBMITTED`, `IN_PROGRESS`, `RESOLVED` | Protective Services and campus facilities operational handling state. |
| **`ReportType`** | ENUM | Required | `QUICK_REPORT`, `FORM_REPORT` | `QUICK_REPORT` (1-tap GPS pin, skips moderation) vs `FORM_REPORT` (detailed narrative, requires moderation). |
| **`NotificationType`** | ENUM | Required | `EVENT_REMINDER`, `EVENT_CANCELLED`, `CLUB_RATIFIED`, `CLUB_REJECTED`, `INCIDENT_ALERT` | Categorization used by `NotificationService` to route automated alerts and in-app toasts. |

---

## 3. Core Domain Entities

### Module 1: User Identity & Authentication (Auth Tier)

#### Entity: `User`
Represents student accounts, club executives, union administrators, and campus security staff.

| Field | Data Type | Constraint / Key | Description | Concrete Example |
| :--- | :--- | :--- | :--- | :--- |
| **`id`** | `UUID` | PK, Not Null | Unique identity identifier generated by Supabase Auth | `a3b8d142-9ef0-4b6c-b3a1-10c0e817a022` |
| **`name`** | `VARCHAR(150)` | Not Null | Full legal or preferred student/staff name | `Fatima Al-Azaawi` |
| **`email`** | `VARCHAR(255)` | Unique, Not Null | Official university email address | `fatima.alazaawi@usask.ca` |
| **`nsid`** | `VARCHAR(20)` | Unique, Not Null | Network Services Identifier (USask campus SSO handle) | `faa821` |
| **`role`** | `UserRole` | Not Null, Default: `STUDENT` | Role-based access level | `UNION_ADMIN` |
| **`is_verified`** | `BOOLEAN` | Not Null, Default: `false` | Verification flag indicating student union or enrollment validity | `true` |
| **`created_at`** | `TIMESTAMPTZ` | Not Null, Default: `NOW()` | Timestamp recording account creation | `2026-09-01 08:30:00-06` |

---

### Module 2: Campus Events & Reminders (Epic 1 & Persona 4)

#### Entity: `Event`
Central entity for campus public and club events, map pins, and scheduling.

| Field | Data Type | Constraint / Key | Description | Concrete Example |
| :--- | :--- | :--- | :--- | :--- |
| **`id`** | `INT` | PK, Auto-increment | Unique identifier for the campus event | `1023` |
| **`club_id`** | `INT` | FK -> Club(id), Nullable | Hosting club. Null for independent/university department organizers | `12` |
| **`organizer_id`** | `UUID` | FK -> User(id), Not Null | References the user account of the event creator/manager | `a3b8d142-9ef0-4b6c-b3a1-10c0e817a022` |
| **`title`** | `VARCHAR(200)` | Not Null | Event title displayed in cards, feeds, and map pin tooltips | `AWS Cloud Architecture & Lambda Workshop` |
| **`description`** | `TEXT` | Not Null | Full description of event itinerary, requirements, and background | `Hands-on guide to serverless deployments on AWS cloud.` |
| **`poster_url`** | `VARCHAR(500)` | Nullable | Supabase Storage URL or path to event promotional banner | `https://xyz.supabase.co/storage/v1/object/aws_poster.png` |
| **`start_time`** | `TIMESTAMPTZ` | Not Null | Scheduled start date and time | `2026-10-25 18:00:00-06` |
| **`end_time`** | `TIMESTAMPTZ` | Not Null, Check: `> start_time` | Scheduled conclusion date and time | `2026-10-25 20:30:00-06` |
| **`cost`** | `NUMERIC(8,2)` | Not Null, Default: `0.00` | Admission fee in CAD. `0.00` indicates a free event | `0.00` |
| **`free_food`** | `BOOLEAN` | Not Null, Default: `false` | Flag indicating complimentary food is provided to attendees | `true` |
| **`free_food_updated_at`** | `TIMESTAMPTZ` | Nullable | Timestamp recording when the free food indicator was modified | `2026-10-21 12:45:00-06` |
| **`what_to_bring`** | `VARCHAR(300)` | Nullable | Attendee checklist (e.g. laptop, student card, resume) | `Laptop with Wi-Fi and terminal access` |
| **`location_text`** | `VARCHAR(200)` | Not Null | Human-readable venue name or room location | `Spinks Addition Room S320` |
| **`building_id`** | `INT` | FK -> Building(id), Nullable | Associated campus building | `4` |
| **`latitude`** | `NUMERIC(9,6)` | Not Null | Geographic latitude for campus map pin placement | `52.133245` |
| **`longitude`** | `NUMERIC(9,6)` | Not Null | Geographic longitude for campus map pin placement | `-106.634521` |
| **`status`** | `EventStatus` | Not Null, Default: `DRAFT` | Publication status: `DRAFT`, `PUBLISHED`, `CANCELLED`, `COMPLETED` | `PUBLISHED` |
| **`updated_at`** | `TIMESTAMPTZ` | Not Null, Default: `NOW()` | Timestamp marking the most recent modification | `2026-10-21 12:45:00-06` |

#### Entity: `EventSignup` (RSVP Roster)
Manages student registrations and attendee rosters.

| Field | Data Type | Constraint / Key | Description | Concrete Example |
| :--- | :--- | :--- | :--- | :--- |
| **`user_id`** | `UUID` | PK, FK -> User(id), Not Null | Registered student account identifier | `9c2e48aa-2101-44bb-bc73-d1e57c6b901a` |
| **`event_id`** | `INT` | PK, FK -> Event(id), Not Null | Target event registered for | `1023` |
| **`signed_up_at`** | `TIMESTAMPTZ` | Not Null, Default: `NOW()` | Timestamp when registration was confirmed | `2026-10-21 14:15:30-06` |
| **`cancelled_at`** | `TIMESTAMPTZ` | Nullable | Timestamp when RSVP was withdrawn (if applicable) | `null` |

#### Entity: `Reminder`
Schedules automated notifications prior to event start.

| Field | Data Type | Constraint / Key | Description | Concrete Example |
| :--- | :--- | :--- | :--- | :--- |
| **`id`** | `INT` | PK, Auto-increment | Unique identifier for scheduled reminder | `842` |
| **`user_id`** | `UUID` | FK -> User(id), Not Null | Recipient student account | `9c2e48aa-2101-44bb-bc73-d1e57c6b901a` |
| **`event_id`** | `INT` | FK -> Event(id), Not Null | Associated event | `1023` |
| **`minutes_before`** | `INT` | Not Null, Range: `[1, 10080]` | Lead time before event start in minutes (1 min to 1 week) | `60` |
| **`fires_at`** | `TIMESTAMPTZ` | Not Null | Calculated dispatch trigger timestamp (`start_time - minutes_before`) | `2026-10-25 17:00:00-06` |
| **`sent_at`** | `TIMESTAMPTZ` | Nullable | Timestamp when `ReminderWatcher` delivered notification | `null` |

#### Entity: `Notification`
Dispatches system-wide alerts and personal notices.

| Field | Data Type | Constraint / Key | Description | Concrete Example |
| :--- | :--- | :--- | :--- | :--- |
| **`id`** | `INT` | PK, Auto-increment | Unique notification message identifier | `4501` |
| **`user_id`** | `UUID` | FK -> User(id), Not Null | Target recipient user | `9c2e48aa-2101-44bb-bc73-d1e57c6b901a` |
| **`type`** | `NotificationType` | Not Null | Classification category | `EVENT_REMINDER` |
| **`message`** | `VARCHAR(500)` | Not Null | Body text of notification message | `Reminder: 'AWS Cloud Architecture Workshop' starts in 1 hour in Spinks S320.` |
| **`sent_at`** | `TIMESTAMPTZ` | Not Null, Default: `NOW()` | Timestamp when notification was logged and pushed | `2026-10-25 17:00:02-06` |

---

### Module 3: Clubs Management, Ratification & Finance (Epic 3)

#### Entity: `Club`
Maintains official student union club entities, descriptions, and ratification approvals.

| Field | Data Type | Constraint / Key | Description | Concrete Example |
| :--- | :--- | :--- | :--- | :--- |
| **`id`** | `INT` | PK, Auto-increment | Unique identifier for student organization | `12` |
| **`name`** | `VARCHAR(150)` | Unique, Not Null | Registered club name | `USask Robotics & AI Club` |
| **`category`** | `ClubCategory` | Not Null | Domain category | `TECHNOLOGY` |
| **`description`** | `TEXT` | Not Null | Mission statement, activity portfolio, and constitution | `Fostering robotics prototyping and AI research.` |
| **`status`** | `ClubStatus` | Not Null, Default: `DRAFT` | Current union ratification status | `RATIFIED` |
| **`ratified_on`** | `TIMESTAMPTZ` | Nullable | Date and time when union executive approved application | `2026-09-15 11:20:00-06` |
| **`ratified_by`** | `UUID` | FK -> User(id), Nullable | USSU Executive (Fatima Al-Azaawi) who signed off | `a3b8d142-9ef0-4b6c-b3a1-10c0e817a022` |
| **`rejection_reason`**| `TEXT` | Nullable | Mandatory rationale supplied if application was rejected | `null` |
| **`published_at`** | `TIMESTAMPTZ` | Nullable | Timestamp when club appeared in public directory | `2026-09-15 11:20:05-06` |
| **`created_at`** | `TIMESTAMPTZ` | Not Null, Default: `NOW()` | Application submission timestamp | `2026-09-10 16:40:00-06` |

#### Entity: `ClubMembership`
Maintains club general and executive roster memberships.

| Field | Data Type | Constraint / Key | Description | Concrete Example |
| :--- | :--- | :--- | :--- | :--- |
| **`id`** | `INT` | PK, Auto-increment | Unique membership record identifier | `304` |
| **`club_id`** | `INT` | FK -> Club(id), Not Null | Governing club | `12` |
| **`user_id`** | `UUID` | FK -> User(id), Not Null | Enrolled student user | `9c2e48aa-2101-44bb-bc73-d1e57c6b901a` |
| **`role`** | `VARCHAR(50)` | Not Null, Default: `'MEMBER'` | Membership role tier: `'MEMBER'`, `'EXECUTIVE'`, `'PRESIDENT'` | `MEMBER` |
| **`title`** | `VARCHAR(100)` | Nullable | Custom leadership title | `Hardware Lab Lead` |
| **`joined_on`** | `DATE` | Not Null, Default: `CURRENT_DATE` | Date membership began | `2026-09-18` |
| **`status`** | `VARCHAR(20)` | Not Null, Default: `'ACTIVE'` | Membership state: `'ACTIVE'`, `'INACTIVE'`, `'ALUMNI'` | `ACTIVE` |

#### Entity: `ClubExecutive`
Records official union-recognized executive appointments and tenures.

| Field | Data Type | Constraint / Key | Description | Concrete Example |
| :--- | :--- | :--- | :--- | :--- |
| **`id`** | `INT` | PK, Auto-increment | Unique executive appointment identifier | `78` |
| **`club_id`** | `INT` | FK -> Club(id), Not Null | Associated club | `12` |
| **`user_id`** | `UUID` | FK -> User(id), Not Null | Appointed executive student | `b7c4d511-33aa-4eef-9812-78d101010101` |
| **`position`** | `VARCHAR(100)` | Not Null | Union recognized position (`President`, `VP Finance`, `VP Academic`) | `President` |
| **`term_start`** | `DATE` | Not Null | Term starting date | `2026-05-01` |
| **`term_end`** | `DATE` | Nullable | Term conclusion date | `2027-04-30` |

#### Entity: `Budget` & `Expense` (Club Financial Governance)

**Budget:**
| Field | Data Type | Constraint / Key | Description | Concrete Example |
| :--- | :--- | :--- | :--- | :--- |
| **`id`** | `INT` | PK, Auto-increment | Unique fiscal budget ledger identifier | `15` |
| **`club_id`** | `INT` | FK -> Club(id), Not Null | Club receiving allocation | `12` |
| **`fiscal_year`** | `INT` | Not Null | Academic fiscal year | `2026` |
| **`allocated_amount`**| `NUMERIC(10,2)`| Not Null, Default: `0.00`| Grant and union budget allocation in CAD | `2500.00` |

**Expense:**
| Field | Data Type | Constraint / Key | Description | Concrete Example |
| :--- | :--- | :--- | :--- | :--- |
| **`id`** | `INT` | PK, Auto-increment | Unique expense transaction identifier | `112` |
| **`budget_id`** | `INT` | FK -> Budget(id), Not Null | Target budget record | `15` |
| **`amount`** | `NUMERIC(10,2)`| Not Null | Disbursed expenditure amount in CAD | `340.50` |
| **`description`** | `VARCHAR(255)` | Not Null | Accounting ledger justification | `Sensor starter kits for robotics lab workshop` |
| **`spent_on`** | `DATE` | Not Null | Transaction date | `2026-10-05` |
| **`status`** | `VARCHAR(30)` | Not Null, Default: `'APPROVED'` | Expense audit state: `'PENDING'`, `'APPROVED'`, `'REIMBURSED'` | `APPROVED` |

#### Entity: `Election` & `ElectionResult` (Club Democratic Governance)

**Election:**
| Field | Data Type | Constraint / Key | Description | Concrete Example |
| :--- | :--- | :--- | :--- | :--- |
| **`id`** | `INT` | PK, Auto-increment | Unique election contest identifier | `9` |
| **`club_id`** | `INT` | FK -> Club(id), Not Null | Club hosting vote | `12` |
| **`held_on`** | `DATE` | Not Null | Election poll date | `2026-03-24` |
| **`status`** | `VARCHAR(30)` | Not Null, Default: `'COMPLETED'`| State: `'SCHEDULED'`, `'POLLING'`, `'COMPLETED'`, `'TIED'` | `COMPLETED` |
| **`has_tie`** | `BOOLEAN` | Not Null, Default: `false` | Flag indicating tie requiring union manual intervention | `false` |

**ElectionResult:**
| Field | Data Type | Constraint / Key | Description | Concrete Example |
| :--- | :--- | :--- | :--- | :--- |
| **`id`** | `INT` | PK, Auto-increment | Unique ballot tally record identifier | `28` |
| **`election_id`** | `INT` | FK -> Election(id), Not Null | Parent election | `9` |
| **`candidate_id`** | `UUID` | FK -> User(id), Not Null | Running candidate user | `b7c4d511-33aa-4eef-9812-78d101010101` |
| **`position`** | `VARCHAR(100)` | Not Null | Contested office | `President` |
| **`votes`** | `INT` | Not Null, Check: `>= 0` | Valid ballots received | `42` |
| **`is_winner`** | `BOOLEAN` | Not Null, Default: `false` | Certified winning candidate flag | `true` |

---

### Module 4: Campus Facilities & Space Bookings (Facilities Tier)

#### Entity: `Building`
Campus physical structures hosting events, meetings, and incident observations.

| Field | Data Type | Constraint / Key | Description | Concrete Example |
| :--- | :--- | :--- | :--- | :--- |
| **`id`** | `INT` | PK, Auto-increment | Unique campus facility identifier | `4` |
| **`name`** | `VARCHAR(150)` | Unique, Not Null | Official facility title | `Thorvaldson Building` |
| **`latitude`** | `NUMERIC(9,6)` | Not Null | Geographic facility centroid latitude | `52.132890` |
| **`longitude`** | `NUMERIC(9,6)` | Not Null | Geographic facility centroid longitude | `-106.633110` |

#### Entity: `Room`
Individual rooms, laboratories, and lecture theaters inside buildings.

| Field | Data Type | Constraint / Key | Description | Concrete Example |
| :--- | :--- | :--- | :--- | :--- |
| **`id`** | `INT` | PK, Auto-increment | Unique room identifier | `88` |
| **`building_id`** | `INT` | FK -> Building(id), Not Null | Parent building facility | `4` |
| **`name`** | `VARCHAR(50)` | Not Null | Room / hall designation | `Room 105 (Thorv 105)` |
| **`capacity`** | `INT` | Not Null, Check: `> 0` | Fire-code maximum occupant capacity | `120` |

#### Entity: `RoomBooking` / `SpaceBooking`
Campus space reservation requests filed by clubs and reviewed by union/facilities administrators.

| Field | Data Type | Constraint / Key | Description | Concrete Example |
| :--- | :--- | :--- | :--- | :--- |
| **`id`** | `INT` | PK, Auto-increment | Unique reservation request identifier | `512` |
| **`room_id`** | `INT` | FK -> Room(id), Not Null | Requested room asset | `88` |
| **`club_id`** | `INT` | FK -> Club(id), Not Null | Requesting club organization | `12` |
| **`start_time`** | `TIMESTAMPTZ` | Not Null | Booking start timestamp | `2026-11-04 17:00:00-06` |
| **`end_time`** | `TIMESTAMPTZ` | Not Null, Check: `> start_time` | Booking conclusion timestamp | `2026-11-04 20:00:00-06` |
| **`status`** | `BookingStatus` | Not Null, Default: `PENDING` | Approval state: `PENDING`, `APPROVED`, `REJECTED` | `APPROVED` |
| **`requested_at`** | `TIMESTAMPTZ` | Not Null, Default: `NOW()` | Timestamp when reservation was submitted | `2026-10-18 10:30:00-06` |
| **`decided_at`** | `TIMESTAMPTZ` | Nullable | Timestamp when decision was rendered | `2026-10-19 14:00:00-06` |
| **`reviewed_by`** | `UUID` | FK -> User(id), Nullable | Staff/admin reviewer account | `a3b8d142-9ef0-4b6c-b3a1-10c0e817a022` |

---

### Module 5: Community Incident Reporting & Moderation (Epic 2A)

#### Entity: `IncidentCategory`
Taxonomy of campus hazard and security concerns.

| Field | Data Type | Constraint / Key | Description | Concrete Example |
| :--- | :--- | :--- | :--- | :--- |
| **`id`** | `INT` | PK, Auto-increment | Unique category identifier | `3` |
| **`name`** | `VARCHAR(100)` | Unique, Not Null | Category label | `Physical Hazard / Ice Hazard` |
| **`is_dangerous`** | `BOOLEAN` | Not Null, Default: `false` | Immediate hazard flag triggering 911 / Protective Services warning | `true` |

#### Entity: `IncidentReport`
Crowdsourced safety incident reports submitted via Quick Report or Form Report.

| Field | Data Type | Constraint / Key | Description | Concrete Example |
| :--- | :--- | :--- | :--- | :--- |
| **`id`** | `INT` | PK, Auto-increment | Unique incident report identifier | `701` |
| **`user_id`** | `UUID` | FK -> User(id), Nullable | Submitting user account. Null if submitted anonymously | `null` |
| **`category_id`** | `INT` | FK -> IncidentCategory(id), Not Null | Associated incident category | `3` |
| **`report_type`** | `ReportType` | Not Null | `'QUICK_REPORT'` (1-tap GPS) or `'FORM_REPORT'` (manual form) | `FORM_REPORT` |
| **`is_anonymous`** | `BOOLEAN` | Not Null, Default: `false` | Protects reporter identity from public/admin logs | `true` |
| **`severity`** | `Severity` | Not Null | Assessed severity level: `LOW`, `MEDIUM`, `HIGH` | `MEDIUM` |
| **`description`** | `TEXT` | Nullable | Detailed narrative. Omitted in quick reports | `Black ice accumulation on outdoor stairs.` |
| **`occurred_at`** | `TIMESTAMPTZ` | Not Null | Timestamp when the incident occurred | `2026-10-21 09:15:00-06` |
| **`location_text`**| `VARCHAR(255)` | Not Null | Descriptive location / landmark | `Thorvaldson Building West Steps` |
| **`latitude`** | `NUMERIC(9,6)` | Not Null | Coordinate latitude of reported occurrence | `52.132950` |
| **`longitude`** | `NUMERIC(9,6)` | Not Null | Coordinate longitude of reported occurrence | `-106.633200` |
| **`resolution_status`**| `ResolutionStatus`| Not Null, Default: `SUBMITTED` | Handling state: `SUBMITTED`, `IN_PROGRESS`, `RESOLVED` | `IN_PROGRESS` |
| **`moderation_status`**| `ModerationStatus`| Not Null, Default: `PENDING_REVIEW` | Gate status: Form reports require `APPROVED` to display on heat map | `APPROVED` |
| **`ps_prompt_acknowledged`**| `BOOLEAN`| Not Null, Default: `false` | Affirmation of emergency services call advisory | `true` |
| **`net_votes`** | `INT` | Not Null, Default: `0` | Cached net community votes (upvotes - downvotes) | `7` |
| **`created_at`** | `TIMESTAMPTZ` | Not Null, Default: `NOW()` | Record insertion timestamp | `2026-10-21 09:20:00-06` |

#### Entity: `IncidentVote`
Enforces community corroboration (1 vote per user per incident) to calibrate severity.

| Field | Data Type | Constraint / Key | Description | Concrete Example |
| :--- | :--- | :--- | :--- | :--- |
| **`user_id`** | `UUID` | PK, FK -> User(id), Not Null | Voting student account identifier | `9c2e48aa-2101-44bb-bc73-d1e57c6b901a` |
| **`incident_id`** | `INT` | PK, FK -> IncidentReport(id), Not Null| Target incident report receiving vote | `701` |
| **`vote_type`** | `SMALLINT` | Not Null, Check: `IN (1, -1)` | Value: `+1` (upvote / confirm), `-1` (downvote) | `1` |
| **`voted_at`** | `TIMESTAMPTZ` | Not Null, Default: `NOW()` | Timestamp when vote was logged or updated | `2026-10-21 10:04:12-06` |

#### Entity: `IncidentPhoto`
Photographic evidence attached to incident reports.

| Field | Data Type | Constraint / Key | Description | Concrete Example |
| :--- | :--- | :--- | :--- | :--- |
| **`id`** | `INT` | PK, Auto-increment | Unique photographic record identifier | `154` |
| **`incident_id`** | `INT` | FK -> IncidentReport(id), Not Null | Parent incident report reference | `701` |
| **`photo_url`** | `VARCHAR(500)` | Not Null | Supabase Storage URL of uploaded image | `https://xyz.supabase.co/storage/v1/object/incidents/ice_701.jpg` |
| **`uploaded_at`** | `TIMESTAMPTZ` | Not Null, Default: `NOW()` | Timestamp when photo upload completed | `2026-10-21 09:21:10-06` |

#### Entity: `IncidentStatusUpdate`
Audit log of protective services and administrative interventions.

| Field | Data Type | Constraint / Key | Description | Concrete Example |
| :--- | :--- | :--- | :--- | :--- |
| **`id`** | `INT` | PK, Auto-increment | Unique audit timeline record identifier | `42` |
| **`incident_id`** | `INT` | FK -> IncidentReport(id), Not Null | Associated incident report reference | `701` |
| **`status`** | `ResolutionStatus`| Not Null | Newly transitioned operational state | `RESOLVED` |
| **`notes`** | `TEXT` | Nullable | Protective services dispatch action summary | `Facilities salted steps and cordoned off icy hazard.` |
| **`changed_by`** | `UUID` | FK -> User(id), Not Null | Staff officer enacting update | `a3b8d142-9ef0-4b6c-b3a1-10c0e817a022` |
| **`changed_at`** | `TIMESTAMPTZ` | Not Null, Default: `NOW()` | Timestamp of state transition | `2026-10-21 11:30:00-06` |

---

## 4. Map Projections & API Transport Contracts (Persona 4 & DTOs)

### Data Object: `EventPin` (Leaflet / Mapbox Visual Projection)
Virtual DTO returned by `GET /map/pins` for client-side pin rendering and clustering.

| Property | Data Type | Requirement | Functional Purpose | Concrete Example |
| :--- | :--- | :--- | :--- | :--- |
| **`event_id`** | `INT` | Mandatory | Target event identifier for detail drawer navigation | `1023` |
| **`pin_latitude`** | `NUMERIC(9,6)` | Mandatory | Map coordinate latitude | `52.133245` |
| **`pin_longitude`** | `NUMERIC(9,6)` | Mandatory | Map coordinate longitude | `-106.634521` |
| **`pin_label`** | `VARCHAR(100)` | Mandatory | Abbreviated label rendered on hover pin tooltip | `AWS Cloud Workshop` |
| **`status`** | `VARCHAR(30)` | Mandatory | Computed status: `'Upcoming'`, `'Happening Now'`, `'Cancelled'` | `Upcoming` |
| **`free_food`** | `BOOLEAN` | Mandatory | Free food banner badge tag indicator | `true` |
| **`cost_label`** | `VARCHAR(20)` | Mandatory | Human display tag: `'Free'` or `'$X.XX'` | `Free` |
| **`building_name`**| `VARCHAR(150)` | Optional | Campus building label hosting event pin | `Spinks Addition` |

### Data Object: `MapServiceRequest` / `FilterParameters`
Query parameters passed into `GET /events` and `GET /map/pins`.

| Parameter | Data Type | Requirement | Filtering Behavior | Concrete Example |
| :--- | :--- | :--- | :--- | :--- |
| **`request_type`** | `VARCHAR(50)` | Mandatory | Query intent (`'GET_EVENT_PINS'`, `'GET_HEATMAP_INCIDENTS'`) | `GET_EVENT_PINS` |
| **`categories`** | `LIST[STRING]` | Optional | Selected club or incident category filters | `['TECHNOLOGY', 'ACADEMIC']` |
| **`date_range`** | `OBJECT` | Optional | Date filtering window `{start: 'YYYY-MM-DD', end: 'YYYY-MM-DD'}` | `{'from': '2026-10-21'}` |
| **`cost_filter`** | `VARCHAR(10)` | Optional | `'ALL'`, `'FREE_ONLY'`, `'PAID_ONLY'` | `FREE_ONLY` |
| **`radius_meters`**| `INT` | Optional | Proximity geofence filter around user GPS position | `500` |
| **`include_cancelled`**| `BOOLEAN`| Optional | Whether cancelled events are included with greyed pins (Default: `false`) | `false` |

### Data Object: `AreaSummary` (Incident Area Risk Aggregator)
Aggregated safety metrics computed for map quadrants or buildings.

| Attribute | Data Type | Requirement | Analytical Interpretation | Concrete Example |
| :--- | :--- | :--- | :--- | :--- |
| **`building_id`** | `INT` | Mandatory | Target building or campus quadrant identifier | `4` |
| **`building_name`**| `VARCHAR(150)` | Mandatory | Building facility description | `Thorvaldson Building` |
| **`total_reports`**| `INT` | Mandatory | Count of verified incidents in specified timeframe | `5` |
| **`unique_reporters`**| `INT` | Mandatory | Distinct student reporters (prevents single-user skew) | `4` |
| **`highest_severity`**| `Severity` | Mandatory | Peak active severity tier in zone | `HIGH` |
| **`density_score`**| `FLOAT` | Mandatory | Calculated density score used for heat map gradient rendering | `0.78` |

---

## 5. Relational Integrity & Foreign Key Catalog

| Table | Foreign Key Column | References | On Delete Action | Integrity Rationale |
| :--- | :--- | :--- | :--- | :--- |
| **`Event`** | `club_id` | `Club(id)` | `SET NULL` | Preserves historical campus event records if a club is decommissioned. |
| **`Event`** | `organizer_id` | `User(id)` | `RESTRICT` | Prevents deleting an organizer's account while active events are published. |
| **`Event`** | `building_id` | `Building(id)` | `SET NULL` | Preserves event GPS coordinates even if campus building records are restructured. |
| **`EventSignup`** | `user_id` | `User(id)` | `CASCADE` | Purges attendee registration records if a student account is removed. |
| **`EventSignup`** | `event_id` | `Event(id)` | `CASCADE` | Automatically clears RSVP rosters if an event is permanently purged. |
| **`Reminder`** | `user_id` | `User(id)` | `CASCADE` | Automatically clears scheduled alert jobs if the recipient account is closed. |
| **`Reminder`** | `event_id` | `Event(id)` | `CASCADE` | Automatically cancels reminder alerts if the target event is cancelled or deleted. |
| **`ClubMembership`**| `club_id` | `Club(id)` | `CASCADE` | Cleans up membership associations upon club deletion. |
| **`ClubMembership`**| `user_id` | `User(id)` | `CASCADE` | Removes deleted student accounts from active club membership rosters. |
| **`ClubExecutive`** | `club_id` | `Club(id)` | `CASCADE` | Cleans up executive appointment records upon club removal. |
| **`ClubExecutive`** | `user_id` | `User(id)` | `RESTRICT` | Restricts account deletion while an officer serves an active executive tenure. |
| **`Budget`** | `club_id` | `Club(id)` | `RESTRICT` | Maintains financial ledger accountability for student union audits. |
| **`Expense`** | `budget_id` | `Budget(id)` | `RESTRICT` | Protects expense invoices against accidental budget ledger deletion. |
| **`Election`** | `club_id` | `Club(id)` | `RESTRICT` | Preserves historic democratic governance logs for student union compliance. |
| **`ElectionResult`**| `election_id` | `Election(id)` | `CASCADE` | Ties candidate ballot tallies directly to the parent election contest. |
| **`Room`** | `building_id` | `Building(id)` | `CASCADE` | Rooms cannot exist orphaned from their host campus building. |
| **`RoomBooking`** | `room_id` | `Room(id)` | `RESTRICT` | Prevents deleting rooms that hold active future bookings. |
| **`RoomBooking`** | `club_id` | `Club(id)` | `RESTRICT` | Maintains booking audit history. |
| **`IncidentReport`**| `category_id` | `IncidentCategory(id)`| `RESTRICT` | Standard taxonomy categories cannot be deleted while assigned to reports. |
| **`IncidentReport`**| `user_id` | `User(id)` | `SET NULL` | Preserves community safety reports anonymously if a user deletes their profile. |
| **`IncidentVote`** | `incident_id` | `IncidentReport(id)`| `CASCADE` | Community votes are purged if the incident report is permanently deleted. |
| **`IncidentPhoto`**| `incident_id` | `IncidentReport(id)`| `CASCADE` | Evidence photos are deleted when the parent incident report is purged. |
| **`IncidentStatusUpdate`**| `incident_id`| `IncidentReport(id)`| `CASCADE`| Audit timeline records cascade with the parent incident report. |

---

## 6. Business Validation Rules & Integrity Constraints

1. **Free Food Expiration & Audit Trail (US-1.1A, US-3.3):**
   * When an organizer toggles the `free_food` flag on an `Event`, the backend automatically sets `free_food_updated_at = NOW()`.
   * On map visual projections, the free food indicator is automatically deactivated if `event.end_time < NOW()`.

2. **Reminder Window Boundaries (US-1.3A):**
   * Reminders require: `(event.start_time - INTERVAL minutes_before MINUTE) > NOW()`.
   * Permitted lead times: $1 \le \text{minutes\_before} \le 10,080$ (1 minute to 1 week). Submissions outside this range trigger HTTP 400.

3. **Incident Moderation Pipeline Split (US-2.1A, US-2.2A):**
   * **Quick Reports:** One-tap submissions containing GPS coordinates, time, and optional photo immediately receive `moderation_status = 'APPROVED'` and appear on the community heat map without administrative delay.
   * **Form Reports:** Detailed narrative submissions receive `moderation_status = 'PENDING_REVIEW'` and are quarantined from the public map until approved by an administrator.

4. **Dynamic Community Severity Recalibration (US-2.3A):**
   * Each user has a unique constraint on `(user_id, incident_id)` in `IncidentVote`.
   * If $\text{net\_votes} \ge +5$ and initial severity is `'LOW'`, severity automatically promotes to `'MEDIUM'`.
   * If $\text{net\_votes} \ge +15$, severity promotes to `'HIGH'`.
   * If $\text{net\_votes} \le -5$, the report is flagged for administrative review.

5. **Mandatory Rejection Justification for Clubs (US-3.4):**
   * When Fatima (USSU Union Admin) rejects a pending club application, the API mandates a non-empty `rejection_reason`.
   * The status transitions to `'REJECTED'`, the club is excluded from the public directory, and an automated notification is pushed to the applicant's founding executives.

6. **Space Booking Conflict Detection (US-3.1):**
   * The system prevents double-booking rooms by rejecting any new `RoomBooking` with HTTP 409 Conflict if there exists any record where:
     $$\text{room\_id} = \text{new.room\_id} \quad \text{AND} \quad \text{status} = \text{'APPROVED'} \quad \text{AND} \quad (\text{new.start\_time} < \text{existing.end\_time} \;\land\; \text{new.end\_time} > \text{existing.start\_time})$$

7. **Attendee Privacy Enforcement (US-1.3A, Component Diagram):**
   * Regular students are only permitted to query the aggregate `attendeeCount()`.
   * Detailed attendee rosters (names, emails, sign-up timestamps) are strictly restricted via FastAPI middleware and Supabase RLS to the verified `organizer_id` and accounts with role `'ADMIN'`.