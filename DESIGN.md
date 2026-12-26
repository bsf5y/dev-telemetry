# Dev Telemetry - Using It Day to Day

*How Dev Telemetry is meant to be used. What it must do is in [SPEC.md](SPEC.md), and how it is
built is in [ARCHITECTURE.md](ARCHITECTURE.md). Written December 25, 2026.*

---

## 1. Setting up

**Do this in each repo before its first build session,** as its own piece of work. In a trial
build, the session that created the setup went on to write everything else, and nearly all of it
was missed.

1. Install the plugin, from the repo:

   ```bash
   claude plugin install dev-telemetry --marketplace bsf5y/dev-telemetry --scope local
   ```

   `local` turns it on for you in this repo only. Use `project` to offer it to every contributor
   through the repo's committed settings.
2. Run `/dev-telemetry:setup`. It checks for the programs the plugin needs, asks whether to record
   the conversation text, creates `.telemetry/`, and shows the command to start sessions with.
   There is nothing to commit. To answer in advance, type `/dev-telemetry:setup text` or
   `/dev-telemetry:setup no-text`.
3. **Start a new session with that command** (section 2), and check that it shows up before going
   on.

**What the conversation text is:** your prompts, Claude's messages, its questions and plans, and
your responses to them, all in full. It also includes what you type when you reject a tool call.
It can include secrets, and code that Claude quotes. It isn't redacted, it is kept until you
delete it, and your backups will include it. **For client or other sensitive work, turn it off**
at setup, or at any time with:

```bash
.telemetry/bin/dev-telemetry init --no-text
```

Everything else is still recorded, including the account details that Claude Code exports, such as
your email address. Text that was already recorded stays until you delete it. To turn it back on,
use `init --text`.

**If you already export telemetry somewhere,** sessions started with the repo's settings report
here instead of to your usual place. Other sessions aren't affected. If you set
`OTEL_RESOURCE_ATTRIBUTES`, such as for a team label, add your labels to the same variable in
`.telemetry/export.json`, separated by commas. Setup keeps them.

**To update the plugin,** run these from the repo, then start a new session:

```bash
claude plugin marketplace update dev-telemetry
claude plugin update dev-telemetry@dev-telemetry --scope local
```

**After a plugin update that changes the export settings,** run `/dev-telemetry:setup` again. It
updates the repo's settings, and keeps its port, ID, and labels. **After one that changes the
collector's settings,** exit any open sessions, run `.telemetry/bin/dev-telemetry stop`, then
start a new session. The [release notes](CHANGELOG.md) say when either is needed.

**If the plugin warns that another program is using the port,** exit, run
`.telemetry/bin/dev-telemetry init --new-port`, and start a new session. The ID and labels stay.

Each clone is set up separately. Git worktrees share the main clone's `.telemetry/`.

**What it means for other contributors:** nothing changes for anyone who hasn't run the setup,
even if the repo offers the plugin.

**To stop recording,** exit any open sessions, run `.telemetry/bin/dev-telemetry stop`, then
delete `.telemetry/`. That also deletes the records. An open session would start the collector
again at its next prompt. To remove the plugin too, run
`claude plugin uninstall dev-telemetry@dev-telemetry --scope local`.

**`git clean -x` deletes the records too,** because it removes ignored files.

---

## 2. Recording work

**Start every session with the repo's settings.** From the repo root:

```bash
claude --settings .telemetry/export.json
```

The plugin starts this repo's collector if it isn't running, and checks again at each prompt. Each
repo has its own port and collector, so you can work in several repos at once. **The collector
keeps running after the session ends,** until you run `.telemetry/bin/dev-telemetry stop` or
restart the machine.

- **If you forget the settings,** conversation text, branches, commits, and interrupts are still
  recorded, but tokens, tool calls, and active time aren't. The plugin warns you when the session
  starts. Exit, and run the command it shows. Add `--continue` to pick up the same conversation.
- **Only sessions started from the command line are fully recorded.** The desktop app and IDE
  extensions may have no way to pass the settings.
- **Use one branch per feature or fix.** The branch name is the work item. You can switch branches
  during a session, and later work is counted under the new one.

### A shorter command

To avoid typing the settings each time, add a function to your shell's startup file:

```bash
claude-dt() {
  local f
  f="$(git rev-parse --path-format=absolute --git-common-dir 2>/dev/null)"
  f="$f/../.telemetry/export.json"
  if [ -f "$f" ]; then claude --settings "$f" "$@"; else claude "$@"; fi
}
```

It works from any folder or worktree of the repo. In a repo that isn't set up, it runs plain
`claude`.

### Tests and evals

The project's own test and eval commands record each run, by calling one script with the counts:

```bash
dt="$(git rev-parse --git-common-dir)/../.telemetry/bin/dev-telemetry"
if [ -x "$dt" ]; then "$dt" record tests passed=41 failed=1 skipped=0 ms=5200; fi
```

This is the only format for reporting results. It works with any language or test runner, because
the project gets the counts from its own runner. For anyone without the plugin, including CI, it
does nothing.

- **Run the tests again right after a commit.** Tests that run before it are recorded against the
  previous commit. In a trial build, 20 of 22 test records were like this.
- **In a worktree, a sandboxed command can't write the record,** and gives a warning. Run the
  tests from the main clone, or outside the sandbox.
- **If the run itself writes files to the repo,** check for uncommitted changes before it starts
  and pass `dirty=true` or `dirty=false`. Otherwise its own output makes the record look dirty.

### Sessions that weren't recorded

Tokens and tool calls that were missed, such as when a session was started without the repo's
settings, can be added later from Claude Code's own transcripts. So can conversation text from
before the plugin was recording, such as the start of the session that ran the setup, unless the
text is turned off. **Claude Code deletes transcripts after 30 days by default.**

```bash
.telemetry/bin/dev-telemetry import              # list the sessions with something missing
.telemetry/bin/dev-telemetry import SESSION...   # add some, by ID or the start of one
.telemetry/bin/dev-telemetry import --all        # add them all
```

- **Exit the session first,** and wait 5 minutes. Sessions that may still be running are skipped.
- **The list can include sessions from before the setup.** Importing one adds its conversation
  text too, unless the text is turned off.
- **Costs, durations, and active time can't be recovered.**
- **Importing again is safe.** Nothing is counted twice.

---

## 3. Using the records

**Dev Telemetry only logs.** It has no viewer, queries, or reports. The records are JSON lines in
`.telemetry/`, so another plugin, project, or general tool can read them directly.
`ARCHITECTURE.md` section 5 lists the files and fields, and section 6 says what a tool needs to
know to read them correctly.

**Reading them with a hosted tool sends them off this machine.** That includes having Claude read
them. They can hold the conversation text and your account details, so check what a tool does with
them first. If they need to be removed, that is up to the tool.
