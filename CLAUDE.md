# CLAUDE.md - Dev Telemetry

This file provides guidance to Claude Code when working in this repository.

Dev Telemetry is a Claude Code plugin that records the work of building software. It only logs:
viewing, analysis, and reporting belong in other tools. Any project can adopt it, and it works on
one repo at a time. It is published at https://github.com/bsf5y/dev-telemetry, and is being built
in phases, following `docs/plans/build-plan.md`.

## Stay inside this repo

Treat this repo as the whole project until the user says otherwise.

- **Don't read outside it:** work from these documents, the user's prompts, and public
  documentation. Don't search or open the user's other repos or notes for context, and don't bring
  in their ideas, unless the user asks.
- **Don't change anything outside it** unless the user asks.
- **Don't mention outside items** in these documents, such as the user's other projects or tools.

## Files

- `README.md`: A short introduction for people new to the project: what it is, its status, and
  where to read more.
- `docs/telemetry-background.md`: A survey of existing tools and the gaps they leave. It is
  written as if it came before `SPEC.md`, so don't add references to the spec.
- `SPEC.md`: What Dev Telemetry must do: principles, what to record, and privacy.
- `DESIGN.md`: How it is used: setting it up and recording work.
- `ARCHITECTURE.md`: How it is built: the plugin's layout, settings, hooks, collector, and
  records. If it disagrees with `SPEC.md`, the spec wins.
- `.claude-plugin/`, `hooks/`, `config/`, `scripts/`: The plugin itself. `ARCHITECTURE.md`
  section 2 says what each file is for.
- `skills/setup/SKILL.md`: The instructions Claude follows for `/dev-telemetry:setup`.
- `tests/run`: The tests for the plugin's scripts. `tests/capture` saves what real hooks receive.
- `CHANGELOG.md`: The release notes. Say what to do after updating, such as running setup again.
- `LICENSE`: The MIT license.
- `docs/plans/`: Plans for carrying out the work. `build-plan.md` covers building the plugin.

Keep each concern in its own file, and point to the others instead of repeating them. `SPEC.md`
and `ARCHITECTURE.md` each end with their own open questions.

## Checking the code

Run these before committing a change to the plugin:

- `/bin/bash tests/run`: the tests. On macOS this is `bash` 3.2, the oldest version supported. Add
  a pattern to run only the tests whose names match, such as `'init|record'`.
- `shellcheck scripts/* tests/*`: must print nothing.
- `claude plugin validate .`: must pass. It warns that the plugin won't load this `CLAUDE.md`,
  which is expected, so don't use `--strict`.

If this repo is set up, a full `tests/run` is recorded in `.telemetry/`. To record a session here,
start it with `claude --plugin-dir . --settings .telemetry/export.json`, so that it uses the
plugin's working copy. Don't read the records in `.telemetry/` unless the user asks.

Add a test with every fix, and see it fail first. `PLUGIN=<folder> tests/run` tests another copy
of the plugin, such as an older commit.

## Keeping the documents current

A change isn't complete until the documents match it. Update them in the same commit as the code
or decision that affects them.

| When this changes | Update |
|---|---|
| What is recorded, privacy, principles, or the rollout | `SPEC.md` |
| Setup, commands, warnings, or anything else a user does or sees | `DESIGN.md` |
| Layout, settings, hooks, scripts, or record formats | `ARCHITECTURE.md` |
| Status, requirements, basic steps, or the summary of what is recorded | `README.md` |
| The version, or anything a user has to do after updating | `CHANGELOG.md` |
| The order of the build, or the progress of a phase | `docs/plans/build-plan.md` |
| The files, tooling, or status described here | `CLAUDE.md` |

- **Check all of them:** one change often affects several. Search for the old names, behavior, and
  section numbers, and fix every mention.
- **The spec leads:** if the work needs something `SPEC.md` doesn't allow, ask the user before
  changing the spec. Don't rewrite it to match the code.
- **Close open items:** when something is built, tested, or decided, remove it from the open
  questions and record the result where it belongs. Only call something tested if it was.
- **One copy of the code:** once a code block in `ARCHITECTURE.md` is saved as a file, replace the
  block with a pointer to the file.

## Document formatting

- **No YAML frontmatter.** Start each document with a single `# H1` that names the subject,
  optionally followed by ` - ` and the document's angle.
- **Plain ASCII only:** `-` instead of em or en dashes, straight quotes, `[1]` for footnote
  markers, and words like "section 2" instead of symbols.
- **Wrap at 98 characters:** hard-wrap prose, list items, and blockquotes. Indent list
  continuation lines to the item's text. Headings, table rows, and a single link or URL that can't
  be broken may run longer.
- **Links:** use relative Markdown links between documents, such as `[SPEC.md](SPEC.md)`.
- **Inline conventions:** bold the facts and warnings a reader must not miss. Use tables for
  anything compared across more than two attributes, with footnotes directly below the table. Flag
  time-sensitive status with an italic `*Note:*` line.

These also apply to every document except `README.md` and this file:

- **Opening line:** an italic paragraph right after the H1 that says what the document covers or
  is based on, and ends with the date it was written or reviewed. Give the version or date of
  anything that goes stale, and update the review date when you recheck the content.
- **Sections:** put a `---` rule before each `##` section, and number them (`## 1. Heading`). Use
  `###` for subsections.
- **Sources:** end a researched document with an unnumbered `## Sources` section: a bullet list of
  links, each with what it was used for. Join closely related links with ` | `.

## Git

- **Branches:** don't commit directly to `main` or `dev`. Start a short-lived branch from `dev`,
  named for the change in lowercase words joined by hyphens, such as `refine-project-docs`.
- **When to act:** during long-running development, commit to the working branch without asking
  whenever a piece of work is complete. Otherwise, commit only when the user asks. Always wait to
  be asked before pushing or merging.
- **Before committing:** check `git status` and the diff. Stage files by name rather than with
  `git add -A`, and leave out changes that aren't part of the work.
- **One change per commit:** keep unrelated edits in separate commits. When a change affects more
  than one document, commit them together so they never disagree.
- **Messages:** for every commit except a merge, use
  [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/):
  `type(scope): description`, such as `docs(spec): clarify the privacy rules`. The scope is
  optional. Use `feat`, `fix`, `docs`, `refactor`, `test`, `build`, `ci`, or `chore`, and mark a
  breaking change with `!` before the colon. Start the description with a lowercase imperative
  verb.
- **Message length:** keep the whole subject line to 80 characters, and wrap the body at 98. Use
  the body to say why when the subject doesn't make that clear.
- **Merging:** merge a finished branch into `dev` with `git merge --no-ff`, so there is always a
  merge commit.
- **Merge commit subject:** use Git's default merge message. Let Git write it instead of passing
  your own with `-m` or `-F`, then add the body below it.
- **Merge commit body:** review everything the branch changed, so that the merge can be understood
  without reading its commits. Work from the full diff and log against `dev`, not from memory:
  - Start with the branch name, the number of commits, and what kind of files changed.
  - Group the changes by topic, not by commit, under short plain headings with bullets. Give the
    reason for each change, and describe the end result, not steps that were later undone.
  - Point out any earlier decision or rule that the branch reverses.
  - Say what was tested and how, and what wasn't.
  - End with what is still open or undecided.
- **History:** don't amend or rebase pushed commits, force-push, or discard uncommitted work
  unless the user asks.
- **Never commit** secrets, machine-specific settings, or recorded telemetry data.
