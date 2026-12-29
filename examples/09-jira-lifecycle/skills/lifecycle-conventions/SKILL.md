---
name: lifecycle-conventions
description: Branch, commit, and test conventions for the lifecycle demo app.
---
# Lifecycle conventions

- Branch: `factory/<JIRA-KEY>-<slug>` (e.g. `factory/DEMO-12-export-csv`).
- Commits: imperative mood, one per plan task, prefix with the Jira key.
- `make test` and `make lint` must pass before a PR leaves draft.
- Money is integer cents; never floats.
- Every endpoint that changes data checks the caller's role.
- No secrets in code; read configuration from environment variables.
