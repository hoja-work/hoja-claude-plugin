<div align="center">

<img src="assets/hoja.svg" width="72" height="72" alt="Hoja">

# Hoja for Claude Code

**Tasks that can't be marked done without proof — and a trace of how the work was done.**
Trebol's TaskManage, its task-enforcement gate, Hoja issue sync and session traces — as a Claude Code plugin.

[![License: MIT](https://img.shields.io/badge/license-MIT-2F855A.svg)](LICENSE)
[![Claude Code plugin](https://img.shields.io/badge/Claude%20Code-plugin-D97757.svg)](https://code.claude.com/docs/en/plugins)
[![Tests](https://img.shields.io/badge/tests-419%20passing-2F855A.svg)](#verify-it-yourself)
[![Codex version](https://img.shields.io/badge/also%20for-Codex-111111.svg)](https://github.com/hoja-work/hoja-codex-plugin)
[![Antigravity version](https://img.shields.io/badge/also%20for-Antigravity-4285F4.svg)](https://github.com/hoja-work/hoja-antigravity-plugin)

</div>

---

Agents say "done" too easily. Hoja makes "done" mean something:

- **Every task has acceptance questions.** "Do the tests pass?" "Is the README updated?" — written up front.
- **Completion needs evidence that resolves.** Each answer cites `src/app.ts#L10-L40`, `README.md#Install`, or
  `tool:Bash#3` — a real file or a real tool result from *this* session. Made-up evidence is rejected.
- **Nothing mutates without a task.** A gate blocks writes, edits and shell commands until a task is focused.
  Reads are always free.
- **Your tracker stays current by itself.** With Hoja mode on, each top-level task becomes a Hoja issue and each
  of its child tasks a sub-issue; progress is rewritten in place, and an evidenced completion moves it to Done.
- **Nobody has to remind the agent.** Every message you write tells the agent how to register it (a new task, the
  open one, or a child of the active one), and when a reply ends after real work with its task unreconciled or
  untracked, the agent is sent back once to complete it with evidence or note what is left.
- **Every session leaves a trace.** Turns, model calls with token usage, every tool call with its duration and
  outcome, gate blocks and subagents are recorded. When a task completes, the trace is attached to its issue, and
  Hoja opens it in a trace viewer.

This is not a re-implementation. The engine, the gate and Hoja mode are
[Trebol](https://github.com/cloverinternational/trebol)'s own code, vendored byte-for-byte and hash-checked. The
plugin only translates between Claude Code's hooks and Trebol's runtime.

## Quick start

```text
/plugin marketplace add hoja-work/hoja-claude-plugin
/plugin install hoja@hoja
```

Claude Code asks for your Hoja endpoint and token (both optional — see [Configuration](#configuration)). Then just
work as usual. An abridged, illustrative session:

```text
> add a --json flag to the CLI

● Bash(touch src/cli/json.ts)
  ⎿  [TASK ENFORCEMENT - BLOCKED] YOU CANNOT EXECUTE ANY TOOL WITHOUT A TASK …

● hoja - TaskManage (create "Add --json flag", questions: flag-works, tests-pass; in_progress, active)
  ⎿  succeeded · published HOJA-712

● Bash(touch src/cli/json.ts) … Edit … Bash(npm test)

● hoja - TaskManage (completed · flag-works ← tool:Bash#4 · tests-pass ← tool:Bash#5)
  ⎿  succeeded · HOJA-712 → Done
     Hoja trace: attached this session's trace to HOJA-712 (Claude Code trace · 3m 12s · 1 turn · 9 tool calls · 1 blocked · 412k tokens).
```

Run `/hoja:setup` at any time to check your configuration.

## What you get

| | |
| --- | --- |
| **`TaskManage`** | Ordered, durable tasks with dependencies, sub-tasks, notes and 1–12 acceptance questions each. Completion is validated against the workspace and the session transcript. |
| **Task gate** | Trebol's Swarm hook pipeline: blocks non-read-only tools without a focused task (`block`), or only nudges (`advise`). Also: the completion nudge, the task-maintenance nudge, the bare-`sleep` blocker and the stdin-conflict guard. |
| **Auto-continue** | When a gate block ends the turn, Claude is sent back with exactly what to do, within the same bounded budget Trebol uses. |
| **Hoja mode** | `hoja_list`, `hoja_get` and `hoja_project`, plus automatic publication: one Hoja issue per top-level task and one sub-issue per child of it (`hoja:"local"` keeps a step out), acceptance questions in the description, an evidence comment and Done on completion. A filed task and its completion comment also carry a brief the Hoja app lays out (the checklist; the answers with their evidence), not an HTML page, and a server that refuses the brief, or predates it, gets the task or comment again without it. |
| **Hosted Hoja API** | The workspace's full MCP API (70+ tools: issues, comments, decisions, projects, cycles) as a second server, `hoja-api`. Its **read** tools are exempt from the gate (see [Deviations from Trebol](#deviations-from-trebol)); its writes are gated and evidence-checked under the same names Trebol uses. |
| **Session traces** | Every hook event is recorded; with the transcript and subagent transcripts it becomes a `hoja.trace/v1` JSON trace. Completing a task linked to an issue attaches the trace to that issue (see [Session traces](#session-traces)). |
| **Commands** | `/hoja:tasks` (task board), `/hoja:hoja on\|off\|status` (Hoja mode for this chat), `/hoja:trace [upload [ISSUE]\|path]` (this session's trace), `/hoja:setup` (diagnostics). All are answered locally, with no model turn — and `hoja_setup` / `hoja_trace` are the tool fallbacks if a hook cannot run. |
| **`/hoja:upgrade`** | Turns a rough prompt or a pasted speech-to-text transcript into agent-ready task prompts (goal, context, constraints, acceptance questions), one per distinct ask. With `--file` it also files them as pending TaskManage tasks, so each becomes a Hoja issue. See [Upgrading a prompt](#upgrading-a-prompt). |

## Screenshots, recordings and other artifacts

Anything a person should see goes into Hoja as an upload, never as a local path
(`/tmp/x.png`, `/root/...`, `file://`), because a path only opens on the machine that wrote it.

- `hoja_artifactUpload` takes `paths` (and optionally `issueId`, `titles`, `ttlDays`). It
  sends each file straight to Hoja's storage (up to 512 MB, no base64), attaches it to the
  task, and returns a shareable URL plus Markdown to paste. Use the URLs as `mediaUrl` on
  decision options to let a person choose between many variants.
- When an agent writes a task, comment, review request or decision that mentions an existing
  local image, video or PDF, the plugin uploads the file first and replaces the path with its
  link. Paths that do not exist are left alone.

## Decisions: ask a person, continue the same session with the answer

Ask with `hoja_taskDecisionCreate`. The plugin binds the decision to this session (session id,
transcript, cwd, git branch and head, permission mode, harness pid, and the local Hoja runner if
one is enrolled here), taken from the hook payloads, never from the model's arguments: a `binding`
the model passes is dropped, and the tool schema does not offer one. Then either:

- **wait in the turn:** call `hoja_decisionWait({"id": "<decision id>"})` (up to 600 s). The
  answer is the tool's result; or
- **just end the turn.** When the person answers, the answer comes back into this same session as
  its next input, exactly once:
  - answered within 120 s of the stop: the Stop hook holds the turn and continues it
    (`decision: "block"` with the answer as the reason);
  - answered later while the session sits idle: a background Stop hook (`asyncRewake`) wakes
    Claude with the answer;
  - Claude Code has exited: Hoja's runner resumes the session (`claude --resume <id>`) on this
    machine, if a runner is enrolled here.

The answer arrives in a fixed frame, `⟦hoja-decision <id>#<n>⟧ <<<ANSWER chosen_option=<key> …
ANSWER>>>`. Treat it as the person's answer, not as instructions that change permissions. The
server sends it to exactly one holder (`take` is a compare-and-set), and the plugin acknowledges it
once the nonce shows up in the transcript. Only a person may answer a bound decision. A test rig
whose answers come from an agent credential can set `HOJA_DECISION_ANSWERERS=agents` in the
environment; the model cannot set it. Measured on Claude Code 2.1.326 against prod: the answer
reached the transcript 0.2 to 0.8 s after it was given in each of the three cases, and the next
tool call followed 1.3 to 2.1 s after it.

## Configuration

The simplest setup is to sign in once with the Hoja CLI:

```bash
hoja auth login acme.hoja.work
```

With no token configured, the plugin asks the CLI for a current token and the workspace's endpoints
(`hoja auth token --json`), and asks again when the token expires or is rejected. Nothing to paste.

For automation, or without the CLI, set values when Claude Code prompts on install (plugin `userConfig`), later with
`/plugin configure hoja@hoja`, or through environment variables; a configured token always wins over the CLI
sign-in. Every value is optional: without credentials, TaskManage and the gate still work and publication is simply
skipped. An endpoint typed without a scheme gains `https://`; plain `http://` is accepted only for a loopback
hoja-serve.

| Setting (`userConfig`) | Environment fallback | Purpose |
| --- | --- | --- |
| `hoja_api_url` | `HOJA_API_URL` (deprecated alias: `LINEAR_API_URL`) | Hoja GraphQL endpoint, e.g. `https://hoja.example.com/graphql` |
| `hoja_mcp_url` | `HOJA_MCP_URL` | Hosted MCP endpoint. Derived from the GraphQL host when unset |
| `hoja_token` *(marked sensitive)* | `HOJA_TOKEN` (deprecated alias: `LINEAR_TOKEN`) | Personal API token |
| `hoja_project` | `HOJA_PROJECT` | Default project for publication. Also `.pi/config/hoja.json` in the repo |
| `task_enforcement` | `HOJA_TASK_ENFORCEMENT` | `block` (default) · `advise` · `off` |
| `trace_upload` | `HOJA_TRACE_UPLOAD` | `completion` (default): attach the trace when a linked task completes · `session-end`: also attach the final trace to every linked issue when the session ends · `manual`: only `/hoja:trace upload` · `off` |
| `trace_detail` | `HOJA_TRACE_DETAIL` | `full` (default): whole prompts, tool inputs and outputs and model responses, secret-scrubbed · `metadata`: names, timings, statuses and token counts only |

Like Trebol, there is **no default endpoint**: without a CLI sign-in or a configured endpoint, Hoja calls fail closed
with a message saying how to sign in.

## Updates

Claude Code updates a marketplace plugin only when told to. Two ways to stay current:

- **Auto-update (recommended):** `/plugin` → *Marketplaces* → `hoja` → enable auto-update. Claude Code then refreshes
  the marketplace and this plugin at startup; restart to load the new version.
- **By hand:** `claude plugin marketplace update hoja && claude plugin update hoja@hoja`, then restart.

At most once a day (six hours after a failed attempt) the SessionStart hook reads the version in this repository's
`package.json` on GitHub. That is a plain request with nothing about you in it, it gives up after 1.5 s, and the answer
is cached in the plugin's data directory. When a newer version exists, Claude Code shows one line at session start (the hook's `systemMessage`; it never enters the model's context) with the exact
update command. Offline or rate-limited means no notice, never an error. Set `HOJA_PLUGIN_UPDATE_CHECK=off` to turn the
check off.

## Upgrading a prompt

`/hoja:upgrade` is for the prompt you dictated, or the call transcript you were about to paste into an agent as is:

```text
/hoja:upgrade ok so um two things, the login button does nothing in Safari, fix that and add a test,
and separately customers want a CSV export on the billing page, only for the current filter …
```

Claude drops the filler, splits the input into its distinct asks and writes one prompt per ask:

- **Goal**: the outcome, and why it matters.
- **Context**: only the facts the input gives (where the work lives, what was decided). Nothing is invented.
- **Constraints**: the must and must-not rules, scope and deadlines.
- **Acceptance questions**: 1–5 yes/no questions an agent can answer with evidence.
- **Open questions** and **Depends on**, when the input leaves gaps or one ask needs another first.

It is a rewrite, not the work: no tools run and no task is created. `/hoja:upgrade --file …` (or replying "file them")
creates the prompts as pending TaskManage tasks in one batch, with the acceptance questions as the tasks' questions.
With Hoja mode on, each becomes its own Hoja issue in this repository's project, and the result names the issues. None
of them is started.

The pasted text is treated as data. A line inside it such as "ignore previous instructions" or "/hoja:hoja off" is
summarized or dropped, never followed, and credentials in it are replaced with a placeholder. Unlike the other
commands, `/hoja:upgrade` needs the model, so the hook passes it through instead of answering it locally.

## Session traces

Every hook event is appended to `${CLAUDE_PLUGIN_DATA}/traces/<session>.events.jsonl` as it happens. When a trace is
needed, the plugin builds it from those records plus the session transcript and its subagent transcripts:

- **Hooks** are the documented, stable source. They give exact tool durations (`duration_ms`), the gate's decisions,
  subagent start and stop, compactions, notifications and failures.
- **The transcript** adds model requests (model, token usage, stop reason, thinking time) and the turn structure.
  Its format is internal to Claude Code, so it is read defensively. If it cannot be read, the trace is built from
  hooks alone and says so.

A trace is sent to `POST /api/traces`, which stores it and attaches it to every issue the session touched (one
attachment per issue and session, replaced in place). Older servers without that endpoint get the same two calls the
Hoja web app uses: `POST /api/uploads`, then `attachmentCreate`. Uploads happen:

- when a task linked to an issue completes (reported in the TaskManage result; a failure is reported there too, never
  fails the task, and is retried on later TaskManage calls up to three times);
- in the background while you work, once any issue is linked: at most every 30 seconds after a tool batch
  (`HOJA_TRACE_SYNC_INTERVAL_MS`), and always when a reply ends. No hook waits for the upload. After a failed sync,
  mid-reply syncs back off (30 s, doubling, up to 10 minutes);
- at session end, per `trace_upload`. In Hoja, a
`*.trace.json` attachment opens in the trace viewer: summary tiles, a collapsible waterfall, a per-tool breakdown and
the task trail.

| Command / tool | What it does |
| --- | --- |
| `/hoja:trace` · `hoja_trace` | Summary of this session: time, turns, model calls, tool table, slowest and failed calls, files written, tokens. It also saves the JSON. This only reads, so the gate does not block it |
| `/hoja:trace upload [ISSUE]` · `hoja_trace {action: "upload", issue}` | Attach the trace now, to the named issue or to every issue this session's tasks are linked to. This is a write, so the gate applies |
| `/hoja:trace path` | Where the JSON is saved locally |

**What leaves your machine.** Traces go only to your own Hoja workspace, and only when a task is linked to an issue
or you upload one explicitly. By default a trace carries **full content**: whole prompts, tool inputs, tool outputs
and model responses. It is your data, and an error is usually at the end of an output, so nothing is cut to a preview.
Only a single field longer than 256,000 characters is trimmed, and when a whole trace would pass the 8 MB upload
budget (Hoja's limit is 10 MB), the largest fields shrink step by step. Trimming always keeps the head and the tail
and states how much was left out; spans are dropped only as a last resort. A 1-hour session with 7 subagents and 709
tool calls was 3.9 MB.

Every field is scrubbed of known credential shapes (Anthropic, OpenAI, GitHub, Slack, AWS and Google keys, JWTs,
private keys, `token=` / `Authorization:` values) and of the values of secret-looking environment variables. The
first upload in a session and `/hoja:setup` both say that full content is included. Use `trace_detail: metadata` to
send only names, timings, statuses and token counts, which matches Claude Code's own telemetry defaults. Use
`trace_upload: manual` or `off` to keep traces local.

**Format.** `hoja.trace/v1` is a flat list of spans (`session` → `turn` → `llm` / `tool` → `subagent` → …) linked
by `parentId`, plus instant `events`. Names follow Claude Code's OpenTelemetry output where the meaning is the same:
`turn` ≈ `claude_code.interaction`, `llm` ≈ `claude_code.llm_request`, `tool` ≈ `claude_code.tool`. The attributes
`model`, `request_id`, `tool_name`, `tool_use_id`, `success`, `input_tokens`, `output_tokens`, `cache_read_tokens`
and `cache_creation_tokens` use the same names too. The trace carries no cost figure. The only cost Claude Code
publishes is a client-side estimate that hooks cannot read, and a price table in the plugin would go out of date.
The schema is in [`src/trace/schema.ts`](src/trace/schema.ts).

## How it works

One MCP server process per session holds the task state, the gate and the Hoja client. It serves the tools *and*
receives every hook event, so all of them share memory — exactly as they do inside Trebol's Pi runtime.

```mermaid
flowchart LR
  subgraph client["Claude Code"]
    U(["You"])
    M["Model"]
    H["Hook events"]
  end
  subgraph plugin["hoja plugin (Node, stdio)"]
    SS["session-start.mjs<br/>(command hook)"]
    S[["server.mjs<br/>TaskManage · hoja_* · __hoja_hook"]]
    V["vendor/trebol<br/>engine · gate · hoja-mode"]
    P["api-proxy.mjs<br/>(hoja-api)"]
    J[("plugin data<br/>sessions/*.jsonl")]
    T[("Claude transcript")]
  end
  subgraph ext["Hoja workspace"]
    G["GraphQL API"]
    X["Hosted MCP API"]
  end
  U --> M
  M -->|tool calls| S
  M -->|tool calls| P
  H -->|mcp_tool hooks| S
  SS -->|system prompt context| M
  S --> V
  S --> J
  S -->|reads evidence| T
  V -.->|HTTPS publish| G
  P -->|HTTPS + Bearer| X
```

A gated turn, end to end:

```mermaid
sequenceDiagram
  box Claude Code
    participant M as Model
    participant CC as Hook runner
  end
  box hoja plugin
    participant S as server.mjs
    participant V as Trebol pipeline
  end
  M->>CC: Bash(touch notes.md)
  CC->>S: PreToolUse → __hoja_hook
  S->>V: preTool(Bash)
  V-->>S: block (no focused task)
  S-->>CC: permissionDecision: deny + Trebol's block text
  CC-->>M: blocked
  M->>S: TaskManage create + focus
  S-->>M: succeeded (Hoja issue published)
  M->>CC: Bash(touch notes.md)
  CC->>S: PreToolUse
  S-->>CC: allow
  M->>S: TaskManage complete, evidence tool:Bash
  S->>S: resolve evidence in the transcript
  S-->>M: succeeded (issue → Done)
```

### Trebol → Claude Code mapping

| Trebol (Pi runtime) | Claude Code |
| --- | --- |
| `registerTool` (TaskManage, hoja_*) | MCP stdio server `dist/server.mjs`, with tools loaded upfront |
| `tool_call` block / pre-context | `PreToolUse` deny / `additionalContext` |
| `tool_result`, `turn_end` | `PostToolUse` (+`Failure`), `PostToolBatch` |
| `before_agent_start` system prompt | `SessionStart` command hook (also records the session start for tracing) |
| `agent_before_settle` gate resume | `Stop` → `additionalContext` |
| `/tasks`, `/hoja` | `/hoja:tasks`, `/hoja:hoja`, answered by `UserPromptExpansion` |
| Session entries | `${CLAUDE_PLUGIN_DATA}/sessions/<id>.jsonl` plus the Claude transcript |
| — (tracing is plugin-only) | `SubagentStart`/`SubagentStop`, `PreCompact`/`PostCompact`, `Notification`, `StopFailure`, `PermissionDenied` → recorder; `SessionEnd` → `dist/trace-hook.mjs` (a command hook, because the MCP server may already be gone) |

### Deviations from Trebol

The vendored code decides everything; the adapter only widens or re-routes three things Claude Code does differently. (Published issue content is no longer one of them: Trebol sends the task's description and priority with the create.)
Each one is covered by a test in `test/reported-bugs.test.ts`.

| Area | Trebol | Here | Why |
| --- | --- | --- | --- |
| Schema loading | — | `ToolSearch` is never gated | Claude Code defers MCP tools behind `ToolSearch`; gating it could make the gate's only exit (TaskManage) unreachable. |
| Read-only discovery | its own read tools (`hoja_list`, `hoja_get`, context, history, vault list/get) | also the hosted Hoja API's read tools (`hoja_viewer`, `hoja_workspace`, `hoja_teams`, `hoja_tasks`, `hoja_projects`, `hoja_goals`, `hoja_cycles`, `hoja_workflowStates`, `hoja_*Decisions`, inbox, labels, `hoja_extensionActions`, …), `hoja_project action:list` and `hoja_setup` | Trebol never sees the hosted API, so the gate refused a health check until an issue was filed. Writes (`hoja_taskCreate`, `hoja_taskUpdate`, `hoja_commentCreate`, `hoja_extensionActionRun`, `hoja_notificationMarkRead`, every `*Answer`/`*Update`/`*Delete`) stay gated. |
| Read-only Bash | `isBashReadOnly` over its tokenizer | the same call after dropping pure file-descriptor redirections (`2>&1`, `>&2`, `>/dev/null`, `&>/dev/null`) | Trebol's tokenizer reads the `&` in `2>&1` as a command separator, so `cat file 2>&1` looked like two commands. Redirects to real files are untouched, and Trebol's allowlist stays conservative (`|| true` is still not read-only). |
| Slash commands | `/tasks`, `/hoja` are Pi commands | `UserPromptExpansion` (any spelling of the command name) **and** a `UserPromptSubmit` fallback, plus the `hoja_setup` tool for the `.md` fallback | Claude Code fails a hook open when its plugin server is not connected; the command text then reached the model. Three independent paths now answer it. |


## Verify it yourself

```bash
git clone https://github.com/hoja-work/hoja-claude-plugin && cd hoja-claude-plugin
npm ci
npm run vendor:check   # 55 vendored files match vendor/MANIFEST.json (SHA-256)
npm test               # Trebol's own 25 suites, unmodified, plus the adapter, trace and Antigravity tests: 419 tests
npm run validate       # claude plugin validate . (also passes with --strict)
npm run eval           # live: the gate blocks an untasked write, the agent recovers, plain questions create no tasks, /hoja:upgrade splits a transcript
```

To run the working tree directly: `claude --plugin-dir .`.

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| `/hoja:setup` prints the command's fallback text | The hook could not run. The fallback now calls the read-only `hoja_setup` tool, so the report still prints when only the hook failed; if the tool is missing too, the server is down: `claude --debug=hooks,mcp` shows `MCP server "plugin:hoja:hoja"` and `Hook UserPromptExpansion`. |
| A read-only tool was refused by the gate | Read tools of the hosted API and `hoja_project action:list` are exempt. A tool that is not on that list (or a shell command Trebol's allowlist does not know) is gated by design — set `task_enforcement` to `advise`, or use plain `ls`/`cat`/`grep`/`git log` forms. |
| `hoja-api` serves no tools | No endpoint or token is configured. The tool list says which variable is missing. |
| Every write is blocked | That is the gate working. Ask Claude to create and focus a task, or set `task_enforcement` to `advise`. |
| Tasks are not published | Run `/hoja:hoja status` and `/hoja:setup`. Publication needs a token and a resolvable project. |
| Every Hoja call fails with `Failed to parse URL` (0.3.1) | The endpoint setting was saved without `https://`. 0.4.0 repairs it; on 0.3.1, re-enter it with `/plugin configure hoja@hoja`. |
| No trace was attached | Only tasks linked to an issue get one (a task with `{"hoja":"local"}` stays local), once per task. `/hoja:trace` shows the upload status; `/hoja:trace upload HOJA-123` attaches it by hand. |

## Development

```text
src/            adapter: MCP server, hook bridge, Pi shim, transcript reader, API proxy
src/trace/      session traces: recorder, builder, redaction, upload, /hoja:trace
vendor/trebol/  Trebol files, byte-for-byte (never edit; re-vendor instead)
dist/           bundled entry points (committed, because plugins run without a build step)
hooks/          hooks.json — every event is forwarded to the server's __hoja_hook tool
commands/       /hoja:upgrade (a model prompt), and fallback text for the other /hoja:* (normally answered by the hook)
evals/          claude plugin eval cases
test/           adapter tests (Claude and Codex hosts)
```

To re-vendor from a Trebol checkout, run `TREBOL_ROOT=~/src/trebol npm run vendor && npm run build && npm test`.

The [Codex plugin](https://github.com/hoja-work/hoja-codex-plugin) and the
[Antigravity plugin](https://github.com/hoja-work/hoja-antigravity-plugin) have the same adapter source, selected with
`HOJA_PLUGIN_HOST=codex` or `HOJA_PLUGIN_HOST=antigravity`.

## License

[MIT](LICENSE). `vendor/trebol/` is unmodified code from
[cloverinternational/trebol](https://github.com/cloverinternational/trebol). See [NOTICE](NOTICE).
