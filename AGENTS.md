# agent-jam-band: AGENTS.md

## Rules for every coding agent (Codex included)

Read `CLAUDE.md` in this repo too: it has this app's specifics, and they apply to you.

- Work only on what the GitHub issue or the `@codex` comment asks. Keep changes small; no redesigns or large refactors nobody asked for.
- Open a pull request and stop. Never merge, never push to the default branch, never force-push, never deploy.
- Before opening the PR: run the tests and build, and say in the PR what you ran and what to check (one yes/no line).
- This repo is public: never commit `.env` files, API keys or secrets. The browser build keeps a visitor's key in their tab only.
