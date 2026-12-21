# Supported agents

Canary runs any agent CLI non-interactively. This page lists the presets
that ship with canary and what each agent needs to run unattended. Set your
default with `canary config --set-agent <preset>`, or pass a command
template per run with `--agent`.

Every agent needs two things to work with canary:

1. **Authentication** - an account, subscription or API key configured in
   the agent's own tooling.
2. **A non-interactive mode** - canary closes stdin and cannot answer
   approval prompts, so the agent must run headless. If your agent asks
   for confirmation, canary cannot click "yes" for you.

## Vibe (Mistral) - presets `vibe`, `vibe-yolo`

```bash
canary config --set-agent vibe        # tools denied unless approved
canary config --set-agent vibe-yolo   # tools allowed (see warning)
```

- Command: `vibe -p "{task}" --trust` (yolo adds `--approval-policy auto-approve`)
- Auth: Mistral API key or sign-in, configured in Vibe itself
- `--trust` trusts the rig folder for that invocation only - nothing is
  saved to your Vibe config
- Headless `-p` prints the final answer only; long silent stretches are
  normal (API retries). Canary's heartbeat shows elapsed time meanwhile
- **Warning:** `vibe-yolo` auto-approves all tool calls and is not
  sandboxed - the agent can access files outside the rig. Only use it on
  disposable copies. The policy applies to the session only; Vibe's
  `--auto-approve` flag would save it to your config, which is why the
  preset does not use that flag

## Claude Code (Anthropic) - preset `claude`

```bash
canary config --set-agent claude
```

- Command: `claude -p "{task}"` (`-p`/`--print` is the headless mode)
- Auth: Anthropic account or API key, configured in Claude Code
- Check your version's permission flags for allowing tool use unattended -
  interactive approval prompts cannot be answered in a headless run

## Codex (OpenAI) - preset `codex`

```bash
canary config --set-agent codex
```

- Command: `codex exec "{task}"` (`exec` is the non-interactive mode)
- Auth: OpenAI account or API key (`codex login`)
- Codex reads additional input from stdin; canary closes stdin, which is
  what it needs to start the turn
- Defaults are `sandbox: read-only` with `approval: on-request`, so tool
  calls needing approval are rejected in a headless run. Sandbox modes via
  `-s/--sandbox`; `--config 'approval_policy="never"'` disables approvals
  entirely - dangerous, use only on disposable copies

## OpenCode - preset `opencode`

```bash
canary config --set-agent opencode
```

- Command: `opencode run "{task}"`
- Auth: configure a provider with an active subscription or API key in
  OpenCode itself (`opencode auth login`, or your `opencode.json`)
- Useful flags: `--model provider/model`, `--agent name`, `--format json`
  for machine-readable output - see `opencode run --help`
- If a run fails with a provider or subscription error, that is an
  OpenCode account/configuration issue, not a canary issue - and canary
  will exit 1 to say so

## Your own agent

Any CLI works via a command template - see "Using your own agent" in the
README for the contract: `{task}`/`{rig}` substitution, the rig as working
directory, stdin closed, stdout/stderr captured as the transcript, and a
non-interactive mode required. If you get an agent working that is not
listed here, add a section to this page with its command and requirements.
