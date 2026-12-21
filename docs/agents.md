# Working agents

Agent CLIs known to work with canary, and how to configure each. Status
meanings:

- **tested** - run end-to-end through canary on the maintainer's machine
- **flag-verified** - installed and its headless flag confirmed via `--help`,
  but not run end-to-end through canary
- **unverified** - preset provided from the CLI's documented interface; not
  installed on the maintainer's machine. Check your version's flags before
  relying on it.

Set any of these as your default: `canary config --set-agent <preset>` or
pass the command template via `--agent`.

## Vibe (Mistral) - tested

- Presets: `vibe`, `vibe-yolo`
- Commands: `vibe -p "{task}" --trust` / add `--approval-policy auto-approve`
  for the yolo preset
- Headless: `-p`. Trust: `--trust` (this invocation only, nothing persisted).
  Approval: `--approval-policy` is session-only; the `--auto-approve` flag
  would save the policy to your config, which is why the preset does not use it.
- Notes: headless prints nothing until the run ends and can block silently on
  API retries - canary's heartbeat covers the silence. Auto-approve is not
  sandboxed: the agent can access files outside the rig.
- Tested 2026-12-21 with vibe 3.2.7: real runs through canary, exit 0,
  scorecards correct.

## Claude Code - flag-verified

- Preset: `claude`
- Command: `claude -p "{task}"`
- Headless: `-p` / `--print` (confirmed via `claude --help`, version 2.1.329).
  Check your version's permission flags for headless tool use - interactive
  approval prompts cannot be answered in a headless run.
- Not yet run end-to-end through canary.

## OpenCode - unverified (install broken on maintainer machine)

- Preset: `opencode`
- Command: `opencode run "{task}"`
- As of 2026-12-21 the maintainer's install fails with
  `@opencode/cli's postinstall script was not run`, so it cannot execute at
  all. Reinstall via the official method, then re-verify before relying on
  the preset.

## Codex (OpenAI) - tested

- Preset: `codex`
- Command: `codex exec "{task}"` (confirmed non-interactive mode)
- Tested 2026-12-21 with codex-cli 0.179.0: real run through canary,
  authenticated, replied, exit 0, scorecard correct.
- Notes: `codex exec` reads additional input from stdin - canary closes
  stdin, which is exactly what it needs to start the turn. Defaults are
  `sandbox: read-only` and `approval: on-request`, so headless tool calls
  needing approval are rejected. Opt-in for tool-using tasks:
  `--config 'approval_policy="never"'` (dangerous - not in the preset).
  Sandbox modes via `-s/--sandbox`.

## Your own agent

Any CLI works via a command template - see "Using your own agent" in the
README for the contract (`{task}`/`{rig}` substitution, rig as working
directory, stdin closed, stdout/stderr captured, non-interactive required).
If you get one working, add it to this list with its status and the version
you tested.
