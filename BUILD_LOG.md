# Build log — Channel Verdict (M3 · Where should the money go?)

## First prompt
"Build a single-file web app (HTML/CSS/JS, works on a phone, no login, no keys) for challenge M3: help a marketing team decide on evidence which channels to stop, keep and test. Build the course model into the app: decisions under risk and uncertainty, decision criteria, a pass mark set in advance, sunk cost and escalation of commitment."

## Three biggest changes
1. **The pass mark became a lock, not just a setting.** First version only had input fields. We made results hidden until the pass mark is locked, and unlocking now requires a written reason that appears in the report — so "set in advance" is enforced, not just suggested.
2. **Added "How do you know?" (risk vs. uncertainty).** A ROAS number alone looked like hard evidence even when it came from the platform's own dashboard. Each channel now has an evidence level; with no reliable data the verdict is always TEST (a small experiment), never KEEP or STOP.
3. **Added the budget re-split and the decision report.** Verdicts alone didn't answer "where should the money go?". Now the same total budget is redistributed: TEST channels get a capped test share, KEEP channels share the rest by revenue, STOP channels go to zero. The report can be copied into an email.

## What the AI got wrong and how we fixed it
- **It gave money to tests above what they had before.** A channel with €2,000 spend received a test budget of €4,800. We capped each test at its previous spend.
- **Sunk-cost warnings appeared on channels the app said to KEEP**, which is confusing (keeping a good channel is not a sunk-cost error). We show the warning only when the verdict is TEST or STOP.
- **Weights that did not add up to 100 broke the score.** We normalise the weights and show the user the total.

## The course model inside our app and where the user sees it
| Course model | Where the user sees it |
|---|---|
| Pass mark set in advance | Step 1 — lock button; results hidden until locked; reason required to unlock, shown in Step 3 and in the report |
| Decision criteria (weighted) | Step 1 — three weights (return, evidence, fit); score vs pass mark on every verdict |
| Decisions under risk vs. uncertainty | Step 2 — "How do you know?"; Step 3 — label "Decision under risk / uncertainty" on each channel |
| Sunk cost & escalation of commitment | Step 3 — orange warning boxes (invested money, years of habit, failed last review) |

Also summarised in the "📘 Course model inside this app" box at the top of the page.
