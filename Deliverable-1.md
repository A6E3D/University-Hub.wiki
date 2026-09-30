---
title: Deliverable 1
---
# Deliverable 1 — Software Requirements

**Project:** University Hub **Course:** CMPT 370 **Team:** `[Team name / number]` **Submitted:** `[Date]`

[[_TOC_]]

---

## Team Members

| Persona | Feature Area | Name | NSID | Student Number |
|---------|--------------|------|------|----------------|
| Persona 1 | Event Management | Borhan Uddin | hvr193 | 11342068 |
| Persona 2 | Incident Reporting | Mir Shabab Hasnat | pnh498 | 11369045 |
| Persona 3 | Clubs Management | Muhammad Abeed Hassan | gva135 | 11353934 |
| Persona 4 | `[e.g. Campus Map / Dashboard]` | `[Harris Massroor]` | `[Bgl742]` | `[11340878]` |

<!--Numbering scheme used throughout: Persona N → Epic EN → User Story US-N.x → Acceptance Test AT-N.x
     e.g. Persona 3 → E3 → US-3.1, US-3.2 → AT-3.1, AT-3.2-->

---

## Persona 1 — Hal Jordan

> **Author:** **Borhan uddin** · **NSID:** hvr193 · **Student #:** 11342068 **Feature area:** Campus events`· **Stakeholder source:**`Ccontinuing Student(4th year), interview 24th September

### 1.1 Persona

| Attribute | Description |
|-----------|-------------|
| Step 1: |  |
| Name: FourthYearHalJordan |  |
| Vital stats: 4th year Computer Science student, in 3-4 clubs. |  |
| Goals/needs: One dedicated place for campus events; reminders; know what an event offers before going; updates on issues he reports. |  |
| Motivations: Free events, networking opportunities, staying active in his clubs. |  |
| Frustrations: Missed events because he forgot and got no reminder; no dedicated events page; events scattered across Instagram, Discord and word of mouth; no updates on reported issues. |  |
| Activities: Use Instagram and Discord; rarely uses PAWS; attends club events; reports facility problems. |  |
| Tech Proficiency: High. |  |
| Privacy Concerns: Wants control over his personal info and sign-ups; wants an anonymous reporting option. |  |

Epic1: As a 4<sup>th</sup> year student Hal, I am very familiar with the university grounds. But I still have trouble finding and managing events. So, I want to find all campus events in one place. I want to have a reminder of the ones I signed up in. This was I will not miss the events that are important to me.

Epic2: In the four year I have been in university, I had to face a lot of issues that ranged from small to big, there it was reliable way to convey the message to the right authority. So, I want to report campus issues and follow their progress to know that the problem was handled.

**Step 3: User Stories**

**Epic 1**

**User Story 1.1A:** As a fourth-year student, I cannot attend every event, so I have certain criteria for the events I will attend, such as event name, time/date, location, attendance, food provided, and if I need to bring anything for the event. So, I want to be able to browse these about the event.

**User Story 1.2A**: I am a current student, and budget is an important thing for me. So, I want to be able to filter events for free or paid so I can attend events that are more in my budget.

**User Story 1.3A**: When I sign up for an event, I only want me and the event organizers to see that I signed up for the event. 

**Epic 2**

**User Story 2.4B:** I want to report an issue with details such as image, location, and description. So, it’s easier to determine where and what the issue is.

**User Story 2.5B:** I want to see the status of my reports so that I know whether they are being worked on.

**User Story 2.6B:** I want the ability to report issues with accuracy and see how the submitted report is progressing.

**Step 4: Acceptance tests**

**AT 1.1A: Browse upcoming events**

·       Given 4 upcoming events exist, when I open the events page, then event should show poster, name, date/time and attendee count.

* When I open particular event dashboard for details, then food provided and what to bring are shown; if one is empty, that field should remain hidden.
* An event with no poster should provide a default/placeholder image.
* A current event that is ongoing should be labelled “Happening now.”

**AT 1.2A: Event finder**

* Given there is 5 even 3 free and 2 paid, when I select “Free”, then exactly the 3 free events appear.
* When I select “paid” then exactly the 2 paid events show up.
* If I do not use the filter all 5 events show.
* In case no event matches the filter search, “NO EVENT FOUND” is shown.

**AT 1.3A: Sign up and get a reminder**

* · When I sign up for an event, its attendee count goes up by 1 and it appears in my Event list.
* · If I try to sign up for the same event I am signed up for, it should prompt a message “Already Signed up”
* Given I signed up for an event with start time 6:00pm, I should be able to set up a custom reminder for that event.

**AT 1.4B: Report a campus issue**

* When an issue is submitted, all the required fields should be filled up, if one of the required fields are missing, then the report is rejected and the missing field is highlighted.
* When submitting an image for the report, only accepted formats are JPG and PNG, other file types are rejected.
* When a valid report is submitted, then a report ID is created in respect to the user and the status changes to "Submitted."
*  

**AT 1.5B: Track status and get notified**

* · When a report is submitted, there should be one of three statuses shown: Submitted, In Progress, and Resolved.
* · When admin or staff changes the report status, it shows up on the user end with a notification or a reminder saying the report status changed.
* · Each user can only see their reports on their dashboard and get status changes notifications about those reports.

**AT 1.6B: Report anonymously**

* · Reports submission should have an "Anonymous" an option; when “Anonymous” is selected and submitted, then user details are hidden.
* · The anonymous reports should still end up on my dashboard.

### 1.5 Story Points

<!--1 point ≈ one evening / morning / afternoon ≈ 2–3 hours. Use 1, 2, 3, 5, 8.-->

<table>
<tr>
<th>User Story</th>
<th>Points</th>
<th>Est. Hours</th>
<th>Rationale</th>
</tr>
<tr>
<td>US-1.1A</td>
<td>

`3`
</td>
<td>

`6-9`
</td>
<td>Events list and detail views, ordering, placeholder, "Happening now" logic</td>
</tr>
<tr>
<td>US-1.2A</td>
<td>

`2`
</td>
<td>

`4-6`
</td>
<td>

<table>
<tr>
<td>Filter UI and query, empty state</td>
</tr>
</table>

</td>
</tr>
<tr>
<td>US-1.3A</td>
<td>5</td>
<td>

`10-15`
</td>
<td>

<table>
<tr>
<td>Sign-up records, duplicate check, My Events list, scheduled reminder</td>
</tr>
</table>

</td>
</tr>
<tr>
<td>US-1.4B</td>
<td>3</td>
<td>

`6-9`
</td>
<td>

<table>
<tr>
<td>From, validation, photo upload, confirmation</td>
</tr>
</table>

</td>
</tr>
<tr>
<td>US-1.5B</td>
<td>5</td>
<td>

`10-15`
</td>
<td>

<table>
<tr>
<td>Status history, my-reports view, notification on change</td>
</tr>
</table>

</td>
</tr>
<tr>
<td>US-1.6B</td>
<td>2</td>
<td>

`4-6`
</td>
<td>

<table>
<tr>
<td>

 

Anonymous flag, hiding identity in views
</td>
</tr>
</table>

</td>
</tr>
<tr>
<td>

**Total**
</td>
<td>

**`20`**
</td>
<td>

**`[x]`**
</td>
<td></td>
</tr>
</table>

---

## Persona 2 — `Chris Morin`

> **Author:** Mir Shabab Hasnat · **NSID:** pnh498 · **Student #:** 11369045 **Feature area:** Incident Reporting · **Stakeholder source:** Admin User, University Relations and Communications, Interviews Sep 29th.

### 2.1 Persona

| Attribute | Description |
|-----------|-------------|
| **Descriptive Name** | Chris Morin |
| **Vital Statistics** | 38\. Team Lead, External Communications, University Relations, University of Saskatchewan. Recently moved into the lead role after 10 years in communications positions at the university. Lives in Saskatoon with his partner and young child. |
| **Goals / Needs** | Stay aware of what the campus community is saying and experiencing before it becomes a public story. Escalate issues quickly to the right people (Protective Services or campus leaders). Get information that is structured, credible and verifiable, not scattered and anonymous. |
| **Motivations** | Protecting the university's reputation and making sure its public response is accurate. He is accountable for every external channel, so a story that catches the university off guard lands on his team. He also genuinely wants campus problems to reach people who can fix them. |
| **Frustrations** | No single tool captures every mention of the university across social media, news and Reddit, so he checks many platforms and still misses things. Monitoring tools return mostly irrelevant noise. Posts on open platforms like Reddit are unverified, so he can't tell whether 30 reports are 30 people or one person. Unverified claims can reach journalists before the university can confirm anything. |
| **Activities** | Meets with campus units (colleges, research, student events, Huskies Athletics) about upcoming content and where it should go. Scans social media, local news, Reddit and the student newsletter. Escalates issues by email, phone and Teams. Writes communications policy and trains staff. Mostly desk-based, but attends events during busy periods like September and Homecoming. |
| **Technical Usage / Proficiency** | High as a professional user of digital communications tools: social media platforms, web content management, YouTube, Google Alerts, third-party keyword-monitoring tools, Microsoft Teams and email. Not a developer. He judges tools by whether they cut noise and give him information he can trust. Uses a laptop at his desk and a phone at events. |

### 2.2 Epic

**E2A:** As Chris Morin, I want to see campus incident reports in one structured, filterable view so that I can spot emerging issues without scanning a dozen platforms and wading through irrelevant noise..

**E2B:** As Chris Morin, I want to see campus incident reports in one structured, filterable view so that I can spot emerging issues without scanning a dozen platforms and wading through irrelevant noise..

### 2.3 User Stories

| ID | User Story | Priority |
|----|------------|----------|
| US-2.1A | As Chris, I want every incident report to include a date and time, a location, a category, a severity level and a description so that I can understand an issue at a glance without chasing details. | Must |
| US-2.2A | As Chris, I want to view incidents on a campus heat map filtered by category, severity and date range so that I can see where issues concentrate and ignore what isn't relevant to me. | Must |
| US-2.3A | As Chris, I want to see how many unique reporters are behind the reports in an area, alongside the total report count, so that I can tell whether an issue is widespread or driven by one person. | Should |
| US-2.4B | As Chris, I want reports involving danger, injury or an imminent threat to prompt the reporter to contact Protective Services immediately so that urgent situations reach people who can respond instead of waiting in an app. | Could |
| US-2.5B | As Chris, I want reports from first-time reporters to be held for moderator review before they appear publicly so that one bad actor can't flood the platform with false or harmful claims. | Could |
| US-2.6B | As Chris, I want each report to show whether it came from a verified university community member so that I can judge how much weight to give it. | Could |

**INVEST check:** `[...]`

### 2.4 Acceptance Tests

**AT-2.1A — Structured incident report**

- **Given** a signed-in user is on the "Report an Incident" form
- **When** they enter a date and time, pick a location on the map, choose a category (e.g. Maintenance, Hazard to Health, Safety), choose a severity (Low / Medium / High), add a description and submit
- **Then** the report is saved with all five fields, and the reporter sees a confirmation with a reference number
- **And** the report appears in the incident list with its category and severity visible
- _Negative case:_ **When** the user submits without a location, category or severity, **Then** the form is not submitted, each missing field is highlighted with a message, and the values already entered are kept

**AT-2.2A — Filterable incident heat map**

- **Given** the database holds 30 approved incidents across 3 buildings with mixed categories, severities and dates
- **When** Chris opens the heat map and filters to "Hazard to Health," "High" severity, last 7 days
- **Then** only incidents matching all three filters affect the heat map, and the number of matching incidents is shown
- **And** clearing the filters restores the full view
- _Edge case:_ **When** no incidents match the filters, **Then** the map shows "No incidents match these filters" instead of a blank or broken map

**AT-2.3A — Unique reporters vs. total reports**

- **Given** 30 reports exist for the same building in one weekend: 25 from one account and 5 from five other accounts
- **When** Chris selects that building on the map
- **Then** the summary shows "30 reports from 6 unique reporters"
- _Privacy case:_ **Then** the reporters' identities are **not** shown in this summary; only the counts are visible

**AT-2.4B — Protective Services redirect**

- **Given** a user is filling out the incident form
- **When** they select a category or severity flagged as dangerous (e.g. "Safety – imminent threat," "Injury," or severity "High – danger to people")
- **Then** before they can continue, a prominent prompt tells them to contact Protective Services immediately and shows the phone number as tappable, selectable text
- **And** the user must acknowledge the prompt before continuing with the report
- _Edge case:_ **When** the user selects a non-dangerous category (e.g. "Maintenance – light out"), **Then** no prompt appears and the form continues normally

**AT-2.5B — Moderation hold for first-time reporters**

- **Given** a user has never had a report approved
- **When** they submit an incident report
- **Then** it is saved with status "Pending review" and does **not** appear on the public map or list
- **And** it appears in the moderator queue, where a moderator can approve or reject it
- **And** once approved, it appears on the map within 10 seconds
- _Negative case:_ **Given** a user whose earlier reports were approved, **When** they submit a new report, **Then** it appears publicly without a hold

**AT-2.6B — Verified reporter indicator**

- **Given** one report was submitted from an account verified with a university email address and another from an unverified account
- **When** Chris views both reports
- **Then** the first shows a "Verified community member" badge and the second shows "Unverified"
- _Edge case:_ **Then** the badge includes a text label, not only an icon, so it can be read by screen readers

### 2.5 Story Points

| User Story | Points | Est. Hours | Rationale |
|------------|--------|------------|-----------|
| US-2.1 | 1 | \~1 | Form, validation, map location picker, category and severity lists, save endpoint |
| US-2.2 | 2 | \~4 | Heat map layer, three combined filters, aggregation endpoint, empty state. New territory for the team |
| US-2.3 | 1 | \~2 | One aggregate query (count vs. count distinct) plus a summary panel |
| US-2.4 | 1 | \~1 | Category/severity rule and an acknowledgement prompt. Small, but must be tested carefully |
| US-2.5 | 2 | \~4. | Moderation status field, trust rule, moderator queue view, approve/reject actions |
| US-2.6 | 1 | \~1. | Verification flag from university email domain plus a badge on reports |
| Total | 8 | \~13 |  |

---

## Persona 3 — Fatima Al-Azaawi

> **Author:** \`Muhammad Abeed Hassan · **NSID:** gva135 · **Student #:** 11353934 **Feature area:** Clubs Coordinator and Management **Stakeholder source:** Student Union Vice-President Operations and Finance interviewed 28th September 2026

### 3.1 Persona

| Attribute | Description |
|-----------|-------------|
| **Descriptive Name** | Fatima Al-Azaawi |
| **Vital Statistics** | 23\. Vice-President Operations and Finance, Student Union, in her final year of a Chemical Engineering degree while completing an internship at Nutrien researching phosphate. Sits on a 4-person executive team. An international student from Libya whose family lives in Libya, whom she visits periodically. Lives with her cat, Momo. |
| **Goals / Needs** | Keep club space bookings conflict-free and transparent. Track each club's budget against its spending as part of preparing the annual Union budget. Reduce missed events and low turnout across campus groups through better visibility and timely reminders. Streamline how new clubs are created, staffed, and transitioned through elections. |
| **Motivations** | Directly accountable for the Union's operational and financial health, including the annual budget and audit. Wants campus groups to run smoothly without her having to manually chase down booking conflicts, unreported spending, or clubs that quietly stop functioning. Cares about student engagement and sees incentives like free food as a practical, low-cost way to improve turnout. |
| **Frustrations** | Space bookings are handled through a static form with no visibility into existing bookings, so conflicts surface only after the fact. Club finances are reported inconsistently, making budget prep and audit support slower than it should be. Events suffer from low turnout due to schedule conflicts, poor timing, or simply low visibility, not lack of interest. Creating a new club, onboarding its executives, and recording election results all rely on manual, ad hoc processes. |
| **Activities** | Reviews and approves club space-booking requests. Prepares the annual Union budget and works with the Controller on the annual audit. Fields questions from club executives about operational and financial issues. Oversees the transit and transportation portfolio for the Union. Maintains and updates operational policy documents. Attends weekly executive team meetings. |
| **Technical Usage / Proficiency** | High. Her engineering background and Nutrien internship make her comfortable with technical and data-driven tools, spreadsheets, and structured reporting. Not a developer, but evaluates platforms critically based on whether they reduce manual work. Uses a laptop for budget and policy work, and her phone for day-to-day club communication. |

### 3.2 Epic

**E3:** As Fatima Al-Azaawi, I want club space bookings, event schedules, and club finances organized in one platform so that I can manage campus group operations efficiently and catch conflicts, low turnout, and budget issues before they escalate.

### 3.3 User Stories

| ID | User Story | Priority |
|----|------------|----------|
| US-3.1 | As Fatima, I want to see all existing and requested club space bookings in one calendar view so that I can catch scheduling conflicts before approving a new request. |  |
| US-3.2 | As Fatima, I want each club's spending to be tracked against its allocated budget so that I can prepare the annual Union budget and flag clubs approaching their limit. |  |
| US-3.3 | As Fatima, I want events to automatically remind registered students before they happen so that turnout improves and fewer events are missed due to forgetfulness. |  |
| US-3.4 | As Fatima, I want event listings to show whether free food is offered so that I can recommend the incentive to clubs whose events are at risk of low turnout. |  |
| US-3.5 | As Fatima, I want a streamlined process for creating a new club and adding its founding executives so that new clubs can be ratified and operational without manual paperwork. |  |
| US-3.6 | As Fatima, I want club election results recorded in the platform so that leadership transitions are transparent and documented over time. |  |
| US-3.7 | As Fatima, I want each club to have a portfolio page showing its executives, current membership, and history of past events so that I can assess a club's activity level and standing at a glance. | Must |

**INVEST check:** _To be updated_

### 3.4 Acceptance Tests

**AT-3.1 — Space-booking conflict detection**

- Given two clubs already have approved bookings for the Multipurpose Room on Thursday from 4–6pm and 6–7pm
- When a third club requests the Multipurpose Room for Thursday 5–6pm
- Then the system flags the request as conflicting with the 4–6pm booking and shows both existing bookings before Fatima can approve it
- Edge case: When a club requests a room and time slot with no existing bookings, Then the request proceeds without a conflict warning and is queued for approval

**AT-3.2 — Club budget tracking**

**Given** a club has an allocated budget of $500 and has logged $420 in approved expenses

- **When** Fatima opens the club's finance page
- **Then** the page displays the allocated budget, amount spent, and remaining balance ($80)
- _Negative case:_ **When** logged expenses exceed the allocated budget, **Then** the finance page displays a visible over-budget warning rather than a silent negative balance

**AT-3.3 — Automatic event reminders**

- **Given** a student has registered for an event scheduled 48 hours from now
- **When** the reminder window is reached
- **Then** the student receives a reminder with the event's date, time, and location
- _Negative case:_ **Given** the student cancels their registration before the reminder window, **When** the reminder job runs, **Then** no reminder is sent to that student

**AT-3.4 — Free food indicator**

- **Given** an organizer has marked an event as offering free food
- **When** Fatima reviews upcoming events with low registration counts
- **Then** events with the free food tag are visually distinguished from those without it
- _Edge case:_ **Given** an organizer removes the free food tag after publishing, **When** Fatima reviews the event, **Then** the tag no longer appears and the change is timestamped

**AT-3.5 — Club creation and roster setup**

- **Given** a new club has been ratified by the Union
- **When** Fatima creates its profile and adds its founding executives
- **Then** the club appears in the directory with its executives listed and an empty roster ready for member sign-ups
- _Negative case:_ **When** a required field (club name, category, or at least one executive) is missing, **Then** the club cannot be published and the missing fields are highlighted

**AT-3.6 — Election results tracking**

- **Given** a club holds an executive election
- **When** the results are entered into the system
- **Then** the club's executive list updates to reflect the newly elected members, and a dated election record is stored
- _Edge case:_ **Given** the entered results include a tie, **When** Fatima reviews the record, **Then** the system flags the tie for manual resolution instead of assigning a winner automatically

**AT-3.7 — Club portfolio overview**

- **Given** a club has 3 executives, 42 members, and 5 past events logged in the system
- **When** Fatima opens the club's portfolio page
- **Then** the page displays the current executive list, total membership count, and a chronological list of past events
- _Edge case:_ **Given** a newly ratified club has no logged events yet, **When** Fatima opens its portfolio page, **Then** the events section displays "No events recorded yet" instead of an empty or broken list

### 3.5 Story Points

| User Story | Points | Est. Hours | Rationale |
|------------|--------|------------|-----------|
| US-3.1 | 3 | \~6 | Calendar view, conflict-detection logic across rooms and time ranges, approval workflow — new, moderately complex feature |
| US-3.2 | 2 | \~4 | Scheduled reminder job, notification delivery, cancellation handling |
| US-3.3 | 1 | \~2 | Boolean field on events plus display/filter logic — small |
| US-3.4 | 3 | \~6 | Multi-field club creation form, validation, directory integration, initial roster |
| US-3.5 | 2 | \~4 | Result entry, executive list update, tie-flagging edge case |
| US-3.7 | 2 | \~4 | Aggregates existing club data (executives, members, events) into a single read-only view — no new data entry required |
| **Total** | **13** | **\~26** |  |

---

## Persona 4 — `[BusyBasisah]`

> **Author:** `[Harris Massroor]` · **NSID:** `[Bgl742]` · **Student #:** `[11340878]` **Feature area:** `[e.g. Campus Map / Dashboard]` · **Stakeholder source:** `[Basisah]`

### 4.1 Persona

| Attribute | Description |
|-----------|-------------|
| **Descriptive Name** | `[BusyBasisah]` |
| **Vital Statistics** | `[20 year undergrad student in her first year of studying computer science. She is also a events director in a club and she is also organizing events around campus as well, the club is amazon web services student builder group. Studying Computer Science, taking a full course load aka 5 courses a term, But she also want to network so she can improve her chances of a good Job Prospects. ]` |
| **Goals / Needs** | `[make sure to attend as many networking events as possible. ]` |
| **Motivations** | `[Want to graduate with a full time Job.]` |
| **Frustrations** | `[A lot of classes, That makes it hard to keep up with all the events happening.]` |
| **Activities** | `[in Her free time she likes to draw, Go for walks and explore the campus as much as she can because she feels she hasn't explored a lot of things yet.]` |
| **Technical Usage / Proficiency** | `[A computer science student that is well versed in basic technology and using things such as apple watch's, laptop's and Phones.]` |

### 4.2 Epic

**E4:** As `[BusyBasisah]`, I want to `[able to get notifications when an event is about to happen and the person should be notified at least a hour before the event. ]` so that `[Students don't miss any Events Happning around campus]`.

### 4.3 User Stories

| ID | User Story | Priority |
|----|------------|----------|
| US-4.1 | As `[BusyBasisah]`, I want to `[see all the Events happening on campus in one glance]` so that `[the benefit of that would be I wouldn't have to search every event on campus.]`. | `[It would save me time if all the events would be on map that I can view in one glance. MUST]` |
| US-4.2 | As `[BusyBasisah]`, I want to `be able to advertise her events on the map with a location Pin]` so that `[the benefit of that would be that campus clubs will be able to advertise their clubs easily]`. | `[students can access the locations easily on the map SHOULD]` |
| US-4.3 | As `[BusyBasisah]`, I want to `[ As a event organizer I want's to be able to update event details and be able to publish them on the map]` so that `[The benefit of that would be It would be easy to make last minute changes]`. | `[the students involved would be well informed. COULD]` |

**INVEST check:** `[...]`

### 4.4 Acceptance Tests

**AT-4.1 — `[Campus map]`**

- **Given** `[Displayed on the Screen]`
- **When** `[On the Map Page]`
- **Then** `[All events Happning on Campus Pop up as Pins]`
- _Negative / edge case:_ **When** `[NO Events]` **Then** `[Prompt Saying No Events Available]`

**AT-4.2 — `[Interactable Pins]`**

- **Given** `[User can click on Pins]`
- **When** `[On the Map Page]`
- **Then** `[Event's description is displayed on the side of the Screen Like a Tab]`
- _Negative / edge case:_ **When** `[Event Dosent Update]` **Then** `[Refresh Button]`

**AT-4.3 — `[Update/Edit Event Button]`**

- **Given** `[Clicking the button allows editing and republishing event details]`
- **When** `[On the Map Page When the User Click's the Pin]`
- **Then** `[They should be able to edit Event Description tab Such as the name, Location, Host and Room/Building]`
- _Negative / edge case:_ **When** `[Type of Data entered]` **Then** `[If the type of data entered is incorrect prompt user.]`

### 4.5 Story Points

| User Story | Points | Est. Hours | Rationale |
|------------|--------|------------|-----------|
| US-4.1 | `[5]` | `[5]` | `[Interactive map, event pin rendering, building outlines, event aggregation.]` |
| US-4.2 | `[3]` | `[3]` | `[Pin creation UI, location selection, validation.]` |
| US-4.3 | `[2]` | `[2]` | `[Edit form, update logic, republish flow]` |
| **Total** | **`[10]`** | **`[20]`** |  |

---

## 6. Prioritized Product Backlog

**GitLab board:** \[link to issue board\]

### Prioritized

<table>
<tr>
<th>Rank</th>
<th>ID</th>
<th>User Story</th>
<th>Persona · Owner</th>
<th>Epic</th>
<th>Priority</th>
<th>Points</th>
<th>Notes</th>
</tr>
<tr>
<td>1</td>
<td>US-2.1A</td>
<td>Structured incident report (date, location, category, severity, description)</td>
<td>P2 · Mir Shabab Hasnat</td>
<td>E2A</td>
<td>Must</td>
<td>1</td>
<td>Data source for the heat map and all other incident features</td>
</tr>
<tr>
<td>2</td>
<td>US-2.2A</td>
<td>Incident heat map filtered by category, severity and date range</td>
<td>P2 · Mir Shabab Hasnat</td>
<td>E2A</td>
<td>Must</td>
<td>2</td>
<td>Depends on US-2.1A and the campus map</td>
</tr>
<tr>
<td>3</td>
<td>US 1.1A</td>
<td>

**Browse upcoming events**
</td>
<td>P1 Borhan uddin</td>
<td>E1A</td>
<td>Must</td>
<td>3</td>
<td></td>
</tr>
<tr>
<td>4</td>
<td>US 1.2A</td>
<td>

**Event finder (Filter)**
</td>
<td>P1 - Borhan Uddin</td>
<td>E1A</td>
<td>Must</td>
<td>2</td>
<td>Must finish 1.1A to start</td>
</tr>
<tr>
<td>5</td>
<td>US 1.3A</td>
<td>

**Sign up and get a reminder**
</td>
<td>

P1-Borhan

Uddin
</td>
<td>E1A</td>
<td>Must</td>
<td>5</td>
<td>sign up is 1st priority, reminder maybe included</td>
</tr>
<tr>
<td>6</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>7</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>8</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>9</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</table>

### Unprioritized

| \# | ID | User Story | Persona · Owner | Epic | Priority | Points | Notes |
|----|----|------------|-----------------|------|----------|--------|-------|
| 10 | US-2.3A | Show unique reporters vs. total reports | P2 · Mir Shabab Hasnat | E2A | Must | 1 | Summary panel on the heat map |
| 11 | US-2.4B | Prompt reporters to contact Protective Services for dangerous incidents | P2 · Mir Shabab Hasnat | E2B | Could | 1 |  |
| 12 | US-2.5B | Hold first-time reporters' reports for moderator review | P2 · Mir Shabab Hasnat | E2B | Could | 2 |  |
| 13 | US-2.6B | Show whether a reporter is a verified community member | P2 · Mir Shabab Hasnat | E2B | Should | 1 |  |
| 14 | US-2.4B | Report A campus issue with details | P1 - Borhan Uddin | E2B | Could | 1 | Might overlap with other US |
| 15 | US-2.5B | **Track status and get notified** | P1- Borhan Uddin | E2B | Could | 1 | Tracking and notification are substantial amount of work, low priority |
| 16 | **US-1.6B** | **Report anonymously** | P1- Borhan Uddin | E2B | Could | 2 | Not an important feature to the core platform |
| 17 |  |  |  |  |  |  |  |
| 18 |  |  |  |  |  |  |  |
| 19 |  |  |  |  |  |  |  |
| 20 |  |  |  |  |  |  |  |
| 21 |  |  |  |  |  |  |  |

### Totals

|  | Stories | Points |
|--|---------|--------|
| Prioritized | 9 |  |
| Unprioritized | 12 |  |
| **Total** | **21** |  |

# University Hub: Conceptual Data Model

```mermaid
erDiagram
    USER ||--o{ CLUB_MEMBER : "joins"
    CLUB ||--o{ CLUB_MEMBER : "has"
    CLUB ||--o{ EVENT : "hosts"
    USER ||--o{ EVENT : "organizes"
    EVENT ||--o{ EVENT_SIGNUP : "receives"
    USER ||--o{ EVENT_SIGNUP : "makes"
    USER ||--o{ REMINDER : "sets"
    EVENT ||--o{ REMINDER : "has"
    USER ||--o{ NOTIFICATION : "receives"
    BUILDING ||--o{ ROOM : "contains"
    BUILDING ||--o{ EVENT : "location of"
    ROOM ||--o{ ROOM_BOOKING : "booked in"
    CLUB ||--o{ ROOM_BOOKING : "requests"
    CLUB ||--o{ BUDGET : "allocated"
    CLUB ||--o{ EXPENSE : "spends"
    CLUB ||--o{ ELECTION : "holds"
    ELECTION ||--o{ ELECTION_RESULT : "records"
    USER ||--o{ ELECTION_RESULT : "wins"
    USER ||--o{ INCIDENT_REPORT : "submits"
    INCIDENT_CATEGORY ||--o{ INCIDENT_REPORT : "classifies"
    BUILDING ||--o{ INCIDENT_REPORT : "location of"
    INCIDENT_REPORT ||--o{ INCIDENT_PHOTO : "has"
    INCIDENT_REPORT ||--o{ INCIDENT_STATUS_UPDATE : "tracked by"

    USER {
        uuid id PK
        string name
        string email
        string role
        boolean is_verified
    }
    CLUB {
        int id PK
        string name
        string description
        string category
        date ratified_on
    }
    CLUB_MEMBER {
        uuid user_id FK
        int club_id FK
        string role
        string title
        date joined_on
    }
    EVENT {
        int id PK
        int club_id FK
        uuid organizer_id FK
        string title
        string description
        string poster_url
        datetime start_time
        datetime end_time
        decimal cost
        boolean free_food
        datetime free_food_updated_at
        string what_to_bring
        string location_text
        int building_id FK
        float latitude
        float longitude
        string status
        datetime updated_at
    }
    EVENT_SIGNUP {
        uuid user_id FK
        int event_id FK
        datetime signed_up_at
    }
    REMINDER {
        int id PK
        uuid user_id FK
        int event_id FK
        int minutes_before
        datetime sent_at
    }
    NOTIFICATION {
        int id PK
        uuid user_id FK
        string type
        string message
        datetime sent_at
    }
    BUILDING {
        int id PK
        string name
        float latitude
        float longitude
    }
    ROOM {
        int id PK
        int building_id FK
        string name
        int capacity
    }
    ROOM_BOOKING {
        int id PK
        int room_id FK
        int club_id FK
        datetime start_time
        datetime end_time
        string status
        uuid reviewed_by FK
    }
    BUDGET {
        int id PK
        int club_id FK
        string fiscal_year
        decimal allocated_amount
    }
    EXPENSE {
        int id PK
        int club_id FK
        decimal amount
        string description
        date spent_on
        string status
    }
    ELECTION {
        int id PK
        int club_id FK
        date held_on
        boolean has_tie
    }
    ELECTION_RESULT {
        int election_id FK
        uuid user_id FK
        string position
    }
    INCIDENT_CATEGORY {
        int id PK
        string name
        boolean is_dangerous
    }
    INCIDENT_REPORT {
        int id PK
        uuid reporter_id FK
        boolean is_anonymous
        int category_id FK
        string severity
        string description
        datetime occurred_at
        string location_text
        int building_id FK
        float latitude
        float longitude
        string resolution_status
        string moderation_status
        boolean ps_prompt_acknowledged
        datetime created_at
    }
    INCIDENT_PHOTO {
        int id PK
        int report_id FK
        string photo_url
    }
    INCIDENT_STATUS_UPDATE {
        int id PK
        int report_id FK
        string status
        uuid changed_by FK
        datetime changed_at
    }
```

## Entity summary

| Entity | Purpose | Main persona |
|--------|---------|--------------|
| USER | Anyone with an account (student, organizer, staff, moderator) | All |
| CLUB, CLUB_MEMBER | Clubs and who belongs to them (members and executives) | P3 |
| EVENT | A campus event with time, cost, food, location and pin coordinates | P1, P3, P4 |
| EVENT_SIGNUP | A student's sign-up for an event; visible only to the student and the organizer | P1, P3 |
| REMINDER | A reminder set for a signed-up event (minutes before start) | P1, P3, P4 |
| NOTIFICATION | Messages sent to users (reminders, status changes) | All |
| BUILDING, ROOM | Campus locations used by events, bookings and incidents | P2, P3, P4 |
| ROOM_BOOKING | A club's request to use a room at a given time | P3 |
| BUDGET, EXPENSE | A club's allocated budget and its logged spending | P3 |
| ELECTION, ELECTION_RESULT | Club elections and their outcomes | P3 |
| INCIDENT_REPORT | A reported campus issue or incident (shared by P1 and P2) | P1, P2 |
| INCIDENT_CATEGORY | Category list, with a flag for dangerous categories | P2 |
| INCIDENT_PHOTO | Photos attached to a report | P1 |
| INCIDENT_STATUS_UPDATE | History of status changes on a report | P1 |

## Key design decisions

- One INCIDENT_REPORT table serves both the student's "report an issue" stories (P1) and the staff incident view (P2).
- `resolution_status` (Submitted, In progress, Resolved) and `moderation_status` (Pending review, Approved, Rejected) are separate fields.
- `reporter_id` is always stored. `is_anonymous` only hides the reporter in the interface, so unique-reporter counts and the verified badge still work.
- EVENT is shared: P1 browses it, P3 adds the free-food flag, and P4 shows it as a map pin using latitude, longitude and building.