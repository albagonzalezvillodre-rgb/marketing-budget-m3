# Channel Verdict — M3 · Where should the money go?

**Team:** Alba González and Clara Quiles
**Repository:** https://github.com/albagonzalezvillodre-rgb/marketing-budget-m3

A one-page web app that helps a marketing team decide **on evidence** which channels to **stop, keep and test**, with the same budget.

**Live app:** https://albagonzalezvillodre-rgb.github.io/marketing-budget-m3/

## How it works
1. **Set the pass mark before you look** — target ROAS, minimum score, weights of three decision criteria (return, quality of evidence, fit with strategy). Results stay hidden until you lock it. Unlocking needs a written reason that is shown in the report.
2. **List your channels** — spend, revenue, *how do you know?* (tested / tracked / gut feeling), fit, years used, last review.
3. **Get verdicts and a new split of the same budget** — KEEP / TEST / STOP per channel with the reason, risk-vs-uncertainty label, sunk-cost and escalation warnings, and a copyable decision report.

## Course model inside the app
- **Pass mark set in advance** + **decision criteria** → Step 1 (lock button, weights)
- **Decisions under risk vs. uncertainty** → "How do you know?" field (Step 2) and the label on each verdict (Step 3). No reliable data = uncertainty = TEST.
- **Sunk cost & escalation of commitment** → orange warnings in Step 3

## Tech
Plain HTML + CSS + JavaScript in one file (`index.html`). No server, no accounts, no API keys. Data is kept only in the user's browser (localStorage). Hosted on GitHub Pages.
