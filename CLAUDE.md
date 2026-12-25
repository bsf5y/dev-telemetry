# CLAUDE.md - Dev Telemetry

This file provides guidance to Claude Code when working in this repository.

Dev Telemetry is a Claude Code plugin that records the work of building software. It only logs:
viewing, analysis, and reporting belong in other tools. Any project can adopt it, and it works on
one repo at a time. This repo holds only planning documents so far. There is no code yet, and no
build, lint, or test tooling.

## Stay inside this repo

Treat this repo as the whole project until the user says otherwise.

- **Don't read outside it:** work from these documents, the user's prompts, and public
  documentation. Don't search or open the user's other repos or notes for context, and don't bring
  in their ideas, unless the user asks.
- **Don't change anything outside it** unless the user asks.
- **Don't mention outside items** in these documents, such as the user's other projects or tools.

## Files

- `README.md`: A short introduction for people new to the project: what it is, its status, and
  where to read more. Update it when the status or the basic steps change.
- `docs/telemetry-background.md`: A survey of existing tools and the gaps they leave. It is
  written as if it came before `SPEC.md`, so don't add references to the spec.
- `SPEC.md`: What Dev Telemetry must do: principles, what to record, and privacy.
- `DESIGN.md`: How it is used: setting it up and recording work.
- `ARCHITECTURE.md`: How it is built: the plugin's layout, settings, hooks, collector, and
  records. If it disagrees with `SPEC.md`, the spec wins.

Keep each concern in its own file, and point to the others instead of repeating them. `SPEC.md`
and `ARCHITECTURE.md` each end with their own open questions.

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
- **Messages:** use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/):
  `type(scope): description`, such as `docs(spec): clarify the privacy rules`. The scope is
  optional. Use `feat`, `fix`, `docs`, `refactor`, `test`, `build`, `ci`, or `chore`, and mark a
  breaking change with `!` before the colon. Start the description with a lowercase imperative
  verb.
- **Message length:** keep the whole subject line to 80 characters, and wrap the body at 98. Use
  the body to say why when the subject doesn't make that clear.
- **History:** don't amend or rebase pushed commits, force-push, or discard uncommitted work
  unless the user asks.
- **Never commit** secrets, machine-specific settings, or recorded telemetry data.
