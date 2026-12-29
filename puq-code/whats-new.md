---
title: What's New
description: New features and changed defaults in each puq code release.
parent: puq code
nav_order: 13
last_modified_date: 2026-12-29
---

# What's New

This page lists the changes that matter for everyday use. To update, run `puq update`.

puq has two release channels. `latest` gets new versions first, and `stable` usually follows about a week later. See [updates]({% link puq-code/getting-started.md %}#updates).

---

## 1.8.1

*December 29, 2026*

- **The prompt stays in place.** The conversation [scrolls inside puq]({% link puq-code/working-in-a-session.md %}#scrolling-and-copying-text) with the mouse wheel, `Page Up`, and `Page Down`.
- **Select to copy.** Drag over text, and puq copies it as Markdown.
- Click a group of tool calls to see each call and its output.
- Answer the agent's questions with the mouse.

**Before you update**

- The scrollback and the search of your terminal no longer show the conversation. To select text with your terminal, hold `Shift` while you drag.
- The settings `tui.pinnedInput` and `tui.copyOnSelect` are gone. puq ignores old values.

---

## 1.8

*December 28, 2026*

**Security**

- **[Project trust]({% link puq-code/security-and-privacy.md %}#project-trust).** puq asks before it loads hooks and other code from a project folder. In scripts, use `--trust-project`.
- **[Pasted secrets are hidden]({% link puq-code/security-and-privacy.md %}#keep-secrets-from-the-model).** API keys that you paste into the prompt no longer reach the model.
- **[Saved secrets]({% link puq-code/security-and-privacy.md %}#saved-secrets).** Save a secret with `/secrets` and let the agent use it by name.
- **[Rules for single actions]({% link puq-code/configuration.md %}#per-tool-rules).** For example, confirm every `git push` or workflow run.

**Sessions**

- `Esc` takes a prompt back into the editor if the answer has not started yet.
- `F5` cuts a stuck request and sends it again.
- [`/btw`]({% link puq-code/working-in-a-session.md %}#side-questions) can read your files to answer.
- Very long pastes are saved to a file instead of filling the prompt.
- `--session-id` starts or opens a session with an ID that you choose.

**Models and agents**

- [`--preset`]({% link puq-code/model-presets-and-routing.md %}#model-presets) starts a session with a saved model setup, and each session keeps its own.
- [Model instructions]({% link puq-code/context-files-and-skills.md %}#instructions-for-one-model) apply only to the models you name.
- [Custom agents]({% link puq-code/plan-mode-and-subagents.md %}#custom-agents) can be limited to certain MCP servers and skills.
- Subagents no longer think harder than the session that started them.
- `--skill` loads a skill from any folder.

**Tools**

- The agent can read [git history]({% link puq-code/built-in-tools.md %}#git-history), and view PDF pages as images without extra programs.
- Programs started with `&` appear in [`/ps`]({% link puq-code/long-running-work.md %}#background-work).
- Subagents use puq's own browser instead of your Chrome.

**Before you update**

- If you use the browser relay, [install the extension again]({% link puq-code/browser-and-media.md %}#use-your-own-chrome).
- puq asks once for each folder before it loads project hooks, tools, and extensions. `puq -p` skips them until you trust the folder.
- With the optimizer on, long sessions are now summarized at 400,000 tokens instead of 250,000.

---

## 1.7

*December 7, 2026*

- The model's thinking is hidden by default. Press `Ctrl+T` to show it.
- [`/history`]({% link puq-code/sessions-and-shortcuts.md %}#prompt-history) searches the prompts of a session, a project, or all projects.
- The status line shows running background work, and a row below it shows the approval mode.
- Each tool call takes one short row. Press `Ctrl+O` for details.
- puq resets the terminal after a crash.
- 1.7.3: the prompt box has a new look. To change it, see [Appearance]({% link puq-code/appearance.md %}).

---

## 1.6

*December 3, 2026*

- [`/schedule`]({% link puq-code/long-running-work.md %}#scheduled-prompts) sends a prompt later.
- `puq mv` moves a project folder together with its sessions.
- [Tool interception rules]({% link puq-code/configuration.md %}#steer-the-agent-away-from-a-command) tell the agent to use another command.
- `puq debug` inspects a running session from another terminal.
- puq waits up to 15 minutes for a silent model instead of 5.

---

## 1.5

*November 12, 2026*

- `@file#5-10` attaches only these lines.
- `puq acp --acp-config-mcp` uses your own MCP servers in [editors]({% link puq-code/automation-and-integrations.md %}#editors-acp).
- 1.5.1: with the browser relay, the agent opens its own tabs and leaves yours alone.
- 1.5.1: remote MCP servers accept a company certificate from `NODE_EXTRA_CA_CERTS`.

---

## 1.4

*November 9, 2026*

- `Alt+K` pins a session in the resume list, and `/unpin` removes the pin.
- While a `!` command runs, your keystrokes go to it, so it can ask you questions.
- `/compact` sent with `Ctrl+Q` waits until the agent is done.
- `/prewalk` accepts a model name.

---

## 1.3

*November 5, 2026*

- [Auto model]({% link puq-code/model-presets-and-routing.md %}#auto-model) uses a cheaper model for easy work.

---

## 1.2

*October 22, 2026*

- [Model presets]({% link puq-code/model-presets-and-routing.md %}#model-presets) save whole model setups.
- `puq --goal` starts a session with a [goal]({% link puq-code/long-running-work.md %}#goals).
- 1.2.1: `--warn-cost` and `--max-cost` [limit what a session spends]({% link puq-code/long-running-work.md %}#spending-limits). When `puq -p` reaches the limit, it ends with [exit code]({% link puq-code/cli-reference.md %}#exit-codes) `3`.
- 1.2.1: `puq -p --wait-async` waits for background work.
- 1.2.1: the agent can read HEIC, HEIF, and AVIF photos.
- 1.2.1: custom commands can run as side questions with `side: true`.

---

## 1.0 and 1.1

*October 2026*

- 1.0.2: `/ps` replaced `/jobs`.
- 1.0.3: puq code works with puq API keys only. Keys and logins from other providers are no longer offered.
- 1.0.3: commands such as `sudo` ask for input in the prompt area.
- 1.0.5: the agent can test [puq workflows]({% link puq-code/built-in-tools.md %}#puq-apps-and-workflows) step by step and manage their versions and variables.
