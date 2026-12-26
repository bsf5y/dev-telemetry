# Dev Telemetry

Dev Telemetry is a Claude Code plugin that records the work of building a project: its sessions,
prompts, commits, tests, and evals. It only keeps the log. Other tools can use the records to work
out what each feature or fix cost, and how it got to its result. Any project can adopt it, and the
plugin keeps all records on your machine.

**Status: being built.** The plugin can't be installed yet. Its main script and hooks were tested
as a prototype on macOS, with some later additions that haven't been tried in a real session. The
setup skill isn't written. The [build plan](docs/plans/build-plan.md) lists what is left.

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

## How it will work

You will need `git`, `bash`, `jq`, and `otelcol-contrib` (the OpenTelemetry Collector, see
[below](#installing-the-collector)). macOS and Linux come first.

1. Install the plugin and run `/dev-telemetry:setup` in the repo.
2. Start each session with the command it shows you, `claude --settings .telemetry/export.json`.
   If you forget, the plugin warns you that tokens aren't being recorded.
3. Work as usual, with one branch per feature or fix.
4. Point any tool that reads JSON lines at the records in `.telemetry/`.

[DESIGN.md](DESIGN.md) has the full steps, including how to record tests and evals, and how to
stop recording.

---

## Installing the collector

`otelcol-contrib` is a single program, published by the OpenTelemetry project. Homebrew doesn't
have it. To install it on macOS or Linux, paste this into a terminal:

```bash
(
  set -e
  version=0.167.0
  os=$(uname -s | tr '[:upper:]' '[:lower:]')
  arch=$(uname -m | sed 's/x86_64/amd64/; s/aarch64/arm64/')
  file="otelcol-contrib_${version}_${os}_${arch}.tar.gz"
  repo=https://github.com/open-telemetry/opentelemetry-collector-releases
  cd "$(mktemp -d)"
  curl -fL -O "$repo/releases/download/v$version/$file" -O "$repo/releases/download/v$version/$file.sha256"
  echo "$(cat "$file.sha256")  $file" > checksum
  if command -v sha256sum >/dev/null; then sha256sum -c checksum; else shasum -a 256 -c checksum; fi
  tar -xzf "$file" otelcol-contrib
  mkdir -p "$HOME/.local/bin"
  mv otelcol-contrib "$HOME/.local/bin/"
  echo "Installed in $HOME/.local/bin"
)
```

It downloads the version that Dev Telemetry was tested with, checks it against the published
checksum, and puts it in `~/.local/bin`, so it doesn't need `sudo`. Then check that your shell
finds it:

```bash
otelcol-contrib --version
```

If it isn't found, add `~/.local/bin` to your `PATH`: put
`export PATH="$HOME/.local/bin:$PATH"` in `~/.zshrc` or `~/.bashrc`, and open a new terminal.

To update it, change `version` and run the same command. Other versions, and packages for Linux,
are on the [releases page][releases]. To remove it, delete `~/.local/bin/otelcol-contrib`.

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
