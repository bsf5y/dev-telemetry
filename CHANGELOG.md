# Dev Telemetry - Release Notes

*What changed in each version, and what to do after updating. Written December 26, 2026.*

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
- Can't yet import sessions that weren't recorded.
