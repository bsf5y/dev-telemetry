# Dev Telemetry

Dev Telemetry is a Claude Code plugin that records the work of building a project: its sessions,
prompts, commits, tests, and evals. It only keeps the log. Other tools can use the records to work
out what each feature or fix cost, and how it got to its result. Any project can adopt it, and the
plugin keeps all records on your machine.

**Status: early release.** It works in real sessions on macOS. On Linux, the script and collector
work, but no real Claude Code session has been tried. It can't yet import sessions that it missed.
The [release notes](CHANGELOG.md) list what each version has, and the [build
plan](docs/plans/build-plan.md) lists what is left.

---

## What it does

- **Ties work to a branch.** Tokens, active time, tool calls, prompts, and commits are recorded
  under the git branch you are on.
- **Works on one repo at a time.** You opt in for each clone. Its records are JSON lines in a
  git-ignored `.telemetry/` folder, and other projects' records are never stored there.
- **Only logs.** It records what happened. Viewing, analyzing, and reporting on the records is
  left to other tools.
- **Stays out of the way.** If something can't be recorded, it warns you and the work carries on.

**It records the conversation text in full:** your prompts, Claude's messages, its questions and
plans, and your responses to them, including what you type when you reject a tool call. That
includes any secrets or personal details you type or paste, and any code or file contents that
Claude quotes. You can turn this off for a repo.

**It also keeps your account details,** such as your email address, as Claude Code exports them.
It doesn't record Claude's thinking, other tool input or output, or whole files. See
[SPEC.md](SPEC.md) section 4 before using it on sensitive work.

---

## Getting started

You will need `git`, `bash`, `jq`, and `otelcol-contrib` (the OpenTelemetry Collector, see
[below](#installing-the-collector)), on macOS or Linux, and Claude Code 2.1.335 or later.

1. Install the plugin, from the repo you want to record:

   ```bash
   claude plugin install dev-telemetry --marketplace bsf5y/dev-telemetry --scope local
   ```

2. Start `claude` there, and run `/dev-telemetry:setup`. It asks whether to record the
   conversation text.
3. Exit, and start each session with the command it shows you, which is `claude --settings` with
   the path to `.telemetry/export.json`. If you forget, the plugin warns you that tokens aren't
   being recorded.
4. After your first prompt, check that `ls -l .telemetry` shows that `events.jsonl` and
   `context.jsonl` aren't empty.
5. Work as usual, with one branch per feature or fix.
6. Point any tool that reads JSON lines at the records in `.telemetry/`.

[DESIGN.md](DESIGN.md) has the full steps, including how to record tests and evals, and how to
stop recording.

---

## Installing the collector

`otelcol-contrib` is a single program, published by the OpenTelemetry project. Homebrew doesn't
have it. To install it on macOS or Linux, run
[scripts/install-collector](scripts/install-collector) from a clone of this repo:

```bash
git clone https://github.com/bsf5y/dev-telemetry.git
dev-telemetry/scripts/install-collector
```

It downloads the version that Dev Telemetry was tested with, checks it against the published
checksum, and puts it in `~/.local/bin`, so it doesn't need `sudo`. If that folder isn't in your
`PATH`, it shows the line to add. Then check that your shell finds it:

```bash
otelcol-contrib --version
```

To install another version, add its number, such as `scripts/install-collector 0.167.0`. All
versions, and packages for Linux, are on the [releases page][releases]. To remove it, delete
`~/.local/bin/otelcol-contrib`.

[releases]: https://github.com/open-telemetry/opentelemetry-collector-releases/releases

---

## Documents

| Document | Read it for |
|---|---|
| [docs/telemetry-background.md](docs/telemetry-background.md) | Existing tools, and the gaps they leave |
| [SPEC.md](SPEC.md) | What the plugin must do, privacy, and the rollout plan |
| [DESIGN.md](DESIGN.md) | Setting it up and recording work |
| [ARCHITECTURE.md](ARCHITECTURE.md) | How it is built, and what is still untested |
| [docs/plans/build-plan.md](docs/plans/build-plan.md) | The order of the build, and what is left to do |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

---

## License

[MIT](LICENSE)
