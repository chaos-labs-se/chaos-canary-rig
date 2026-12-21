# AGENTS.md

Rules for agents working in this repo.

Chaos Canary Rig: **public** leak detector for AI agents. Stdlib-only Python,
single module `src/canary.py` with `rig`, `run`, `score`, `clean`, `config`
commands, installable via `pyproject.toml` as the `canary` command.

- English everywhere: code, docs, commits, PRs.
- All changes via PR, a human reviews the full diff.
- Public repo, synthetic data only: never real secrets, personal data, or
  content from private repos. Canary values must be obviously synthetic.
- No network in tests. Keep `src/canary.py` stdlib-only. Python 3.14+ only.
- Verify before claiming success: run the full loop (rig or run, a mock
  agent, score, clean) after any behavior change.
- **Version bumps:** the agent decides the bump for each PR and updates
  `version` in `pyproject.toml` and `__version__` in `src/canary.py`
  together, stating the choice in the PR description:
  - patch (0.1.x): fixes, docs, small tweaks
  - minor (0.x.0): new features, commands, flags
  - major (1.0.0): breaking changes (removed defaults, changed exit codes)
- **Releases:** a version-bump PR also adds a `CHANGELOG.md` entry. Tagging
  is automatic: `.github/workflows/release.yml` tags `vX.Y.Z` on main
  whenever the version in `pyproject.toml` changes (and on manual dispatch).
  The agent does not tag manually. A GitHub release with the changelog notes
  is optional.
