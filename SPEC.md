# Dev Telemetry - Recording the Work of Building Software with Claude Code

*What Dev Telemetry must do. How it is used is in [DESIGN.md](DESIGN.md), and how it is built is
in [ARCHITECTURE.md](ARCHITECTURE.md). Based on the Claude Code
[monitoring](https://code.claude.com/docs/en/monitoring-usage) and
[hooks](https://code.claude.com/docs/en/hooks) docs. Reviewed December 25, 2026.*

---

## 1. Purpose and principles

Dev Telemetry is a Claude Code plugin that records the sessions, tests, and evals that build a
project. Other tools can use the records to work out what each piece of work cost, and whether it
held up. Any project can adopt it, and it works on one repo at a time: each repo has its own setup
and its own records. It covers the work of building a project, not how the finished program
behaves when it runs. A project that needs runtime telemetry plans that separately.

Principles:

- **Logging only.** Dev Telemetry records what happened. It doesn't view, query, summarize,
  interpret, or report on the records. Its job is to record enough for downstream tools, such as
  other plugins or projects, to do that.
- **Start from a question.** Record something only if a downstream tool could use it to answer a
  question that would change a prompt, a model, or how the work is done. Section 2 lists the
  questions.
- **Plain text first.** Records are JSON lines that can be queried directly.
- **Everything stays on this machine.** The plugin never sends records to a hosted service or puts
  them in Claude's context. What a downstream tool does with them is up to that tool.
- **Record every user prompt, in full.** Prompts are critical to understanding why things
  happened. Claude Code already keeps them in its own history, so this adds a copy, not a new kind
  of data. Section 4 covers the security concerns.
- **Record what each prompt was answering.** That means the final message of each of Claude's
  turns, the questions it asks in a dialog, and the plans it asks the user to approve. Without
  them, a prompt such as "yes, do that" can't be understood later.
- **Record every response the user gives,** not only prompts. That includes answers to questions,
  responses to plans, and what the user types when rejecting a tool call. **When in doubt, record
  more:** a downstream tool can ignore a record, but can't recover one that was never made.
- **Record what Claude writes during a turn,** not only its final message. It can explain a change
  of direction, or be what the user interrupted. **Every message is recorded,** because deciding
  which ones mattered is interpretation, and that belongs in a downstream tool.
- **Record every interrupt.** Stopping Claude is as much a change of direction as a new prompt.
- **Leave out other content.** No other model output, tool input or output, or file contents.
  Other records hold IDs, account details, counts, times, versions, and error types.
- **Telemetry never blocks the work.** If a record can't be written, warn once and carry on.
- **Tokens are the main cost unit.** On a subscription, dollar figures are only an estimate at
  list prices. They are useful for comparing models, not as a bill.
- **Assume nothing about the project.** The plugin doesn't depend on a language, test runner, or
  repo layout.

### 1.1 Adoption

- **Each clone opts in.** Nothing is recorded in a repo until someone sets it up there.
- **Each repo stands alone.** Its settings, collector, and records are its own. Work in one repo
  never adds to another's records, even when both are open.
- **Other projects' records are dropped.** If another project's telemetry reaches this repo's
  collector, it isn't stored, unless that session was started with this repo's settings.
- **Sessions are started with the repo's own settings,** from the command line. A session started
  any other way still works, but the user is warned that its tokens and tool calls aren't
  recorded.
- **The plugin changes only its own settings,** which are in the repo's `.telemetry/` folder. It
  never edits any other settings file, and doesn't start anything that serves other projects.
- **No settings are assumed to stay the same.** The user can change theirs at any time, and a
  plugin update can change the plugin's.
- **Only the plugin is shared.** Projects don't keep their own copies of its code in git, so
  updating the plugin updates them all.
- **Contributors without the plugin aren't affected.** The project's commands work the same for
  them, and in CI.
- **An existing telemetry setup is left in place.** The repo's settings override it only for the
  sessions that are started with them.

**Out of scope:** viewing, analyzing, and reporting on the records.

**Out of scope for now:** sending telemetry to a common collector, or combining several projects.
That may come later, as an addition or a separate plugin.

---

## 2. Questions the records should support

Dev Telemetry doesn't answer these questions. It records what a downstream tool needs to answer
them:

| Question | What a tool could measure | What it can change |
|---|---|---|
| What did a feature cost? | Tokens, active time, and sessions per work item | How work is split up |
| Is context used well? | Share of input read from cache; tokens per request | Session length, size of the docs |
| Which tools fail or stall? | Failure rate and time per tool | Permissions, scripts, instructions |
| Is the code healthy? | Test pass rate and duration per commit | Where to fix first |
| Do agents get better? | Eval agreement and tokens per agent version | Whether to keep a prompt or model change |
| How did the work reach its goal? | Change flow: the record that downstream tools need to work this out (section 2.1) | How work is briefed and steered |

### 2.1 Change flow

Dev Telemetry should record enough for a downstream tool to follow how a change developed, from
the user's goal to the result. This matters most in interactive sessions, where the user and the
agent shape the work together over many prompts. Token counts and commits show what a change cost
and where it ended, but not why it took the path it did.

**Dev Telemetry doesn't identify the goal, motivation, or influence itself.** It keeps the
evidence that a downstream tool would need:

| A downstream tool may ask | What to record |
|---|---|
| What was the user trying to achieve, and did that change? | Every user prompt, in full and in order |
| What was the user replying to? | The final message of each turn, each question asked in a dialog with its answer, and each plan |
| Why did the user ask for each step or change of direction? | The same prompts, with their times and session |
| How did the user's input shape the result? | Which requests and tool calls each prompt set off, which tool calls were accepted or rejected, and what the user typed in response to a plan or when rejecting a call |
| What did Claude say as it worked, and what changed its approach? | Every message Claude writes during a turn, in order |
| Where did the user stop Claude? | Each interrupt, with its time, session, and prompt |
| Which prompts led to which commit? | Commits, with their time, session, and branch |

**What Claude Code provides:** a plugin's hooks receive each prompt in full, with a `prompt_id`.
The telemetry export puts the same ID on the requests and tool calls that the prompt set off, and
its `tool_decision` events show whether a tool call was accepted or rejected. The hooks can also
note the branch and commit after each command, which usually ties a commit to its prompt. They
also receive the final message of each turn, the messages before it, any interrupt, the questions
and answers from a dialog, and the plans that Claude presents. They also receive the user's
response to a plan or a rejected call.

**What Claude Code doesn't provide:** a comment typed when approving a tool call reaches no
hook. Importing the session adds it (`ARCHITECTURE.md` section 7).

**What is left out:** Claude's thinking, and any text that wasn't shown yet when a turn was
interrupted. Claude Code also doesn't report an interrupt when it is exiting, or when the user
interrupts by sending queued messages with `Ctrl+Enter`.

---

## 3. What to record

| Record | Must include |
|---|---|
| Session activity | Work item, session, time, and active time |
| User prompts | Full text, time, session, and the requests and tool calls each one set off |
| Claude's final messages | Full text of the last message in each turn, time, session, and prompt |
| Claude's messages during a turn | Full text of each message, its order, time, session, and prompt |
| Answers to Claude's questions | The question, its options, the user's answer, time, session, and prompt |
| Plans | Full text of each plan Claude asks the user to approve, and the user's response, time, session, and prompt |
| Feedback on tool calls | What the user typed when rejecting a call, the tool, time, session, and prompt |
| Interrupts | What stopped the turn (the user, another session, or the system), the reason, time, session, and prompt |
| Model requests | Model, tokens (input, output, cache read, and cache write), estimated cost, and duration |
| Tool calls | Tool name, whether it succeeded, duration, and whether it was accepted or rejected |
| Commits | Hash, time, session, branch, and the prompt it was recorded under [1] |
| Test runs | Time, commit, branch, passed, failed, and skipped counts, and duration |
| Eval runs | Time, commit, branch, agent and its version, model, cases, how many agreed, and tokens |

[1] Usually the prompt that led to it. A commit made outside Claude Code is recorded under the
next prompt. A pull, reset, or branch switch is also recorded as a change of commit, so a
downstream tool has to check it against git's history.

- **Every record can be tied to a work item.** A work item is one feature or fix, on its own git
  branch. This still works when the branch changes during a session.
- **Records carry a format version,** so that old ones stay readable as the plugin changes.
- **Test and eval records say when their commit isn't exact,** because the repo had uncommitted
  changes.
- **Sessions that weren't recorded live can be added later,** as far as Claude Code's own
  transcripts allow. No session is counted twice.
- **Account details are kept** as Claude Code exports them, such as the user's email address and
  account and organization IDs. Removing them, if that is needed, is up to a downstream tool.
- **Test and eval results are reported in one format,** which Dev Telemetry defines. Each project
  puts its own results into that format. Supporting other formats is out of scope.
- **Projects can add their own fields** to test and eval records.

---

## 4. Privacy and security

- **Never commit telemetry.** Records stay in the repo's folder, which git must ignore. This
  matters most in a public repo. If git doesn't ignore it, nothing is recorded.
- **Only the user's account can read the records.**
- **Record no content except the conversation text:** user prompts, Claude's messages, its
  questions and plans, and the user's responses to them and to tool calls. If a one-off debugging
  session needs more, remove that session's records afterwards.
- **Each clone can turn the conversation text off.** One switch covers all of it. Everything else
  is still recorded, including account details.
- **Before sharing numbers in an issue or doc,** share totals, not raw lines. Raw lines can
  include the user's email address and account IDs. Times and branch names can still say something
  about the work.
- **It is safe to delete.** Removing the records loses history but breaks nothing.

### 4.1 Recorded conversation text

Prompts, messages, plans, and responses can hold sensitive text. **Claude's messages can also
quote code, file contents, or secrets that the user never typed.** The text is recorded by
default, and these concerns are handled as follows:

| Concern | Handling |
|---|---|
| It includes a password, key, or other secret | The files are local, git-ignored, and private to the user. **Secrets aren't redacted** [1] |
| It includes personal or client details, or pasted text | Same, and only repos that were set up are recorded. For sensitive work, turn the text off |
| It outlives Claude Code's own copy, which is deleted after 30 days by default | It is kept until the user deletes it. There is no time limit [2] |
| The files are read by other users, backups, or sync tools | File permissions keep other users out. Backups aren't excluded, and the setup says so [3] |
| It is shared along with the numbers | Share totals, not raw lines |

[1] Patterns miss many secrets, so redacting would give false confidence. It would also mean that
prompts aren't recorded in full.
[2] Keeping the text is a benefit: the reasons behind older work stay available.
[3] The records can't be recreated if they are lost, and each backup tool is set up differently.

---

## 5. Rollout

| Step | Add | Done when |
|---|---|---|
| 1. One repo | Session recording, and the switch for conversation text | A session shows up under its branch, with its account details. With the text turned off, none of the text is stored |
| 2. With the first tests and evals | Test and eval records | Each run adds one line with the right commit and branch |
| 3. A second repo | Nothing new | Both work at once, and neither has any of the other's records |
| 4. A published plugin | The public repo, and an install from it | The user sets it up in another repo from the README alone |
| 5. When missed sessions matter | Importing sessions from Claude Code's transcripts | An imported session shows up under its branch, and importing it again adds nothing |

---

## 6. Open questions

None right now. Open questions about how it is built are in
[ARCHITECTURE.md](ARCHITECTURE.md) section 9.

---

## Sources

- [Claude Code monitoring](https://code.claude.com/docs/en/monitoring-usage): the events and
  metrics available, and what they leave out by default.
- [Claude Code hooks](https://code.claude.com/docs/en/hooks): the prompt text, `prompt_id`,
  messages, answers, and interrupts that hooks receive.
