# Dev Telemetry - Architecture

*How Dev Telemetry is built. What it must do is in [SPEC.md](SPEC.md), and how it is used is in
[DESIGN.md](DESIGN.md). If this file disagrees with `SPEC.md`, the spec wins. The code here was
tested as a prototype plugin on macOS, with Claude Code 2.1.358, OpenTelemetry Collector 0.167.0,
and DuckDB 2.0.1. Section 9 lists what that test didn't cover, including later additions. Reviewed
December 25, 2026.*

*Note for agents: the code blocks here are starting points. Once one is saved as a file, replace
the block with a pointer to the file, so there is only one copy.*

---

## 1. Overview

The plugin works on one repo at a time. Its records are in `.telemetry/` at the root of that repo,
and it stores nothing from other projects.

Records come from two sources:

- **Claude Code's telemetry export** supplies tokens, tool calls, and active time. It goes to a
  collector that belongs to this repo, which removes account details and writes files.
- **The plugin's hooks** supply the conversation text (prompts, Claude's final messages, and
  answers to its questions), the branch, and the commit. A hook also starts the collector.

| Part | Where it lives |
|---|---|
| Plugin: hooks, script, config, views, skills | Its own git repo, which is also its marketplace |
| Collector files and records | `.telemetry/` in each repo that was set up |
| Repo ID | `.claude/settings.local.json` in the same repo |
| Export settings | `~/.claude/settings.json` (recommended), or `.telemetry/export.json` |

**The folder is the switch.** The hooks and script do nothing in a repo without `.telemetry/`, so
it doesn't matter if the plugin is installed for every project.

### Why it is built this way

- **Why the export settings are personal:** a plugin can't turn on the export, and Claude Code
  ignores exporter settings in a repo's own settings files, so that a repo can't turn on telemetry
  by itself. Personal settings let people start Claude Code as usual.
- **Why each repo has an ID:** personal settings send every project's telemetry to the same port.
  The ID lets a repo's collector keep its own records and drop the rest. Unlike the exporter
  settings, a repo's settings files are allowed to set it.
- **Why `--settings` is still an option:** it gives a repo its own port, so that two repos can
  record tokens at once. It also suits people whose personal settings already export elsewhere.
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
  config/
    export.json          section 3
    collector.yaml       section 3
    views.sql            section 6
  skills/
    setup/SKILL.md       once per clone: check programs, ask whether to record the
                         conversation text, run init, show the export settings
    report/SKILL.md      run the queries in DESIGN.md and summarize the results
```

- **Programs it needs:** `bash`, `git`, `jq`, and `otelcol-contrib`, from the [OpenTelemetry
  releases](https://github.com/open-telemetry/opentelemetry-collector-releases/releases). DuckDB
  is needed only for reading. The plugin doesn't download programs. The setup skill reports what
  is missing.
- **Platforms:** macOS and Linux first. Windows would need different scripts.
- **Setup runs only when the user types it,** not when Claude decides to.
- **The script and views are copied** to `.telemetry/bin/` when a session starts, because the
  plugin's own path changes with each update. The project's commands and people use the copy.
- **Set `version` in `plugin.json`,** so that people get a change only when it is released.

---

## 3. Export settings and collector

### Export settings

Both ways of turning on the export use the plugin's `config/export.json`, with `@URL@` and
`@PORT@` filled in:

| | Personal settings (recommended) | `--settings .telemetry/export.json` |
|---|---|---|
| Written by | The person, from `dev-telemetry user-settings` | `dev-telemetry init` |
| Port | 43180, the same for every repo | The repo's own, picked at random |
| Repos recording tokens at once | One | Any number |
| Projects that export | All | Only sessions started this way |

```json
{
  "env": {
    "CLAUDE_CODE_ENABLE_TELEMETRY": "1",
    "DEV_TELEMETRY_PORT": "@PORT@",
    "OTEL_METRICS_EXPORTER": "otlp",
    "OTEL_LOGS_EXPORTER": "otlp",
    "OTEL_TRACES_EXPORTER": "none",
    "OTEL_EXPORTER_OTLP_PROTOCOL": "http/protobuf",
    "OTEL_EXPORTER_OTLP_ENDPOINT": "@URL@",
    "OTEL_EXPORTER_OTLP_METRICS_PROTOCOL": "http/protobuf",
    "OTEL_EXPORTER_OTLP_METRICS_ENDPOINT": "@URL@/v1/metrics",
    "OTEL_EXPORTER_OTLP_LOGS_PROTOCOL": "http/protobuf",
    "OTEL_EXPORTER_OTLP_LOGS_ENDPOINT": "@URL@/v1/logs",
    "OTEL_METRICS_INCLUDE_ACCOUNT_UUID": "false",
    "OTEL_METRICS_INCLUDE_VERSION": "true",
    "OTEL_LOG_USER_PROMPTS": "0",
    "OTEL_LOG_ASSISTANT_RESPONSES": "0",
    "OTEL_LOG_TOOL_DETAILS": "0",
    "OTEL_LOG_TOOL_CONTENT": "0",
    "OTEL_LOG_RAW_API_BODIES": "0"
  }
}
```

- **Setup doesn't edit the personal settings.** It shows the block and explains what it turns on.
  If those settings already export telemetry, it recommends `--settings` instead.
- **The settings for each signal are there** so that `--settings` overrides any that the person
  already has.
- **`DEV_TELEMETRY_PORT` reaches the hooks,** so they can tell whether the session is exporting.
- **No content is in the export.** The hooks record the conversation text, so that the switch in
  section 4 controls all of it. Keep `OTEL_LOG_ASSISTANT_RESPONSES` at `0` explicitly: if it is
  unset, it follows the prompt setting.
- **Settings managed by an organization still win,** and can send the export elsewhere.

### Repo ID

`init` adds a random ID to `.claude/settings.local.json`, and keeps whatever else is in the file:

```json
{ "env": { "OTEL_RESOURCE_ATTRIBUTES": "dev_telemetry.repo=0f3c9a1be2d47568" } }
```

Claude Code puts it on every record it exports. That file is personal to the clone, and worktrees
use the main clone's copy. It replaces any value that the repo's shared settings or the person's
own settings give the same variable.

### Collector

`config/collector.yaml`:

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:${env:DEV_TELEMETRY_PORT}   # this machine only

processors:
  filter/this-repo:   # drop other projects' records
    metric_conditions:
      - resource.attributes["dev_telemetry.repo"] != "${env:DEV_TELEMETRY_REPO}"
    log_conditions:
      - resource.attributes["dev_telemetry.repo"] != "${env:DEV_TELEMETRY_REPO}"
  attributes/drop-identity:
    actions: &identity
      - { key: user.email, action: delete }
      - { key: user.id, action: delete }
      - { key: user.account_uuid, action: delete }
      - { key: user.account_id, action: delete }
      - { key: organization.id, action: delete }
  resource/drop-identity:
    attributes: *identity

exporters:
  file/metrics: { path: ./metrics.jsonl, append: true }
  file/logs: { path: ./events.jsonl, append: true }

service:
  telemetry:
    metrics: { level: none }
  pipelines:
    metrics:
      receivers: [otlp]
      processors: [filter/this-repo, attributes/drop-identity, resource/drop-identity]
      exporters: [file/metrics]
    logs:
      receivers: [otlp]
      processors: [filter/this-repo, attributes/drop-identity, resource/drop-identity]
      exporters: [file/logs]
```

It runs from `.telemetry/`, because its output paths are relative.

- **Keep the `this-repo` filter first.** Without it, other projects' records would be stored here
  while this collector is running.
- **Keep `append: true`.** Without it, each restart empties the files.
- **Keep the `drop-identity` steps.** Claude Code adds the signed-in user's email address to its
  records.
- **It keeps running after the session ends,** because other sessions in the repo may be using it.
  `dev-telemetry stop` stops it. Do that after a plugin update that changes this file.

---

## 4. Hooks and script

One script does everything. The hooks call it on five events. `hooks/hooks.json`:

```json
{
  "hooks": {
    "SessionStart": [
      { "hooks": [{ "type": "command", "command": "bash",
        "args": ["${CLAUDE_PLUGIN_ROOT}/scripts/dev-telemetry", "hook"], "timeout": 10 }] }
    ],
    "UserPromptSubmit": [
      { "hooks": [{ "type": "command", "command": "bash",
        "args": ["${CLAUDE_PLUGIN_ROOT}/scripts/dev-telemetry", "hook"], "timeout": 5 }] }
    ],
    "PostToolUse": [
      { "matcher": "Bash|AskUserQuestion", "hooks": [{ "type": "command", "command": "bash",
        "args": ["${CLAUDE_PLUGIN_ROOT}/scripts/dev-telemetry", "hook"], "timeout": 5 }] }
    ],
    "PostToolUseFailure": [
      { "matcher": "Bash", "hooks": [{ "type": "command", "command": "bash",
        "args": ["${CLAUDE_PLUGIN_ROOT}/scripts/dev-telemetry", "hook"], "timeout": 5 }] }
    ],
    "Stop": [
      { "hooks": [{ "type": "command", "command": "bash",
        "args": ["${CLAUDE_PLUGIN_ROOT}/scripts/dev-telemetry", "hook"], "timeout": 5 }] }
    ]
  }
}
```

`scripts/dev-telemetry`:

```bash
#!/usr/bin/env bash
# Records development work in this repo's .telemetry/ folder. Never fails its caller.
#   dev-telemetry init [--no-text|--text]           set up this clone; turn conversation text
#                                                   off or on
#   dev-telemetry user-settings                     show the personal export settings
#   dev-telemetry hook                              called by the plugin's hooks
#   dev-telemetry record tests|evals key=value...   called by the project's commands
#   dev-telemetry sql [duckdb args]                 query the records
#   dev-telemetry stop                              stop this repo's collector
umask 077
warn() { echo "dev-telemetry: $1" >&2; exit 0; }
notify() { jq -nc --arg m "dev-telemetry: $1" '{systemMessage: $m}'; }   # shown to the user
git_() { git -C "$dir" "$@" 2>/dev/null; }
export_settings() {   # fill in a port
  jq --arg url "http://127.0.0.1:$1" --arg port "$1" \
    '.env |= with_entries(.value |= (sub("@URL@"; $url) | sub("@PORT@"; $port)))' \
    "$(dirname "$0")/../config/export.json"
}

cmd="${1:-}"; shift
[[ "$cmd" != user-settings ]] || { export_settings 43180; exit 0; }
dir=$PWD
if [[ "$cmd" == hook ]]; then
  input=$(cat)
  dir=$(jq -r '.cwd' <<<"$input")
  start="${CLAUDE_PROJECT_DIR:-$dir}"
else
  start=$dir
fi

# All worktrees of a repo share the main worktree's folder.
common=$(git -C "$start" rev-parse --path-format=absolute --git-common-dir 2>/dev/null) || {
  [[ "$cmd" == hook ]] || warn "not in a git repo"; exit 0
}
if [[ "$common" == */.git ]]; then root=${common%/.git}
else root=$(git -C "$start" rev-parse --show-toplevel); fi
store="$root/.telemetry"
local_settings="$root/.claude/settings.local.json"
repo_id() {
  jq -r '.env.OTEL_RESOURCE_ATTRIBUTES // ""' "$local_settings" 2>/dev/null |
    tr ',' '\n' | sed -n 's/^dev_telemetry\.repo=//p'
}

if [[ "$cmd" == init ]]; then
  mkdir -p "$store/bin" && echo '*' > "$store/.gitignore"   # the folder ignores itself
  case "${1:-}" in
    --no-text) touch "$store/no-text" || warn "couldn't turn the conversation text off" ;;
    --text) rm -f "$store/no-text" ;;
  esac
  [[ -f "$store/export.json" ]] ||
    export_settings $((20000 + RANDOM % 12000)) > "$store/export.json"
  if [[ -z "$(repo_id)" ]]; then
    mkdir -p "$root/.claude"
    [[ -s "$local_settings" ]] || echo '{}' > "$local_settings"
    new=$(jq --arg id "dev_telemetry.repo=$(od -An -N8 -tx1 /dev/urandom | tr -d ' \n')" \
      '.env.OTEL_RESOURCE_ATTRIBUTES |= if (. // "") == "" then $id else . + "," + $id end' \
      "$local_settings") || warn "couldn't read $local_settings"
    printf '%s\n' "$new" > "$local_settings"
  fi
  git -C "$root" check-ignore -q "$local_settings" ||
    echo "Add .claude/settings.local.json to .gitignore, so that the repo's ID isn't committed"
fi
[[ -d "$store" ]] || exit 0                                 # this clone isn't set up
git -C "$root" check-ignore -q "$store/events.jsonl" || warn ".telemetry/ isn't git-ignored"

now='def ms: . as $t | ($t | strftime("%Y-%m-%dT%H:%M:%S."))
  + ("00\($t * 1000 % 1000 | floor)" | .[-3:]) + "Z"; now | ms'
ts=$(jq -nr "$now"); branch=$(git_ branch --show-current)
commit=$(git_ rev-parse -q --verify HEAD)

collector() {   # prints the process ID and port of this repo's collector, if it is running
  local pid port; read -r pid port 2>/dev/null < "$store/collector.pid" || return 1
  [[ "$(ps -p "$pid" -o command= 2>/dev/null)" == *otelcol-contrib* ]] && echo "$pid $port"
}

start_collector() {
  local running holder port="${DEV_TELEMETRY_PORT:-}" id; id=$(repo_id)
  local own="claude --settings .telemetry/export.json"
  [[ -n "$port" ]] || { notify "tokens aren't recorded. Turn on the export with \
/dev-telemetry:setup, or start with: $own"; return; }
  [[ -n "$id" ]] || { notify "this repo has no ID. Run /dev-telemetry:setup"; return; }
  if running=$(collector); then
    [[ "${running#* }" == "$port" ]] || notify "tokens aren't recorded, because this repo's \
collector uses another port. Run .telemetry/bin/dev-telemetry stop, then start a new session"
    return
  fi
  command -v otelcol-contrib >/dev/null || { notify "otelcol-contrib isn't installed"; return; }
  if (exec 3<>"/dev/tcp/127.0.0.1/$port") 2>/dev/null; then
    # A collector runs from its repo's .telemetry/, so its working directory names the repo.
    holder=$(lsof -nP -t -iTCP:"$port" -sTCP:LISTEN 2>/dev/null | head -1)
    holder=$(lsof -a -p "$holder" -d cwd -Fn 2>/dev/null | sed -n 's/^n//p')
    if [[ "$holder" == */.telemetry ]]; then
      holder=" by the collector in ${holder%/.telemetry}. Run .telemetry/bin/dev-telemetry stop \
there"
    else holder=", maybe by another repo's collector. Stop that one"; fi
    notify "tokens aren't recorded, because port $port is in use$holder, or start with: $own"
    return
  fi
  cd "$store" || return
  DEV_TELEMETRY_REPO=$id nohup otelcol-contrib \
    --config "$CLAUDE_PLUGIN_ROOT/config/collector.yaml" > collector.log 2>&1 &
  # If another session started one at the same moment, this one has exited by now.
  local pid=$!; sleep 1; kill -0 "$pid" 2>/dev/null && echo "$pid $port" > collector.pid
}

case "$cmd" in
  init) touch "$store"/{events,metrics,context,tests,evals}.jsonl ;;
  hook)
    text=true; [[ ! -e "$store/no-text" ]] || text=false
    jq -c --arg ts "$ts" --arg branch "$branch" --arg commit "$commit" --argjson text $text \
      '{v: 1, ts: $ts, session_id, prompt_id, event: .hook_event_name,
        branch: $branch, commit: $commit}
       + if $text then {prompt, reply: .last_assistant_message,
           answers: (if .tool_name == "AskUserQuestion" then
             ((.tool_response.answers? // .tool_input.answers) as $a | .tool_input.questions
              | map({question, options: [.options[]?.label], answer: $a[.question]}))
             else null end)}
         else {} end' <<<"$input" >> "$store/context.jsonl" ||
      notify "couldn't write a record"
    if [[ "$(jq -r '.hook_event_name' <<<"$input")" == SessionStart ]]; then
      cp "$CLAUDE_PLUGIN_ROOT"/{scripts/dev-telemetry,config/views.sql} "$store/bin/"
      chmod u+x "$store/bin/dev-telemetry"
      start_collector
    fi ;;
  record)
    kind="${1:-}"; shift
    [[ "$kind" == tests || "$kind" == evals ]] || warn "unknown record: $kind"
    dirty=false; [[ -z "$(git_ status --porcelain)" ]] || dirty=true
    jq -nc --arg ts "$ts" --arg branch "$branch" --arg commit "$commit" --argjson dirty $dirty \
      '{v: 1, ts: $ts, commit: $commit, branch: $branch, dirty: $dirty}
       + ($ARGS.positional | map(capture("^(?<key>[^=]+)=(?<value>.*)$"; "s")
            | .value |= (. as $s | try fromjson catch $s)) | from_entries)' \
      --args -- "$@" >> "$store/$kind.jsonl" || warn "couldn't write the $kind record" ;;
  sql) cd "$store" && exec duckdb -init bin/views.sql "$@" ;;
  stop) running=$(collector) && kill "${running% *}" ;;
  *) warn "unknown command: $cmd" ;;
esac
exit 0
```

- **It never gets in the way.** It always exits with 0, the hooks have short timeouts, and it
  prints only warnings. Anything else a hook printed would be added to Claude's context.
- **It writes nothing if git doesn't ignore the folder.** The folder holds its own `.gitignore`,
  so the project's doesn't need to change.
- **It runs after each Bash command,** successful or not, because that is when the branch or
  commit can change. It records only the branch and commit, never the command.
- **It runs when a turn ends,** to record Claude's final message. Claude Code doesn't call the
  `Stop` hook when the user interrupts a turn, or when an API error ends it.
- **It runs after `AskUserQuestion`,** because an answer picked in a dialog goes back to Claude as
  a tool result, not as a prompt. It records the question, the option labels, and the answer.
- **`.telemetry/no-text` turns the conversation text off.** `init --no-text` creates it, and
  `init --text` removes it. The hooks check for it each time, so a change applies at once. The
  rest of the record is still written. Text that was already recorded stays.

---

## 5. Records

Everything is stored as JSON lines in `.telemetry/`:

| File | Written by | Fields |
|---|---|---|
| `events.jsonl`, `metrics.jsonl` | The collector | Claude Code's export, in OpenTelemetry's format |
| `context.jsonl` | The hooks | `v`, `ts`, `session_id`, `prompt_id`, `event`, `branch`, `commit`, and, unless turned off, `prompt`, `reply`, `answers` |
| `tests.jsonl` | The project's test command | `v`, `ts`, `commit`, `branch`, `dirty`, plus `passed`, `failed`, `skipped`, `ms` |
| `evals.jsonl` | The project's eval command, if it builds agents | The same first five, plus `agent`, `agent_version`, `model`, `cases`, `agreed`, `input`, `output`, `cache_read`, `cache_write` |

In `context.jsonl`, only one of the three text fields has a value on any line: `prompt` for
`UserPromptSubmit`, `reply` for `Stop`, and `answers` for `PostToolUse` after a dialog. `answers`
is a list, with a `question`, `options`, and `answer` for each question.

`v` is the format version. Raise it when a field changes meaning, and keep the views able to read
older versions.

### Test and eval records

The project's test and eval commands call `dev-telemetry record` (`DESIGN.md` section 2):

- **It works with any test runner.** It takes plain `key=value` pairs and fills in the commit and
  branch. A project can add its own fields, such as a hash of any other input that changes an
  agent's results, or a count of one kind of miss.
- **It doesn't read JUnit XML or other report formats.** That would add a parser, and variations
  between runners to keep up with. `DESIGN.md` section 2 shows how to get the counts from one.
- **Eval records hold counts only.** The labeled cases are fixtures.
- **It never fails the caller,** and does nothing in a clone that isn't set up.

### Shared keys

- **Work item** is the branch. The views give each exported record the branch that the hooks last
  saw in its session.
- **Commit** links test and eval results to the work. If the program also stores the commit with
  its own runs, a slower or worse run can be traced to the work that caused it.
- **The commit is exact only when there are no uncommitted changes.** Otherwise, it names the
  commit before the work. So each test and eval record also stores `dirty`, which is true if the
  repo had uncommitted changes when it was recorded.

---

## 6. Views

`config/views.sql`. Example queries are in `DESIGN.md` section 3.

```sql
CREATE OR REPLACE MACRO otlp_attrs(a) AS map_from_entries(list_transform(
  CAST(a AS JSON[]),
  lambda x: {k: x->>'$.key', v: coalesce(x->>'$.value.stringValue', x->>'$.value.intValue',
                                  x->>'$.value.doubleValue', x->>'$.value.boolValue')}));

CREATE OR REPLACE VIEW dev_context AS
SELECT * FROM read_json('context.jsonl', format = 'newline_delimited', columns = {
  v: 'INT', ts: 'TIMESTAMPTZ', session_id: 'VARCHAR', prompt_id: 'VARCHAR',
  event: 'VARCHAR', branch: 'VARCHAR', commit: 'VARCHAR', prompt: 'VARCHAR',
  reply: 'VARCHAR', answers: 'JSON'});

CREATE OR REPLACE VIEW dev_events AS
WITH r AS (SELECT unnest(resourceLogs) AS r FROM read_json('events.jsonl',
             format = 'newline_delimited', columns = {resourceLogs: 'JSON[]'})),
     s AS (SELECT unnest(CAST(r->'$.scopeLogs' AS JSON[])) AS s FROM r),
     l AS (SELECT unnest(CAST(s->'$.logRecords' AS JSON[])) AS l FROM s),
     e AS (SELECT otlp_attrs(l->'$.attributes') AS a FROM l),
     t AS (SELECT a, a['session.id'] AS session_id,
                  a['event.timestamp']::TIMESTAMPTZ AS ts FROM e)
SELECT t.*, c.branch AS work_item
FROM t ASOF LEFT JOIN dev_context c
  ON t.session_id = c.session_id AND t.ts >= c.ts;

CREATE OR REPLACE VIEW dev_requests AS
SELECT work_item, ts, session_id, a['prompt.id'] AS prompt_id, a['model'] AS model,
       a['input_tokens']::BIGINT AS input, a['output_tokens']::BIGINT AS output,
       a['cache_read_tokens']::BIGINT AS cache_read,
       a['cache_creation_tokens']::BIGINT AS cache_write,
       a['cost_usd']::DOUBLE AS cost_est_usd, a['duration_ms']::BIGINT AS ms
FROM dev_events WHERE a['event.name'] = 'api_request';

CREATE OR REPLACE VIEW dev_tools AS
SELECT work_item, ts, session_id, a['prompt.id'] AS prompt_id, a['tool_name'] AS tool,
       a['success'] = 'true' AS ok, a['duration_ms']::BIGINT AS ms
FROM dev_events WHERE a['event.name'] = 'tool_result';

CREATE OR REPLACE VIEW dev_prompts AS
SELECT branch AS work_item, ts, session_id, prompt_id, prompt
FROM dev_context WHERE event = 'UserPromptSubmit';

CREATE OR REPLACE VIEW dev_head_moves AS
SELECT branch AS work_item, ts, session_id, prompt_id, previous, commit
FROM (SELECT *, lag(commit) OVER (PARTITION BY session_id ORDER BY ts) AS previous
      FROM dev_context)
WHERE commit <> previous;

CREATE OR REPLACE VIEW dev_metrics AS
WITH r AS (SELECT unnest(resourceMetrics) AS r FROM read_json('metrics.jsonl',
             format = 'newline_delimited', columns = {resourceMetrics: 'JSON[]'})),
     s AS (SELECT unnest(CAST(r->'$.scopeMetrics' AS JSON[])) AS s FROM r),
     m AS (SELECT unnest(CAST(s->'$.metrics' AS JSON[])) AS m FROM s),
     p AS (SELECT m->>'$.name' AS name,
                  unnest(CAST(m->'$.sum.dataPoints' AS JSON[])) AS p FROM m),
     t AS (SELECT name,
                  otlp_attrs(p->'$.attributes') AS a,
                  make_timestamptz((p->>'$.timeUnixNano')::BIGINT // 1000) AS ts,
                  coalesce(p->>'$.asDouble', p->>'$.asInt')::DOUBLE AS value FROM p),
     k AS (SELECT *, a['session.id'] AS session_id FROM t)
SELECT k.*, c.branch AS work_item
FROM k ASOF LEFT JOIN dev_context c
  ON k.session_id = c.session_id AND k.ts >= c.ts;

CREATE OR REPLACE VIEW dev_tests AS
SELECT * FROM read_json('tests.jsonl', format = 'newline_delimited', union_by_name = true);

CREATE OR REPLACE VIEW dev_evals AS
SELECT * FROM read_json('evals.jsonl', format = 'newline_delimited', union_by_name = true);
```

- **The time column is `ts`,** because `at` is a reserved word in DuckDB 2.
- **A few startup events have no work item.** They are logged before the first hook runs, and none
  of them carry tokens.
- **A metric covers the time since the last export,** so active time around a branch switch can be
  counted under the new branch.

---

## 7. Sessions the export missed

As a fallback, a small script can count a session from the transcript that Claude Code keeps on
this machine, and write one line per request and tool call to `.telemetry/imported.jsonl`.

- **Prefer the export.** The transcript format is internal to Claude Code and can change. It also
  has no cost estimate, so a work item's cost covers only the exported sessions.
- **Import only sessions that ran in this repo** or its worktrees.
- **Copy the conversation text only for sessions from before the setup.** The hooks already have
  the rest. Copy only what the hooks would have recorded, and none if `.telemetry/no-text` exists.
- **Take the work item from `context.jsonl`,** or from git's reflog if the hooks weren't running.
- **Never count a session twice.** Importing one again replaces its lines, and a session that the
  collector recorded is skipped.

---

## 8. Privacy

How the build meets `SPEC.md` section 4:

- **Opt-in:** nothing is stored in a clone without `.telemetry/`.
- **Account details:** the collector's `drop-identity` steps remove them.
- **Content:** only the hooks write conversation text, and `.telemetry/no-text` stops them. All
  `OTEL_LOG_*` switches are off.
- **Secrets and backups:** the text isn't redacted, and the records aren't excluded from backups.
  The setup skill says so when it asks whether to record the text.
- **Other projects:** the collector drops any record without this repo's ID.
- **Local only:** the collector listens on `127.0.0.1` and writes only to files.
- **File access:** the script and collector create files that only the user can read.
- **Git:** `.telemetry/` ignores itself, and the script checks that before writing.

---

## 9. Open questions

### Not tested yet

The prototype was loaded with `--plugin-dir` and run with `claude -p`. The personal settings were
passed with `--settings` instead of being added to `~/.claude/settings.json`. Records stayed apart
when two repos shared a port and when each had its own, and a worktree wrote to its main clone's
folder. Still to check:

- **Real personal settings:** does everything work the same from `~/.claude/settings.json`?
- **Interactive sessions:** are the warnings easy to see? A repo's settings apply only after the
  user trusts the folder, so does the first session's data carry the repo ID?
- **People who already export telemetry:** do the repo's settings fully replace theirs for the
  session?
- **Desktop app and IDE extensions:** do the personal settings, the repo ID, and the hooks all
  work there?
- **Prompts sent in the middle of a turn:** does the hook run for them, and with which
  `prompt_id`?
- **Claude's final messages and dialog answers:** these were added after the prototype. The script
  handled made-up hook input for them, but they haven't been tried in a real session, and the
  changed `dev_context` view hasn't been run. Does `PostToolUse` receive the answers in
  `tool_response`, as the script expects?
- **Naming the repo that holds the port:** the script uses `lsof` for this. Where `lsof` isn't
  installed, as on some Linux systems, the warning doesn't name the repo.
- **Sandboxed commands:** can a test command that Claude runs in the sandbox write to
  `.telemetry/`, especially from a worktree?
- **The rest of the plugin:** the skills, the marketplace install, updates, and Linux.

### To decide

- **Collector lifetime:** should it stop by itself when no session in the repo is using it? For
  now it keeps running, and the warning in a second repo names the repo to stop it in. A
  `SessionEnd` hook isn't enough alone, because a crash can skip it and other sessions may still
  be open. **Decide at rollout step 3** (`SPEC.md` section 5), when two repos are in use.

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
