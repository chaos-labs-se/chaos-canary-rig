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

## OpenCode - CLI verified, run blocked by provider subscription

- Preset: `opencode`
- Command: `opencode run "{task}"` (confirmed via `opencode run --help`)
- CLI verified 2026-12-21 (v2.6.6): the command starts and reaches the
  provider, but the run fails with `Error: Subscription cancelled` on the
  maintainer's configured provider (zai-org/GLM-5.3-Flash). Fix the
  provider subscription, then re-verify end-to-end.
- Note: this failure initially scored as a vacuous pass (agent exit 1,
  canary exit 0) - fixed in canary: agent failure/timeout now exits 1.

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
