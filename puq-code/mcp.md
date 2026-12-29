---
title: MCP Servers
description: Connect external tools to puq code with Model Context Protocol (MCP) servers.
parent: puq code
nav_order: 6
last_modified_date: 2026-12-29
---

# MCP Servers

MCP (Model Context Protocol) servers give puq code extra tools, such as access to GitHub, Slack, databases, or your file system.

---

## Adding a server

The easiest way is the guided setup inside a session:

```
/mcp add
```

Or edit the configuration file directly:

| File | Scope |
|------|-------|
| `<project>/.puq/mcp.json` | This project |
| `~/.puq/agent/mcp.json` | You, in every project |

To add a server in one line, give its name and its command or URL:

```
/mcp add files -- npx -y @modelcontextprotocol/server-filesystem /path/to/folder
/mcp add docs --scope user --url https://example.com/mcp --transport http --token <token>
```

By default, the server is added to the current project. With `--scope user`, you can use it in every project. Without `--transport http`, puq uses the older SSE transport.

{: .warning }
`--token` saves the token as plain text in the file. Use it only with `--scope user`. For a project file that you commit, use a [variable](#secrets) instead.

A `mcp.json` or `.mcp.json` in the project root is also read. puq reads project files only in the folder where you start it, not in parent folders. puq code can also read MCP servers configured for Claude Code, Codex, Gemini CLI, Cursor, Windsurf, VS Code, and OpenCode. Project configurations are discovered unless disabled. User-level configurations from Claude Code, Codex, Gemini CLI, Cursor, Windsurf, and OpenCode require the corresponding source in `enabledProviders`; see [Files from other tools]({% link puq-code/context-files-and-skills.md %}#files-from-other-tools).

### If a server is defined twice

If several files define a server with the same name, puq uses the first one in this order:

1. `<project>/.puq/mcp.json`
2. `~/.puq/agent/mcp.json`
3. The other files: `mcp.json` and `.mcp.json` in the project root, and the files of other tools

If two entries with different names start the same server, puq loads it once.

---

## File format

Server names can contain letters, digits, `_`, `.`, `-`, `:`, and single spaces, up to 100 characters. For example: `cloudflare:cloudflare-api`.

```json
{
  "$schema": "https://docs.puq.ai/puq-code/mcp-schema.json",
  "mcpServers": {
    "server-name": {
      "command": "npx",
      "args": ["-y", "some-mcp-server"]
    }
  }
}
```

The optional `$schema` line gives autocomplete and validation in editors like VS Code. This documentation includes the [MCP schema]({{ '/puq-code/mcp-schema.json' | relative_url }}); omit `$schema` if your editor cannot fetch it. puq code does not need the schema URL to load the configuration.

### Local server (stdio)

Starts a program on your machine. A configuration with `command` and no explicit `type` is treated as stdio.

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/absolute/path/one"]
    }
  }
}
```

Fields: `command` (required), `args`, `env`, `cwd`.

### Remote server (HTTP)

```json
{
  "mcpServers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    }
  }
}
```

Fields: `url` (required), `type: "http"` (recommended explicitly for editor validation), and optional `headers`. The older `type: "sse"` is also supported.

{: .note }
Set `"type": "http"` explicitly for clarity and editor validation. At runtime, puq code infers HTTP when `url` is present without `command`, although the schema requires an explicit remote type. An explicit `"type": "stdio"` requires `command`.

### Common options

| Field | Description |
|-------|-------------|
| `enabled` | Set `false` to turn the server off |
| `timeout` | Request timeout in milliseconds (default `30000`, `0` = no timeout) |
| `instructions` | Set `false` to leave the server's instructions out of the prompt |
| `oauth` | OAuth client settings for servers that need them: `clientId`, `clientSecret`, `scope`, `redirectUri`, `callbackPort`, `callbackPath` |
| `requestIdFormat` | `"string"` or `"number"`, for servers that accept only one kind of request ID |

---

## Secrets

Don't put tokens directly in a shared `mcp.json`. Use one of these instead:

**`${VAR}` placeholders:**

```json
"headers": { "Authorization": "Bearer ${GITHUB_TOKEN}" }
```

`${VAR:-default}` uses `default` when the variable is not set or empty. Without a default, a variable that is not set stays in the text as `${VAR}`.

**Environment variable name** — if the value is the name of a set variable, its value is used:

```json
"env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "GITHUB_PERSONAL_ACCESS_TOKEN" }
```

**Shell command** — a value starting with `!` runs the command and uses its output:

```json
"headers": { "Authorization": "!printf 'Bearer %s' \"$GITHUB_TOKEN\"" }
```

For OAuth servers, run `/mcp reauth <name>` to sign in. The login is stored in your profile, not in the config file, so a project `mcp.json` can be committed safely.

---

## Servers from a project

puq starts the servers in a project's `mcp.json` or `.mcp.json` without asking. A server with a `command` runs a program on your machine with your permissions.

{: .warning }
Read these files before you open a project that you don't trust. To ignore MCP files from projects, run `puq config set mcp.enableProjectConfig false`.

---

## Managing servers

| Command | Description |
|---------|-------------|
| `/mcp list` | Show servers and which file each one comes from |
| `/mcp add` | Add a server with a guided setup |
| `/mcp add <name> [options] -- <command>` | [Add a server in one line](#adding-a-server) |
| `/mcp smithery-search <word>` | Find a server in the Smithery registry and add it. `/mcp smithery-login` saves your Smithery key |
| `/mcp remove <name>` | Remove a server from the project. Add `--scope user` for a server in your own file |
| `/mcp test <name>` | Test one server |
| `/mcp reload` | Reload all configs and reconnect |
| `/mcp reconnect <name>` | Reconnect one server |
| `/mcp enable <name>` / `/mcp disable <name>` | Turn a server on or off |
| `/mcp reauth <name>` / `/mcp unauth <name>` | Replace or remove OAuth credentials |
| `/mcp resources`, `/mcp prompts` | Show [resources and prompts](#resources-and-prompts) |
| `/mcp notifications` | Show which servers report changes |
| `/mcp help` | Show all options |

MCP tools appear to the agent as `mcp__<server>_<tool>`, in lowercase letters and with `_` instead of other characters. For example, the tool `list` of the server `my-server` becomes `mcp__my_server_list`. Names longer than 64 characters are shortened, so copy the exact name from `/tools`. Use this name in [tool approval rules]({% link puq-code/configuration.md %}#per-tool-rules).

`/mcp disable` writes `"enabled": false` into the file that defines the server. For a server from a project file, this changes the project file, so check it before you commit. For servers from other tools, such as Claude Code or Cursor, puq saves your choice in your own `~/.puq/agent/mcp.json` and leaves their files as they are.

To turn a server off only for yourself, add its name to your own `~/.puq/agent/mcp.json`:

```json
{
  "disabledServers": ["server-name"]
}
```

This works for a server from any file and always wins. The opposite is `enabledServers`: it turns on a server that a project file turns off.

To limit a subagent to certain servers, use the `mcp` field in [custom agents]({% link puq-code/plan-mode-and-subagents.md %}#custom-agents).

---

## Resources and prompts

Some servers offer more than tools:

- **Resources** are data that the agent can read, such as a file or a table. `/mcp resources` lists them. The agent finds them by itself at addresses that start with `mcp://`. You can also name one: `Read mcp://docs://pricing and summarize it`.
- **Prompts** are ready-made requests. They become commands: `/<server>:<prompt> name=value`. `/mcp prompts` lists them with their arguments.

puq can tell the agent when a resource changes. This is off by default because each change starts a new model request:

```sh
puq config set mcp.notifications true
```

`/mcp notifications` shows which servers support this.

---

## MCP in scripts

`puq -p` waits up to 30 seconds for your servers before it sends the prompt. If a server is not ready, puq prints a warning and continues without its tools.

| Environment variable | Effect |
|----------------------|--------|
| `PUQ_CODE_MCP_TIMEOUT_MS` | Wait this many milliseconds instead. `0` waits without a limit. This also replaces the `timeout` of every server |
| `PUQ_CODE_MCP_REQUIRE_READY=1` | Exit with code `1` if a server is not ready. The prompt is not sent |

---

## Troubleshooting

- **Server doesn't connect:** run `/mcp test <name>`. Check that the program or Docker image exists, required environment variables are set, the URL is reachable, and the token is valid.
- **Server from another tool is missing:** run `/mcp list`. Check `enabledProviders` for user-level foreign sources, `disabledProviders`, `disabledServers` in your user `mcp.json`, and `mcp.enableProjectConfig`.
- **Browser servers (Playwright, Puppeteer) are ignored:** puq code has its own browser and skips these servers. To use one of them instead, run `puq config set browser.enabled false`.
- **An Exa server is ignored:** when puq finds an Exa API key, its own web search uses Exa directly and skips the server. A server that asks for other Exa tools, for example with `tools=web_fetch_exa` in its URL, is always kept.
- **A remote server fails with a certificate error:** set `NODE_EXTRA_CA_CERTS` to the path of your company's certificate file.
