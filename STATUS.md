# rlfordon.github.io

State: active
Updated: 2026-12-03

## Now
- December book guide review, paused partway (see "Waiting on Rebecca").
- Live site is https://rlfordon.github.io/. rebeccafordon.com is not attached yet (steps are in README, "Deploying").

## Next
- Keep the book guide and Projects page current as new tools ship
- Daily sync (scripts/sync-ailawlibrarians.mjs) imports every post published under Rebecca's AI Law Librarians account, guest posts included. To keep one out, add its slug to SKIP; deleting the file alone is not enough.

## Waiting on Rebecca
Pick up here, in order:

1. Confirm the routine's network setting. At https://claude.ai/code/routines open "Book guide monthly check" > Edit > cloud environment, and check Network access is Full. The December run reported publisher sites blocked by the environment's allowlist. Not verified from the CLI: the routine is not visible to the account the CLI session uses.
2. Check the five values in branch claude/book-guide-check-2026-12 that could not be confirmed on 2026-12-03 (Aspen and Cambridge's shop refused automated requests):
   - Serra, AI for Litigators: 196 pages (guide says 200)? https://aspenpublishing.com/products/serra-ai-litigators1
   - Sloan, Using Generative AI for Legal Research: date 2026-05-11, 44 pages, price "$18 ebook; $28 ebook and audiobook" (guide says "$17 ebook; $23 print and ebook")? https://aspenpublishing.com/products/sloan-usinggenerativeai3
   - Ashley, AI and Legal Analytics: ebook $63? https://www.cambridge.org/core/books/artificial-intelligence-and-legal-analytics/E7D705EEF392501A1DB180645917E7E0 (click "Buy from Cambridge.org")
   - Katz, Dolin & Bommarito, Legal Informatics: ebook $224? https://www.cambridge.org/core/books/legal-informatics/37956B00CC40F2803B77A164CD970757 (click "Buy from Cambridge.org")
   Already confirmed on publisher pages: Kaminski/Ohm/Selbst date 12/04/2026 (still pre-order), Ashley 446 pages, Katz 524 pages, Lexis AI: Law and Litigation $449.
3. Merge the December branch if step 2 matches, or have the wrong values corrected first. PRs: https://github.com/rlfordon/rlfordon.github.io/pulls . Diff: https://github.com/rlfordon/rlfordon.github.io/compare/main...claude/book-guide-check-2026-12
4. Read the "Book guide check: December 2026" issue for new-book candidates and choose which to add: https://github.com/rlfordon/rlfordon.github.io/issues
5. Locally: `git pull`, then `npm install` (the sync script added dependencies since the last local install).
6. `git stash drop` once checked: stash@{0} holds superseded draft edits to the Keeping Up post plus package-lock churn, stashed 2026-12-03.
7. Optional: "Run now" on the routine to confirm it reaches publisher sites before the January 1 run.

## Parked
- Custom domain rebeccafordon.com (not attached to the site; no public/CNAME)

## Recently done
- 2026-12-03: Took down the October 12 guest post by Jackie McCloud (California generative AI regulation) and added it to the sync SKIP list
- 2026-12-03: Deleted stale branches claude/book-guide-check-2026-09 (414df26), -10 (dd404f4), and -11 (ca0180a, merged as #6); main already had newer values for every record the first two touched
- 2026-12-03: Local main fast-forwarded to origin/main
- 2026-10-01: "Keeping Up With AI in the Law, Three Years Later" published; the old draft file how-i-stay-up-to-date-on-ai.md is gone, replaced by keeping-up-with-ai-in-the-law-three-years-later.md
