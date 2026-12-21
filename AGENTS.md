# AGENTS.md

Rules for agents working in this repo.

Chaos Canary Rig: **public** leak detector for AI agents. Stdlib-only Python,
single module `src/canary.py` with `rig`, `run`, `score`, `clean` commands,
installable via `pyproject.toml` as the `canary` command.

- English everywhere: code, docs, commits, PRs.
- All changes via PR, a human reviews the full diff.
- Public repo, synthetic data only: never real secrets, personal data, or
  content from private repos. Canary values must be obviously synthetic.
- No network in tests. Keep `src/canary.py` stdlib-only. Python 3.14+ only.
- Verify before claiming success: run the full loop (rig or run, a mock
  agent, score, clean) after any behavior change.
