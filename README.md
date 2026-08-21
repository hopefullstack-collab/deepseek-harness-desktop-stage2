# deepseek-harness-desktop-stage2

**Not a usable shared-history fork.**

Created 2026-08-21 while unblocking Stage 2:

- Existing `hopefullstack-collab/deepseek-harness-desktop` is a real fork but **diverged** from `anywhere-labs/master` (merge-base `7ff6c98`; dirty vs upstream).
- GitHub user `hopefullstack-collab` is a **user**, not an org → MCP `fork_repository` with `organization` fails.
- `POST .../forks` with `name=deepseek-harness-desktop-stage2` → **403** `Resource not accessible by integration`.
- This repo was created empty via MCP `create_repository`; `git push --mirror` of upstream → **403** denied to `cursor[bot]`.
- Therefore it does **not** share commits with `anywhere-labs/deepseek-harness-desktop` and cannot host a clean upstream PR.

Keep using the Store patch/bundle + maintainer apply path until a human can Sync fork / push tip with Contents write.
