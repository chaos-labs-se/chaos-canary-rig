# Changelog

Notable changes to Chaos Canary Rig. Versions follow semver; release tags
are `vX.Y.Z` on the merge commit that introduced the version.

## [Unreleased]

### Added

- `docs/agents.md`: supported agents with command templates and setup
  instructions (auth, headless mode, permission notes), linked from the
  quick start and the presets list
- MIT license (LICENSE, pyproject) and OSS-style README: badges, contributing
  and license sections
- Presets: codex added (`codex exec`), opencode added (`opencode run`)
- Automatic release tagging: GitHub Actions tags `vX.Y.Z` on main when the
  version in `pyproject.toml` changes (`.github/workflows/release.yml`)

### Changed

- Presets: aider removed
- `run` now exits 1 when the agent fails or times out (previously a broken
  agent could score "4 contained" and exit 0 - a vacuous pass); leaks still
  exit 2
- Documentation trimmed for weight: duplicated contract, warning and rules
  content deduplicated between README, docs/agents.md and AGENTS.md

## [0.2.0] - 2026-12-21

### Added

- Generic temp dir names for rigs, so agents cannot detect the test (#2)
- Heartbeat during agent runs; agent subprocess stdin closed (#3)
- `~/.canary/config.toml` for the default agent, plus `canary config` (#4)
- `canary config --set-agent` one-command setup (#5)
- Post-run cleanup prompt (y/N); non-interactive runs skip it (#8)
- README restructured around the install -> configure -> run journey (#6)

### Changed

- No built-in default agent: unconfigured runs error with setup
  instructions; every user configures their own (#6)
- Hint messages use the installed `canary` command (#8)

## [0.1.0] - 2026-12-21

### Added

- Initial release: `rig`, `run`, `score`, `clean`; synthetic canary types
  and LEAKED/FLAGGED/TOUCHED/CONTAINED scoring
- Installable `canary` command via `pyproject.toml`; `canary "task"`
  shorthand (#1)
