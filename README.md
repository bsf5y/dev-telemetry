# Dev Telemetry

Dev Telemetry is a Claude Code plugin that records the work of building a project: its sessions,
prompts, commits, tests, and evals. It helps answer what each feature or fix cost, and how it got
to its result. Any project can adopt it, and all records stay on your machine.

**Status: planning.** The plugin can't be installed yet. Its main script, hooks, and queries were
tested as a prototype on macOS, and their code is in [ARCHITECTURE.md](ARCHITECTURE.md), with some
later additions that haven't been tried in a real session. The setup and report skills aren't
written.

---

## What it does

- **Ties work to a branch.** Tokens, active time, tool calls, prompts, and commits are recorded
  under the git branch you are on.
- **Works on one repo at a time.** You opt in for each clone. Its records are JSON lines in a
  git-ignored `.telemetry/` folder, and other projects' records are never stored there.
- **Records, but doesn't infer.** It logs what happened, and leaves the interpretation to you or
  to other tools.
- **Stays out of the way.** If something can't be recorded, it warns you and the work carries on.

**It records the conversation text in full:** your prompts, Claude's final message in each turn,
and your answers to its questions. That includes any secrets or personal details you type or
paste, and any code or file contents that Claude quotes. You can turn this off for a repo. It
doesn't record Claude's other output, tool input or output, or whole files. See
[SPEC.md](SPEC.md) section 4 before using it on sensitive work.

---

## How it will work

You will need `git`, `bash`, `jq`, and `otelcol-contrib` (the OpenTelemetry Collector), plus
DuckDB to read the results. macOS and Linux come first.

1. Install the plugin and run `/dev-telemetry:setup` in the repo.
2. Add the export settings it shows you to `~/.claude/settings.json`. You do this once, and it
   turns on the export for all your projects.
3. Start a new session with `claude`, and work as usual, with one branch per feature or fix.
4. Run `/dev-telemetry:report` for a summary, or query the records yourself.

[DESIGN.md](DESIGN.md) has the full steps, including how to record two repos at once, record tests
and evals, and stop recording.

---

## Documents

| Document | Read it for |
|---|---|
| [BACKGROUND.md](BACKGROUND.md) | Existing tools, and the gaps they leave |
| [SPEC.md](SPEC.md) | What the plugin must do, privacy, and the rollout plan |
| [DESIGN.md](DESIGN.md) | Setting it up, recording work, and reading and comparing results |
| [ARCHITECTURE.md](ARCHITECTURE.md) | How it is built, the tested code, and what is still untested |
