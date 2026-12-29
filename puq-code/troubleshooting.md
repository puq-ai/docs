---
title: Troubleshooting
description: Solutions for common puq code problems.
parent: puq code
nav_order: 12
last_modified_date: 2026-12-29
---

# Troubleshooting

## General checks

```sh
puq --version            # installed version
puq update               # update from the selected release channel
puq setup python --check # check which Python the agent uses
puq config list          # effective settings
puq models               # models you can use right now
```

Inside a session, `/restart` restarts puq code and continues the current session.

puq also knows its own documentation. Ask it in a session, for example:

> How do I turn on Vim mode in puq?

---

## puq does not start

**"Settings config is invalid"**
`config.yml` is not valid YAML. puq renames the file to `config.yml.broken-…` in the same folder and starts with default settings the next time. Fix the mistake in that file and rename it back to `config.yml`.

**A setting has no effect**
In `config.yml`, each dot in a setting name starts a new level. See [Settings files]({% link puq-code/configuration.md %}#settings-files). `puq config get <setting>` shows the value that puq uses.

**A file named `agent.db.corrupt-…` appears in `~/.puq/agent/`**
The file with your login and saved secrets was damaged. puq started a new one and copied what it could read. If you are asked to log in again, run `puq login puq`.

**"Not loaded, because this folder is not trusted"**
The project has its own tools, hooks, or extensions, and you have not trusted the folder yet. See [Project trust]({% link puq-code/security-and-privacy.md %}#project-trust).

---

## The agent made unwanted changes

Run `/undo` to take back your last message and its file changes (`/redo` brings them back). See [Undoing changes](/puq-code/working-in-a-session/#undoing-changes).

To make file changes and command execution ask for approval by default, use `puq --approval-mode always-ask`, or press `Shift+Tab` to select it. Explicit tool and user policies can change these defaults; see [tool approval](/puq-code/configuration/#tool-approval).

## The agent forgets earlier instructions

Long sessions are compacted automatically, so early details can be summarized away. Put lasting rules in `RULES.md`, start unrelated tasks with `/new`, or run `/compact <what to keep>` yourself.

---

## Models and login

**"No API key found", "No models available", or a model is missing from the list**
- Run `puq login puq` or `/login puq`. In scripts and CI, pass the key with `--api-key` together with `--model`.
- puq code works only with a puq API key. Keys of other providers, such as `ANTHROPIC_API_KEY` or `OPENAI_API_KEY`, are not used.
- Setting the `PUQ_API_KEY` variable is not enough. Pass the key with `--api-key`, or [name the variable in `models.yml`]({% link puq-code/models-and-providers.md %}#use-an-environment-variable-or-a-command).
- Refresh the model list: `puq models refresh`.

**The wrong API key is used**
A key passed with `--api-key` takes precedence, followed by `providers.puq.apiKey` in `models.yml`, then the key saved with `/login puq`. To replace the saved key, run `/logout` and then `/login puq` again. See [credential order]({% link puq-code/models-and-providers.md %}#puq-credential-order).

---

## Requests and sessions

**A request seems stuck**
After a minute without data, puq shows how long it has been waiting. Press `F5` to cut the request and send it again. Without `F5`, puq gives up after 15 minutes of silence. Change this with `providers.streamIdleTimeoutSeconds`.

**"Could not restore model" when resuming with `-p`**
The model of the saved session is no longer available. Choose another one with `--model`.

**"All web search providers failed"**
Check your puq balance with `/usage`. To use your own search service, see [Web search]({% link puq-code/configuration.md %}#web-search).

---

## Context files and skills

**`AGENTS.md` is not loaded**
- puq loads one context file for each folder. If the folder also has a file such as `.claude/CLAUDE.md` or `.github/copilot-instructions.md`, puq uses that file instead of `AGENTS.md`. See [Which file is used]({% link puq-code/context-files-and-skills.md %}#which-file-is-used).
- Only one `.puq/AGENTS.md` is read: the one in the nearest non-empty `.puq/` folder.
- Check `enabledProviders` for user-level foreign sources, `disabledProviders`, and `disabledExtensions`. `/extensions` lists every discovered file and whether it is active.
- Subagents never receive files with the name `AGENTS.md`. Put rules for them in `RULES.md`.

**Changes to `RULES.md` have no effect**
`RULES.md` is read again when you run `/reload`, `/new`, or `/clear`.

**A skill is not found**
Skills must be at `skills/<name>/SKILL.md` (exactly one folder deep). Skills in `.puq/skills/` also need a `description`.

---

## MCP servers

**A server doesn't connect**
Run `/mcp test <name>`. Check that the command or Docker image exists, required environment variables are set, and the URL and token are valid.

**`stdio server requires "command" field`**
Check for an explicit `"type": "stdio"` without `command`, or a configuration with neither `command` nor `url`. For a remote server, use `"type": "http"` and `url` explicitly for editor validation; runtime also infers HTTP from `url` when no `command` is present.

**A server from Claude/Cursor/VS Code is missing**
Run `/mcp list`. Check `enabledProviders` for user-level foreign sources, `disabledProviders`, `disabledServers` in `~/.puq/agent/mcp.json`, and `mcp.enableProjectConfig`.

---

## Terminal and input

**puq asks "Allow it to work here and remember this choice?"**
This happens when you start puq in your home folder (`~`). With `y`, puq starts there and doesn't ask again. Any other answer closes puq. It is better to start inside a project folder, or to choose one with `puq --cwd <folder>`.

**Image paste doesn't work on Windows Terminal**
Use `Alt+V` instead of `Ctrl+V`.

**`Ctrl+Enter` doesn't queue a follow-up**
Some terminals capture it. Use `Ctrl+Q`.

**The display is garbled**
Press `Alt+L` to reset the display. If your terminal behaves strangely after puq has ended, run `reset`.

**Symbols are shown as boxes or question marks**
Run `puq config set symbolPreset ascii`. If you use a Nerd Font, choose `nerd`.

**I cleared my prompt by accident**
Press `Up` right after `Ctrl+C` to get it back.

---

## Plugins and hooks

**A plugin doesn't work after installing**
Run `/reload`, or `/restart` for new tools and hooks. Diagnose with `puq plugin doctor --fix`.

**Project hooks don't run**
Project hooks need to be trusted once in an interactive session. For `puq -p`, run `puq config set hooks.trustProject true`, which applies to every project. The setting has no effect in the project's own `.puq/config.yml`.

**A TypeScript hook is ignored**
It must be in `hooks/pre/` or `hooks/post/` under `.puq/` (project) or `~/.puq/agent/` (user), not directly in `hooks/`. Project hooks also need a [trusted folder]({% link puq-code/security-and-privacy.md %}#project-trust).

---

## Reporting a problem

Logs are in `~/.puq/logs/`. To collect what we need to help you, open `/debug` in the session, or run this from another terminal:

```sh
puq debug report <pid>
```

The report is saved in `~/.puq/reports/`. It contains parts of your session, so check it before you share it.
