# Dev Telemetry - Measuring the Work of Building Software with Claude Code

*What Dev Telemetry must do. How it is used is in [DESIGN.md](DESIGN.md), and how it is built is
in [ARCHITECTURE.md](ARCHITECTURE.md). Based on the Claude Code
[monitoring](https://code.claude.com/docs/en/monitoring-usage) and
[hooks](https://code.claude.com/docs/en/hooks) docs. Reviewed December 25, 2026.*

---

## 1. Purpose and principles

Dev Telemetry is a Claude Code plugin that records the sessions, tests, and evals that build a
project. Its main question is what each piece of work costs, and whether it holds up. Any project
can adopt it, and it works on one repo at a time: each repo has its own setup and its own records.
It covers the work of building a project, not how the finished program behaves when it runs. A
project that needs runtime telemetry plans that separately.

Principles:

- **Record, don't infer.** Dev Telemetry logs what happened. It doesn't interpret it, classify it,
  or draw conclusions. Its job is to record enough for downstream tools to do that. The queries in
  the other documents only count and add up what was recorded.
- **Start from a question.** Record something only if an answer, here or in a downstream tool,
  would change a prompt, a model, or how the work is done. Section 2 lists the questions.
- **Plain text first.** Records are JSON lines that can be queried directly.
- **Everything stays on this machine.** Nothing here sends data to a hosted service.
- **Record every user prompt, in full.** Prompts are critical to understanding why things
  happened. Claude Code already keeps them in its own history, so this adds a copy, not a new kind
  of data. Section 4 covers the security concerns.
- **Leave out other content.** No model output, tool input or output, or file contents. Other
  records hold IDs, counts, times, versions, and error types.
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
  collector, it is never stored.
- **Setup never edits personal settings.** It may recommend a change, and says what else that
  change affects. It doesn't start anything that serves other projects.
- **Only the plugin is shared.** Projects don't keep their own copies of its code in git, so
  updating the plugin updates them all.
- **Contributors without the plugin aren't affected.** The project's commands work the same for
  them, and in CI.
- **An existing telemetry setup is never changed.**

**Out of scope for now:** sending telemetry to a common collector, or combining several projects.
That may come later, as an addition or a separate plugin.

---

## 2. What to measure

| Question | Measure | What it can change |
|---|---|---|
| What did a feature cost? | Tokens, active time, and sessions per work item | How work is split up |
| Is context used well? | Share of input read from cache; tokens per request | Session length, size of the docs |
| Which tools fail or stall? | Failure rate and time per tool | Permissions, scripts, instructions |
| Is the code healthy? | Test pass rate and duration per commit | Where to fix first |
| Do agents get better? | Eval agreement and tokens per agent version | Whether to keep a prompt or model change |
| How did the work reach its goal? | Change flow: the record that downstream tools need to work this out (section 2.1) | How work is briefed and steered |

**Don't set targets for lines of code or commit counts.** They show activity, not progress.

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
| Why did the user ask for each step or change of direction? | The same prompts, with their times and session |
| How did the user's input shape the result? | Which requests and tool calls each prompt set off, and which tool calls were accepted or rejected |
| Which prompts led to which commit? | Commits, with their time, session, and branch |

**What Claude Code provides:** a plugin's hooks receive each prompt in full, with a `prompt_id`.
The telemetry export puts the same ID on the requests and tool calls that the prompt set off, and
its `tool_decision` events show whether a tool call was accepted or rejected. The hooks can also
note the branch and commit after each command, which ties a commit to its prompt.

**What is missing:** what the user was replying to. A prompt such as "yes, do that" means little
without it. Section 6 covers this.

---

## 3. What to record

| Record | Must include |
|---|---|
| Session activity | Work item, session, time, and active time |
| User prompts | Full text, time, session, and the requests and tool calls each one set off |
| Model requests | Model, tokens (input, output, cache read, and cache write), estimated cost, and duration |
| Tool calls | Tool name, whether it succeeded, duration, and whether it was accepted or rejected |
| Commits | Hash, time, session, branch, and the prompt that led to it |
| Test runs | Time, commit, branch, passed, failed, and skipped counts, and duration |
| Eval runs | Time, commit, agent and its version, model, cases, how many agreed, and tokens |

- **Every record can be tied to a work item.** A work item is one feature or fix, on its own git
  branch. This still works when the branch changes during a session.
- **Records carry a format version,** so that old ones stay readable as the plugin changes.
- **Test and eval records say when their commit isn't exact,** because the repo had uncommitted
  changes.
- **Sessions that weren't recorded live can be added later,** as far as Claude Code's own
  transcripts allow. No session is counted twice.
- **Account details are removed** before anything is stored.
- **Projects can add their own fields** to test and eval records.

---

## 4. Privacy and security

- **Never commit telemetry.** Records stay in the repo's folder, which git must ignore. This
  matters most in a public repo. If git doesn't ignore it, nothing is recorded.
- **Only the user's account can read the records.**
- **Record no content except user prompts.** If a one-off debugging session needs more, remove
  that session's records afterwards.
- **Before sharing numbers in an issue or doc,** share totals, not raw lines. Times and branch
  names can still say something about the work.
- **It is safe to delete.** Removing the records loses history but breaks nothing.

### 4.1 Recorded prompts

Prompts can hold sensitive text. These concerns are handled here, not by leaving prompts out:

| Concern | Handling now | Still open |
|---|---|---|
| A prompt includes a password, key, or other secret | The files are local, git-ignored, and private to the user | Whether to redact known secret patterns before writing |
| A prompt includes personal or client details, or pasted text | Same, and only repos that were set up are recorded | Whether a repo can be set up without recording prompts |
| Prompts outlive Claude Code's own copy, which it deletes after 30 days by default | Delete `.telemetry/` when it is no longer needed | How long to keep prompts |
| The files are read by other users, backups, or sync tools | File permissions keep other users out | Whether to exclude the records from backups |
| Prompts are shared along with the numbers | Share totals, not raw lines | None |

Keeping prompts for longer than Claude Code does is also a benefit: the reasons behind older work
stay available.

---

## 5. Rollout

| Step | Add | Done when |
|---|---|---|
| 1. One repo | Session recording | A session shows up under its branch, with no email address in the files |
| 2. With the first tests and evals | Test and eval records | Each run adds one line with the right commit and branch |
| 3. A second repo | Nothing new | Both work at once, and neither has any of the other's records |
| 4. Another person | A published plugin | Someone else sets it up from the README alone |

---

## 6. Open questions

- **Context for short prompts:** should Claude's replies be recorded too, so that a downstream
  tool can tell what the user was answering? Section 1 leaves them out for now. A `message.uuid`
  on most prompts points to Claude Code's own transcript, but only until that is deleted.
- **Securing recorded prompts:** which of the open items in section 4.1 are worth doing, and which
  come before the first recorded session?

---

## Sources

- [Claude Code monitoring](https://code.claude.com/docs/en/monitoring-usage): the events and
  metrics available, and what they leave out by default.
- [Claude Code hooks](https://code.claude.com/docs/en/hooks): the prompt text and `prompt_id` that
  hooks receive.
