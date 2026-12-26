# Dev Telemetry - Architecture

*How Dev Telemetry is built. What it must do is in [SPEC.md](SPEC.md), and how it is used is in
[DESIGN.md](DESIGN.md). If this file disagrees with `SPEC.md`, the spec wins. The code here was
tested on macOS with Claude Code 2.1.358 and OpenTelemetry Collector 0.167.0. Section 9 lists what
hasn't been tested. Reviewed December 26, 2026.*

---

## 1. Overview

The plugin works on one repo at a time. Its records are in `.telemetry/` at the root of that repo,
and it stores nothing from other projects.

Records come from three sources:

- **Claude Code's telemetry export** supplies tokens, tool calls, and active time. It goes to a
  collector that belongs to this repo, which drops other projects' records and writes files.
- **The plugin's hooks** supply the conversation text (prompts, Claude's messages, its
  questions and plans, and the user's responses), the branch, and the commit. A hook also starts
  the collector.
- **The project's own commands** supply test and eval results, by calling the plugin's script.

| Part | Where it lives |
|---|---|
| Plugin: hooks, script, config, setup skill | Its own git repo, which is also its marketplace |
| Collector files and records | `.telemetry/` in each repo that was set up |
| Export settings, with the repo's port and ID | `.telemetry/export.json` in the same repo |

**The folder is the switch.** The hooks and script do nothing in a repo without `.telemetry/`, so
it doesn't matter if the plugin is installed for every project.

### Why it is built this way

- **Why sessions need `--settings`:** a plugin can't turn on the export, and Claude Code ignores
  exporter settings in a repo's own settings files, so that a repo can't turn on telemetry by
  itself. The command line is the only way to turn it on for one repo.
- **Why not use personal settings:** they would make every project export to one port. Only one
  repo's collector could use it at a time, and one left running would block the next repo.
- **Why each repo has an ID:** two repos could pick the same port by chance. The ID lets a
  collector drop records that aren't from its own repo's settings.
- **Why hooks record the text, branch, and commit:** they still work when the export is off or
  the collector isn't running. They also follow a branch switch during a session, which a label
  set at the start can't.
- **Why worktrees share a folder:** a feature's records would otherwise be lost when its worktree
  is removed.

---

## 2. Plugin layout

```text
dev-telemetry/
  .claude-plugin/
    marketplace.json     lists this one plugin
    plugin.json          name, version, and lowest supported Claude Code version (engines)
  hooks/hooks.json       section 4
  scripts/dev-telemetry  section 4
  scripts/import-sessions    section 7
  scripts/install-collector  installs the collector, when the user runs it
  CHANGELOG.md           release notes
  LICENSE                MIT
  tests/run              tests for the script, in temporary repos with made-up hook input
  tests/capture          saves what real hooks receive, in a temporary repo
  config/
    export.json          section 3
    collector.yaml       section 3
  skills/
    setup/SKILL.md       once per clone: check programs, ask whether to record the
                         conversation text, run init, show the start command
```

- **Programs it needs:** `bash`, `git`, `jq`, and `otelcol-contrib`, from the [OpenTelemetry
  releases](https://github.com/open-telemetry/opentelemetry-collector-releases/releases). The
  plugin doesn't download programs by itself. The setup skill reports what is missing. The user
  can run `scripts/install-collector` to install the collector.
- **Platforms:** macOS and Linux first. Windows would need different scripts.
- **Setup runs only when the user types it,** not when Claude decides to. It asks about the
  conversation text only if the clone isn't set up yet, and never chooses for the user. If it
  can't ask, it sets nothing up.
- **Setup may run only two commands without asking for permission:** the script's `check`, which
  changes nothing, and `init`.
- **The script is copied** to `.telemetry/bin/`, with `import-sessions`, by setup and when a
  session starts, because the plugin's own path changes with each update. The project's commands
  and people use the copy. Its `init`, `stop`, and `import` act on the repo it is in, wherever
  they are run from.
- **Set `version` in `plugin.json`,** so that people get a change only when it is released.

---

## 3. Export settings and collector

### Export settings

`dev-telemetry init` writes `.telemetry/export.json` from the plugin's
[config/export.json](config/export.json). It fills in `@URL@` and `@PORT@` with a port picked at
random for the repo, and `@LABELS@` with a random ID, such as
`dev_telemetry.repo=0f3c9a1be2d47568`. Claude Code puts the labels on every record it exports.

- **The start command is** `claude --settings` with the path to this file. The script always shows
  the full path, because a worktree doesn't have its own copy.
- **The settings for each signal are there** so that `--settings` overrides any that the person
  already has.
- **Two defaults are set for the same reason.** Section 6 relies on both: `delta` metrics can be
  added up, and the session ID ties a record to its branch.
- **`DEV_TELEMETRY_PORT` reaches the hooks,** so they can tell whether the session was started
  with this repo's settings, another repo's, or none.
- **No content is in the export.** The hooks record the conversation text, so that the switch in
  section 4 controls all of it. Keep `OTEL_LOG_ASSISTANT_RESPONSES` at `0` explicitly: if it is
  unset, it follows the prompt setting.
- **Settings managed by an organization still win,** and can send the export elsewhere.
- **A plugin update can change these settings.** Running setup again rewrites the file, and keeps
  the port and labels, including any labels the user added. `init --new-port` changes only the
  port, for when another program is using it.
- **Don't use one repo's file in another repo.** The second repo's telemetry would carry the first
  one's ID and be stored there. The hook warns about this if the second repo is set up.

### Collector

The settings are in [config/collector.yaml](config/collector.yaml). The collector runs from
`.telemetry/`, because its output paths are relative.

- **Keep the `this-repo` filter first.** Without it, a repo that picked the same port would have
  its records stored here.
- **Keep `append: true`.** Without it, each restart empties the files.
- **It keeps account details.** Claude Code adds the signed-in user's email address, account IDs,
  and organization ID to its records, and their groups if they sign in through an organization's
  Claude gateway. The collector stores them as they are.
- **It keeps running after the session ends,** until `dev-telemetry stop` or a restart of the
  machine. Other sessions in the repo may be using it, and it doesn't block other repos, because
  each has its own port. Stop it after a plugin update that changes this file.
- **A hook starts it again if it stopped.** This is checked when a session starts and at each
  prompt, so work between a crash and the next prompt can still lose tokens. The log of the one
  that stopped is kept in `collector.old.log`. If a start fails, the plugin warns once and doesn't
  try again until the next session, so that prompts aren't held up.
- **After `dev-telemetry stop`, an open session starts it again** at its next prompt.

---

## 4. Hooks and script

One script, [scripts/dev-telemetry](scripts/dev-telemetry), does everything except the import
(section 7). The hooks call it on ten events, which are listed in
[hooks/hooks.json](hooks/hooks.json).

- **It never gets in the way.** It always exits with 0, the hooks have short timeouts, and it
  prints only warnings. Anything else a hook printed would be added to Claude's context.
- **It adds each record in a single write.** Otherwise, long records from hooks that run at the
  same moment get mixed up. Up to 200 KB was tested on macOS and Linux.
- **It warns once per session about each problem** that stops it recording: `jq` is missing, git
  doesn't ignore the folder, or a record can't be written. Empty marker folders in the system's
  temp folder keep track of what was shown.
- **It records the branch and commit of this repo only.** If Claude moves to a folder in another
  repo, it uses the folder the session started in.
- **It warns when a session starts without this repo's settings,** and shows the command to use.
  This is the main safeguard against lost tokens. It says nothing in a repo that isn't set up.
- **It writes nothing if git doesn't ignore the folder.** The folder holds its own `.gitignore`,
  so the project's doesn't need to change.
- **It runs after each Bash command,** successful or not, because that is when the branch or
  commit can change. It records only the branch and commit, never the command.
- **It runs when a turn ends,** to record Claude's final message. Claude Code doesn't call the
  `Stop` hook when the user interrupts a turn, or when an API error ends it.
- **It runs as Claude's messages are displayed,** to record what Claude writes during a turn. A
  long message arrives in pieces, and each piece is its own line. This hook runs in the background
  (`async`), because Claude Code would otherwise wait for it before showing each piece.
- **It runs when a turn is interrupted,** to record who or what stopped it and why. This isn't
  conversation text, so it is recorded even when the text is turned off. It needs Claude Code
  2.1.335 or later, so `plugin.json` must require at least that version.
- **It runs before `AskUserQuestion`,** to record the question and its option labels, even if the
  user then dismisses the dialog.
- **It runs after `AskUserQuestion`,** because an answer picked in a dialog goes back to Claude as
  a tool result, not as a prompt. It records the question, the option labels, and the answer.
- **It runs when Claude asks for permission,** to record a plan as it is presented, even if the
  user then rejects it. For other tools it writes nothing.
- **It runs after each batch of tool calls,** because feedback on a plan or a rejected call goes
  back to Claude as a tool result, not as a prompt. It records the result only for plans and
  rejected calls. No other tool output is kept.
- **Don't add a matcher that names `ExitPlanMode`.** Claude Code would then stop opening `/plan`
  in its sidebar. These two hooks have no matcher for that reason.
- **`.telemetry/no-text` turns the conversation text off.** `init --no-text` creates it, and
  `init --text` removes it. The hooks check for it each time, so a change applies at once. The
  rest of the record is still written. Text that was already recorded stays.

---

## 5. Records

Everything is stored as JSON lines in `.telemetry/`:

| File | Written by | Fields |
|---|---|---|
| `events.jsonl`, `metrics.jsonl` | The collector | Claude Code's export, in OpenTelemetry's format |
| `context.jsonl` | The hooks | `v`, `ts`, `session_id`, `prompt_id`, `event`, `branch`, `commit`, `interrupt`, and, unless turned off, `prompt`, `reply`, `message`, `questions`, `answers`, `plan`, `feedback` |
| `imported.jsonl` | The import script (section 7) | One line per request and tool call, and for any conversation text that was missed. The fields are listed below |
| `tests.jsonl` | The project's test command | `v`, `ts`, `commit`, `branch`, `dirty`, plus `passed`, `failed`, `skipped`, `ms` |
| `evals.jsonl` | The project's eval command, if it builds agents | The same first five, plus `agent`, `agent_version`, `model`, `cases`, `agreed`, `input`, `output`, `cache_read`, `cache_write` |

In `context.jsonl`, only one of the text fields has a value on any line:

| Field | Event | Value |
|---|---|---|
| `prompt` | `UserPromptSubmit` | The prompt |
| `reply` | `Stop` | Claude's final message |
| `message` | `MessageDisplay` | One piece of a message: the message's `id`, the piece's `index`, whether it is the `final` piece, and its `text` |
| `questions` | `PreToolUse`, before a dialog | A list, with a `question` and its `options` for each question |
| `answers` | `PostToolUse`, after a dialog | A list, with a `question`, `options`, and `answer` for each question |
| `plan` | `PermissionRequest`, for a plan | The plan, as it was presented |
| `feedback` | `PostToolBatch`, for a plan or a rejected call | A list, with the `tool`, `tool_use_id`, and `text` that Claude received for each call |

`interrupt` has a value only for the `Interrupt` event. It holds the `source` (`user`, `session`,
or `system`), the `reason`, such as `stop` or `permission_denied`, and `via`.

`feedback` is the whole result, so it includes Claude Code's own wording as well as the user's.
For an approved plan, it may repeat the plan.

Each line of `imported.jsonl` starts with the same fields as `context.jsonl`, plus `agent_id`,
which is null outside subagents. The names match the export's where it has them. `event` says what
the rest of the line holds:

| Event | Other fields |
|---|---|
| `api_request` | `request_id`, `model`, `input_tokens`, `output_tokens`, `cache_read_tokens`, `cache_creation_tokens` |
| `tool_result` | `request_id`, `tool_use_id`, `tool_name`, `success`, and `decision`, if the transcript has one |
| `tool_decision`, for a rejected call | `request_id`, `tool_use_id`, `tool_name`, and `decision`, which is `reject` |
| `ApprovalComment` | `approval_comment`: the `tool`, `tool_use_id`, and `text` typed when approving the call |
| The hooks' events | The same field as in `context.jsonl`. `via` is always null for an interrupt |

`v` is the format version. Raise it when a field changes meaning, so that tools can tell old
records from new ones.

### Test and eval records

The project's test and eval commands call `dev-telemetry record` (`DESIGN.md` section 2):

- **It works with any test runner.** It takes plain `key=value` pairs and fills in the commit and
  branch. A project can add its own fields, such as a hash of any other input that changes an
  agent's results, or a count of one kind of miss.
- **Only plain numbers, `true`, and `false` are converted.** Everything else is stored as text,
  including numbers with an exponent, a leading zero, or more than 15 whole digits. `agent`,
  `agent_version`, and `model` are always text, so version `1.10` doesn't become 1.1. A hash made
  only of digits can still look like a number, so give it a prefix, such as `sha-`.
- **It is the only format.** The script doesn't read test runners' own reports. Each project turns
  its results into these fields.
- **Eval records hold counts only.** The labeled cases are fixtures.
- **A sandboxed command in a worktree can't write to `.telemetry/`,** because the sandbox allows
  only the worktree's own folder. It gets a warning, and the run isn't recorded. Setup doesn't
  open the folder to the sandbox, because sandboxed commands could then change the script in
  `.telemetry/bin/`, which people run outside it.
- **It never fails the caller,** and does nothing in a clone that isn't set up. It warns about an
  argument that isn't `key=value`, and records the rest.

### Shared keys

- **Work item** is the branch. The hooks record it, and section 6 says how to match it to the
  exported records.
- **Commit** links test and eval results to the work. If the program also stores the commit with
  its own runs, a slower or worse run can be traced to the work that caused it.
- **The commit is exact only when there are no uncommitted changes.** Otherwise, it names the
  commit before the work. So each test and eval record also stores `dirty`, which is true if the
  repo had uncommitted changes when it was recorded.

---

## 6. Reading the records

The plugin doesn't read the records. Tools that do need to know the following.

### Exported records

- **Each line of `events.jsonl` and `metrics.jsonl` is one batch,** in OpenTelemetry's nested
  JSON. The records are under `resourceLogs` or `resourceMetrics`, and their attributes are lists
  of keys and values.
- **To find a record's work item,** take the `branch` from the last `context.jsonl` line in the
  same session at or before the record's time. A few startup events come before the first hook and
  have no work item. None of them carry tokens.
- **Take tokens and cost from events only.** The metrics report the same usage, so adding both
  counts it twice. Use metrics for active time.
- **Add metric values up.** Claude Code reports each one as the change since the last export, so
  active time around a branch switch can be counted under the new branch.

- **Include `imported.jsonl`** if it exists. It holds the requests and tool calls that the export
  missed, and any conversation text from before the hooks were running. It has no cost estimates,
  durations, or active time.

### Prompts and commits

- **Not every prompt was typed by the user.** Scheduled tasks, background agents, and messages
  from other sessions are recorded as prompts too.
- **More than one prompt can share a `prompt_id`.** One sent in the middle of a turn carries that
  turn's ID, so add up the turn's work before joining prompts to it.
- **A commit shows up as a change** in `commit` between two `context.jsonl` lines in a session. It
  isn't always a new commit, because pulls, resets, and branch switches also change it. Check it
  against `git log`.
- **A commit made outside Claude Code** shows up at the next prompt, linked to that prompt, even
  though the prompt didn't cause it.

- **To rebuild a message,** group the `message` lines by `id` and join their `text` in order of
  `index`. Don't rely on the order of the lines or their times, because the hook runs in the
  background.
- **Claude's final message is recorded twice:** in pieces as `message`, and whole as `reply`. Use
  `reply` for the final message, and `message` for the rest.
- **A question is recorded twice if it was answered:** in `questions` when it was asked, and in
  `answers` with the reply. If the user dismissed it, there is no `answers` line, and an
  `Interrupt` line follows with the reason `permission_denied`.
- **A comment typed when approving a tool call isn't in `context.jsonl`,** because no hook
  receives it. Importing the session (section 7) adds it to `imported.jsonl`.
- **Rejecting a tool call without a comment** also gives an `Interrupt` line with the reason
  `permission_denied`, and no `feedback`. The `tool_decision` event in `events.jsonl` names the
  tool.
- **An interrupted turn has an `Interrupt` line and no `Stop` line.** A turn with neither may have
  ended with an API error, an exit, or `Ctrl+Enter`, which Claude Code doesn't report as an
  interrupt.

### Tests and evals

- **Use only clean records to compare commits,** and group dirty ones by `branch`.

---

## 7. Sessions the export missed

As a fallback, [scripts/import-sessions](scripts/import-sessions) reads the transcripts that
Claude Code keeps on this machine, and writes what is missing to `.telemetry/imported.jsonl`.
People run it as `dev-telemetry import`.

- **Prefer the export.** The transcript format is internal to Claude Code and can change.
- **Cost, durations, and active time aren't imported.** The transcript has only a total cost for
  the whole session, which can't be split by request or branch. So a work item's cost covers only
  the exported requests.
- **It imports nothing unless asked.** Without arguments, it only lists the sessions with
  something missing. They can include sessions from before the setup.
- **It uses only sessions that ran in this repo** or its worktrees. It finds them by the folder
  they started in, and by the session IDs in `context.jsonl`.
- **It skips a transcript that changed in the last 5 minutes.** That session may still be running,
  and a record could be imported just before its export arrives.
- **It copies only the conversation text from before the session's first line in
  `context.jsonl`,** or all of it if the session has no lines there. This recovers the start of
  the session that ran the setup, and never brings back text from a time when recording was turned
  off. It copies only what the hooks would have recorded, and none if `.telemetry/no-text` exists.
  Text that was already imported stays.
- **It also copies comments typed when approving a tool call,** which no hook receives, from any
  time in the session. After the hooks began, it needs `context.jsonl` to have the text of the
  prompt, so that text was being recorded then.
- **The branch comes from the transcript,** which has it on every line. If Claude had moved to
  another repo, it comes from the last hook record, as the commit does. The commit is null if no
  hook had run yet.
- **It checks for duplicates by record, not by session,** so that a partly recorded session gets
  only what it is missing. It imports a request only if no `api_request` event in `events.jsonl`
  has its ID, and a tool call only if no `tool_result` event has its ID, or a `tool_decision`
  event that rejected it. Other events can carry the same IDs, even when the record itself was
  missed.
- **It counts a request once.** The transcript repeats a request's tokens on a line for each block
  of its content. Subagents have their own files, which are read too.
- **It leaves out what a fork copied.** A forked session starts with a copy of another one, with
  new prompt IDs and the wrong branch. The copied lines keep their `uuid`, so they are skipped if
  the other transcript still exists.
- **If a record has no ID,** it is imported only if the collector recorded nothing from that
  session. A small gap is better than counting something twice.
- **If a transcript has no IDs at all,** the script warns and imports nothing from it, because its
  format has probably changed.
- **Importing a session again** replaces the lines imported for it before.

---

## 8. Privacy

How the build meets `SPEC.md` section 4:

- **Opt-in:** nothing is stored in a clone without `.telemetry/`.
- **Account details:** they are kept in `events.jsonl` and `metrics.jsonl`. The other files don't
  have them, but `context.jsonl` can be matched to them by session.
- **Content:** only the hooks write conversation text, and `.telemetry/no-text` stops them. All
  `OTEL_LOG_*` switches are off.
- **Secrets and backups:** the text isn't redacted, and the records aren't excluded from backups.
  The setup skill says so when it asks whether to record the text.
- **Other projects:** the collector drops any record without this repo's ID. Projects that aren't
  set up don't export anything here.
- **Local only:** the collector listens on `127.0.0.1` and writes only to files.
- **File access:** the script and collector create files that only the user can read.
- **Git:** `.telemetry/` ignores itself, and the script checks that before writing.

---

## 9. Open questions

### Not tested yet

Tested on macOS with Claude Code 2.1.358, in interactive and `claude -p` sessions, with the plugin
loaded by `--plugin-dir` and a real collector. Recording, resuming with `--continue`, and turning
the text off all worked, and so did the setup skill, including its question.

Two repos recorded at once without mixing, on their own ports and when forced onto the same one.
Another program on the port, a collector left on an old port, and a change to the export and
collector settings were also tested, and the documented steps fixed each one. On Debian 13, the
script and the real collector worked, with made-up hook input and records. Still to check:

- **People who already export telemetry:** the repo's settings replaced `OTEL_*` variables set in
  the shell. Do they also replace ones from a person's own settings file?
- **Desktop app and IDE extensions:** do the hooks work there, and is there any way to pass the
  settings?
- **Plans in the `/plan` sidebar:** Claude Code carries these out without calling `ExitPlanMode`,
  so they aren't recorded. Is there another way to get them?
- **Wording that could change:** a rejected call is found by the start of its result, which isn't
  documented. Check it again with new versions of Claude Code, using `tests/capture`.
- **What subagents write:** in one test, `MessageDisplay` didn't run for a subagent. Its tool
  calls are recorded under the prompt that started it.
- **Importing** was tested on real transcripts from made-up sessions, with Claude Code 2.1.358.
  Requests, tokens, and tool calls matched the export. A compacted session, and one resumed from
  another worktree, haven't been tried.
- **The rest of the plugin:** an update from GitHub, and a real session on Linux. Installing from
  GitHub worked, including in another of the user's repos. Updating and uninstalling worked from a
  local copy of the marketplace, in a temporary config folder.

---

## Sources

- [Claude Code monitoring](https://code.claude.com/docs/en/monitoring-usage) |
  [ignored variables](https://code.claude.com/docs/en/settings-reference#variables-claude-code-ignores-in-env):
  export settings, events, privacy switches, and the limits on repo settings.
- [Claude Code hooks](https://code.claude.com/docs/en/hooks): events, inputs, output rules, and
  starting a background process.
- [Plugin manifest](https://code.claude.com/docs/en/plugins-reference) |
  [marketplaces](https://code.claude.com/docs/en/plugin-marketplaces) |
  [installing](https://code.claude.com/docs/en/plugins/install): layout, variables, data folder,
  and scopes.
- Collector
  [file exporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/exporter/fileexporter):
  file format and the append option.
