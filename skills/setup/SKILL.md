---
name: setup
description: Set up Dev Telemetry in this clone, or update its settings after a plugin update.
argument-hint: "[text | no-text]"
disable-model-invocation: true
allowed-tools: Bash(bash "${CLAUDE_PLUGIN_ROOT}/scripts/dev-telemetry" init *), Bash(bash "${CLAUDE_PLUGIN_ROOT}/scripts/dev-telemetry" check)
---

# Set up Dev Telemetry in this clone

What the user typed after the command, if anything: "$ARGUMENTS"

Follow these steps in order. Don't open the files in `.telemetry/`: records must stay out of your
context. Don't install programs, and don't change any file yourself.

## 1. Check

Run exactly:

```bash
bash "${CLAUDE_PLUGIN_ROOT}/scripts/dev-telemetry" check
```

- **`repo: none`:** say that this folder isn't in a git repo, and stop.
- **`jq: missing`:** say that nothing can be recorded without it, that it can be installed with
  the system's package manager, and stop.
- **`otelcol-contrib: missing`:** carry on, but tell the user at the end that tokens, tool calls,
  and active time won't be recorded until it is installed. They can install it by typing
  `! "${CLAUDE_PLUGIN_ROOT}/scripts/install-collector"`, which downloads it from the OpenTelemetry
  project and puts it in `~/.local/bin`.

## 2. Ask about the conversation text

- **If the user typed a choice after the command,** use it and don't ask.
- **If the check says `text: on` or `text: off`,** this clone is already set up. Keep that setting
  and don't ask.
- **If it says `text: not set`,** ask with the AskUserQuestion tool whether to record the
  conversation text. First tell the user, in your own message:
  - It is their prompts, Claude's messages, its questions and plans, and their responses, in full.
  - It can include passwords and other secrets, and code or file contents that Claude quotes.
    Nothing is redacted.
  - It stays on this machine, in files that git ignores and only their account can read. It is
    kept until they delete it, and their backups will include it.
  - For client or other sensitive work, they should turn it off.
  - Either way, their account details, such as their email address, are recorded.

**Never choose for the user.** If you can't ask, or they don't answer, stop without setting
anything up, and say that they can run `/dev-telemetry:setup text` or
`/dev-telemetry:setup no-text`.

## 3. Set up

Run the one that matches. Use the last one to keep the current setting:

```bash
bash "${CLAUDE_PLUGIN_ROOT}/scripts/dev-telemetry" init --text
bash "${CLAUDE_PLUGIN_ROOT}/scripts/dev-telemetry" init --no-text
bash "${CLAUDE_PLUGIN_ROOT}/scripts/dev-telemetry" init
```

If it prints a warning, show it to the user and stop.

## 4. Say what to do next

Keep it short:

- Whether the conversation text is recorded, and that
  `.telemetry/bin/dev-telemetry init --no-text` or `init --text` changes it.
- **Exit, and start a new session with the command that `init` printed.** Show it in full. This
  session's tokens and tool calls aren't recorded. Every session has to be started this way.
- After the first prompt in the new session, `ls -l .telemetry` should show that `events.jsonl`
  and `context.jsonl` aren't empty.
- There is nothing to commit, because `.telemetry/` ignores itself.
