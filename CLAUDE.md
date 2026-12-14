# Agent Jam Band

## Standing review and release gate (Dec 14, 2026)

- No five-PR review cap. North Star order, 5SC first. This app is bug-fix-only. DEV-3 (central issue #59) isolated previews is the first prerequisite.
- One small ticket per PR; fresh isolated worktree, non-default branch. Keep draft until tests, build and relevant browser QA pass at the exact head and a working non-production preview is verified. Write one yes/no check against the preview, never the live site. Only then promote to review-ready; otherwise list under In progress in central docs/REVIEW.md. A changed head invalidates readiness until reverified.
- Never merge, push to a default branch or deploy live. Production changes require Kelly to check the preview and explicitly say "ship". Isolated previews must not affect production aliases, expose private data or secrets. No routine messages or checks Dec 14–19; review batch Dec 20. Contact Kelly only for a blocker.


Follow `kellymartin-dev/docs/HOW-WE-WORK.md` (shared across Kelly's projects): steps live in `docs/BACKLOG.md`, checks in `docs/SESSION-CHECKS.md`, ship only when Kelly asks.

Public, open-source repo; default branch `master`. Never commit .env or keys. The browser build keeps a visitor's key in their tab and sends it only to the provider they pick.
