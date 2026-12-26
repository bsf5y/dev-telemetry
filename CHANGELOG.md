# Dev Telemetry - Release Notes

*What changed in each version, and what to do after updating. Written December 26, 2026.*

---

## 0.2.0

- Adds `dev-telemetry import`, which adds requests, tool calls, and conversation text that weren't
  recorded, from Claude Code's own transcripts. By itself, it only lists what is missing.
- Records comments typed when approving a tool call, when their session is imported.

After updating, start a new session, which installs the new command in `.telemetry/bin/`. You
don't need to run setup again or stop the collector.

---

## 0.1.0

The first release.

- Records sessions, prompts, Claude's messages, plans, answers, branches, commits, and interrupts
  with hooks, and tokens, tool calls, and active time with a local OpenTelemetry collector.
- Adds `/dev-telemetry:setup`, which sets up one clone and asks whether to record the conversation
  text.
- Adds `dev-telemetry record`, for a project's own test and eval commands.
- Tested on macOS. On Linux, the script and collector were tested, but not a real Claude Code
  session.
- Can't import sessions that weren't recorded.
