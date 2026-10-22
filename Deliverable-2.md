---
title: Deliverable 2
---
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
