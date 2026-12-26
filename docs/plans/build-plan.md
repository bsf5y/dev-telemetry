# Dev Telemetry - Build Plan

*The order in which to build the plugin, and how to tell when each part is done. What it must do
is in [SPEC.md](../../SPEC.md), and how it is built is in
[ARCHITECTURE.md](../../ARCHITECTURE.md). Based on running the documented script on macOS with
Claude Code 2.1.358, and on the Claude Code docs. Written December 26, 2026.*

---

## 1. Where things stand

The code blocks in `ARCHITECTURE.md` were extracted and run in a throwaway repo, with made-up hook
input. Setup, hook records, test records, and the missing settings warning all worked. The
collector wasn't run, because `otelcol-contrib` isn't installed on this machine.

**Three problems turned up,** all fixed in phase 1:

| Problem | Evidence | Fix in |
|---|---|---|
| **Records written at the same moment corrupt each other** | With 40 writers at once, 2 of 120 lines were broken at 5 KB, 86 at 20 KB, and 119 at 200 KB. None were at 3 KB or less | Phase 1 |
| `.telemetry/bin/dev-telemetry` doesn't exist until the next session starts, though `DESIGN.md` tells the user to run it after setup | `bin/` was empty after `init` | Phase 1 |
| `record` silently drops an argument that isn't `key=value` | `bad` left no trace in the record or on screen | Phase 1 |

The first one matters most. Prompts and plans can easily pass 5 KB, and several sessions or
worktrees share one `context.jsonl`. It also answers the question in `ARCHITECTURE.md` section 9
about two hooks writing at once.

**The biggest unknown is what the hooks really receive.** Much of the script has only seen made-up
input, and the parts of the hooks docs that could be read didn't settle it. Phase 2 captures real
input before more is built on those guesses.

---

## 2. Phases

Each phase ends in something that works. Phases 1 to 4 follow the rollout in `SPEC.md` section 5.

| Phase | Result | Rollout step | Needs the user |
|---|---|---|---|
| 1. Files and tests | The plugin's files exist, with the known problems fixed and tests passing | - | Install `shellcheck` |
| 2. Real sessions | Every hook record is confirmed against real input | 1 | Install `otelcol-contrib`, with `scripts/install-collector`; take part in interactive sessions |
| 3. Setup skill | `/dev-telemetry:setup` works, and this repo records its own build | 1, 2 | Run the skill |
| 4. Two repos and Linux | Repos stay apart, and the script and collector work on Linux | 3 | - |
| 5. Publishing | The user installs it from the README alone | 4 | Follow the README in another repo (done) |
| 6. Import | Missed sessions are added from transcripts | 5 | - |

---

## 3. Phase 1: files and tests

**Done December 26, 2026,** on macOS. All 26 tests pass, and `shellcheck` is clean. Notes:

- **The tests found a fourth problem,** now fixed: a question that hadn't been answered yet was
  also recorded in `answers`, with a null answer.
- **Records are added in a single `dd` write,** not under a lock. The tests also pass on Debian
  13, including the one for long records written at once.
- **`claude plugin validate` passes, but not with `--strict`.** Its only warning is that a plugin
  doesn't load a `CLAUDE.md` at its root. That file is for working on this repo, so it stays.
- **Added afterwards:** the hooks restart a stopped collector at each prompt. This, and dropping
  another project's records, worked with the real collector on macOS and Debian 13.
- **Not covered:** the tests use a stand-in for the collector and made-up hook input. Phase 2 uses
  the real ones.

1. **Save each code block as its file,** and replace the block with a pointer in the same commit:
   `config/export.json`, `config/collector.yaml`, `hooks/hooks.json`, and `scripts/dev-telemetry`.
2. **Write `.claude-plugin/plugin.json` and `marketplace.json`.** Set `version` to `0.1.0`, and
   set `engines` to `{"claude-code": ">=2.1.335"}`, the first version with the `Interrupt` hook.
3. **Add `tests/run`,** a plain `bash` script that needs only what the plugin needs. It runs in
   temporary repos and never touches a real `.telemetry/`.
4. **Fix the three problems in section 1,** each with a test that fails first:
   - Build the whole line, then append it as one write or under a lock. Both a `mkdir` lock and a
     single `dd` write had no broken lines in 120 at every size tried, up to 200 KB. `printf` from
     a variable still broke some. Prefer the single write if it also holds on Linux. A lock has to
     recover when its owner is killed by a hook timeout.
   - Make `init` copy the script to `.telemetry/bin/`.
   - Warn about a bad argument, and still write the rest of the record.

**The tests cover:**

- `init`: new, repeated, `--no-text`, `--text`, and `--new-port`. The ID and added labels survive.
- Each of the ten hook events, with the text on and off. **With it off, none of the text appears
  anywhere in `.telemetry/`.**
- Nothing is written when the repo isn't set up, or when git doesn't ignore the folder.
- Worktrees share one folder, and another repo's branch and commit are never recorded.
- `record`: number and text rules, `dirty`, and added fields.
- Failures: no `jq`, a folder that can't be written, and malformed input. The script always exits
  with 0, warns once, and prints nothing else.
- Records and the folder are readable only by the user.
- Many large records written at once.

**Done when:** `tests/run` passes with the `bash` 3.2 that comes with macOS, `shellcheck` is
clean, and `claude plugin validate .` passes.

---

## 4. Phase 2: real sessions

**Done December 26, 2026,** on macOS. Every hook record matched the real input, and no guess in
the script was wrong. Notes:

- **All 33 pieces of text shown in the main session were recorded,** and all 8 final replies could
  be rebuilt from them. None of the text reached the export.
- **One bug turned up along the way,** now fixed: `stop` and `init`, run by their full path from
  another folder, acted on that folder's repo or did nothing.
- **Two gaps turned up,** and the user decided how to handle them. Comments typed when approving a
  call will come from the import script, in phase 6. Sandboxed commands in a worktree stay unable
  to record, for safety.
- **An interrupt needed two presses of Esc,** with or without the plugin. Claude Code's Vim keys
  were on, so the first press only left insert mode.
- **Not covered:** `OTEL_*` settings in a person's own settings file. The rest of what is untested
  is in `ARCHITECTURE.md` section 9.

**Capture first, then correct.** Load a small temporary logging plugin with `--plugin-dir` in a
throwaway repo, and save the raw input of every hook. `tests/capture` sets this up. Use made-up
prompts only, because the raw input holds content that the plugin must never keep. Then turn the
useful cases into test inputs, with personal details removed.

**Sessions to run,** some of which need a person at the keyboard:

| Do this | To settle |
|---|---|
| Answer a dialog, and dismiss another | Whether both hooks run for `AskUserQuestion`, and where the answers are |
| Approve a plan, and reject one with a comment | Whether `PermissionRequest` runs for `ExitPlanMode`, and what `PostToolBatch` holds |
| Reject a tool call with a comment, and approve one with a comment | Whether the typed text arrives, and how a rejection is worded |
| Send a prompt in the middle of a turn | Whether the hook runs, and with which `prompt_id` |
| Interrupt a turn | The real values of `source`, `reason`, and `via` |
| Get long replies, use a subagent, and exit right after a reply | Whether display stays smooth, subagents are included, and pieces are lost |
| Start without the settings, then resume with them and `--continue` | Whether the warning is easy to see, and recording resumes |
| Run a test command in the sandbox, from a worktree | Whether it can write to `.telemetry/` |

**Fallbacks if a guess is wrong:**

- **Plans:** the docs list the plan in `PreToolUse` input for `ExitPlanMode`. Use a hook with no
  matcher, because naming `ExitPlanMode` in one breaks the `/plan` sidebar.
- **Lost message pieces:** the docs say `claude -p` ends background hooks that are still running
  when it exits. `reply` still holds the final message. If more is lost, weigh the delay of
  running this hook in the foreground.
- **Something no hook provides:** ask the user before changing `SPEC.md`.

**Then check the collector:** every exported record carries the ID, records without it are
dropped, session IDs and `delta` metrics are present, and existing `OTEL_*` settings are
overridden. Check that it survives the end of the session and that `stop` ends it.

**Done when:** rollout step 1 passes, and each question above is answered in `ARCHITECTURE.md`.

---

## 5. Phase 3: setup skill

**Done December 26, 2026,** on macOS. It was tested in throwaway repos: a new clone, one that was
set up already, one without the collector, and one where nobody could answer the question. The
user then ran it in this repo and answered its question in the dialog, and records are being
written. A full `tests/run` here added one line, with the right commit and branch.

1. **Write `skills/setup/SKILL.md`** with `disable-model-invocation: true`, so that only the user
   can start it. It checks for the needed programs, asks about the conversation text with the
   warnings from `SPEC.md` section 4.1, runs `init`, and shows the start command.
2. **Call the script through `${CLAUDE_PLUGIN_ROOT}`** in the skill's text. Claude Code fills it
   in there, but doesn't set it for the commands that Claude runs.
3. **Try it** on a new clone, on one that is already set up, with a program missing, and with the
   text turned down.
4. **Set up this repo with it,** and make `tests/run` call `dev-telemetry record`. The rest of the
   build then tests the plugin on real work.

The build's sessions before this weren't recorded. Phase 6 can recover them only while their
transcripts exist, which is **30 days by default**.

**Done when:** a new clone is recording after only the skill and the start command, and each test
run here adds one line with the right commit and branch, as rollout step 2 asks. Eval records are
covered by the script's tests, since this repo has no evals.

---

## 6. Phase 4: two repos and Linux

**Done December 26, 2026,** on macOS and in a Debian 13 container. The script needed no changes
beyond a comment for `shellcheck`. Notes:

- **Neither repo held any of the other's records,** in real sessions run at once on their own
  ports, and in sessions run one after the other on a shared port. The second repo was warned, and
  recorded its tokens again after `init --new-port`.
- **If two repos on one port start at the same moment,** the one that loses gets no warning at the
  start. It is warned at its first prompt, before any tokens are used.
- **A session can start right after `stop`.** The collector came back in all 5 tries.
- **After an update,** setup kept the port, ID, and an added label. The new collector settings
  applied after `stop` and a new session.
- **Not covered:** a real Claude Code session on Linux. Linux was tested with made-up hook input
  and records sent to the real collector.

- **Two repos at once,** with their own ports, and then forced onto the same port. Neither may
  hold any of the other's records.
- **Port problems:** another program on the port, `init --new-port`, and an old collector.
- **Linux, in a container:** done early, in phase 1. Run it again after later changes. It doesn't
  cover a real Claude Code session on Linux, so say so in the README unless one is run.
- **Updates:** change the export and collector settings, then follow the steps in `DESIGN.md`.

**Done when:** rollout step 3 passes, and the Linux run is clean.

---

## 7. Phases 5 and 6: publishing and import

**Phase 5 was done December 26, 2026.** Version 0.1.0 is published at
[bsf5y/dev-telemetry](https://github.com/bsf5y/dev-telemetry). Installing it from GitHub worked,
and so did an update and an uninstall from a local copy of the marketplace. These ran in a
temporary Claude Code config folder, so the user's settings weren't touched. The user then
installed it in another repo, and confirmed that it records there. An update from GitHub
worked too, when 0.2.0 was released. **Not covered:** an install by someone new to the project.

1. Rewrite the README around the real install steps, and add release notes.
2. Test the marketplace install, an update, and an uninstall. **This changes the user's own Claude
   Code settings,** so ask first. Earlier phases use `--plugin-dir`, which doesn't.
3. The user follows the README, without help, in another repo. They are the only user for now, so
   nobody new to the project has tried it. That completes rollout step 4.

**Phase 6 was done December 26, 2026,** on macOS, with the tests also run on Debian 13. The user
approved the format of `imported.jsonl` first. Notes:

- **An import matched the export** in every request, token count, and tool call, for sessions with
  parallel and failed calls, a subagent, and a branch switch. Importing again changed nothing.
- **Questions, plans, rejections, interrupts, prompts sent in the middle of a turn, and comments
  typed when approving a call** were recovered from the real transcripts of phase 2.
- **Forks turned out to repeat records.** A forked session copies the earlier requests under a new
  session ID, and changes their branch. The script leaves the copies out.
- **This repo's early sessions were imported:** 10 sessions from before or during the setup, with
  208 requests and 210 tool calls. Each was counted once, and all have a branch and a prompt.
- **The user updated another repo to 0.2.0 from GitHub,** and confirmed that `import` and
  `import --all` work there.
- **Not covered:** compacted sessions.

---

## 8. Decisions for the user

All made on December 26, 2026:

| Decision | Answer |
|---|---|
| Where is the plugin published, and is it public? | A public GitHub repo, `bsf5y/dev-telemetry` |
| Which license? | MIT |
| Who tries the install? | The user, who is the only one for now |

---

## 9. Working rules

- **Work on the `build-plugin` branch,** with a commit for each finished piece. Offer a merge into
  `dev` at the end of each phase.
- **Update the documents in the same commit** as the code. Phase 1 also changes the status in
  `README.md` and adds the test commands to `CLAUDE.md`.
- **Watch the cost of the hooks.** A hook call takes about 55 ms now, and some run after every
  batch of tool calls. Measure again after each change to that path.
- **Keep this plan current:** mark a phase done when its check passes, and note anything skipped.

---

## Sources

- [Claude Code hooks](https://code.claude.com/docs/en/hooks): hook events and inputs,
  `ExitPlanMode` fields, and what happens to background hooks at exit.
- [Plugin manifest](https://code.claude.com/docs/en/plugins-reference): `engines` and
  `claude plugin validate`.
- [Skills](https://code.claude.com/docs/en/skills): `disable-model-invocation` and
  `${CLAUDE_PLUGIN_ROOT}` in a skill's text.
