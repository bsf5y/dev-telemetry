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
   claude plugin marketplace add <owner>/dev-telemetry
   claude plugin install dev-telemetry@dev-telemetry --scope local
   ```

   `local` turns it on for you in this repo only. Use `project` to offer it to every contributor
   through the repo's committed settings.
2. Run `/dev-telemetry:setup`. It checks for the programs the plugin needs, asks whether to record
   the conversation text, creates `.telemetry/`, and adds an ID for the repo to
   `.claude/settings.local.json`. If git doesn't already ignore that file, the setup asks you to
   add it to `.gitignore`. That is the only change you might need to commit.
3. **Turn on the export, once per person (recommended).** The setup shows a block of settings to
   add to `env` in `~/.claude/settings.json`. After that, plain `claude` is enough in every repo.
4. **Start a new session,** and check that it shows up before going on.

**What the conversation text is:** your prompts, Claude's final message in each turn, its
questions and plans, and your responses to them, all in full. It also includes what you type when
you reject a tool call. It can include secrets, and code that Claude quotes. It isn't redacted, it
is kept until you delete it, and your backups will include it. **For client or other sensitive
work, turn it off** at setup, or at any time with:

```bash
.telemetry/bin/dev-telemetry init --no-text
```

Everything else is still recorded. Text that was already recorded stays until you delete it. To
turn it back on, use `init --text`.

**What the personal settings turn on:** Claude Code then exports from every project, to a port on
this machine. Where nothing is listening, the data is lost. If another repo's collector is
running, it drops the data. No prompts or other content are in the export. To undo it, remove the
block.

**If you'd rather not, or you already export telemetry somewhere,** skip step 3 and start sessions
with `--settings` (section 2). **Those sessions then report here, not to your usual place.**

**If you already set `OTEL_RESOURCE_ATTRIBUTES`,** such as for a team label, the repo's ID
replaces it for every session in this repo. To keep your labels, add them to the same variable in
the repo's `.claude/settings.local.json`, separated by commas.

**After a plugin update that changes the export settings,** run `/dev-telemetry:setup` again. It
updates the repo's settings and keeps its port and ID. If you added the block to your personal
settings, replace it with the new one.

Each clone is set up separately. Git worktrees share the main clone's `.telemetry/`.

**What it means for other contributors:** nothing changes for anyone who hasn't run the setup,
even if the repo offers the plugin.

**To stop recording,** run `.telemetry/bin/dev-telemetry stop`, then delete `.telemetry/`. That
also deletes the records. **`git clean -x` deletes them too,** because it removes ignored files.

---

## 2. Recording work

**Start Claude Code as usual.** The plugin starts this repo's collector if it isn't running.

- **If the export isn't on,** conversation text, branches, and commits are still recorded, but
  tokens, tool calls, and active time aren't. The plugin warns you when the session starts.
- **Use one branch per feature or fix.** The branch name is the work item. You can switch branches
  during a session, and later work is counted under the new one.

### Two repos at once

The personal settings use one port, so only one repo's collector can use it at a time. In a second
repo, the plugin warns you that tokens aren't being recorded, and names the first repo if it can.
A collector keeps running after its sessions end, so this can happen even when the first repo has
none open. You can:

- **Stop the first repo's collector** with `.telemetry/bin/dev-telemetry stop` in that repo, then
  start a new session in the second.
- **Give the second repo its own port,** by starting its sessions from the repo root with:

  ```bash
  claude --settings .telemetry/export.json
  ```

  This overrides your personal export settings for that session only. Use the same way of starting
  for every session in a repo, because its collector listens on one port. To change, stop the
  collector first.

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
- **If the run itself writes files to the repo,** check for uncommitted changes before it starts
  and pass `dirty=true` or `dirty=false`. Otherwise its own output makes the record look dirty.

### Sessions that weren't recorded

Tokens and tool calls that were missed, such as when another repo held the port, can be added
later from Claude Code's own transcripts. **Claude Code deletes those after 30 days by default.**
The import script isn't written yet (`ARCHITECTURE.md` section 7).

---

## 3. Using the records

**Dev Telemetry only logs.** It has no viewer, queries, or reports. The records are JSON lines in
`.telemetry/`, so another plugin, project, or general tool can read them directly.
`ARCHITECTURE.md` section 5 lists the files and fields, and section 6 says what a tool needs to
know to read them correctly.

**Reading them with a hosted tool sends them off this machine.** That includes having Claude read
them. They can hold the conversation text, so check what a tool does with it first.
