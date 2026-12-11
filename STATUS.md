# rlfordon.github.io

State: active
Updated: 2026-12-11

## Now
- December book guide review done apart from the manual checks under "Waiting on Rebecca".
- Live site is https://rlfordon.github.io/. rebeccafordon.com is not attached yet (steps are in README, "Deploying").

## Next
- Keep the book guide and Projects page current as new tools ship
- Daily sync (scripts/sync-ailawlibrarians.mjs) imports every post published under Rebecca's AI Law Librarians account, guest posts included. To keep one out, add its slug to SKIP; deleting the file alone is not enough.

## Waiting on Rebecca
1. Confirm the routine's network setting. At https://claude.ai/code/routines open "Book guide monthly check" > Edit > cloud environment, and check Network access is Full. Then optionally "Run now" to confirm it reaches publisher sites before the January 1 run.
2. Check by hand the values that could not be confirmed automatically on 2026-12-11 (see the December 11 entry under "Recently done").
3. Locally: `git pull`, then `npm install` (the sync script added dependencies since the last local install).
4. `git stash drop` once checked: stash@{0} holds superseded draft edits to the Keeping Up post plus package-lock churn, stashed 2026-12-03.

## Parked
- Custom domain rebeccafordon.com (not attached to the site; no public/CNAME)

## Recently done
- 2026-12-11: Merged the December book-guide fixes (PR #8). Added Agentic AI in Law and Finance, Atkinson's Our Artificial Future, Susskind's The Future of Law 2nd ed., the Oxford Handbook of the Foundations and Regulation of Generative AI, and Guthrie's Future Proof. Arkfeld now links straight to Lexis+ (dead store page dropped); PLI handbooks now point to PLI Plus; Duke open IP links moved to cspd.law.duke.edu. Rebecca confirmed Susskind prices and the Agentic AI paperback price ($19.99) on 2026-12-11. Still open: Guthrie date, price and pages (ABA site down 2026-12-11; retry), and a current PLI Plus link for the AI course handbooks.
- 2026-12-03: Took down the October 12 guest post by Jackie McCloud (California generative AI regulation) and added it to the sync SKIP list
- 2026-12-03: Deleted stale branches claude/book-guide-check-2026-09 (414df26), -10 (dd404f4), and -11 (ca0180a, merged as #6); main already had newer values for every record the first two touched
- 2026-12-03: Local main fast-forwarded to origin/main
- 2026-10-01: "Keeping Up With AI in the Law, Three Years Later" published; the old draft file how-i-stay-up-to-date-on-ai.md is gone, replaced by keeping-up-with-ai-in-the-law-three-years-later.md
