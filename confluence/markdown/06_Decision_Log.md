# Decision log

| # | Date | Decision | Options considered | Reason | Decided by |
|---|---|---|---|---|---|
| D1 | [date] | Use **n8n** for the workflow | n8n, Make, Zapier | Self-hostable, no per-task cost, client can own it | BA + client |
| D2 | [date] | Use **Google Sheets** as data layer | Sheets, BigQuery | Client can read and check numbers; small data volume | BA |
| D3 | [date] | Bookings via **monthly CSV** first | API, CSV | Booking system API not available yet (open question 1) | BA + client |
| D4 | [date] | AI only **drafts** the verdict; a human approves | Fully automatic, draft + review | Client trust and quality | BA |
