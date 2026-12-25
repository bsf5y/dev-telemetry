# Dev Telemetry - Architecture

*How Dev Telemetry is built. What it must do is in [SPEC.md](SPEC.md), and how it is used is in
[DESIGN.md](DESIGN.md). If this file disagrees with `SPEC.md`, the spec wins. The code here was
tested as a prototype plugin on macOS, with Claude Code 2.1.358 and OpenTelemetry Collector
0.167.0. Section 9 lists what that test didn't cover, including later additions. Reviewed December
25, 2026.*

*Note for agents: the code blocks here are starting points. Once one is saved as a file, replace
the block with a pointer to the file, so there is only one copy.*

---

## 1. Overview

The plugin works on one repo at a time. Its records are in `.telemetry/` at the root of that repo,
and it stores nothing from other projects.

Records come from three sources:

- **Claude Code's telemetry export** supplies tokens, tool calls, and active time. It goes to a
  collector that belongs to this repo, which removes account details and writes files.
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
  config/
    export.json          section 3
    collector.yaml       section 3
  skills/
    setup/SKILL.md       once per clone: check programs, ask whether to record the
                         conversation text, run init, show the start command
```

- **Programs it needs:** `bash`, `git`, `jq`, and `otelcol-contrib`, from the [OpenTelemetry
  releases](https://github.com/open-telemetry/opentelemetry-collector-releases/releases). The
  plugin doesn't download programs. The setup skill reports what is missing.
- **Platforms:** macOS and Linux first. Windows would need different scripts.
- **Setup runs only when the user types it,** not when Claude decides to.
- **The script is copied** to `.telemetry/bin/` when a session starts, because the plugin's own
  path changes with each update. The project's commands and people use the copy.
- **Set `version` in `plugin.json`,** so that people get a change only when it is released.

---

## 3. Export settings and collector

### Export settings

`dev-telemetry init` writes `.telemetry/export.json` from the plugin's `config/export.json`. It
fills in `@URL@` and `@PORT@` with a port picked at random for the repo, and `@LABELS@` with a
random ID, such as `dev_telemetry.repo=0f3c9a1be2d47568`. Claude Code puts the labels on every
record it exports.

```json
{
  "env": {
    "CLAUDE_CODE_ENABLE_TELEMETRY": "1",
    "DEV_TELEMETRY_PORT": "@PORT@",
    "OTEL_RESOURCE_ATTRIBUTES": "@LABELS@",
    "OTEL_METRICS_EXPORTER": "otlp",
    "OTEL_LOGS_EXPORTER": "otlp",
    "OTEL_TRACES_EXPORTER": "none",
    "OTEL_EXPORTER_OTLP_PROTOCOL": "http/protobuf",
    "OTEL_EXPORTER_OTLP_ENDPOINT": "@URL@",
    "OTEL_EXPORTER_OTLP_METRICS_PROTOCOL": "http/protobuf",
    "OTEL_EXPORTER_OTLP_METRICS_ENDPOINT": "@URL@/v1/metrics",
    "OTEL_EXPORTER_OTLP_LOGS_PROTOCOL": "http/protobuf",
    "OTEL_EXPORTER_OTLP_LOGS_ENDPOINT": "@URL@/v1/logs",
    "OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE": "delta",
    "OTEL_METRICS_INCLUDE_SESSION_ID": "true",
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
      - { key: user.groups, action: delete }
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

- **Keep the `this-repo` filter first.** Without it, a repo that picked the same port would have
  its records stored here.
- **Keep `append: true`.** Without it, each restart empties the files.
- **Keep the `drop-identity` steps.** Claude Code adds the signed-in user's email address to its
  records, and their groups if they sign in through an organization's Claude gateway.
- **It keeps running after the session ends,** until `dev-telemetry stop` or a restart of the
  machine. Other sessions in the repo may be using it, and it doesn't block other repos, because
  each has its own port. Stop it after a plugin update that changes this file.

---

## 4. Hooks and script

One script does everything. The hooks call it on ten events. `hooks/hooks.json`:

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
    "PreToolUse": [
      { "matcher": "AskUserQuestion", "hooks": [{ "type": "command", "command": "bash",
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
    "PermissionRequest": [
      { "hooks": [{ "type": "command", "command": "bash",
        "args": ["${CLAUDE_PLUGIN_ROOT}/scripts/dev-telemetry", "hook"], "timeout": 5 }] }
    ],
    "PostToolBatch": [
      { "hooks": [{ "type": "command", "command": "bash",
        "args": ["${CLAUDE_PLUGIN_ROOT}/scripts/dev-telemetry", "hook"], "timeout": 5 }] }
    ],
    "MessageDisplay": [
      { "hooks": [{ "type": "command", "command": "bash",
        "args": ["${CLAUDE_PLUGIN_ROOT}/scripts/dev-telemetry", "hook"], "async": true,
        "timeout": 5 }] }
    ],
    "Interrupt": [
      { "hooks": [{ "type": "command", "command": "bash",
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
#   dev-telemetry init --new-port                   pick another port, and keep the ID and labels
#   dev-telemetry hook                              called by the plugin's hooks
#   dev-telemetry record tests|evals key=value...   called by the project's commands
#   dev-telemetry stop                              stop this repo's collector
umask 077
warn() { echo "dev-telemetry: $1" >&2; exit 0; }

# A hook may print only one JSON object, so messages for the user are collected and shown at exit.
notice=""; newline=$'\n'
notify() { notice+="${notice:+$newline}dev-telemetry: $1"; }
show_notice() {   # the plain version is for when jq is missing
  [[ -z "$notice" ]] || jq -nc --arg m "$notice" '{systemMessage: $m}' 2>/dev/null ||
    printf '{"systemMessage":"%s"}\n' "$notice"
}
trap show_notice EXIT
notify_once() {   # notify_once KIND MESSAGE: warn once per session about each kind of problem
  # Claude Code ignores what these two events print, so leave the warning for the next event.
  [[ "$event" != MessageDisplay && "$event" != Interrupt ]] || return 0
  # The marker isn't in .telemetry/, because that may be what can't be written.
  local seen="${TMPDIR:-/tmp}/dev-telemetry-$session-$1"
  mkdir "$seen" 2>/dev/null || [[ ! -d "$seen" ]] || return 0
  notify "$2"
}
cannot_record() {   # cannot_record KIND MESSAGE: warn, and stop
  [[ "$cmd" == hook ]] || warn "$2"
  notify_once "$1" "$2"; exit 0
}

git_() { git -C "$dir" "$@" 2>/dev/null; }
setting() { jq -r --arg k "$1" '.env[$k] // empty' "$store/export.json" 2>/dev/null; }

cmd="${1:-}"; shift
dir=$PWD; session=unknown; event=""
if [[ "$cmd" == hook ]]; then
  input=$(cat)
  # Read these without jq, so that a missing jq can be reported.
  [[ "$input" =~ \"session_id\":\ *\"([A-Za-z0-9_-]+)\" ]] && session=${BASH_REMATCH[1]}
  [[ "$input" =~ \"hook_event_name\":\ *\"([A-Za-z]+)\" ]] && event=${BASH_REMATCH[1]}
  dir=$(jq -r '.cwd' <<<"$input" 2>/dev/null); dir=${dir:-$PWD}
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
# If Claude has moved to a folder outside this repo, don't record that folder's branch and commit.
[[ "$(git_ rev-parse --path-format=absolute --git-common-dir)" == "$common" ]] || dir=$start
own="claude --settings \"$store/export.json\""   # how to start a session

if [[ "$cmd" == init ]]; then
  mkdir -p "$store/bin" && echo '*' > "$store/.gitignore"   # the folder ignores itself
  case "${1:-}" in
    --no-text) touch "$store/no-text" || warn "couldn't turn the conversation text off" ;;
    --text) rm -f "$store/no-text" ;;
  esac
  # Keep the port and labels, but take any new settings from a plugin update. The copy of this
  # script in .telemetry/bin has no template, so it leaves the file alone, except to change the
  # port.
  template="$(dirname "$0")/../config/export.json"
  [[ -f "$template" || "${1:-}" != --new-port ]] || template="$store/export.json"
  if [[ -f "$template" ]]; then
    port=$(setting DEV_TELEMETRY_PORT)
    [[ -n "$port" && "${1:-}" != --new-port ]] || port=$((20000 + RANDOM % 12000))
    labels=$(setting OTEL_RESOURCE_ATTRIBUTES)
    [[ "$labels" == *dev_telemetry.repo=* ]] ||
      labels+="${labels:+,}dev_telemetry.repo=$(od -An -N8 -tx1 /dev/urandom | tr -d ' \n')"
    new=$(jq --arg url "http://127.0.0.1:$port" --arg port "$port" --arg labels "$labels" \
      '.env |= with_entries(.value |= (sub("^(@URL@|http://127[.]0[.]0[.]1:[0-9]+)"; $url)
         | sub("@LABELS@"; $labels)))
       | .env.DEV_TELEMETRY_PORT = $port' "$template") &&
      printf '%s\n' "$new" > "$store/export.json"
  fi
fi
[[ -d "$store" ]] || exit 0                                 # this clone isn't set up
command -v jq >/dev/null || cannot_record jq "nothing is recorded, because jq isn't installed"
git -C "$root" check-ignore -q "$store/events.jsonl" ||
  cannot_record ignore "nothing is recorded, because .telemetry/ isn't git-ignored"

now='def ms: . as $t | ($t | strftime("%Y-%m-%dT%H:%M:%S."))
  + ("00\($t * 1000 % 1000 | floor)" | .[-3:]) + "Z"; now | ms'
ts=$(jq -nr "$now"); branch=$(git_ branch --show-current)
commit=$(git_ rev-parse -q --verify HEAD)

collector() {   # prints the process ID and port of this repo's collector, if it is running
  local pid port; read -r pid port 2>/dev/null < "$store/collector.pid" || return 1
  [[ "$(ps -p "$pid" -o command= 2>/dev/null)" == *otelcol-contrib* ]] && echo "$pid $port"
}

start_collector() {
  local running port="${DEV_TELEMETRY_PORT:-}" own_port id
  own_port=$(setting DEV_TELEMETRY_PORT)
  id=$(setting OTEL_RESOURCE_ATTRIBUTES | tr ',' '\n' | sed -n 's/^dev_telemetry\.repo=//p')
  [[ -n "$own_port" && -n "$id" ]] || {
    notify "this repo's setup isn't finished. Run /dev-telemetry:setup"; return; }
  [[ -n "$port" ]] || { notify "tokens and tool calls aren't recorded, because this session \
wasn't started with this repo's settings. Exit, then run: $own (add --continue to resume)"
    return; }
  [[ "$port" == "$own_port" ]] || { notify "this session was started with another repo's \
settings, so its tokens and tool calls may be stored in that repo, not here. Exit, then run: $own"
    return; }
  if running=$(collector); then
    [[ "${running#* }" == "$port" ]] || notify "tokens aren't recorded, because this repo's \
collector uses an old port. Run .telemetry/bin/dev-telemetry stop, then start a new session"
    return
  fi
  command -v otelcol-contrib >/dev/null || { notify "otelcol-contrib isn't installed"; return; }
  if (exec 3<>"/dev/tcp/127.0.0.1/$port") 2>/dev/null; then
    notify "tokens aren't recorded, because another program is using port $port. Exit, run \
.telemetry/bin/dev-telemetry init --new-port, then start a new session"
    return
  fi
  cd "$store" || return
  DEV_TELEMETRY_REPO=$id nohup otelcol-contrib \
    --config "$CLAUDE_PLUGIN_ROOT/config/collector.yaml" > collector.log 2>&1 &
  # If another session started one at the same moment, this one has exited by now.
  local pid=$!; sleep 1; kill -0 "$pid" 2>/dev/null && echo "$pid $port" > collector.pid
}

case "$cmd" in
  init)
    touch "$store"/{events,metrics,context,tests,evals}.jsonl
    echo "Start sessions in this repo with: $own" ;;
  hook)
    text=true; [[ ! -e "$store/no-text" ]] || text=false
    # How Claude Code starts the result of a call that the user rejected.
    rejected="The user doesn't want to proceed with this tool use"
    jq -c --arg ts "$ts" --arg branch "$branch" --arg commit "$commit" --argjson text $text \
      --arg rejected "$rejected" \
      'def result: if type == "array" then map(.text? // empty) | join("\n")
         else tostring end;
       {v: 1, ts: $ts, session_id, prompt_id, event: .hook_event_name,
        branch: $branch, commit: $commit}
       + if .hook_event_name == "Interrupt" then {interrupt: {source, reason, via}} else {} end
       + if $text then {prompt, reply: .last_assistant_message,
           questions: (if .hook_event_name == "PreToolUse" and .tool_name == "AskUserQuestion"
             then .tool_input.questions | map({question, options: [.options[]?.label]})
             else null end),
           answers: (if .tool_name == "AskUserQuestion" then
             ((.tool_response.answers? // .tool_input.answers) as $a | .tool_input.questions
              | map({question, options: [.options[]?.label], answer: $a[.question]}))
             else null end),
           message: (if .hook_event_name == "MessageDisplay"
             then {id: .message_id, index, final, text: .delta} else null end),
           plan: (if .hook_event_name == "PermissionRequest" and .tool_name == "ExitPlanMode"
             then .tool_input.plan else null end),
           feedback: (if .hook_event_name == "PostToolBatch" then
             [.tool_calls[]? | {tool: .tool_name, tool_use_id, text: (.tool_response | result)}
              | select(.tool == "ExitPlanMode" or (.text | startswith($rejected)))]
             | if . == [] then null else . end
             else null end)}
         else {} end
       # These events run often, so keep them only when they add text.
       | select((.event | IN("PreToolUse", "PermissionRequest", "PostToolBatch",
                             "MessageDisplay") | not)
                or .questions != null or .plan != null or .feedback != null
                or .message != null)' \
      <<<"$input" >> "$store/context.jsonl" || notify_once write "couldn't write a record"
    if [[ "$event" == SessionStart ]]; then
      cp "$CLAUDE_PLUGIN_ROOT/scripts/dev-telemetry" "$store/bin/"
      chmod u+x "$store/bin/dev-telemetry"
      start_collector
    fi ;;
  record)
    kind="${1:-}"; shift
    [[ "$kind" == tests || "$kind" == evals ]] || warn "unknown record: $kind"
    dirty=false; [[ -z "$(git_ status --porcelain)" ]] || dirty=true
    # Store only plain numbers, true, and false as such. Hashes and versions stay as text.
    jq -nc --arg ts "$ts" --arg branch "$branch" --arg commit "$commit" --argjson dirty $dirty \
      '{v: 1, ts: $ts, commit: $commit, branch: $branch, dirty: $dirty}
       + ($ARGS.positional | map(capture("^(?<key>[^=]+)=(?<value>.*)$"; "s")
            | if (.key | IN("agent", "agent_version", "model") | not) and (.value
                | test("^(true|false|-?(0|[1-9][0-9]{0,14})([.][0-9]+)?)$"))
              then .value |= fromjson else . end) | from_entries)' \
      --args -- "$@" >> "$store/$kind.jsonl" || warn "couldn't write the $kind record" ;;
  stop) running=$(collector) && kill "${running% *}" ;;
  *) warn "unknown command: $cmd" ;;
esac
exit 0
```

- **It never gets in the way.** It always exits with 0, the hooks have short timeouts, and it
  prints only warnings. Anything else a hook printed would be added to Claude's context.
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
| `imported.jsonl` | The import script (section 7), not written yet | One line per request and tool call, and any conversation text that was missed, in a format still to be decided |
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
- **It never fails the caller,** and does nothing in a clone that isn't set up.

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
  missed, and any conversation text from before the hooks were running. It has no cost estimates.

### Prompts and commits

- **Not every prompt was typed by the user.** Scheduled tasks, background agents, and messages
  from other sessions are recorded as prompts too.
- **More than one prompt can share a `prompt_id`.** One sent in the middle of a turn may carry
  that turn's ID, so add up the turn's work before joining prompts to it.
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
  `answers` with the reply. If the same prompt has no `answers` line for it, the user dismissed it
  or the turn ended first.
- **An interrupted turn has an `Interrupt` line and no `Stop` line.** A turn with neither may have
  ended with an API error, an exit, or `Ctrl+Enter`, which Claude Code doesn't report as an
  interrupt.

### Tests and evals

- **Use only clean records to compare commits,** and group dirty ones by `branch`.

---

## 7. Sessions the export missed

As a fallback, a small script can count a session from the transcript that Claude Code keeps on
this machine, and write one line per request and tool call to `.telemetry/imported.jsonl`. It
also adds conversation text that the hooks missed, within the limits below.

- **Prefer the export.** The transcript format is internal to Claude Code and can change. It also
  has no cost estimate, so a work item's cost covers only the exported sessions.
- **Import only sessions that ran in this repo** or its worktrees.
- **Copy only the conversation text from before the session's first line in `context.jsonl`,** or
  all of it if the session has no lines there. This recovers the start of the session that ran the
  setup, and never brings back text from a time when recording was turned off. Copy only what the
  hooks would have recorded, and none if `.telemetry/no-text` exists.
- **Take the work item from `context.jsonl`,** or from git's reflog if the hooks weren't running.
- **Check for duplicates by record, not by session,** so that a partly recorded session gets only
  what it is missing. Import a request only if no `api_request` event in `events.jsonl` has its
  ID, and a tool call only if no `tool_result` event has its ID, or a `tool_decision` event that
  rejected it. Other events can carry the same IDs, even when the record itself was missed. The
  export's `request_id` is `requestId` in the transcript, and its `tool_use_id` is the ID of the
  tool call.
- **If a record has no ID,** import it only if the collector recorded nothing from that session. A
  small gap is better than counting something twice.
- **If a transcript has no IDs at all,** warn and import nothing from it, because its format has
  probably changed.
- **Importing a session again** replaces the lines imported for it before.

---

## 8. Privacy

How the build meets `SPEC.md` section 4:

- **Opt-in:** nothing is stored in a clone without `.telemetry/`.
- **Account details:** the collector's `drop-identity` steps remove them.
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

The prototype was loaded with `--plugin-dir` and run with `claude -p`. The export settings were
passed with `--settings`. Records stayed apart when two repos shared a port and when each had its
own, and a worktree wrote to its main clone's folder. Still to check:

- **Interactive sessions:** are the warnings easy to see?
- **People who already export telemetry:** do the repo's settings fully replace theirs for the
  session?
- **Desktop app and IDE extensions:** do the hooks work there, and is there any way to pass the
  settings?
- **Prompts sent in the middle of a turn:** does the hook run for them, and with which
  `prompt_id`?
- **Claude's final messages and dialog answers:** these were added after the prototype. The script
  handled made-up hook input for them, but they haven't been tried in a real session. Does
  `PostToolUse` receive the answers in `tool_response`, as the script expects?
- **Plans and feedback:** these were also added after the prototype, and have only been run on
  made-up hook input. Does `PermissionRequest` run for a plan? Does `PostToolBatch` include
  rejected calls, with what the user typed? The script finds them by the wording of the result,
  which isn't documented and could change. Is anything typed when approving a call included?
- **Messages during a turn, and interrupts:** also added after the prototype, and only run on
  made-up hook input. Do long messages stay smooth on screen, and are any pieces lost when a
  session ends? Can two hooks writing at once mix up their lines? Does `MessageDisplay` also run
  for subagents?
- **Plans in the `/plan` sidebar:** Claude Code carries these out without calling `ExitPlanMode`,
  so they aren't recorded. Is there another way to get them?
- **Changes from the final review:** recording a question before it is answered, the once per
  session warnings, `init --new-port`, and ignoring other repos' folders have only been run on
  made-up input. Does `PreToolUse` run for a question that the user then dismisses?
- **Metric and session ID settings:** `export.json` now sets both, but this hasn't been tried with
  a real collector. Do they override a person's own settings?
- **Sandboxed commands:** can a test command that Claude runs in the sandbox write to
  `.telemetry/`, especially from a worktree?
- **Setup run again after an update:** `init` now rewrites `.telemetry/export.json`, which was
  added after the prototype. Does it work through the setup skill?
- **The ID in `.telemetry/export.json`:** the prototype had it in `.claude/settings.local.json`.
  Does it still reach every exported record?
- **Resuming with `--continue`:** is a session that was started without the settings recorded in
  full from the point where it is resumed with them?
- **The import script** (section 7) isn't written.
- **The rest of the plugin:** the setup skill, the marketplace install, updates, and Linux.

### To decide

- **A collector that stops during a session:** the hooks start one only when a session starts, so
  tokens are lost until the next one. Should they also check at each prompt?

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
