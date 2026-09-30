---
title: Deliverable 1 - Software Req
---
# Deliverable 1 — Software Requirements

**Project:** University Hub
**Course:** CMPT 370
**Team:** `[Team name / number]`
**Submitted:** `[Date]`

[[_TOC_]]

---

## Team Members

| Persona | Feature Area | Name | NSID | Student Number |
|---|---|---|---|---|
| Persona 1 | `[e.g. Campus Clubs]` | `[Full Name]` | `[abc123]` | `[11xxxxxxx]` |
| Persona 2 | Incident Reporting | Mir Shabab Hasnat | pnh498 | 11369045 |
| Persona 3 | '[e.g. Incident Report]' | `[Full Name]` | `[abc123]` | `[11xxxxxxx]` |
| Persona 4 | `[e.g. Campus Map / Dashboard]` | `[Full Name]` | `[abc123]` | `[11xxxxxxx]` |

<!-- Numbering scheme used throughout: Persona N → Epic EN → User Story US-N.x → Acceptance Test AT-N.x
     e.g. Persona 3 → E3 → US-3.1, US-3.2 → AT-3.1, AT-3.2 -->

---

## Persona 1 — `[DescriptiveName]`

> **Author:** `[Full Name]` · **NSID:** `[abc123]` · **Student #:** `[11xxxxxxx]`
> **Feature area:** `[e.g. Campus Clubs]` · **Stakeholder source:** `[e.g. USSU representative, interviewed Oct X]`

### 1.1 Persona

| Attribute | Description |
|---|---|
| **Descriptive Name** | `[e.g. MarcusClubPresident]` |
| **Vital Statistics** | `[Age, job/program and year, family/living situation, other relevant context]` |
| **Goals / Needs** | `[What they are trying to achieve]` |
| **Motivations** | `[Why they care — what drives them]` |
| **Frustrations** | `[What gets in their way today — use real examples from the interview]` |
| **Activities** | `[What they do day to day that relates to the product]` |
| **Technical Usage / Proficiency** | `[Devices, apps they use daily, comfort level — e.g. High / Medium / Low with explanation]` |

### 1.2 Epic

**E1:** As `[persona]`, I want to `[goal / desired feature]` so that `[value / benefit]`.

<!-- Optional second epic:
**E1b:** As [persona], I want to [goal] so that [benefit]. -->

### 1.3 User Stories

| ID | User Story | Priority |
|---|---|---|
| US-1.1 | As `[persona]`, I want to `[desired feature]` so that `[value / benefit]`. | `[Must / Should / Could]` |
| US-1.2 | As `[persona]`, I want to `[desired feature]` so that `[value / benefit]`. | `[Must / Should / Could]` |
| US-1.3 | As `[persona]`, I want to `[desired feature]` so that `[value / benefit]`. | `[Must / Should / Could]` |

**INVEST check:** `[One or two sentences confirming the stories are Independent, Negotiable, Valuable, Estimable, Small, Testable — note any story you split to satisfy this.]`

### 1.4 Acceptance Tests

**AT-1.1 — `[Short title for US-1.1]`**
- **Given** `[starting state / precondition]`
- **And** `[additional precondition, if any]`
- **When** `[action the user takes]`
- **Then** `[observable, measurable outcome]`
- **And** `[additional outcome, if any]`
- *Negative / edge case:* **When** `[invalid input or unusual condition]` **Then** `[expected handling]`

**AT-1.2 — `[Short title for US-1.2]`**
- **Given** `[...]`
- **When** `[...]`
- **Then** `[...]`
- *Negative / edge case:* **When** `[...]` **Then** `[...]`

**AT-1.3 — `[Short title for US-1.3]`**
- **Given** `[...]`
- **When** `[...]`
- **Then** `[...]`
- *Negative / edge case:* **When** `[...]` **Then** `[...]`

### 1.5 Story Points

<!-- 1 point ≈ one evening / morning / afternoon ≈ 2–3 hours. Use 1, 2, 3, 5, 8. -->

| User Story | Points | Est. Hours | Rationale |
|---|---|---|---|
| US-1.1 | `[x]` | `[x × 2.5]` | `[Why this size]` |
| US-1.2 | `[x]` | `[...]` | `[...]` |
| US-1.3 | `[x]` | `[...]` | `[...]` |
| **Total** | **`[x]`** | **`[x]`** | |

---

## Persona 2 — `Chris Morin`

> **Author:** Mir Shabab Hasnat · **NSID:** pnh498 · **Student #:** 11369045
> **Feature area:** Incident Reporting · **Stakeholder source:** Admin User, University Relations and Communications, Interviews Sep 29th.

### 2.1 Persona

| Attribute | Description |
|---|---|
| **Descriptive Name** | Chris Morin |
| **Vital Statistics** | 38. Team Lead, External Communications, University Relations, University of Saskatchewan. Recently moved into the lead role after 10 years in communications positions at the university. Lives in Saskatoon with his partner and young child. |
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
|---|---|---|
| US-2.1A | As Chris, I want every incident report to include a date and time, a location, a category, a severity level and a description so that I can understand an issue at a glance without chasing details. | Must |
| US-2.2A | As Chris, I want to view incidents on a campus heat map filtered by category, severity and date range so that I can see where issues concentrate and ignore what isn't relevant to me. | Must |
| US-2.3A | As Chris, I want to see how many unique reporters are behind the reports in an area, alongside the total report count, so that I can tell whether an issue is widespread or driven by one person. | Must |
| US-2.4B | As Chris, I want reports involving danger, injury or an imminent threat to prompt the reporter to contact Protective Services immediately so that urgent situations reach people who can respond instead of waiting in an app.| Could |
| US-2.5B | As Chris, I want reports from first-time reporters to be held for moderator review before they appear publicly so that one bad actor can't flood the platform with false or harmful claims. | Could |
| US-2.6B | As MikeMediaMonitor, I want each report to show whether it came from a verified university community member so that I can judge how much weight to give it. | Should |

**INVEST check:** `[...]`

### 2.4 Acceptance Tests

**AT-2.1A — Structured incident report**
- **Given** a signed-in user is on the "Report an Incident" form
- **When** they enter a date and time, pick a location on the map, choose a category (e.g. Maintenance, Hazard to Health, Safety), choose a severity (Low / Medium / High), add a description and submit
- **Then** the report is saved with all five fields, and the reporter sees a confirmation with a reference number
- **And** the report appears in the incident list with its category and severity visible
- *Negative case:* **When** the user submits without a location, category or severity, **Then** the form is not submitted, each missing field is highlighted with a message, and the values already entered are kept

**AT-2.2A — Filterable incident heat map**
- **Given** the database holds 30 approved incidents across 3 buildings with mixed categories, severities and dates
- **When** Mike opens the heat map and filters to "Hazard to Health," "High" severity, last 7 days
- **Then** only incidents matching all three filters affect the heat map, and the number of matching incidents is shown
- **And** clearing the filters restores the full view
- *Edge case:* **When** no incidents match the filters, **Then** the map shows "No incidents match these filters" instead of a blank or broken map

**AT-2.3A — Unique reporters vs. total reports**
- **Given** 30 reports exist for the same building in one weekend: 25 from one account and 5 from five other accounts
- **When** Mike selects that building on the map
- **Then** the summary shows "30 reports from 6 unique reporters"
- *Privacy case:* **Then** the reporters' identities are **not** shown in this summary; only the counts are visible

**AT-2.4B — Protective Services redirect**
- **Given** a user is filling out the incident form
- **When** they select a category or severity flagged as dangerous (e.g. "Safety – imminent threat," "Injury," or severity "High – danger to people")
- **Then** before they can continue, a prominent prompt tells them to contact Protective Services immediately and shows the phone number as tappable, selectable text
- **And** the user must acknowledge the prompt before continuing with the report
- *Edge case:* **When** the user selects a non-dangerous category (e.g. "Maintenance – light out"), **Then** no prompt appears and the form continues normally

**AT-2.5B — Moderation hold for first-time reporters**
- **Given** a user has never had a report approved
- **When** they submit an incident report
- **Then** it is saved with status "Pending review" and does **not** appear on the public map or list
- **And** it appears in the moderator queue, where a moderator can approve or reject it
- **And** once approved, it appears on the map within 10 seconds
- *Negative case:* **Given** a user whose earlier reports were approved, **When** they submit a new report, **Then** it appears publicly without a hold

**AT-2.6B — Verified reporter indicator**
- **Given** one report was submitted from an account verified with a university email address and another from an unverified account
- **When** Mike views both reports
- **Then** the first shows a "Verified community member" badge and the second shows "Unverified"
- *Edge case:* **Then** the badge includes a text label, not only an icon, so it can be read by screen readers

### 2.5 Story Points

| User Story | Points | Est. Hours | Rationale                                                                                             |
|------------|--------|------------|-------------------------------------------------------------------------------------------------------|
| US-2.1     | 1      | ~1         | Form, validation, map location picker, category and severity lists, save endpoint                     |
| US-2.2     | 2      | ~4         | Heat map layer, three combined filters, aggregation endpoint, empty state. New territory for the team |
| US-2.3     | 1      | ~2         | One aggregate query (count vs. count distinct) plus a summary panel                                   |
| US-2.4     | 1      | ~1         | Category/severity rule and an acknowledgement prompt. Small, but must be tested carefully             |
| US-2.5     | 2      | ~4.        | Moderation status field, trust rule, moderator queue view, approve/reject actions                     |
| US-2.6     | 1      | ~1.        | Verification flag from university email domain plus a badge on reports                                |
| Total      | 8      | ~13        |                                                                                                       |

---

## Persona 3 — `[DescriptiveName]`

> **Author:** `[Full Name]` · **NSID:** `[abc123]` · **Student #:** `[11xxxxxxx]`
> **Feature area:** Incident Reporting · **Stakeholder source:** University Relations representative, interviewed `[date]`

### 3.1 Persona

| Attribute | Description |
|---|---|
| **Descriptive Name** | `[e.g. DavidUniversityRelations]` |
| **Vital Statistics** | `[Age range, role in University Relations, years at the university, team size, family situation]` |
| **Goals / Needs** | `[e.g. What he wants to do with reported campus issues]` |
| **Motivations** | `[...]` |
| **Frustrations** | `[e.g. How campus issues reach him today and what goes wrong]` |
| **Activities** | `[...]` |
| **Technical Usage / Proficiency** | `[...]` |

### 3.2 Epic

**E3:** As `[persona]`, I want to `[goal / desired feature]` so that `[value / benefit]`.

### 3.3 User Stories

| ID | User Story | Priority |
|---|---|---|
| US-3.1 | As `[persona]`, I want to `[desired feature]` so that `[value / benefit]`. | `[Must / Should / Could]` |
| US-3.2 | As `[persona]`, I want to `[desired feature]` so that `[value / benefit]`. | `[Must / Should / Could]` |
| US-3.3 | As `[persona]`, I want to `[desired feature]` so that `[value / benefit]`. | `[Must / Should / Could]` |

**INVEST check:** `[...]`

### 3.4 Acceptance Tests

**AT-3.1 — `[Short title for US-3.1]`**
- **Given** `[...]`
- **When** `[...]`
- **Then** `[...]`
- *Negative / edge case:* **When** `[...]` **Then** `[...]`

**AT-3.2 — `[Short title for US-3.2]`**
- **Given** `[...]`
- **When** `[...]`
- **Then** `[...]`
- *Negative / edge case:* **When** `[...]` **Then** `[...]`

**AT-3.3 — `[Short title for US-3.3]`**
- **Given** `[...]`
- **When** `[...]`
- **Then** `[...]`
- *Negative / edge case:* **When** `[...]` **Then** `[...]`

### 3.5 Story Points

| User Story | Points | Est. Hours | Rationale |
|---|---|---|---|
| US-3.1 | `[x]` | `[...]` | `[...]` |
| US-3.2 | `[x]` | `[...]` | `[...]` |
| US-3.3 | `[x]` | `[...]` | `[...]` |
| **Total** | **`[x]`** | **`[x]`** | |

---

## Persona 4 — `[DescriptiveName]`

> **Author:** `[Full Name]` · **NSID:** `[abc123]` · **Student #:** `[11xxxxxxx]`
> **Feature area:** `[e.g. Campus Map / Dashboard]` · **Stakeholder source:** `[...]`

### 4.1 Persona

| Attribute | Description |
|---|---|
| **Descriptive Name** | `[...]` |
| **Vital Statistics** | `[...]` |
| **Goals / Needs** | `[...]` |
| **Motivations** | `[...]` |
| **Frustrations** | `[...]` |
| **Activities** | `[...]` |
| **Technical Usage / Proficiency** | `[...]` |

### 4.2 Epic

**E4:** As `[persona]`, I want to `[goal / desired feature]` so that `[value / benefit]`.

### 4.3 User Stories

| ID | User Story | Priority |
|---|---|---|
| US-4.1 | As `[persona]`, I want to `[desired feature]` so that `[value / benefit]`. | `[Must / Should / Could]` |
| US-4.2 | As `[persona]`, I want to `[desired feature]` so that `[value / benefit]`. | `[Must / Should / Could]` |
| US-4.3 | As `[persona]`, I want to `[desired feature]` so that `[value / benefit]`. | `[Must / Should / Could]` |

**INVEST check:** `[...]`

### 4.4 Acceptance Tests

**AT-4.1 — `[Short title for US-4.1]`**
- **Given** `[...]`
- **When** `[...]`
- **Then** `[...]`
- *Negative / edge case:* **When** `[...]` **Then** `[...]`

**AT-4.2 — `[Short title for US-4.2]`**
- **Given** `[...]`
- **When** `[...]`
- **Then** `[...]`
- *Negative / edge case:* **When** `[...]` **Then** `[...]`

**AT-4.3 — `[Short title for US-4.3]`**
- **Given** `[...]`
- **When** `[...]`
- **Then** `[...]`
- *Negative / edge case:* **When** `[...]` **Then** `[...]`

### 4.5 Story Points

| User Story | Points | Est. Hours | Rationale |
|---|---|---|---|
| US-4.1 | `[x]` | `[...]` | `[...]` |
| US-4.2 | `[x]` | `[...]` | `[...]` |
| US-4.3 | `[x]` | `[...]` | `[...]` |
| **Total** | **`[x]`** | **`[x]`** | |

---


