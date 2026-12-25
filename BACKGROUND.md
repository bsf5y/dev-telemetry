# Build-Time Telemetry - Off-the-Shelf Options

*Based on the Claude Code [monitoring](https://code.claude.com/docs/en/monitoring-usage) docs and
each tool's own docs or README, linked under Sources. Versions and licenses are as of the review
date. Nothing here was installed or tested. Reviewed December 25, 2026.*

---

## 1. Overview

**Build-time telemetry** measures the work of building software: the Claude Code sessions, tests,
and evals. It doesn't cover how the finished program behaves when it runs. This note surveys what
already exists, to help decide what to adopt and what, if anything, to build.

**The short answer:** no single tool found here covers all of it. **AI Observer is the closest
fit** for session data. Tests and evals need separate tools or small scripts, and linking all
three to a piece of work is left to the user.

The options fall into six groups:

| Group | Answers | Examples |
|---|---|---|
| Built into Claude Code | What did this session use? | `/usage`, `/insights`, OpenTelemetry export |
| Local usage tools | What did sessions cost, by day or project? | ccusage, AI Observer |
| Observability backends | What happened over time, on dashboards? | SigNoz, Grafana |
| Agent tracing platforms | What did the agent do, step by step? | Langfuse, LangSmith, Phoenix |
| Git attribution | Which session wrote this commit? | Git AI, Entire |
| Engineering analytics | Does AI use speed up a team? | Dash0, Jellyfish, DX |

Test reporting and eval tools are a separate need, covered in section 6.

### Questions to answer

- What did a feature or fix cost, in tokens and time?
- Is the prompt cache being used well?
- Which tools fail or take too long?
- Are the tests healthy, and which change broke them?
- Did a prompt or model change make an agent better?

### What a good fit looks like

This survey assumes one developer, working on one machine, whose code and prompts may be private:

- **Local:** nothing has to be sent to a hosted service.
- **No content:** prompts, model output, and file contents can be left out.
- **Tied to the work:** results can be grouped by git branch or commit.
- **Open data:** records can be queried directly, not only seen on a dashboard.
- **Light:** little to install and keep running.

---

## 2. Built into Claude Code

| Feature | What it gives | Limits |
|---|---|---|
| `/usage` | Tokens and estimated cost for the session, and plan usage | A view, not a record to query |
| `/insights` | A local HTML report on recent sessions | A model-written analysis that uses tokens |
| OpenTelemetry export | Metrics and events for tokens, cost, tools, commits, and active time | Needs somewhere to send them |
| Analytics dashboard | Usage, and pull requests written with Claude Code | Organizations only: Team, Enterprise, or API |

**The OpenTelemetry export is the base for most other options.** It is off by default, and leaves
out prompts and tool input unless they are turned on. Three details matter when choosing a tool:

- **Labels:** `OTEL_RESOURCE_ATTRIBUTES` adds custom labels to every record. The docs list no
  attribute that puts the current branch on every record, so grouping by branch means setting a
  label when each session starts.
- **Repository:** `OTEL_METRICS_INCLUDE_REPOSITORY=true` labels each record with its repository,
  which helps when several projects share a backend. It needs Claude Code 2.1.269 or later and an
  `origin` remote.
- **Commits:** `OTEL_LOG_TOOL_DETAILS=1` adds the commit hash and branch to the event for each
  successful `git commit`. **It also records Bash commands and tool input,** so it conflicts with
  leaving content out, unless something strips them on the way.

---

## 3. Local usage tools and backends

| Tool | License | Runs as | Branch grouping | Storage |
|---|---|---|---|---|
| [ccusage](https://github.com/ccusage/ccusage) | MIT | A command, no setup | No, by project and session | None, reads transcripts |
| [AI Observer](https://github.com/tobilg/ai-observer) | MIT | One binary or container | Yes [1] | DuckDB |
| [SigNoz](https://signoz.io/docs/claude-code-monitoring/) | Mixed [2] | Self-hosted server or cloud | By label | Its own database |
| [claude-code-otel](https://github.com/ColeMurray/claude-code-otel) | MIT | Docker: collector, Prometheus, Loki, Grafana | By label | Prometheus and Loki |
| [Grafana Cloud](https://grafana.com/docs/grafana-cloud/monitor-infrastructure/integrations/integration-reference/integration-claude-code/) | Hosted | Cloud service | By label | Hosted |

[1] Imported sessions get the first branch recorded in the session. Live sessions would need a
custom label.
[2] GitHub doesn't report a single standard license. Check the repo before relying on it.

"By label" means the backend should be able to group by a custom branch label, because Claude Code
puts custom labels on every record. The prebuilt dashboards may not use it.

### ccusage

The quickest way to see tokens and estimated cost by day, week, month, session, or project. It
reads the transcripts Claude Code already keeps, so it also covers past sessions, and it can
output JSON. It doesn't report tool failures or active time. It sends a small daily usage ping,
without log data, unless you run `ccusage telemetry disable`.

### AI Observer

A local dashboard built for coding agents. It accepts Claude Code's OpenTelemetry export and
stores it in a DuckDB file. It can also import or watch transcripts, and it can export to Parquet.

- **Import and watch store conversation content.** Sending only OpenTelemetry data, with the
  `OTEL_LOG_*` content switches off, should avoid that.
- **It keeps account details by default.** `AI_OBSERVER_REDACT=all` replaces email addresses with
  a short hash, but its docs don't list account or organization IDs. To remove those too, put
  an OpenTelemetry Collector in front of it.
- **It is a small project:** about 310 GitHub stars, with version 0.8.0 released in November 2026.

### SigNoz and Grafana

Both are capable, with ready-made Claude Code dashboards, but they are heavy for one developer.
They make sense if one is already running.

- **claude-code-otel looks unmaintained:** its last commit was in June 2025.
- **Grafana Cloud needs cumulative metrics.** Its setup sets
  `OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE=cumulative`, while Claude Code defaults to
  `delta`. The choice changes how totals are worked out: `delta` values are added up, and
  `cumulative` values are not.

---

## 4. Agent tracing platforms

These show each prompt, model call, and tool call as a trace. They are good for debugging how an
agent behaved, but **recording content is their purpose, so they are a poor fit for private
work**.

| Tool | License | Hosting | Claude Code support |
|---|---|---|---|
| [Langfuse](https://langfuse.com/integrations/developer-tools/claude-code) | Mostly MIT [3] | Cloud, or self-hosted with PostgreSQL, ClickHouse, Redis, and object storage | Official plugin |
| [LangSmith](https://docs.langchain.com/langsmith/trace-claude-code) | Commercial | Cloud by default; the server address can be changed | Official plugin |
| [Phoenix](https://github.com/Arize-ai/phoenix) | Elastic License 2.0 | One local container with SQLite or PostgreSQL | Documented integration |

[3] The core is reported to be MIT, with some parts under other terms.

- **Phoenix is the lightest to run locally,** and it also handles evals. Its license allows free
  self-hosting, but it isn't an OSI-approved open source license.
- **LangSmith's docs warn that a cloned repo can turn tracing on** and send conversations to
  someone else's server. Check a repo's settings files before trusting it.

---

## 5. Git attribution and engineering analytics

### Git attribution

These link agent sessions to commits. That makes the commit a natural key for joining cost, tests,
and evals.

| Tool | License | What it records | Where it goes |
|---|---|---|---|
| [Git AI](https://github.com/git-ai-project/git-ai) | Apache 2.0 | Which agent, model, and session wrote each line | Git notes, with sessions stored outside git |
| [Entire](https://github.com/entireio/cli) | MIT (the CLI) | Prompts, transcript, and files touched for each commit | Checkpoint refs in the git repo |

- **Entire pushes transcripts to the git remote by default.** In a public repo, anyone can read
  them. Uploads can be turned off or sent to a private repo.
- **Git AI lists "tokens and cost per commit and PR" as supported,** which would show
  what a feature cost. The README also describes tying spend to pull requests as part of its
  teams version, so check what the free command includes.
- **Git AI syncs its notes with the remote,** and sends error and performance data to its
  maintainers unless `telemetry_oss` is set to `off`.

### Engineering analytics

These join agent data to pull requests for a whole team. They are hosted products aimed at
managers, so they are a poor fit for one developer working locally.

- **[Dash0 AI SDLC Insights](https://www.dash0.com/docs/dash0/darkplane/insights)** reports what a
  merged, agent-assisted pull request costs. It launched in September 2026, uses an open source
  plugin, and can strip content before sending. Pricing is by data volume.
- **[Jellyfish](https://jellyfish.co/library/tools-to-measure-ai-developer-productivity/), DX,
  Faros, and LinearB** compare AI use with delivery speed and cost. This is based on search
  results and vendor pages only, and wasn't checked in detail.

---

## 6. Tests and evals

None of the session tools above is a test-history tool, so this part needs its own choice.

| Tool | For | License | Keeps history | Local |
|---|---|---|---|---|
| [Allure Report 3](https://allurereport.org/docs/v3/configure/) | Tests | Apache 2.0 | Yes, in a JSON lines file | Yes |
| [Trunk Flaky Tests](https://docs.trunk.io/flaky-tests/get-started/frameworks/vitest) | Tests | Commercial | Yes | No, uploads from CI |
| [Datadog Test Optimization](https://docs.datadoghq.com/tests/) | Tests | Commercial | Yes | No |
| [Inspect](https://inspect.aisi.org.uk/eval-logs.html) | Evals | MIT | Yes, one log file per eval | Yes |
| [Promptfoo](https://github.com/promptfoo/promptfoo) | Evals | MIT | Yes | Yes |
| [Phoenix](https://github.com/Arize-ai/phoenix) | Evals | Elastic License 2.0 | Yes | Yes |

- **Allure is the best fit for tests.** It has a Vitest adapter, flaky test detection, and pass or
  fail limits. Whether its history file holds the commit and branch wasn't checked.
- **Inspect and Promptfoo run evals as well as record them.** They are worth adopting for the eval
  runner, not just for telemetry. Their logs can hold full prompts and output, so keep them out of
  git.
- **Promptfoo is now part of OpenAI.** Its README says that it stays open source. It also collects
  usage data unless `PROMPTFOO_DISABLE_TELEMETRY=1` is set.

---

## 7. What this means

| Question | Best existing option | Gap |
|---|---|---|
| What did a feature cost? | AI Observer | A branch label has to be set for each session |
| Is the cache used well? | AI Observer or ccusage | None found |
| Which tools fail or stall? | AI Observer | Whether its views break this down by tool wasn't checked |
| Are the tests healthy? | Allure | Linking each run to a commit and branch |
| Did an agent get better? | Inspect or Promptfoo | Linking each run to a commit and agent version |

**The main gap is the link between them.** Each tool keeps its own records, and none was found
that joins sessions, tests, and evals to the same piece of work. Any solution needs a shared key,
such as the commit or branch, and a way to put it on every record.

### Options

1. **ccusage only.** Almost no setup, but it answers only the cost and cache questions, by project
   and session.
2. **AI Observer, with a branch label (recommended to try first).** It covers most of the session
   questions locally, with a dashboard. The costs are relying on a small project, handling account
   IDs, and still needing something for tests and evals.
3. **Build a small one.** Send Claude Code's export through an OpenTelemetry Collector to local
   files, and query those. This gives full control over what is stored and how it is linked, but
   there is more to write and maintain, and no dashboard.
4. **A full platform,** such as SigNoz or Langfuse. Worth it only for a team, or if one is already
   running.

**Suggested next step:** run ccusage now for a baseline, since it needs no setup. Then try AI
Observer on one feature and compare its token totals with ccusage. Build something only for the
gaps that remain.

---

## 8. Open questions

- **AI Observer grouping:** do its dashboards group by a custom label, or does that take direct
  queries on the DuckDB file? Can the file be queried while the server is running?
- **Account IDs:** is `AI_OBSERVER_REDACT=all` enough, or is a collector needed in front?
- **Git AI:** does the free version report tokens and cost per commit? If it does, a branch label
  may not be needed.
- **Tests and evals:** can Allure, Inspect, and Promptfoo store the commit and branch with each
  run, or is a small script that writes one line per run simpler?
- **Shared key:** should work be tracked by branch, by commit, or by both?

---

## Sources

- [Claude Code monitoring](https://code.claude.com/docs/en/monitoring-usage): export settings,
  repository and commit attributes, and metric defaults.
- [Claude Code costs](https://code.claude.com/docs/en/costs) |
  [analytics](https://code.claude.com/docs/en/analytics): `/usage`, `/insights`, and which plans
  have the dashboard.
- [ccusage README](https://github.com/ccusage/ccusage): reports, options, and its usage ping.
- [AI Observer README](https://github.com/tobilg/ai-observer) |
  [import](https://github.com/tobilg/ai-observer/blob/main/docs/import.md) |
  [redaction](https://github.com/tobilg/ai-observer/blob/main/docs/redaction.md): ports, storage,
  branch attribution, and what is redacted.
- [SigNoz guide](https://signoz.io/docs/claude-code-monitoring/) |
  [claude-code-otel](https://github.com/ColeMurray/claude-code-otel) |
  [Grafana Cloud integration](https://grafana.com/docs/grafana-cloud/monitor-infrastructure/integrations/integration-reference/integration-claude-code/):
  hosting and setup.
- [Langfuse integration](https://langfuse.com/integrations/developer-tools/claude-code) |
  [Langfuse self-hosting](https://langfuse.com/self-hosting) |
  [LangSmith plugin](https://docs.langchain.com/langsmith/trace-claude-code) |
  [Phoenix](https://github.com/Arize-ai/phoenix): content recorded, hosting, and licenses.
- [Git AI README](https://github.com/git-ai-project/git-ai) |
  [Git AI configuration](https://usegitai.com/docs/cli/configuration) |
  [Entire CLI README](https://github.com/entireio/cli): what is stored, and where.
- [Dash0 AI SDLC Insights](https://www.dash0.com/docs/dash0/darkplane/insights) |
  [Dash0 pricing](https://www.dash0.com/pricing) |
  [Jellyfish roundup](https://jellyfish.co/library/tools-to-measure-ai-developer-productivity/):
  team analytics.
- [Allure configuration](https://allurereport.org/docs/v3/configure/) |
  [Allure Vitest](https://allurereport.org/docs/vitest/) |
  [Trunk Vitest](https://docs.trunk.io/flaky-tests/get-started/frameworks/vitest) |
  [Datadog Test Optimization](https://docs.datadoghq.com/tests/): test history.
- [Inspect logs](https://inspect.aisi.org.uk/eval-logs.html) |
  [Promptfoo README](https://github.com/promptfoo/promptfoo) |
  [Promptfoo telemetry](https://www.promptfoo.dev/docs/configuration/telemetry/): eval storage and
  usage data.
