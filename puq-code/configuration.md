---
title: Configuration
description: Configure puq code settings, profiles, and tool approval.
parent: puq code
nav_order: 4
last_modified_date: 2026-12-29
---

# Configuration

puq code settings are stored in YAML files. You can edit them directly, use the `/settings` panel inside a session, or use the `puq config` command.

For the settings themselves, see the [Settings Reference]({% link puq-code/settings-reference.md %}).

---

## Settings files

| File | Scope |
|------|-------|
| `~/.puq/agent/config.yml` | Global (all projects) |
| `<project>/.puq/config.yml` | Project only |
| `--config <file>` | Extra file for a single run |

`<project>` is the folder where you start puq. puq does not look for this file in parent folders.

These are the default paths. `puq config path` prints the folder that is in use, for example with a [profile](#profiles).

To keep sessions, logs, and caches in the XDG folders instead, run `puq config init-xdg` once, and set `XDG_DATA_HOME`, `XDG_STATE_HOME`, and `XDG_CACHE_HOME` in your shell. `config.yml` stays where it is. Existing sessions, your login, and saved secrets are not moved, so run `puq login puq` again afterwards.

{: .note }
In YAML, each dot in a setting name starts a new level. Write `tools.approvalMode` as `tools:` with `approvalMode:` below it. A line such as `tools.approvalMode: write` has no effect.

### Ask puq to change a setting

You can also tell the agent what you want:

> Use a light theme, and don't show tool calls.

puq shows you the change and asks whether to allow it. If you don't answer within a few seconds, nothing changes. The change applies to this session. To keep it, tell the agent to save it. The agent can't see your API keys this way.

### When changes apply

In a running session, puq applies changes to these files right away. If a value is invalid, puq keeps the last valid one. `puq -p` and editors read the files only at the start.

Changes to tools, skills, and MCP servers can wait until the next request would not cost extra. To apply them now, run `/reload`.

### Migration from `.puq-code`

Current releases use `.puq` for user and project configuration. On startup, the default global `~/.puq-code` directory is moved to `~/.puq` when the destination has no data. Legacy XDG roots named `puq-code` are also migrated where configured. Existing populated destinations are left separate instead of being merged or overwritten.

Project-local `.puq-code` folders are not automatically renamed. Review and move their configuration into `<project>/.puq` yourself, preserving any settings already there. Run `puq config path` to inspect the active agent configuration directory, especially when using profiles or directory overrides.

### Precedence

When the same setting is defined in several places, the highest one wins:

1. Environment override declared for the setting (fallback-only variables yield to configured values)
2. Runtime flags (e.g. `--approval-mode`)
3. `--config` files (later files win)
4. Project `.puq/config.yml`
5. Global `~/.puq/agent/config.yml`
6. Built-in default

{: .note }
Lists are replaced, not merged: a project list replaces the whole global list. `disabledExtensions` and `enabledExtensions` are the exception: project entries are added to the global ones, and an empty list (`[]`) clears them.

Settings with named entries, such as `modelRoles` and `tools.approval`, are merged. A project that sets only `smol` keeps your global `default`.

---

## `puq config` command

```sh
puq config list                          # show all settings
puq config get disabledProviders         # show one setting's effective value
puq config set tools.approvalMode write  # change a global setting
puq config reset tools.approvalMode      # return to the default
puq config path                          # show the active agent configuration directory
```

Add `--json` for machine-readable output.

---

## Tool approval

puq code classifies each tool call into a tier:

- **read**: reads data (e.g. reading or searching files)
- **write**: changes files but does not run arbitrary code
- **exec**: runs commands or code, drives a browser, starts subagents

The approval mode supplies the default for calls without a tool-specific or user policy:

| Mode | Runs automatically | Asks first |
|------|--------------------|------------|
| `always-ask` | read | write, exec |
| `write` | read, write | exec |
| `auto` | read, write, and exec calls that the optimizer considers safe | other exec calls |
| `yolo` (default) | all tiers when the resolved policy allows the call | calls whose resolved policy is `prompt` |

Set the mode in `config.yml`:

```yaml
tools:
  approvalMode: write
```

Or per run:

```sh
puq --approval-mode always-ask
puq --auto-approve     # same as yolo
```

Inside a session, press `Shift+Tab` to switch between Manual (`always-ask`), Auto-edit (`write`), Plan, and Yolo. The change applies to this session only. If you started puq with `--auto-approve`, the mode stays `yolo`.

`auto` is not part of this cycle. Set it with `--approval-mode auto` or in `config.yml`. It needs a puq login. When the [optimizer]({% link puq-code/security-and-privacy.md %}#optimizer) is not sure, puq asks you. After three such cases in a row, puq asks you about every command in this session. To let the optimizer decide again, run `/restart`. Your session stays open.

### Per-tool rules

Set user policies for individual tools with `allow`, `deny`, or `prompt`:

```yaml
tools:
  approvalMode: write
  approval:
    bash: prompt
    read: allow
    mcp__filesystem_delete: deny
```

Some actions have a rule of their own:

| Rule | Applies to |
|------|------------|
| `bash.git_push` | Every command that runs `git push` |
| `puq_app.run` | Running a puq app |
| `puq_workflow.run`, `puq_workflow.trigger`, `puq_workflow.step_test`, `puq_workflow.publish` | Running, triggering, testing, and publishing a puq workflow |

```yaml
tools:
  approval:
    bash.git_push: prompt
```

`deny` from either a tool or user settings blocks the call. Otherwise, a tool's explicit policy takes precedence over a user `allow` or `prompt` setting. Calls without an explicit tool policy use the user setting, then the mode default. Outside `yolo`, a tool can also require an approval check regardless of the user setting.

{: .warning }
In `yolo` mode (the default), shell commands and other calls run automatically unless the resolved policy requires a prompt or denies them. A user `prompt` setting can be overridden by an explicit tool `allow`; user `deny` still blocks the call. Recognized dangerous shell commands prompt in other modes, but that built-in check is skipped in `yolo`. Approval decides whether a call may run. To limit what shell commands can change, use the [sandbox]({% link puq-code/security-and-privacy.md %}#sandbox-for-shell-commands).

### Rules for shell commands

`bash.patterns` sets rules for commands that match a pattern. `*` stands for any text, and the first matching rule applies:

```yaml
bash:
  patterns:
    - match: "git push --force*"
      approval: deny
    - match: "npm test*"
      approval: allow
```

- `deny` and `prompt` also check each part of a combined command, such as `cd app && git push --force`.
- `allow` must match the whole command. To allow commands joined with `&&` when every part is allowed, set `bash.allowCompoundCommands` to `true`.
- These rules don't cover code that the agent runs with the `eval` tool. For that, add a rule for `eval` under `tools.approval`.

### Steer the agent away from a command

With `toolInterceptor`, the agent gets a message from you instead of running a matching command:

```yaml
toolInterceptor:
  enabled: true
  rules:
    - tools: bash
      pattern: '^npm (install|i)\b'
      message: Use pnpm in this project.
```

- `tools` is one name or a list. Without it, the rule applies to every tool.
- `pattern` is a regular expression. Add `flags: i` to ignore upper and lower case.
- `message` is required.
- Your rules replace the built-in ones. Those keep the agent from using `eval` for work that other tools do better.

puq checks these rules before it asks you for approval.

---

## Profiles

Profiles keep separate credentials, sessions, settings, and caches — useful for separating work and personal accounts.

```sh
puq --profile work                          # use the "work" profile
puq --profile work --alias puq-work         # create a shell shortcut
```

A profile stores its files in `~/.puq/profiles/<name>/agent/` instead of `~/.puq/agent/`. Project-level files (`<project>/.puq/`) apply to every profile.

---

## Keybindings

Remap shortcuts in `~/.puq/agent/keybindings.yml`:

```yaml
app.model.cycleForward: Ctrl+P
app.plan.toggle: Alt+Shift+P
app.history.search: []     # disable an action
```

You can also give an action several keys, for example `[Alt+M, F2]`. After you change the file, run `/restart`. Your session stays open.

| Action | Default |
|--------|---------|
| `app.model.select`, `app.model.selectTemporary` | `Alt+M`, `Alt+P` |
| `app.model.cycleForward`, `app.model.cycleBackward` | `Ctrl+P`, `Shift+Ctrl+P` |
| `app.thinking.cycle`, `app.thinking.toggle` | `Ctrl+N`, `Ctrl+T` |
| `app.mode.cycle`, `app.plan.toggle` | `Shift+Tab`, `Alt+Shift+P` |
| `app.message.followUp`, `app.message.dequeue` | `Ctrl+Q` or `Ctrl+Enter`, `Alt+Up` or `Shift+Up` |
| `app.interrupt`, `app.retry` | `Esc`, `F5` or `Alt+R` |
| `app.tools.expand`, `app.tools.toggleVisibility` | `Ctrl+O`, `Ctrl+Shift+O` |
| `app.agents.hub` | `Alt+A` |
| `app.history.search` | `Ctrl+R` |
| `app.editor.external`, `app.local.open` | `Ctrl+G`, `Alt+G` |
| `app.clipboard.pasteImage`, `app.clipboard.pasteTextRaw` | `Ctrl+V`, `Ctrl+Shift+V` or `Alt+Shift+V` |
| `app.clipboard.copyLine`, `app.clipboard.copyPrompt` | `Alt+Shift+L`, `Alt+Shift+C` |
| `app.btw.fold` | `Alt+S` |
| `app.live.toggle` | `Ctrl+L` |
| `app.display.reset` | `Alt+L` |
| `app.clear`, `app.exit`, `app.suspend` | `Ctrl+C`, `Ctrl+D`, `Ctrl+Z` |
| `app.session.new`, `app.session.resume`, `app.session.fork`, `app.session.tree` | none |
| `app.stt.toggle` | none. Starts and stops dictation |

A [profile](#profiles) uses these shortcuts too. To change some of them for one profile, add a `keybindings.yml` to its folder.

Run `/hotkeys` in a session to see all active shortcuts. See [Sessions & Shortcuts](/puq-code/sessions-and-shortcuts/#keyboard-shortcuts) for the common ones.

### Vim mode

Enable Vim-style editing in the prompt:

```yaml
tui:
  vimMode: true
```

Or turn on **Vim Editing Mode** in `/settings` → Interaction → Input.

The prompt starts in Insert mode. Press `Esc` for Normal mode, `i` to type again, and `v` to select text. Motions, counts, and text objects such as `3w`, `dd`, and `ciw` work as in Vim.

---

## Optional features

### Web search

The agent can search the web. The default priority starts with `web/puq` when puq credentials are available, so search can use your puq balance. Other configured backends and free search engines are fallback options; the default is not a guarantee of free searches.

You can add a key for a separate search provider:

| Provider | Environment variable |
|----------|----------------------|
| Exa | `EXA_API_KEY` |
| Brave | `BRAVE_API_KEY` |
| Tavily | `TAVILY_API_KEY` |
| Perplexity | `PERPLEXITY_API_KEY` |
| Firecrawl | `FIRECRAWL_API_KEY` |
| Kagi | `KAGI_API_KEY` |
| Jina | `JINA_API_KEY` |
| Parallel | `PARALLEL_API_KEY` |

To choose the provider that puq tries first, set the `web` model role. If it fails, puq tries the others:

```yaml
modelRoles:
  web: web/exa
```

To search without a key and without using your puq balance, choose the free search engines and turn the fallback off. Otherwise puq uses your balance when they fail:

```yaml
modelRoles:
  web: web/public
retry:
  fallbackChains:
    web: []
```

`web/public` asks several free search engines at the same time and combines their results. Some of them need [puq's own browser]({% link puq-code/browser-and-media.md %}), so the first search can start a download of about 180 MB. To use only one engine, enter its name. `web/duckduckgo`, for example, needs no browser. Free engines can be slower and find less.

If you run your own [SearXNG](https://docs.searxng.org) server, use that:

```yaml
searxng:
  endpoint: https://search.example.com
modelRoles:
  web: web/searxng
```

If your server needs a login, set `searxng.token`, or `searxng.basicUsername` and `searxng.basicPassword`.

You can use search operators in your prompt, such as `site:docs.python.org`, `filetype:pdf`, `after:2026-01-01`, `"exact words"`, and `-word`.

Exa returns short excerpts by default. For full summaries, which cost more, set `exa.searchMode` to `full`.

To turn web search off, run `puq config set web_search.enabled false`.

### Hiding secrets from the model

Secrets that you paste into the prompt are hidden from the model by default. To also hide secrets from environment variables, files, and common token formats, run:

```sh
puq config set secrets.enabled on
```

See [Keep secrets from the model]({% link puq-code/security-and-privacy.md %}#keep-secrets-from-the-model).
