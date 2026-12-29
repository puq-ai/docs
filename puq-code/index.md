---
title: puq code
description: puq code is the terminal coding agent from puq.ai. Learn how to install, configure, and use it.
nav_order: 9
has_children: true
has_toc: true
last_modified_date: 2026-12-29
---

# puq code

puq code (`puq`) is a terminal-based AI coding agent. It reads your repository, runs commands, edits files, and answers questions about your code from an interactive terminal UI (TUI) or from scripts in headless mode.

With puq code you can:

- [Work with an agent]({% link puq-code/working-in-a-session.md %}) that reads, searches, edits, and runs code in your project
- Use any [model]({% link puq-code/models-and-providers.md %}) in the puq catalog (Anthropic, OpenAI, Google, and more) with a single puq API key
- [Review changes, write commits, and handle GitHub issues and pull requests]({% link puq-code/git-and-github.md %})
- [Plan changes before editing, and split large tasks across subagents]({% link puq-code/plan-mode-and-subagents.md %})
- [Work toward goals, repeat prompts, and schedule them for later]({% link puq-code/long-running-work.md %})
- [Continue, go back in, copy, and export sessions]({% link puq-code/sessions-and-shortcuts.md %})
- Give the agent [project knowledge]({% link puq-code/context-files-and-skills.md %}), and let it [remember things]({% link puq-code/memory.md %}) between sessions
- Connect external tools through [MCP servers]({% link puq-code/mcp.md %})
- [Use a browser, and create images, speech, music, and video]({% link puq-code/browser-and-media.md %})
- Add your own [slash commands, hooks, and plugins]({% link puq-code/customization.md %}), or write [extensions]({% link puq-code/extensions.md %})
- [Run prompts in scripts and CI]({% link puq-code/automation-and-integrations.md %}) (`puq -p "..."`), answer `/puq` comments on GitHub, or work inside editors

---

## Quick Start

```sh
# Install puq code (macOS / Linux)
curl -fsSL https://puq.sh/install.sh | sh

# Check that puq is installed
puq --version

# Log in with your puq API key
puq login puq

# Start an interactive session in your project
cd path/to/your/project
puq

# Or run a single prompt and exit
puq -p "Summarize the changes in the last commit"
```

---

## Where puq code keeps its files

| Location | Purpose |
|----------|---------|
| `~/.puq/agent/config.yml` | Global settings |
| `~/.puq/agent/models.yml` | Settings for model providers, for example [where puq gets your API key]({% link puq-code/models-and-providers.md %}#use-an-environment-variable-or-a-command) if you don't save it with `puq login` |
| `~/.puq/agent/mcp.json` | Your MCP servers |
| `~/.puq/agent/AGENTS.md`, `RULES.md` | Your instructions for every project |
| `~/.puq/agent/keybindings.yml` | Your keyboard shortcuts |
| `~/.puq/agent/agents/`, `commands/`, `skills/`, `themes/` | Your own agents, slash commands, skills, and themes |
| `~/.puq/agent/sessions/` | Saved sessions |
| `<project>/.puq/` | Settings, MCP servers, agents, slash commands, and skills for one project |
