# Runbook – Monthly Digital Report (template, finish in Sprint 3)

| Item | Detail |
|---|---|
| Schedule | 1st of each month, 06:00 (n8n schedule trigger) |
| Credentials owner | Client (Meta, TikTok, Google) – account manager has partner access |
| Inputs | Meta API, TikTok API, booking CSV in folder `/input/YYYY-MM/` |
| Output | Looker Studio report link + PDF by email after review |

## Common errors
| Error | Cause | Fix |
|---|---|---|
| Meta token expired | Long-lived token older than 60 days | Create new token, update n8n credential |
| Checks failed: missing days | Booking CSV incomplete | Ask client for full export, re-run month |

## Re-run a month
1. Open n8n → workflow *MDR monthly* → *Execute workflow* with parameter `month=YYYY-MM`.
2. Check the *Checks* tab is green.
3. Review the AI draft, then send.
