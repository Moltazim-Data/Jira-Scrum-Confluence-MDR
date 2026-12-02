# MDR – Monthly Digital Report automation – Project overview

> **Practice project** by Abdelhamid Moltazim to practise Jira, Confluence, Scrum and Gherkin. The scenario is based on a real need in my own small agency (Moltazim Digital); client data is fictional.

| | |
|---|---|
| **Problem** | The monthly ads report for each client is built by hand: ~3.5 hours per client, copying errors, and late reports. |
| **Goal** | Produce the report automatically on the 1st of each month; the account manager only reviews (~15 min). |
| **Success measures** | Time per report ≤ 20 min · 0 copy errors · report sent by the 3rd of the month |
| **Scope** | Meta Ads, TikTok Ads, booking CSV, KPI sheet, Looker Studio report, PDF email |
| **Out of scope** | Google Ads, invoicing, changes to ad campaigns |
| **Roles** | Product owner & business analyst: Abdelhamid · Stakeholder: test client (fictional salon) |
| **Timeline** | 3 sprints × 1 week |
| **Jira project** | Key **MDR** · 5 epics · 18 stories/tasks/bugs · 6 sub-tasks |

## Epics
- **Discovery & requirements** – Understand how the monthly ads report is made today, find the real pain points and agree on goals and KPIs.
- **Data collection** – Bring Meta Ads, TikTok Ads and booking data into one Google Sheet automatically.
- **Report automation** – Build the n8n workflow that calculates KPIs and drafts the report every month.
- **Report & recommendation** – Design the report: KPIs, charts and the Good / Not good / To-do verdict.
- **Rollout & handover** – Test with a client, document everything and hand over.

## Pages in this space
1. Project overview (this page)
2. Discovery workshop – meeting notes
3. Requirements (BRD) with user stories
4. Process maps: as-is and to-be
5. KPI glossary
6. Decision log
7. Sprint 1 – review & retrospective
8. Runbook (to be written in Sprint 3 – story "Write the runbook and handover page")
