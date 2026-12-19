# The Ten-Week Promise: Requirements & Solution Brief

Pre-sales brief · Prepared by Mina Gerges · December 2026

## Part A: Requirements analysis

### 1. Stakeholders

| Stakeholder | Wants | Fears |
| --- | --- | --- |
| CEO | Live view of sales and stock before the Ramadan season (about 10 weeks) | Missing the season, or paying for something that overpromises and disrupts the business |
| Finance Manager | Accounting kept running; data kept in Egypt (rule unconfirmed) | Broken accounting; blame for a compliance mistake |
| Head of Sales | Orders that work with no signal in rural areas | Reps rejecting a new app, lost orders, and lower sales at peak |
| IT Admin | To handle only small things | Becoming the sole support for a new system |

**Conflicts (before any solution)**

1. **CEO vs. field reality.** The CEO wants live data, but reps often have no signal, so an order taken offline cannot be visible until they reconnect.
2. **Head of Sales vs. CEO.** The sales team works by phone and WhatsApp and dislikes new apps. Calls need signal and messages are unstructured text that someone must re-type, so neither can feed a live chart.
3. **IT Admin vs. the project.** The only IT person wants nothing new to manage, but any live solution adds something to run (accounts, licenses, a link to on-premises data, user support).

### 2. Requirements

**Constraints:** 10 weeks, one IT person, no new servers, budget not stated.

| Must-have | Nice-to-have | Out of scope |
| --- | --- | --- |
| Management sees sales and stock with a defined freshness (refresh rate to be confirmed) | Familiar, minimal-training order entry | Live data on a phone with no signal |
| Reps can record orders anywhere, including with no signal, without losing them | Orders reach accounting without retyping (depends on vendor) | Replacing, changing, or writing access to the accounting or stock systems |
| Accounting data and availability are not affected | Updated stock and prices visible in the order app | Invoicing and pricing logic |
| Run and supported by one IT person |  | ERP or CRM migration |
| Data handled in line with Egyptian rules (to confirm), and protected on lost devices |  |  |

### 3. Assumptions and open questions

| # | Assumption | If wrong |
| --- | --- | --- |
| 1 | The office Excel sheet is what writes orders to the accounting SQL database (method unknown: macro, ODBC, or import screen) | The submit step may need rework |
| 2 | Accounting and stock data sit in SQL databases on one head-office server, so one gateway host reaches both | A second source or exports are needed |
| 3 | The vendor allows a read-only login on both databases | Fall back to scheduled exports or a restored nightly copy |
| 4 | “Live” means orders visible within minutes or hours; stock and accounting refresh a few times a day | Faster refresh costs more load and money |
| 5 | Orders from go-live live in Dataverse; accounting supplies invoiced figures and history | Dashboard history is thinner |
| 6 | Budget is not stated; we size the solution as a modest share of last year’s 1.2M EGP IT spend (see cost sheet) | Phases shift |

| # | Question for the next call | Why it matters | Ask |
| --- | --- | --- | --- |
| 1 | Does the vendor contract allow a read-only SQL login on the accounting DB, and who can create it? | Biggest dependency for the dashboard | Finance Manager, IT |
| 2 | Can IT back up and restore the accounting and stock DBs (how often, last tested, spare space)? | Safety net, and a fallback source for Power BI | IT Admin |
| 3 | How does the Excel sheet write to accounting: every order line or only totals and invoices? Where are orders kept before invoicing? | Defines the submit step and what accounting holds | Office, Finance |
| 4 | Which rule applies: must all data stay in Egypt, or DBs only, or are only transfers abroad restricted? | Sets the cloud region | Finance Manager |
| 5 | What is the stock app built on, can it export, and who is the vendor? | Stock is the largest unknown | IT Admin |
| 6 | What does “live” mean, and what budget is available? | Sizes the solution | CEO |

## Part B: Solution

### 4. Proposed solution

**Approach.** Add a Microsoft cloud layer beside the accounting system, not inside it: reps capture orders in the cloud, the office keeps its Excel-to-accounting step, and management reads from both.

*![Architecture diagram: orders flow from the Power Apps mobile app to Dataverse, then to the office Excel sheet and the accounting database, with Power BI reading stock and accounting through the gateway](diagram.png)*

| Component | Role | Why we chose it |
| --- | --- | --- |
| Power Apps (mobile canvas app) | Rep order entry, online and offline | Built-in offline mode syncs when signal returns; runs on rep phones; low-code, so no custom software for the IT admin |
| Dataverse | Master record for orders and office data (e.g. price tables) | Required for built-in offline; one source of truth; managed service with security roles |
| Excel with the Dataverse connection | Office employee pulls orders into the sheet, then submits to accounting as usual | Keeps the existing process: no new write path into accounting, and a human check stays |
| Power BI Pro + on-premises data gateway | Near-live orders from Dataverse; stock and accounting by scheduled read-only refresh | On-premises data with no API; the gateway is the supported read-only route |
| Entra ID + Intune (already in Business Premium) | MFA, conditional access, app protection on rep phones | Already owned, set once, protects order data cached on phones |

**Rejected alternative: Dynamics 365 Sales or Business Central.** It would replace the Excel process and likely touch accounting, needs migration and an integration with a hard-to-reach vendor, costs more per user, and is unrealistic in 10 weeks for a one-person IT team. It is a possible phase 3.&#32;

### 5. Phasing

| Weeks | Work | Exit check |
| --- | --- | --- |
| 1–2 | Confirm DB access, stock source, and residency; licenses and tenant security; install the gateway with the IT admin; define “live” | Go/no-go at end of week 2: access confirmed, or switch to exports |
| 3–5 | Build the order app and Dataverse tables; load product, price, and customer data; offline mode; Power BI v1; office pull sheet | An order taken offline reaches the sheet and dashboard |
| 6–7 | Add stock to the dashboard; test pull and submit with the office employee; pilot with about 5 reps in one branch, including a rural route | Office works a full day without retyping; no lost orders and reps keep using it |
| 8–10 | Roll out to all 35 reps in waves; training; runbook handover to the IT admin; week 10 is stabilization with no new features | All branches live by end of week 9; stable peak |

Go-live is week 9 to leave a buffer. If we slip, stock on the dashboard is dropped before offline orders. **Later (phase 2):** automatic submission to accounting if the vendor allows it, stock inside the order app, WhatsApp order intake, extra reports.

### 6. Top 3 risks

| Risk (likelihood / impact) | Mitigation | Fallback |
| --- | --- | --- |
| Accounting is disrupted (low / high) | Read-only login, off-hours refresh, no new write path, office reviews before submitting; tested backup and restore before go-live | Power BI reads a restored nightly copy |
| Data cannot be reached: vendor refuses or stock not SQL (medium / high) | Confirm in weeks 1–2 with a go/no-go | Scheduled exports to SharePoint for Power BI |
| Offline ordering fails or reps reject the app (medium / high) | Pilot with about 5 reps including a rural route; one short screen; visible sync status; duplicate check on order ID; a peer mentor in each branch; incentives for early adopters | Phone and WhatsApp orders accepted during rollout |

### 7. Senior bonus: the vendor refuses any integration

The core design survives because it never writes to accounting: orders stay in Dataverse, and the office pulls and submits as today. **What changes:** accounting figures reach Power BI through scheduled exports, so freshness drops from minutes to hours. **Timeline:** roughly 3–5 extra days, taken from the week-9 buffer. **Relationship:** we tell the Finance Manager the same day, confirm the revised plan in writing, never work around the contract, and offer to join the call with the vendor. Long term, regular backups support a migration plan to a cloud accounting system once residency is confirmed.
