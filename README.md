# The Ten-Week Promise: Pre-sales Package

A pre-sales take-home for a distribution company (3 branches, about 400 retailers, 35 field reps, 15 office staff). Reps take orders by phone and WhatsApp, an office employee re-types them into Excel, accounting runs on an older on-premises SQL system with no API, and the CEO wants live sales and stock before the Ramadan season, about 10 weeks away.

## What I proposed

A Microsoft cloud layer beside accounting, not inside it:

- **Power Apps** mobile app for reps, working offline
- **Dataverse** as the master record for orders and office data
- **Excel** pull: the office employee pulls orders into the existing sheet and submits to accounting as today
- **Power BI** dashboard with near-live orders, plus stock and accounting by scheduled read-only refresh through an on-premises data gateway
- **Entra ID and Intune** (already in Microsoft 365 Business Premium) for sign-in and device protection

**Key trade-off:** accounting is protected over full automation. The new system never writes to it, so one human step stays.

**Plan:** 10 weeks, go-live in week 9. **First-year estimate:** about 537,600 EGP excluding VAT (40 pay-as-you-go users, 4 Power BI Pro licenses, 48 service days at 5,000 EGP).

## Files

| File | What it is |
|---|---|
| `BRIEF.pdf` / `BRIEF.md` | Requirements and solution brief (3 pages max) |
| `diagram.png` / `diagram.drawio` | Architecture diagram |
| `COST.xlsx` | Cost and licensing sheet with formulas and scenarios |
| `CEO_REPLY.md` | Reply to the "4 weeks for half the price" message |
| `AI_USAGE.md` | How I used AI, and what I decided myself |
| Demo files and screenshot | [to add] |
| Video link | [to add] |

## Main assumptions to confirm

Read-only access to the accounting and stock databases is allowed by the vendor, stock data is in SQL on one head-office server, "live" means within minutes for orders, and the data residency rule is still unconfirmed. Exchange rate (50 EGP per USD), VAT, and the day rate are assumptions.

Prepared by Mina Gerges.
