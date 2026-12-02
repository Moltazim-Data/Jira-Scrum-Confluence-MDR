# Requirements (BRD) – MDR – Monthly Digital Report automation

**Status:** Draft → Approved (add date) · **Owner:** Abdelhamid Moltazim

## 1. Background
See *Project overview* and *Process maps*.

## 2. Functional requirements (user stories)

### Map the current (as-is) report process  `MDR Sprint 1` · 3 pts
As an **account manager**, I want **to see every manual step of the monthly report**, so that **we know where time is lost**.

```gherkin
Scenario: Map the current (as-is) report process – case 1
  Given the report is made by hand today
  When I interview the person who makes it
  Then I get a list of every step, tool and time spent
Scenario: Map the current (as-is) report process – case 2
  Given the list of steps
  When I draw the as-is process
  Then the process map is saved in Confluence and linked to this story
```

### Run a discovery workshop with a client  `MDR Sprint 1` · 3 pts
As a **business analyst**, I want **to learn which questions the client wants the report to answer**, so that **the report shows what matters to them**.

```gherkin
Scenario: Run a discovery workshop with a client – case 1
  Given a 45-minute workshop with the client
  When I ask about goals, decisions and pain points
  Then the top 3 questions are written in the meeting notes
Scenario: Run a discovery workshop with a client – case 2
  Given the meeting notes
  When I share them with the client
  Then the client confirms them in writing
```

### Define the KPI list and definitions  `MDR Sprint 1` · 2 pts
As a **client**, I want **one clear definition for every number**, so that **nobody argues about what a number means**.

```gherkin
Scenario: Define the KPI list and definitions – case 1
  Given the questions from the workshop
  When I define KPIs (spend, bookings, cost per booking, CTR)
  Then each KPI has a formula, a source and an owner in the KPI glossary
```

### Write the requirements page (BRD)  `MDR Sprint 1` · 3 pts
As a **product owner**, I want **all requirements in one place**, so that **the team builds the right thing**.

```gherkin
Scenario: Write the requirements page (BRD) – case 1
  Given goals, KPIs and process map
  When I write the requirements page
  Then it contains scope, out of scope, user stories and acceptance criteria
Scenario: Write the requirements page (BRD) – case 2
  Given the requirements page
  When the client reviews it
  Then it is marked "Approved" with a date
```

### Export Meta Ads data automatically  `MDR Sprint 2` · 5 pts
As an **account manager**, I want **Meta campaign data in the sheet without copying**, so that **I save time and avoid typos**.

```gherkin
Scenario: Export Meta Ads data automatically – case 1
  Given a Meta ad account with partner access
  When the workflow runs on the 1st of the month
  Then last month's spend, impressions, clicks and results per campaign are in the sheet
Scenario: Export Meta Ads data automatically – case 2
  Given the Meta API returns an error
  When the workflow runs
  Then I receive an email alert and the old data stays unchanged
```

### Export TikTok Ads data automatically  `MDR Sprint 2` · 5 pts
As an **account manager**, I want **TikTok campaign data in the same format as Meta**, so that **both platforms can be compared**.

```gherkin
Scenario: Export TikTok Ads data automatically – case 1
  Given a TikTok ad account with partner access
  When the workflow runs
  Then last month's TikTok data is in the sheet with the same columns as Meta
```

### Import bookings from the booking system  `MDR Sprint 2` · 3 pts
As a **client**, I want **to see real bookings next to ad results**, so that **I know what the ads really bring**.

```gherkin
Scenario: Import bookings from the booking system – case 1
  Given a monthly CSV export from the booking system
  When I upload it to the input folder
  Then the bookings per week and per source are in the sheet
```

### Calculate KPIs in the sheet  `MDR Sprint 2` · 3 pts
As an **analyst**, I want **KPIs calculated by formulas from the raw data**, so that **the numbers are always consistent**.

```gherkin
Scenario: Calculate KPIs in the sheet – case 1
  Given raw data for both platforms
  When the sheet recalculates
  Then cost per booking, CTR and month-on-month change match the KPI glossary
```

### Schedule the monthly workflow in n8n  `MDR Sprint 3` · 5 pts
As an **account manager**, I want **the whole report to start by itself on the 1st**, so that **I do not forget it**.

```gherkin
Scenario: Schedule the monthly workflow in n8n – case 1
  Given the n8n workflow is active
  When it is 06:00 on the 1st of the month
  Then data import, checks and KPI calculation run in this order
Scenario: Schedule the monthly workflow in n8n – case 2
  Given one step fails
  When the workflow stops
  Then the error is logged and I get an email with the step name
```

### Draft the verdict text with AI  `MDR Sprint 3` · 3 pts
As an **account manager**, I want **a first draft of the Good / Not good / To-do text**, so that **I only need to review, not write from zero**.

```gherkin
Scenario: Draft the verdict text with AI – case 1
  Given the KPI table for the month
  When the AI step runs
  Then a draft with 1 good point, 1 problem and 1 action is written into the report
Scenario: Draft the verdict text with AI – case 2
  Given the AI draft
  When I review it
  Then nothing is sent to the client before I approve it
```

### Design the report layout  `MDR Sprint 1` · 3 pts
As a **client**, I want **a one-page report I understand in 2 minutes**, so that **I can decide quickly**.

```gherkin
Scenario: Design the report layout – case 1
  Given the KPI list
  When I design the layout
  Then the page shows 4 KPI tiles, 2 charts, the top creatives table and the verdict
```

### Build the report in Looker Studio  `MDR Sprint 3` · 5 pts
As a **client**, I want **a live report linked to the sheet**, so that **I can open it any time**.

```gherkin
Scenario: Build the report in Looker Studio – case 1
  Given the KPI sheet
  When I open the report link
  Then the numbers match the sheet and I can switch between months
```

### Export the report as PDF and email it  `MDR Sprint 3` · 2 pts
As a **client**, I want **the report in my inbox each month**, so that **I do not need to log in anywhere**.

```gherkin
Scenario: Export the report as PDF and email it – case 1
  Given the report is approved by the account manager
  When the send step runs
  Then the client receives a PDF and the link by email
```

## 3. Non-functional requirements
| Area | Requirement |
|---|---|
| Timing | Report ready by 06:30 on the 1st; sent by the 3rd after review |
| Data protection (GDPR) | No personal customer data in the sheet; only aggregated bookings. Credentials stored in n8n, owned by the client |
| Reliability | Failed steps stop the flow and send an alert; no partial report is sent |
| Usability | Report readable in 2 minutes on a phone |

## 4. Out of scope
Google Ads · invoicing · changing campaigns automatically

## 5. Open questions
| # | Question | Owner | Due |
|---|---|---|---|
| 1 | Can the booking system export by API instead of CSV? | Client | Sprint 2 |
