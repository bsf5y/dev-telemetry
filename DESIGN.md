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
   `.claude/settings.local.json`. There is nothing to commit.
3. **Turn on the export, once per person (recommended).** The setup shows a block of settings to
   add to `env` in `~/.claude/settings.json`. After that, plain `claude` is enough in every repo.
4. **Start a new session,** and check that it shows up before going on.

**What the conversation text is:** your prompts, Claude's final message in each turn, and your
answers to its questions, all in full. It can include secrets, and code that Claude quotes. It
isn't redacted, it is kept until you delete it, and your backups will include it. **For client or
other sensitive work, turn it off** at setup, or at any time with:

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
with `--settings` (section 2).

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

It works with any language or test runner, because the project reads the counts from its own
runner. For anyone without the plugin, including CI, it does nothing.

Many test runners can write a JUnit XML report. If yours does, `xmllint` can count the results,
with `dt` set as above:

```bash
count() { xmllint --xpath "$1" report.xml; }
failed=$(count 'count(//testcase[failure or error])')
skipped=$(count 'count(//testcase[skipped])')
passed=$(( $(count 'count(//testcase)') - failed - skipped ))
ms=$(count 'round(sum(//testcase/@time) * 1000)')   # the tests' own times, added up
if [ -x "$dt" ]; then
  "$dt" record tests passed=$passed failed=$failed skipped=$skipped ms=$ms
fi
```

- **Run the tests again right after a commit.** Tests that run before it are recorded against the
  previous commit. In a trial build, 20 of 22 test records were like this.
- **If the run itself writes files to the repo,** check for uncommitted changes before it starts
  and pass `dirty=true` or `dirty=false`. Otherwise its own output makes the record look dirty.

---

## 3. Reading the results

Ask `/dev-telemetry:report` for a summary, or open the records in DuckDB with
`.telemetry/bin/dev-telemetry sql`. The views are in `ARCHITECTURE.md` section 6. For example, the
cost of each work item, its active time, how tools behave, which prompt led to each commit, and
the conversation in order:

```sql
SELECT work_item, count(DISTINCT session_id) AS sessions,
       sum(input + cache_read + cache_write) AS tokens_in, sum(output) AS tokens_out,
       round(sum(cache_read) / sum(input + cache_read + cache_write), 2) AS cached_share,
       round(sum(cost_est_usd), 2) AS cost_est_usd
FROM dev_requests GROUP BY ALL ORDER BY tokens_in DESC;

SELECT work_item, a['type'] AS who, round(sum(value) / 60, 1) AS active_minutes
FROM dev_metrics WHERE name = 'claude_code.active_time.total' GROUP BY ALL;

SELECT tool, count(*) AS calls, round(avg((NOT ok)::INT), 3) AS failure_rate,
       median(ms) AS p50_ms
FROM dev_tools GROUP BY ALL ORDER BY calls DESC;

SELECT h.work_item, h.commit, p.prompt
FROM dev_head_moves h LEFT JOIN dev_prompts p USING (session_id, prompt_id);

SELECT session_id, ts, event, coalesce(prompt, reply, answers::VARCHAR) AS said
FROM dev_context WHERE coalesce(prompt, reply, answers::VARCHAR) IS NOT NULL
ORDER BY session_id, ts;
```

- **Take tokens and cost from events only.** The metrics report the same usage, so adding both
  counts it twice. Use metrics for active time, commits, and lines changed.
- **Not every prompt was typed by the user.** Scheduled tasks, background agents, and messages
  from other sessions are recorded as prompts too.
- **More than one prompt can share a `prompt_id`.** One sent in the middle of a turn may carry
  that turn's ID, so add up the turn's work before joining prompts to it.
- **A head move isn't always a new commit.** Pulls, resets, and branch switches also change the
  current commit. Check it against `git log`.
- **A commit made outside Claude Code** shows up at the next prompt, linked to that prompt, even
  though the prompt didn't cause it.
- **Add metric values up.** Claude Code reports each one as the change since the last export.

---

## 4. Comparing results

1. **Collect a baseline first.** Set no limits until there is enough normal work to compare with.
2. **Compare like with like.** Every eval result stores the agent version and model. A change to
   either starts a new baseline.
3. **Change one thing at a time,** and write down the expected effect before looking.
4. **Test prompt and model changes on an eval set,** not on live runs, whose inputs vary.
5. **Treat small numbers with care.** Pool several sessions before trusting a rate, and always
   show the count beside it.
6. **Review on a rhythm,** at the end of each phase of a project. Drop any measure that hasn't
   informed a decision after two phases.

Use only clean records to compare commits, and group dirty ones by `branch`. A record is dirty if
the repo had uncommitted changes when it was recorded (`ARCHITECTURE.md` section 5).
