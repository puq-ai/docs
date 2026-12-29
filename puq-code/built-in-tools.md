---
title: Built-in Tools
description: The tools the puq code agent uses, the file types it can read, and how it runs shell commands.
parent: puq code
nav_order: 6.5
last_modified_date: 2026-12-29
---

# Built-in Tools

The agent works through tools: it reads and edits files, runs commands, and searches the web. You don't call these tools yourself. This page explains what they can do and which settings change them.

---

## Default tools

| Tool | What the agent does with it |
|------|-----------------------------|
| `read` | Reads files, folders, web pages, archives, databases, and git history |
| `grep`, `glob` | Searches file contents, and finds files by name |
| `code_search` | Finds code by asking a question. Available while the [optimizer]({% link puq-code/security-and-privacy.md %}#optimizer) is on |
| `edit`, `write` | Changes files and creates new ones |
| `bash` | Runs shell commands |
| `eval` | Runs Python and JavaScript, and controls the [built-in browser]({% link puq-code/browser-and-media.md %}) |
| `web_search` | Searches the web |
| `task` | Starts [subagents]({% link puq-code/plan-mode-and-subagents.md %}#subagents) |
| `wait` | Waits for background work |
| `todo` | Keeps a task list |
| `ask` | Asks you a question. Interactive sessions only |

Less common tools are loaded when the agent needs them, which keeps each request small. Examples are `lsp` ([language servers](#language-servers)), `debug` ([a debugger](#debugger)), `ast_edit` ([changes many files at once](#change-many-files-at-once)), and the tools of your [MCP servers]({% link puq-code/mcp.md %}).

You can also ask puq about itself, for example `How do I add an MCP server?`. It has its own documentation built in. In an interactive session, it can also [change its settings for you]({% link puq-code/configuration.md %}#ask-puq-to-change-a-setting). It asks you first.

To limit the built-in tools for one run:

```sh
puq --tools read,grep,glob   # the agent can read and search, but not change files
puq --no-tools               # no file, search, or shell tools
```

These flags don't turn off MCP servers, media, puq apps, or `code_search`. To turn those off as well, see [MCP]({% link puq-code/mcp.md %}#managing-servers), [puq apps and workflows](#puq-apps-and-workflows), and `/optimizer off`.

To block or confirm a tool, use [approval rules]({% link puq-code/configuration.md %}#per-tool-rules).

### Optional tools

These tools are off by default:

| Tool | Setting | What it adds |
|------|---------|--------------|
| `find` | `find.enabled` = `on` | [Finds code by meaning](#find-code-by-meaning) |
| `ast_grep` | `astGrep.enabled` = `true` | Searches code by syntax, not text |
| `github` | `github.enabled` = `true` | [Searches GitHub, creates and checks out pull requests, and watches Actions runs]({% link puq-code/git-and-github.md %}#the-github-tool). Needs the `gh` command |
| Computer use | `computer.enabled` = `true` | [Controls desktop apps]({% link puq-code/browser-and-media.md %}#computer-use) |
| Checkpoints | `checkpoint.enabled` = `true` | [Keeps long investigations out of the conversation](#checkpoints) |
| Obsidian | `vault.enabled` = `true` | Reads, searches, and edits the notes in your Obsidian vaults. Needs the Obsidian app, version 1.12.7 or newer, with **Settings → General → Command line interface** turned on |

For example:

```sh
puq config set github.enabled true
```

---

## What the agent can read

| Type | Example | What the agent gets |
|------|---------|---------------------|
| Code and text | `src/app.ts` | The file. For code files over 400 lines, an outline first, then the lines it asks for |
| Images | `photo.png` | The image. HEIC, HEIF, and AVIF photos need `ffmpeg` 8.1 or newer |
| A question about an image | `photo.png?q=What does the error say?` | Only the answer, as text. This keeps the image out of the conversation |
| SVG | `logo.svg`, `logo.svg:img` | The source, or the picture |
| Videos | `demo.mp4` | A grid of frames. Needs `ffmpeg` |
| PDF | `report.pdf` | The text. `report.pdf:p3.png` returns page 3 as an image |
| Office files and e-books | `.docx`, `.xlsx`, `.pptx`, `.epub` | The text. Older `.doc`, `.xls`, and `.ppt` files are not converted |
| Jupyter notebooks | `analysis.ipynb` | The cells as text. The agent can also change cells, but it does not run them |
| Archives | `app.zip`, `app.zip:src/main.ts` | The file list, or one file inside the archive. `.tar.gz`, `.7z`, `.rar`, `.iso`, `.jar`, `.apk`, `.deb`, and others work too |
| SQLite databases | `data.db`, `data.db:users`, `data.db:users:42` | The tables, a table's columns and sample rows, or one row |
| Rows of a table | `data.db:users?where=city='Berlin'&limit=20` | The matching rows |
| Web pages | `https://example.com` | The page as Markdown |

To see what the agent sees, use `puq read` in your terminal:

```sh
puq read report.pdf
puq read app.zip:src/main.ts
puq read "data.db?q=SELECT count(*) FROM users"
```

### Parts of a file

Add line numbers to read only a part. You can use these addresses in your prompt, too.

| Address | Result |
|---------|--------|
| `src/app.ts:50-100` | Lines 50 to 100 |
| `src/app.ts:50+20` | 20 lines, starting with line 50 |
| `src/app.ts:5-16,90-120` | Two parts |
| `src/app.ts:-40` | The last 40 lines |
| `src/app.ts:raw` | The file exactly as it is, without line numbers |

Code files with 400 lines or more are shown as an outline first. To turn the outline off, run `puq config set read.summarize.enabled false`. The agent then reads the text itself, 300 lines at a time.

### Web pages

Give the agent a link, and it reads the page as Markdown. For many sites, puq uses the site's own data instead of the web page. The result is shorter and has no menus or ads:

| Area | Sites |
|------|-------|
| Code | GitHub (repositories, files, commits, issues, pull requests), GitLab |
| Packages | npm, PyPI, crates.io, RubyGems, Packagist, NuGet, Homebrew, Docker Hub, pkg.go.dev |
| Documentation | MDN, docs.rs, Read the Docs, RFCs |
| Questions and news | Stack Overflow and other Stack Exchange sites, Hacker News, Bluesky |
| Science and data | arXiv, bioRxiv, PubMed, Semantic Scholar, Hugging Face, Wikipedia, Wikidata, SEC filings |
| Security | NVD, OSV, CISA (list of known exploited vulnerabilities) |
| Video | YouTube: the description and the transcript |

- To get the page itself, add `:raw` to the link.
- For YouTube, puq downloads `yt-dlp` the first time. If the transcript is missing then, ask again. Videos without subtitles have no transcript.
- GitHub limits how much you can read without an account. To raise the limit, set the `GITHUB_TOKEN` variable.
- To stop the `read` tool from opening web pages, run `puq config set fetch.enabled false`.

### Git history

The agent can read your repository through `git://` addresses. They are read-only and never run programs that a repository's git config defines.

| Address | Content |
|---------|---------|
| `git://status` | Changed and untracked files |
| `git://log?limit=20` | Recent commits |
| `git://diff`, `git://diff/staged` | Changes that are not committed yet |
| `git://diff/main...HEAD` | Changes between two points |
| `git://show/main:src/app.ts` | A file as it was on a branch, tag, or commit |
| `git://commit/<commit>`, `git://branch/<name>`, `git://tag/<name>` | One commit, branch, or tag |

### Files on other machines

The agent can read, search, and write text files on servers that you reach with SSH. Add a server once:

```sh
puq ssh add web1 --host 203.0.113.10 --user deploy
puq ssh list
puq ssh remove web1
```

Then mention the file in your prompt:

> Compare `ssh://web1/etc/nginx/nginx.conf` with the config in this repository.

The server is saved in `.puq/ssh.json` of the project. Add `--scope user` to use it in every project. `--port` sets another port, and `--key` the path of your SSH key.

---

## How files are edited

- **Changed files are protected.** If a file changed since the agent last read it, the edit is refused and the agent reads the file again.
- **Generated files are protected.** The agent can't edit files marked as auto-generated. Turn this off with `puq config set edit.blockAutoGenerated false`.
- **Formatting is kept.** If a file already follows your project's formatter (Prettier, Biome, gofmt, rustfmt, Ruff, or Black), puq formats it again after each change. Turn this off with `puq config set format.onWrite off`.

The agent can also write to one file inside a `.zip` or `.tar.gz` archive, and add, change, or delete rows in a SQLite database:

> In `app.zip`, set `debug` to `false` in `config/app.json`.

If an edit breaks the syntax of a file, the agent gets a warning. To let your `smol` model repair such a file, run `puq config set edit.autoRepair.enabled true`.

`edit.mode` selects the editing method. The default, `hashline`, suits most models. Two modes behave differently:

| Mode | Behavior |
|------|----------|
| `none` | Removes the `edit` tool. The agent changes files with shell commands |
| `magic_edit` | The agent describes the change, and your `smol` model writes it. Uses extra requests |

### Change many files at once

For the same change in many places, the agent can use `ast_edit`. It looks for a code pattern, not for text, so it ignores matches in comments and strings. Example:

> Replace every `assertEqual(a, b)` in `tests/` with `expect(a).toBe(b)`.

puq first collects all changes as a preview. The files change only after the agent has confirmed the preview. It works with most programming languages. To turn it off, run `puq config set astEdit.enabled false`.

### Merge conflicts

Ask the agent to fix them, for example `Resolve the merge conflicts`. See [Merge conflicts]({% link puq-code/git-and-github.md %}#merge-conflicts).

---

## Shell commands

The agent's shell is part of puq code and understands Bash syntax.

- **Your shell config is mostly ignored.** With zsh, your aliases and functions are not available. With Bash, puq takes them from `~/.bashrc`, except aliases for basic commands such as `ls` and `grep`.
- **State is kept.** Variables and functions carry over from one command to the next in the same session.
- **Common commands are built in.** `grep`, `sed`, `jq`, `rm`, and others don't come from your `PATH`. `env grep …` runs your system's version.
- **Prompts are turned off.** Pagers and editors don't open, and `CI=true` is set. Set `PUQ_CODE_BASH_NO_CI=1` to leave `CI` unset.
- **direnv works.** An `.envrc` that you approved with `direnv allow` is loaded. Turn this off with `puq config set bash.direnv off`.

### Commands that need your input

For commands such as `sudo` or `ssh`, the agent can open a terminal in the prompt area. What you type goes to the command; passwords are not shown. Press `Esc` twice to stop the command. `--no-pty` turns this off.

### Long commands and long output

- A command stops after 5 minutes unless the agent asks for more time.
- A command that runs longer than one minute continues in the background. See [Background work]({% link puq-code/long-running-work.md %}#background-work).
- Long output is shortened before the agent reads it. The full output is saved, and the agent can open it when needed. To send the full output of common commands instead, run `puq config set shellMinimizer.enabled false`.

| Setting | Default | Description |
|---------|---------|-------------|
| `tools.maxTimeout` | `0` | Longest time in seconds that the agent can give a tool. `0` means no extra limit. Each tool also has its own limit, for example one hour for `bash`. For `bash` and `eval`, the agent can also ask for no time limit. Then this setting has no effect |
| `bash.autoBackground.enabled` | `true` | Move long commands to the background |
| `bash.autoBackground.thresholdMs` | `60000` | When to do that, in milliseconds |
| `tools.artifactSpillThreshold` | `50` | Output above this size in KB is saved to a file, and the agent sees only a part |
| `tools.outputMaxColumns` | `768` | Longer lines are cut. `0` means no limit |

### Servers

Ask the agent to start your development server, for example `Start the dev server and check the start page`. The agent gives the server a name, waits until it answers, and keeps it running in the background. If it starts a server with the same name again, the old one is replaced. You can see and stop these servers with `/ps` or [`puq ps`]({% link puq-code/long-running-work.md %}#background-work). They stop when you close puq.

---

## Python and JavaScript

The `eval` tool runs code in a session that keeps its variables. For Python, puq uses the first one that works:

1. `python.interpreter`, if you set it
2. the active or project virtual environment (`.venv` or `venv`)
3. puq's own environment in `~/.puq/python-env`
4. `python` or `python3` on your `PATH`

Check it with `puq setup python --check`. To turn a language off, set `eval.py` or `eval.js` to `false`. If both are off, the built-in browser and computer use are off too.

- Python and JavaScript each keep their own variables. To start a new Python for every call, set `python.kernelMode` to `per-call`.
- A call stops after 30 seconds unless the agent asks for more time.
- The code can't ask you for input. In Python, `input()` fails.
- Charts and tables appear in the transcript as images or text.
- The agent can install packages. Python packages go into the Python environment from the list above. JavaScript packages go into a folder that puq manages, so your project doesn't change.
- The agent can load a script and keep working with what it defines, for example `Load analysis.py and plot the result`.

---

## Debugger

The agent can run your program step by step. It sets breakpoints, reads variables, evaluates expressions, and looks at the call stack. It can also connect to a program that is already running. Example:

> The total is wrong for order 1042. Set a breakpoint in `calculateTotal` and find out why.

This works when a debug adapter for your language is installed:

| Language | Adapter |
|----------|---------|
| Python | `debugpy` |
| JavaScript, TypeScript | [`vscode-js-debug`](https://github.com/microsoft/vscode-js-debug), see below |
| Go | `dlv` |
| C, C++, Rust | `lldb-dap`, `codelldb`, or `gdb` |
| Zig | `lldb-dap` or `codelldb` |
| Swift | `lldb-dap` |
| C#, F# | `netcoredbg` |
| Kotlin | `kotlin-debug-adapter` |
| Ruby | `rdbg` |
| PHP | `php-debug-adapter` |
| Dart, Flutter | `dart` |
| Elixir | `elixir-ls-debugger` |
| Bash | `bash-debug-adapter` |

For JavaScript and TypeScript, puq looks for the file `dapDebugServer.js` of `vscode-js-debug`: first in the Mason folder of Neovim, then in `~/.local/opt/js-debug/src/`. If the file is in another place, set the variable `JS_DEBUG_DAP_SERVER` to its path.

To add an adapter, create `.puq/dap.json` in the project or `~/.puq/agent/dap.json`:

```json
{
  "adapters": {
    "my-adapter": { "command": "my-debug-server", "args": ["--stdio"], "fileTypes": [".xyz"] }
  }
}
```

To turn the debugger off, run `puq config set debug.enabled false`.

---

## Language servers

If a language server for your project is installed, puq uses it. puq knows more than 50 servers, for example `typescript-language-server`, `pyright`, `gopls`, `rust-analyzer`, and `clangd`. It does not install them for you.

With a language server, the agent can:

- see errors right after it writes a file
- find definitions, implementations, and all uses of a function
- rename a symbol in all files, or a file together with its imports
- apply quick fixes, such as adding a missing import
- check the whole project for errors

How puq finds a server:

- puq looks in your project's own tools first, then on your `PATH`.
- Most servers need a project file, such as `tsconfig.json`, `go.mod`, or `compile_commands.json`. If no server starts, ask the agent which language servers it found. If your server is not in the list, puq did not find its program or the project file.

| Setting | Default | Description |
|---------|---------|-------------|
| `lsp.enabled` | `true` | Use language servers. `puq --no-lsp` turns them off for one run |
| `lsp.diagnosticsOnWrite` | `true` | Show errors to the agent after it writes a file |
| `lsp.diagnosticsOnEdit` | `false` | Show errors after it edits a file, too |
| `lsp.formatOnWrite` | `false` | Format files with the language server after a write |
| `lsp.shared` | `true` | Several puq windows in one project share the same server |

To change, add, or turn off a server, create `<project>/.puq/lsp.json` or `~/.puq/agent/lsp.json`:

```json
{
  "servers": {
    "eslint": { "disabled": true },
    "my-server": {
      "command": "my-language-server",
      "args": ["--stdio"],
      "fileTypes": [".xyz"],
      "rootMarkers": ["xyz.config"]
    }
  }
}
```

[Subagents]({% link puq-code/plan-mode-and-subagents.md %}#subagents) don't use language servers, unless you set `task.enableLsp` to `true`.

---

## Checkpoints

When the agent looks for the cause of a problem, it often reads many files that don't matter later. With checkpoints, it marks a point first, investigates, and then keeps only a short report. The rest is removed from the conversation, which saves space and cost.

```sh
puq config set checkpoint.enabled true
```

The agent decides when to use it. You can also ask, for example `Use a checkpoint and find out why the login test fails`. Checkpoints don't change files back. For that, use [`/undo`]({% link puq-code/working-in-a-session.md %}#undoing-changes) in a git repository.

---

## Find code by meaning

`puq find` searches a project for code that matches a description. It uses your puq balance:

```sh
puq find "where is the request body size limited?"
puq find "retry with backoff" src/ --keyword retry
```

To let the agent use the same search, turn on the `find` tool:

```sh
puq config set find.enabled on
```

A search by the agent takes at most 20 seconds and then returns what it has found. Change the limit with `find.timeoutMs`.

---

## puq apps and workflows

With a puq API key, the agent can also work with your puq account when you ask it to:

- Run a published app, for example to create a QR code or convert a PDF.
- Create, edit, publish, test, and run [workflows]({% link workflows/index.md %}).

> Create a workflow that posts new form responses to Slack.

Connections can only be created in the puq dashboard. Runs are charged to your puq balance.

To confirm these actions first, add approval rules:

```yaml
tools:
  approval:
    puq_app.run: prompt
    puq_workflow.run: prompt
    puq_workflow.trigger: prompt
    puq_workflow.publish: prompt
```

In the default `yolo` mode, the agent can also delete a workflow without asking. All other modes ask first. To be asked in `yolo` mode too, add `puq_workflow: prompt`, which covers every workflow action.

To turn these tools off, run `puq config set puq.tools.enabled false`.
