---
title: CLI Reference
description: Commands and flags for the puq command-line tool.
parent: puq code
nav_order: 2
last_modified_date: 2026-12-29
---

# CLI Reference

```sh
puq [command] [flags] [messages...]
```

If the first argument is not a known command, `puq` starts a session and uses the arguments as the first message. For example, `puq "fix the build"` starts a session with that prompt, while `puq models` runs the `models` command.

- `puq --help` lists commands and common flags.
- `puq <command> --help` shows the flags of a single command.

---

## Starting a session

```sh
puq                                     # interactive session
puq "List all .ts files in src/"        # with an initial prompt
puq @prompt.md @image.png "Describe"    # attach files/images with @
puq -p "List all .ts files in src/"     # non-interactive: print and exit
puq --continue "What did we discuss?"   # continue the last session in this folder
```

- `@<path>` attaches a file or image to the first message.
- Piped input (stdin) is used as the prompt. If you also pass a message, the piped text comes first.
- Several messages are sent one after another in the same session, for example `puq -p "Run the tests" "Fix what failed"`.
- `--` ends flag parsing; everything after it is treated as message text.

---

## Common flags

### Session and workspace

| Flag | Description |
|------|-------------|
| `--cwd <dir>` | Directory to start in |
| `--add-dir <dir>` | Add another workspace directory (repeatable) |
| `--profile <name>` | Use an isolated profile (separate auth, sessions, settings) |
| `--config <file>` | Load an extra `config.yml`-style file for this run (repeatable) |
| `--no-session` | Don't save the session |
| `--session-dir <dir>` | Directory for session storage and lookup |
| `-c`, `--continue` | Continue the last session in this folder |
| `-r`, `--resume [id]` | Resume a session by ID, or open the session picker |
| `--fork <id>` | Copy a saved session into a new one |
| `--session-id <uuid>` | Open the session with this ID, or start a new one under it |
| `--from-claude` / `--from-codex` | Import a Claude Code or Codex session |
| `--goal <objective>` | Start a session with a [goal]({% link puq-code/long-running-work.md %}#goals) |
| `--trust-project` | Trust this folder and load its own tools, extensions, and TypeScript hooks. [Command hooks]({% link puq-code/security-and-privacy.md %}#command-hooks-in-a-project) are asked about separately. See [Project trust]({% link puq-code/security-and-privacy.md %}#project-trust) |
| `--export <file> [output.html]` | Export a session file to HTML and exit |

### Models and thinking

| Flag | Description |
|------|-------------|
| `--model <id>` | Model to use, e.g. `puq/claude-sonnet-5`. Fuzzy matching works: `sonnet`, `gpt-5.4`, `puq/openai/gpt-5.4` |
| `--smol <id>` | Fast model for lightweight tasks |
| `--slow <id>` | Reasoning model for thorough analysis |
| `--plan <id>` | Model for planning |
| `--preset <name>` | Use a [model preset]({% link puq-code/model-presets-and-routing.md %}#model-presets) |
| `--advisor` | Let a second model [review the work]({% link puq-code/model-presets-and-routing.md %}#advisor) |
| `--prewalk`, `--prewalk-into <id>`, `--no-prewalk` | [Hand over to a cheaper model]({% link puq-code/model-presets-and-routing.md %}#prewalk) at the first file change |
| `--models <a,b,c>` | Show only these models in `/model` and `Alt+P` |
| `--api-key <key>` | API key for the selected provider for this run (not saved; requires explicit model selection) |
| `--thinking <level>` | `off`, `minimal`, `low`, `medium`, `high` (default), `xhigh`, `max`, or `auto` |
| `--hide-thinking` | Hide the model's thinking. This is the default. Press `Ctrl+T` to show it |

### Tools and approvals

| Flag | Description |
|------|-------------|
| `--tools <a,b,c>` | Limit the built-in tools to these. MCP, media, and some puq tools stay on |
| `--no-tools` | Turn off the built-in tools for files, search, and commands. MCP, media, and some puq tools stay on |
| `--no-pty` | Run bash commands without an interactive terminal (PTY) |
| `--no-lsp` | Disable language-server features |
| `--approval-mode <mode>` | `always-ask`, `write`, `auto`, or `yolo` (see [Configuration](/puq-code/configuration/#tool-approval)) |
| `--auto-approve`, `--yolo` | Use `yolo` approval mode (explicit policies can still prompt or deny; see [Configuration](/puq-code/configuration/#per-tool-rules)) |
| `--plan-yolo` | [Plan first, then build]({% link puq-code/plan-mode-and-subagents.md %}#headless-plan-then-build) without asking |
| `--max-time <duration>` | Stop after a duration (`600`, `10m`, `1h`) |
| `--warn-cost <usd>` | Warn once this much is spent |
| `--max-cost <usd>` | [Stop once this much is spent]({% link puq-code/long-running-work.md %}#spending-limits) |

### Extensions, skills, and prompts

| Flag | Description |
|------|-------------|
| `-e`, `--extension <path>` | Load an extension (repeatable) |
| `--hook <path>` | Load a hook file (repeatable) |
| `--no-extensions` | Disable extension discovery |
| `--skills <globs>` | Only load matching skills (e.g. `git-*,docker`) |
| `--skill <path>` | Load a skill from any file or folder (repeatable) |
| `--no-skills` | Disable skills |
| `--no-rules` | Disable rules |
| `--no-context-files` | Don't load `AGENTS.md`, `CLAUDE.md`, and other context files |
| `--plugin-dir <dir>` | Load plugins from a local folder (repeatable) |
| `--system-prompt <text\|file>` | Replace the system prompt |
| `--append-system-prompt <text\|file>` | Append text to the system prompt |

---

## Print mode (non-interactive)

`-p` / `--print` runs a single prompt, writes the answer to stdout, and exits. Use it for scripts and CI. If the input is not a terminal, for example in a pipe, puq works this way even without `-p`.

```sh
# Plain text answer
puq -p "Summarize the changes in the last commit"

# Structured JSON events
puq -p --mode json "List every TODO in src/" > todos.json

# Pipe text in and say what to do with it
git diff | puq -p "Review this diff"
```

Useful options in print mode:

| Flag | Description |
|------|-------------|
| `--mode json` | Write one JSON event per line instead of text |
| `--print-thoughts` | Include thinking blocks in the output |
| `--no-title` | Skip session title generation |
| `--output-schema <json\|@file>` | Require the final answer to be JSON matching a JSON Schema |
| `--wait-async` | Wait for background work and let the agent use the results |

Example with an output schema:

```sh
puq -p --output-schema '{"type":"object","properties":{"ok":{"type":"boolean"}},"required":["ok"]}' \
  "Do the tests in test/ pass?"
```

Only the JSON is written to stdout. With `--mode json`, it is in an extra event with the type `structured_output`.

If the answer doesn't match the schema, puq asks the model to correct it, up to two times. After that it exits with code `1`.

### Exit codes

| Code | Meaning |
|------|---------|
| `0` | The run was successful |
| `1` | The run failed, reached `--max-time`, or the answer never matched the schema |
| `2` | Wrong usage, such as an unknown flag or an invalid flag value |
| `3` | The run reached `--max-cost` |
| `129`, `130`, `143` | The run was stopped from outside: the terminal was closed, `Ctrl+C` was pressed, or the process was ended |

### Output modes

| Mode | Description |
|------|-------------|
| `text` | Default. TUI when interactive, plain text with `-p` |
| `json` | JSON event stream |
| `rpc` | Newline-delimited JSON commands and events over stdio |
| `rpc-ui` | Same as `rpc`, and your program can also answer questions from tools such as `ask` |
| `acp` | ACP (Agent Client Protocol) server, same as `puq acp` |

---

## Commands

| Command | Purpose |
|---------|---------|
| `login` | Log in with your puq API key (`puq login puq`) |
| `models` | List, search, and refresh available models |
| `config` | Read and change settings (`list`, `get`, `set`, `reset`, `path`, `init-xdg`) |
| `update` | Install the newest release. `-l` updates your plugins instead |
| `setup` | Run the setup again, or check Python with `setup python --check` |
| `commit` | [Commit your changes]({% link puq-code/git-and-github.md %}#commits) with a generated message |
| `git` | [Review, stage, and commit changes]({% link puq-code/git-and-github.md %}#the-git-view) in a full-screen view |
| `find` | Semantic code search: describe a behavior, get matching files and lines |
| `read <path>` | Print what the agent sees when it reads a file, folder, or web page. [Addresses]({% link puq-code/built-in-tools.md %}#what-the-agent-can-read) such as `src/app.ts:50-100` work too |
| `worktree`, `wt` | Create [git worktrees]({% link puq-code/git-and-github.md %}#work-on-two-things-at-once), and list or remove the ones in `~/.puq/wt` |
| `mv <from> <to>` | Move a project folder together with its sessions |
| `ps` | List, follow, and stop [background work]({% link puq-code/long-running-work.md %}#background-work) |
| `secrets` | Manage [saved secrets]({% link puq-code/security-and-privacy.md %}#saved-secrets) |
| `browser-relay` | Let the agent [use your own Chrome]({% link puq-code/browser-and-media.md %}#use-your-own-chrome) |
| `plugin`, `install` | Install and manage plugins/extensions |
| `agents unpack` | Save the [built-in agents]({% link puq-code/plan-mode-and-subagents.md %}#built-in-agents) as files, so you can change them |
| `skill list` | List the skills that puq finds in a folder |
| `cleanse` | [Fix all errors](#fix-all-errors-in-a-project) that the project's checks report |
| `compress` | [Shorten a text](#shorten-a-text-for-the-agent) that the agent reads |
| `acp` | Run puq as an ACP (Agent Client Protocol) server |
| `github install` | Add a GitHub Actions workflow so collaborators can comment `/puq <request>` on issues and PRs |
| `usage` | Show your puq balance and usage. Add `--json` for scripts |
| `stats` | Open a [dashboard](#usage-dashboard) with your requests, tokens, and costs |
| `ssh` | Manage SSH host configurations |
| `completions` | Print a shell completion script (bash, zsh, fish) |
| `play` | Play a screen recording made with `/record`, or convert it with `-o`. `-s 2` plays it twice as fast, and `-i 1` shortens pauses to one second |
| `shell` | Open the agent's shell |
| `debug` | Inspect a running session |
| `gc` | [Clean up old data](#clean-up-old-data) |

This table lists the most common commands. Run `puq --help` for the full list and `puq <command> --help` for the options of each command.

---

## Usage dashboard

```sh
puq stats
```

This opens a page in your browser with your requests, errors, tokens, and costs, by model and by project. The page runs on your computer at `http://localhost:3847`. Press `Ctrl+C` in the terminal to stop it.

| Option | Description |
|--------|-------------|
| `-s`, `--summary` | Print the numbers in the terminal instead |
| `-p`, `--port <number>` | Use another port |

The costs are estimates from your saved sessions, not your bill. For your balance, run `puq usage`.

---

## Fix all errors in a project

`puq cleanse` runs the checks of your project, such as a linter or a type checker. Then several subagents fix the errors, each in different files. At the end, puq runs the checks again.

```sh
puq cleanse                # choose a check from a list
puq cleanse --all          # run every check that puq finds
puq cleanse "ts errors"    # describe it, and puq finds the right command
```

| Option | Description |
|--------|-------------|
| `-t`, `--tests` | Also run your tests |
| `-n`, `--agents <number>` | Most subagents at the same time (default 32) |
| `-m`, `--model <id>` | Model for the subagents (default: your `smol` model) |

The checks must be installed and set up in your project. The exit code is `0` if no errors are left, and `1` if some remain.

In a session, use `/cleanse`.

---

## Shorten a text for the agent

A long `AGENTS.md` or prompt costs tokens in every request. `puq compress` rewrites such a text in a short style. Rules get a shorter wording but keep their meaning. Numbers, code, and names stay as they are.

```sh
puq compress AGENTS.md                 # print the short version
puq compress AGENTS.md -o short.md     # save it to a file
puq compress "docs/**/*.md" -i         # replace all these files
```

puq also lists what it left out and why, so you can check it. The result is written for the agent and is hard to read for people. Keep the original if your team reads it.

---

## Clean up old data

```sh
puq gc             # only show what can be cleaned up
puq gc --apply     # do it
```

puq deletes saved data that no session uses anymore, and moves sessions older than 30 days to an archive. `--resume` no longer finds archived sessions. The newest 20 sessions, and the newest 10 of each folder, always stay.

| Option | Description |
|--------|-------------|
| `--archive`, `--blobs`, `--wal` | Only move old sessions, only delete unused data, or only shrink the databases |
| `--stale` | Only delete old debug reports and other leftovers. A normal `puq gc` skips them, unless you set `gc.stale` to `true` |
| `--cold-archive-after-days <days>` | Age after which a session is moved |

To change these limits for good, set `gc.coldArchiveAfterDays`, `gc.retainNewestGlobal`, or `gc.retainNewestPerCwd`.
