# AI Usage

**Tool used:** Claude, in a chat with web search. ChatGpt, in some instances.

## How I used AI

I led the work. The ideation, the core design, and the reasoning behind it are mine: the stakeholder analysis, the solution, the order flow around the existing Excel and accounting setup, and the diagram I drew myself over several versions.

I used AI as a challenger and as an editor:

- **Challenge.** I asked Claude to question my design, timeline, and costs. It raised gaps and alternatives, and I decided which to accept. I also challenged and reviewed its timeline and cost estimates, and changed the user counts, licenses, day rate, and effort days.
- **Fact checks.** It searched Microsoft documentation for offline limits, the gateway, and licensing.
- **Formatting and proofreading.** This was its main role: tables, wording, the page-limit cuts, and the final files. It also drafted the first version of a few items (the CEO reply and the cost workbook structure), which I edited.

## What AI generated vs. what I designed or changed

The design, the decisions, and the numbers are mine. AI generated drafts of wording, formatting, and file structure. I rewrote or cut what did not fit the client or the page limit.

## One AI suggestion that was wrong

Some of its refinements on the data flow and licensing were wrong or did not fit this client. The clearest example is the Power Apps price. AI first cost model used the $5 per-app plan. I questioned this because I believed the per-app price was tied to an Azure subscription. I rechecked Microsoft's documentation and licensing sources: the prepaid per-app plan was discontinued for many new customers on January 2, 2026. Since today is December 19 and the 10-week project period extends beyond that date, I chose the alternative: pay-as-you-go through Azure at $10 per active user per app. Using $5 would have understated the cost, so I adjusted the baseline.

## Decisions I made personally

- The overall architecture and how the existing Excel and accounting steps stay unchanged
- The assumptions, open questions, and the three conflicts I kept
- The senior-bonus answer
- The final license counts, day rate, and effort estimates
- Rejecting Dynamics 365 as the main option for this client

