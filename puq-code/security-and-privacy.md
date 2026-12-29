---
title: Security & Privacy
description: What puq code asks before it runs, how it keeps secrets from the model, and what it sends to puq.
parent: puq code
nav_order: 4.5
last_modified_date: 2026-12-29
---

# Security & Privacy

puq code runs on your machine with your user permissions. This page explains what it asks before running, how it keeps secrets away from the model, and what it sends to puq.

| Topic | Default | Details |
|-------|---------|---------|
| Tool calls | Run without asking (`yolo`) | [Tool approval]({% link puq-code/configuration.md %}#tool-approval) |
| Code inside a project folder | Asks once per folder | [Project trust](#project-trust) |
| MCP and language servers inside a project folder | Start without asking | [Project trust](#project-trust) |
| Sandbox for shell commands | Off | [Sandbox](#sandbox-for-shell-commands) |
| Secrets you paste into the prompt | Hidden from the model | [Secrets](#keep-secrets-from-the-model) |
| Optimizer | On after you log in | [Optimizer](#optimizer) |

---

## Project trust

A project can contain code that puq code loads with your permissions:

- custom tools in `.puq/tools/`
- extensions in `.puq/extensions/`, or listed in the project's settings
- JavaScript and TypeScript hooks and commands
- plugins installed for that project
- instruction files in `.puq/model-instructions/`

The first time you open such a folder, puq lists these files and asks **Trust this folder?** The first option, **No, open without this code**, is selected. The answer is saved for the whole git repository. Press `Esc` to quit without answering.

`puq -p`, RPC, and ACP never ask. They follow the saved answer. Without one, they skip the project's code and say so on stderr:

```
Not loaded, because this folder is not trusted: .puq/extensions/deploy.ts. Start puq with --trust-project to load the project's own code.
```

To trust a folder from the command line, for example in CI:

```sh
puq --trust-project
```

This also saves the answer. To be asked again, delete the folder's entry from `~/.puq/agent/project-trust.json`.

If a project has model instructions but no code, puq does not ask and leaves the instructions out. Start puq once with `--trust-project` to use them.

{: .warning }
Trust covers code modules only. Settings, skills, rules, and MCP servers load in every folder. A server with a `command` in the project's `.mcp.json` starts without a question. To ignore MCP files from projects, run `puq config set mcp.enableProjectConfig false`. [Language servers]({% link puq-code/built-in-tools.md %}#language-servers) that a project brings along also start without a question. To turn them off, run `puq config set lsp.enabled false`.

### Command hooks in a project

[Command hooks]({% link puq-code/customization.md %}#hooks) from a project are asked about separately, once for each set of hooks. Sessions without an interactive screen skip them, unless you allow them in your own config or in a `--config` file:

```yaml
hooks:
  trustProject: true
```

The same setting in the project's own `.puq/config.yml` is ignored.

---

## Subagents and approvals

Subagents never stop to ask. They run in `yolo` mode, whatever mode your session uses: you approve the call that starts a subagent, not each command or edit it makes. Your `tools.approval` rules still apply, so use `deny` for tools that no agent should use.

---

## Sandbox for shell commands

Approval decides whether a command may run. A sandbox limits what a running command can do. Turn it on with `bash.sandbox`:

```yaml
bash:
  sandbox: workspace
```

| Value | Effect |
|-------|--------|
| `off` (default) | No sandbox |
| `workspace` | Commands can write only to the project, their working folder, temporary folders, and tool caches. The network stays available |
| `strict` | Same as `workspace`, and commands can connect only to your own machine, not to the network |

- `bash.sandboxWritablePaths` adds folders that commands may write to.
- `bash.sandboxNetwork` (`auto`, `allow`, `deny`) overrides the network rule.
- `.git/hooks`, `.git/config`, `.puq`, and `.claude` stay read-only.
- macOS uses the built-in `sandbox-exec`. On Linux, install `bubblewrap` first; without it, commands fail instead of running unprotected.
- Commands you run yourself with `!` are never sandboxed.
- The sandbox covers only the `bash` tool. It does not limit code that the agent runs with `eval`, MCP servers, or hooks.

---

## Keep secrets from the model

puq code can replace API keys, tokens, and passwords with placeholders before anything is sent to the model. When the agent uses a placeholder in a tool call, the real value is filled in on your machine. The value is hidden again in the tool's output.

Set the scope with `secrets.enabled`:

| Value | What is hidden |
|-------|----------------|
| `auto` (default) | Secrets you paste, and secrets you save by name |
| `on` | Also environment variables with names such as `KEY`, `TOKEN`, `SECRET`, or `PASSWORD`, values from `secrets.yml`, common token formats (GitHub, OpenAI, AWS, JWT, private keys, …), and passwords in connection URLs |
| `off` | Nothing |

```yaml
secrets:
  enabled: on
```

An older `enabled: true` is read as `on`, and `enabled: false` as `off`.

### When you paste a secret

If pasted text looks like a credential, puq asks before adding it to the prompt:

| You do | Result |
|--------|--------|
| Type a name and press `Enter` | Saves the value as `@s:<name>` |
| Press `Enter` without a name | Hides the value for this session only |
| Press `Esc` | Pastes it as plain text |

### Saved secrets

```sh
puq secrets add stripe-key                     # type the value into a hidden prompt
pbpaste | puq secrets add stripe-key --stdin   # or read it from stdin (macOS clipboard)
puq secrets                                    # list names and where they are stored
puq secrets rename stripe-key stripe-live
puq secrets rm stripe-live
```

Inside a session, use `/secrets`, `/secrets add [name]`, and `/secrets rm <name>`. No command prints a saved value.

Mention a secret as `@s:<name>` to let the agent use it:

```
Call the Stripe API with @s:stripe-key and list the last five charges.
```

Names can contain lowercase letters, digits, `.`, `_`, and `-`, up to 64 characters.

{: .warning }
Saved secrets are stored in `~/.puq/agent/agent.db`, which only your user can read. They are encrypted when puq can use the system keychain. Otherwise they are stored as plain text, and puq says so when you save one. Run `puq secrets` to see which applies to your machine.

### Your own patterns

When `secrets.enabled` is `on`, puq also reads `~/.puq/agent/secrets.yml` and `<project>/.puq/secrets.yml`:

```yaml
- type: plain
  content: my-internal-token-value

- type: regex
  content: "acme_[a-z0-9]{32}"
  flags: i                     # ignore upper and lower case

- type: plain
  content: hunter2
  mode: replace
  replacement: "[password]"
```

| Field | Effect |
|-------|--------|
| `mode: replace` | The model sees only the text in `replacement`. puq does not put the real value back, not even in tool calls |
| `friendlyName` | A label in the placeholder, so that the model knows what it stands for |

Values with fewer than 8 characters are hidden only with `mode: replace`.

### What is not hidden

- Output of commands you run yourself with `!`
- Text you type instead of paste. With `on`, common token formats are still hidden
- Files that a tool or extension writes by itself
- With `on`, values found only by scanning can still appear in an HTML export

---

## Optimizer

The optimizer lowers token use. It ranks search results, shortens long tool output, and picks the tools a session needs. It works only while you are logged in to puq, and its own requests are charged to your puq balance.

To do this, it sends parts of your prompts, code, and tool output to puq. Every folder is included unless you exclude it. It never sends:

- files named `.env*`, `*.pem`, `*.key`, `*.p12`, `id_rsa*`, `id_ed25519*`, or `id_ecdsa*`, and files with `secret` or `credential` in the name
- anything from a folder you exclude
- commands, and their output, that mention one of these paths (best effort)

Common token formats are masked before anything is sent.

| Command | Action |
|---------|--------|
| `/optimizer` | Show whether the optimizer is on |
| `/optimizer status` | Show the connection, excluded folders, and this session's usage |
| `/optimizer on`, `/optimizer off` | Turn it on or off. The choice is saved |
| `/optimizer exclude <folder>` | Never send anything from this folder |
| `/optimizer exclude` | List excluded folders |
| `/optimizer exclude -<folder>` | Remove an exclusion |
| `/optimizer report [days]` | Create a report on your machine about repeated reads and large outputs in your sessions |

{: .note }
`puq find` and the [`find` tool]({% link puq-code/built-in-tools.md %}#find-code-by-meaning) also send code to puq. They skip credential files, but they do not use the exclusion list. The `find` tool is off by default.

---

## Project `.env` files

A project's `.env` file cannot change where puq code connects or stores its data. Variables such as `PUQ_BASE_URL`, `PUQ_CODE_CODING_AGENT_DIR`, `PUQ_CODE_INSTALL_DIR`, and `PUQ_CODE_DISABLE_UPDATES` are ignored there, and puq names them in a warning at startup. Set them in your shell or in `~/.puq/agent/.env`.

---

## Other things to know

- **Git reads.** When puq checks status or diffs by itself, it does not run filters or diff programs that a repository's git config defines. Git commands that you or the agent run in the shell still do.
- **Author photos in `puq git`.** The git UI sends a hash of each commit author's email address to Gravatar. For GitHub repositories, it also sends the address to GitHub, together with your `GITHUB_TOKEN` or `GH_TOKEN` if one is set. Turn this off with `puq config set git.avatars false`.
- **Traces and metrics.** puq can send them to your own OpenTelemetry server. This happens only if you [set an address for it]({% link puq-code/automation-and-integrations.md %}#traces-and-metrics).
- **Usage dashboard.** `puq stats` listens only on your machine. If you open it to a network with `--host`, add its public name to `PUQ_CODE_STATS_ALLOWED_HOSTS`; other public names are refused.
- **Your own Chrome.** The browser relay gives the agent your logged-in tabs, so sites see its actions as yours. See [Browser & Media]({% link puq-code/browser-and-media.md %}#use-your-own-chrome).
