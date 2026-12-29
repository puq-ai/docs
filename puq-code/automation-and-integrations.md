---
title: Automation & Integrations
description: Use puq code in scripts, CI, GitHub, and editors.
parent: puq code
nav_order: 11
last_modified_date: 2026-12-29
---

# Automation & Integrations

## Scripts and CI

Print mode (`-p`) runs one prompt without the interactive UI and exits. For unattended runs, set a time limit. `--approval-mode yolo` is the default and makes sure that a stricter mode in your config doesn't block the run:

```sh
puq -p --approval-mode yolo --max-time 10m \
  "Run the test suite and fix any failing tests"
```

Get machine-readable results:

```sh
# JSON event stream
puq -p --mode json "List every TODO in src/" > todos.json

# Final answer validated against a JSON Schema
puq -p --output-schema @schema.json "Check whether the build passes"
```

`puq -p` ends with a fixed [exit code]({% link puq-code/cli-reference.md %}#exit-codes), so a script can check the result.

With `--mode json`, each line is one event:

| `type` | Meaning |
|--------|---------|
| `session` | Always the first line: the session ID, the folder, and the time |
| `message_update` | A new piece of the answer |
| `message_end` | A complete message |
| `tool_execution_start`, `tool_execution_end` | A tool call and its result |
| `turn_end` | One model request is done |
| `agent_end` | The run is done. `messages` contains your prompt and everything after it. Each answer includes its token usage and cost |

This command prints only the last answer:

```sh
puq -p --mode json "Summarize README.md" \
  | jq -r 'select(.type == "agent_end") | .messages[-1].content[] | select(.type == "text") | .text'
```

Warnings about MCP servers and about saving the session go to stderr. Other warnings are part of the stream, as events of the type `notice`. So choose the events that your script needs by their `type`, as in this example.

Tips for automated runs:

- Pass your puq API key with `--api-key` and choose a model with `--model`, e.g. `--model puq/claude-sonnet-5 --api-key "$PUQ_API_KEY"`. puq code does not read the key from environment variables on its own, so pass it explicitly from your CI secret.
- Nobody can answer questions in a `-p` run. With a stricter approval mode or a `prompt` rule, calls that need approval are refused, and the agent continues without them.
- Limit the cost with `--max-cost 2` (US dollars). See [Spending limits]({% link puq-code/long-running-work.md %}#spending-limits).
- Background work is cancelled when the run ends. With `--wait-async`, puq waits for it and lets the agent use the results.
- Use `--no-session` if you don't need the session saved.
- Use `--config ci.yml` to apply CI-only settings without changing your own config.
- If project hooks must run, set `hooks.trustProject` to `true` in `ci.yml` or in your own config. The same setting in the project's `.puq/config.yml` is ignored.
- If the project has its own tools or extensions, add `--trust-project`. See [Project trust]({% link puq-code/security-and-privacy.md %}#project-trust).
- Runs with MCP servers: see [MCP in scripts]({% link puq-code/mcp.md %}#mcp-in-scripts).

---

## GitHub Actions

Let collaborators ask puq code for help directly in issues and pull requests:

```sh
puq github install
```

This creates `.github/workflows/puq.yml`. After you commit it:

1. Add a repository secret named `PUQ_API_KEY`.
2. In the repository, open **Settings → Actions → General → Workflow permissions**. Select **Read and write permissions** and **Allow GitHub Actions to create and approve pull requests**.
3. Comment `/puq <request>` on an issue, a pull request, or a line in a PR diff. The comment must start with `/puq`.
4. puq code runs, replies with a comment, and:
   - on a pull request from the same repository, pushes its changes to that PR;
   - on a pull request from a fork, only replies;
   - on an issue, opens a new pull request.

Only the repository owner, members, and collaborators can trigger it. The workflow runs on Linux runners.

| Option | Description |
|--------|-------------|
| `--trigger <prefix>` | Use a different comment prefix, e.g. `--trigger /agent` |
| `--force` | Overwrite an existing workflow file |

To change the model, edit `--model` in `.github/workflows/puq.yml`.

---

## Editors (ACP)

puq code can run as an [Agent Client Protocol](https://agentclientprotocol.com) server, so editors and tools that support ACP can use it as their agent:

```sh
puq acp
```

Configure your editor to start `puq acp` as an external agent. The session uses your normal settings, credentials, and project config, so log in first with `puq login puq`.

If your editor supports it, you can:

- choose the mode (**Default** or **Plan**), the model, and the thinking level
- continue, copy, and close earlier sessions
- attach files and images
- use puq's slash commands

To let the agent run tools without the editor asking for permission:

```sh
puq acp --approval-mode yolo
```

Without this, the editor asks you before the agent runs commands or edits files.

MCP servers come from the editor. To use the servers from your puq config too, start `puq acp --acp-config-mcp`.

---

## Programmatic control (RPC)

For your own tools and integrations, control puq code with JSON messages over stdio, one message per line:

```sh
puq --mode rpc
```

The first message is `{"type":"ready", ...}`. Then send commands such as:

```json
{"type": "prompt", "message": "List every TODO in src/"}
```

puq answers each command with a `response` message and then sends events, the same ones as [in the JSON stream](#scripts-and-ci). `prompt_result` tells you that the agent has finished. Its `status` is `completed`, `aborted`, or `error`. If you add an `id` to a command, its `response` and its `prompt_result` have the same `id`. The other events don't have it.

Some slash commands, such as `/plan`, don't start the agent. Their `response` contains `"agentInvoked": false`, and no `prompt_result` follows.

**Prompts**

| Command | Effect |
|---------|--------|
| `{"type": "prompt", "message": "…"}` | Send a prompt |
| `{"type": "steer", "message": "…"}` | Send a message while the agent works |
| `{"type": "follow_up", "message": "…"}` | Send a message when the agent is done |
| `{"type": "abort"}` | Stop the current response |
| `{"type": "abort_and_prompt", "message": "…"}` | Stop, then send a new prompt |
| `{"type": "bash", "command": "npm test"}` | Run a shell command and add its output to the conversation |

**Model and settings**

| Command | Effect |
|---------|--------|
| `{"type": "get_available_models"}` | List the models |
| `{"type": "set_model", "provider": "puq", "modelId": "claude-haiku-4-5"}` | Change the model |
| `{"type": "set_thinking_level", "level": "low"}` | Change the thinking level |
| `{"type": "set_credentials", "providerId": "puq", "apiKey": "…"}` | Use a puq key for this process only. It is not saved |
| `{"type": "set_setting_overrides", "overrides": {"tools.approvalMode": "write"}}` | Change settings for this process only |

**Session**

| Command | Effect |
|---------|--------|
| `{"type": "new_session"}` | Start a new conversation |
| `{"type": "set_session_name", "name": "…"}` | Name the session |
| `{"type": "compact"}` | Shorten the conversation |
| `{"type": "get_state"}` | Get the model, the session, and what puq is doing |
| `{"type": "get_messages"}` | Get the messages that the model sees now. After the conversation was shortened, a summary replaces the older ones |
| `{"type": "get_last_assistant_text"}` | Get the last answer as text |
| `{"type": "get_session_stats"}` | Get token usage and cost |
| `{"type": "get_available_commands"}` | List the slash commands. Send them as prompts, for example `/plan` |
| `{"type": "set_event_filter", "events": ["message_end"]}` | Receive only these events of the agent. `response`, `prompt_result`, and questions always arrive. `null` instead of the list turns all events on again |

A goal does not continue by itself here unless you add `rpc` to `goal.continuationModes`.

Keep reading the output until puq has ended, or the last messages are lost. Close the input to end puq.

### Questions and approvals

If a tool call needs your approval, puq sends a request and waits:

```json
{"type": "extension_ui_request", "id": "a1", "method": "select", "title": "Allow tool: bash\nCommand: npm test", "options": ["Approve", "Deny"], "approval": true}
```

Answer with the same `id`:

```json
{"type": "extension_ui_response", "id": "a1", "value": "Approve"}
```

- With `--mode rpc-ui`, the agent can also ask you questions this way. With `--mode rpc`, it can't.
- If your program can't answer, start puq with `--mode rpc --no-ui`. Tool calls that need approval are then refused.

### Give the agent your own tools

Your program can offer tools that the agent calls:

```json
{"type": "set_host_tools", "tools": [{"name": "find_invoice", "description": "Finds an invoice by its number", "parameters": {"type": "object", "properties": {"number": {"type": "string"}}, "required": ["number"]}}]}
```

When the agent uses the tool, puq sends a `host_tool_call`:

```json
{"type": "host_tool_call", "id": "b2", "toolName": "find_invoice", "arguments": {"number": "42"}}
```

Send the result back with the same `id`:

```json
{"type": "host_tool_result", "id": "b2", "result": {"content": [{"type": "text", "text": "Invoice 42: 100 USD"}]}}
```

---

## Traces and metrics

puq can send traces, logs, and metrics to your own [OpenTelemetry](https://opentelemetry.io) server. Set its address in your shell:

```sh
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318
export OTEL_EXPORTER_OTLP_HEADERS="authorization=Bearer%20<token>"   # if your server needs it
```

- Without an address, puq sends nothing.
- Prompts and answers are not included. To include them, set `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT=true`.
- Only the `http/protobuf` protocol is supported.
- To turn the export off even if an address is set, run `puq config set telemetry.otlpExportEnabled false`.
