# Build log — Channel Verdict (M3 · Where should the money go?)

**Team:** Alba González and Clara Quiles · **App:** https://albagonzalezvillodre-rgb.github.io/marketing-budget-m3/

## First prompt
We pasted the full challenge brief (all five challenges, theory, deadline and hand-in rules) into Claude and wrote: *"haz este trabajo, contesta preguntas o dime paso a paso como hacerlo"* ("do this work, answer questions or tell me step by step how to do it").

## Three biggest changes
1. **From a brief to a working app in one file.** The AI chose challenge M3 and produced a single `index.html` (HTML/CSS/JS, no login, no keys) with three steps: lock the pass mark → enter channels and evidence → get KEEP / TEST / STOP verdicts and a new budget split.
2. **From a file on a laptop to a live link.** The AI cannot publish to our GitHub, so we created the public repository, uploaded the files and switched on GitHub Pages ourselves, following its step-by-step instructions.
3. **From placeholders to our real project.** The README and this log first contained a placeholder link (`YOUR-USERNAME.github.io/channel-verdict`) and a made-up repository name. We replaced them with our real app link, our repository (`marketing-budget-m3`) and our names.

## What the AI got wrong and how we fixed it
- **It picked the challenge for us.** We had not chosen one; it went straight to M3. We checked that M3 fits our course model (decisions under risk and uncertainty) and kept it.
- **Wrong repository name and link.** It assumed the repository would be called `channel-verdict`; ours is `marketing-budget-m3`. We corrected the link in the README and the build log.
- **It wrote this build log in advance** with changes and bugs that had not happened in our session. We rewrote it to describe what really happened.

## The course model inside our app and where the user sees it
| Course model | Where the user sees it |
|---|---|
| Pass mark set in advance | Step 1 — lock button; results hidden until locked; reason required to unlock, shown in Step 3 and in the report |
| Decision criteria (weighted) | Step 1 — three weights (return, evidence, fit); score vs pass mark on every verdict |
| Decisions under risk vs. uncertainty | Step 2 — "How do you know?"; Step 3 — label "Decision under risk / uncertainty" on each channel |
| Sunk cost & escalation of commitment | Step 3 — orange warning boxes (invested money, years of habit, failed last review) |

Also summarised in the "📘 Course model inside this app" box at the top of the page.
