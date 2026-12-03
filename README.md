# Monthly Digital Report (MDR) – Jira Scrum + Confluence

![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)

Practice project: running a small automation project with **Scrum in Jira** and documenting it in **Confluence**.

**Scenario:** a small digital agency builds its monthly ads report for clients (Meta, Google, TikTok) by hand – about a day of copy-paste per month and error-prone numbers. Goal: an automated, consistent monthly report with agreed KPIs.

| As-is | To-be |
|---|---|
| ![As-is](diagrams/as_is_process.png) | ![To-be](diagrams/to_be_process.png) |

## Contents

| Folder | Content |
|---|---|
| `jira/MDR_backlog_import.csv` | Backlog for CSV import: 5 epics, 18 stories/tasks/bugs, 6 sub-tasks, story points, 3 sprints, **Gherkin acceptance criteria** |
| `jira/MDR_backlog_simple.csv` | Same backlog without parent/sprint links (fallback import) |
| `confluence/markdown/` | 8 Confluence pages: project overview, discovery workshop, requirements (BRD), process maps, KPI glossary, decision log, sprint review & retro, runbook |
| `confluence/word/` | The same 8 pages as Word files (Confluence import) |
| `diagrams/` | As-is / to-be process maps (Graphviz + PNG) |
| `data/sample_ads_nov_2026.csv` | Fictional ads dataset for the KPI definitions |

## Example user story
```gherkin
Feature: Run a discovery workshop with a client
  Scenario: Collect the key questions
    Given a 45-minute workshop with the client
    When I ask about goals, decisions and pain points
    Then the top 3 questions are written in the meeting notes
  Scenario: Confirm the notes
    Given the meeting notes
    When I share them with the client
    Then the client confirms them in writing
```

## Scrum setup
- Company-managed Scrum project, key **MDR**
- Sprint 1: problem, KPIs and requirements (15 pts) · Sprint 2: data and automation (20 pts) · Sprint 3: report, runbook and handover
- Sprint report and velocity chart used for review and planning; retro results in Confluence

## Tech
Jira Software (Scrum) · Confluence · Gherkin · Graphviz

All client data is fictional.

## License
MIT – see [LICENSE](LICENSE). Sample data only.

---

### 🇩🇪 Kurzfassung
Übungsprojekt: Scrum-Projekt in Jira (5 Epics, 18 User Stories mit Gherkin-Akzeptanzkriterien, 3 Sprints) zur Automatisierung eines monatlichen Werbe-Reports, dokumentiert in Confluence (Anforderungen, Prozesslandkarten, KPI-Glossar, Entscheidungslog, Review & Retro, Runbook). Fiktive Kundendaten.

Author: Abdelhamid Moltazim · [moltazimdata.com](https://moltazimdata.com)
