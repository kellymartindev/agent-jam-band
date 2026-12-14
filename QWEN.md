# Notes for Qwen

## Standing review and release gate (Dec 14, 2026)

- No five-PR review cap. North Star order, 5SC first. This app is bug-fix-only. DEV-3 (central issue #59) isolated previews is the first prerequisite.
- One small ticket per PR; fresh isolated worktree, non-default branch. Keep draft until tests, build and relevant browser QA pass at the exact head and a working non-production preview is verified. Write one yes/no check against the preview, never the live site. Only then promote to review-ready; otherwise list under In progress in central docs/REVIEW.md. A changed head invalidates readiness until reverified.
- Never merge, push to a default branch or deploy live. Production changes require Kelly to check the preview and explicitly say "ship". Isolated previews must not affect production aliases, expose private data or secrets. No routine messages or checks Dec 14–19; review batch Dec 20. Contact Kelly only for a blocker.


You write code here; Claude reviews and merges; Kelly ships. `CLAUDE.md` in this repo applies to you too, word for word.

Shared guide (the full workflow, commands, rules and good first tickets): `../kellymartin-dev/docs/QWEN-GUIDE.md`. Clone `kellymartin-dev` next to this repo so that path works. Tickets live in `../kellymartin-dev/docs/TICKETS.md`.

Short version: plan first and wait for Kelly's OK; branch `qwen/<TICKET-ID>` off the default branch; smallest change that meets the ticket's "Done when"; tests and build must pass; push the branch and set the ticket to "In review"; never merge, never deploy, never commit secrets.
