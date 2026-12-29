---
title: Context Files & Skills
description: Give puq code project knowledge with AGENTS.md, RULES.md, and skills.
parent: puq code
nav_order: 5
last_modified_date: 2026-12-29
---

# Context Files & Skills

puq code can learn about your project and your preferences from Markdown files. These are loaded automatically when a session starts — you don't need to ask the agent to read them.

---

## `AGENTS.md` — project context

Use `AGENTS.md` for repository background: architecture, code style, build and test commands, and review expectations.

| File | Scope |
|------|-------|
| `~/.puq/agent/AGENTS.md` | You, in every project |
| `<project>/.puq/AGENTS.md` | This project |
| `<project>/AGENTS.md` | This project (also read by other tools) |

Example:

```markdown
# Project notes

- Build with `bun run build`, test with `bun test`.
- API handlers live in `src/api/`; keep them thin.
- Never edit files under `generated/`.
```

### Let puq write it

Run `/init` in a session. puq studies the project and writes an `AGENTS.md` in the project root with the architecture, the important folders, the build and test commands, and the code conventions. If you already have an `AGENTS.md`, puq updates it and keeps what you wrote. If you don't have one yet, puq also takes over the rules from `CLAUDE.md` or `.cursorrules`. Those files stay as they are.

`/init` reads a lot of code, so it costs more than a normal prompt. Check the result and shorten it: the file is part of every session.

### Files from other tools

puq code can also read context files from other AI tools:

- `CLAUDE.md`, `.claude/CLAUDE.md`
- `.gemini/GEMINI.md`
- `.github/copilot-instructions.md`
- `~/.codex/AGENTS.md`, `.agents/AGENTS.md`
- Cursor, Windsurf, and Cline rule files that have a `description` or `alwaysApply: true`

Project sources are discovered by default unless disabled. User-level sources for Claude Code, Claude plugins, Codex, Gemini CLI, Cursor, Windsurf, OpenCode, and GitHub require opt-in through `enabledProviders`. For example, to load user-level Claude Code and Codex files such as `~/.codex/AGENTS.md`:

```yaml
# ~/.puq/agent/config.yml
enabledProviders:
  - claude
  - codex
```

These are the files in your home folder that puq can read this way:

| Tool | File |
|------|------|
| Claude Code | `~/.claude/CLAUDE.md` |
| Codex | `~/.codex/AGENTS.md` |
| Gemini CLI | `~/.gemini/GEMINI.md` |
| OpenCode | `~/.config/opencode/AGENTS.md` |
| GitHub Copilot | `~/.copilot/copilot-instructions.md` |

Native `.puq` and `.agent`/`.agents` sources remain enabled by default. `disabledProviders` takes precedence over opt-in. Explicit legacy capability settings or `CLAUDE_CONFIG_DIR` can also enable the applicable user source.

These are the names for `enabledProviders` and `disabledProviders`:

| Name | Source |
|------|--------|
| `claude`, `claude-plugins` | `.claude/` and Claude Code plugins |
| `codex`, `gemini`, `cursor`, `windsurf`, `cline`, `opencode`, `vscode` | The folder of that tool |
| `github` | `.github/` |
| `agents` | `.agent/` and `.agents/` |
| `agents-md`, `claude-md` | `AGENTS.md` and `CLAUDE.md` directly in a project folder |
| `mcp-json` | `mcp.json` and `.mcp.json` in the project root |
| `native` | `.puq/` |

### Which file is used

puq loads **one context file for each folder**. If a folder has several, it uses the first one in this list:

1. `.puq/AGENTS.md`
2. `.claude/CLAUDE.md`
3. `.agents/AGENTS.md`
4. `.gemini/GEMINI.md`
5. `.github/copilot-instructions.md`
6. `AGENTS.md`
7. `CLAUDE.md`

{: .important }
If your project has both `AGENTS.md` and, for example, `.github/copilot-instructions.md`, then `AGENTS.md` is not loaded. To use `AGENTS.md`, [turn off the other file](#turning-sources-off).

In a monorepo, puq also loads `AGENTS.md`, `CLAUDE.md`, and `.agents/AGENTS.md` from parent folders, up to the root of the git repository, again one for each folder. The other files in the list are read only in the folder where you start puq. For `.puq/AGENTS.md`, puq uses the nearest `.puq/` folder that is not empty.

Files in subfolders of the start folder are not loaded. To make the agent read an `AGENTS.md` in a subfolder before it changes files there, run `puq config set includeWorkspaceTree true`.

From your home folder, puq loads only one file in total. `~/.puq/agent/AGENTS.md` comes first. If it exists, `~/.claude/CLAUDE.md` and `~/.codex/AGENTS.md` are not loaded, even if their sources are turned on. To use their content too, [import](#-imports) them into your `AGENTS.md`.

### `@` imports

Include another file's content with `@path`:

```markdown
Read @docs/architecture.md before changing storage code.
Shared release steps live in @../RELEASE.md.
```

- Paths are relative to the file that contains the import. Paths that start with `~/` or `/` work too.
- `@` inside code blocks, and email-like text such as `user@example.com`, are ignored.
- Imports can be nested up to five levels.

To start puq without any context files, use `puq --no-context-files`.

---

## `RULES.md` — rules that always apply

`AGENTS.md` is loaded once at the start of a session. In long sessions it can move far back in the conversation. Put short, hard requirements in `RULES.md` instead; it is sent with every request.

| File | Scope |
|------|-------|
| `~/.puq/agent/RULES.md` | You, in every project |
| `<project>/.puq/RULES.md` | This project |

```markdown
Never commit or push unless the user explicitly asks.
Do not edit generated files.
```

Keep `RULES.md` short. Edits take effect after `/reload`, `/new`, or `/clear`.

Subagents receive `RULES.md`, but no file with the name `AGENTS.md`. Context files with other names, such as `CLAUDE.md`, still reach them. Put rules that subagents must follow in `RULES.md`.

### Rules for certain files

For longer rules that matter only for some files, create Markdown files in `.puq/rules/` or `~/.puq/agent/rules/`:

```markdown
---
description: Rules for database migrations
globs: migrations/**
---

Never edit a migration that is already merged. Add a new one instead.
```

The agent sees the description and the file pattern, and reads the rule when it needs it. A rule without a `description` is ignored, unless it has `alwaysApply: true`. Such a rule is always included in full. puq reads `.puq/rules/` only in the folder where you start it, and not its subfolders.

To use a rule only for certain agents, add `agents`, for example `agents: reviewer`. The main agent is called `main`. `enabled: false` turns a rule off.

puq also reads the project rules in `.agents/rules/`, `.github/instructions/`, `.cursor/rules/`, `.windsurf/rules/`, and `.clinerules`.

### Rules that correct the agent while it writes

A rule with a `condition` watches what the agent writes. When the text matches, puq stops the agent, shows it the rule, and lets it try again. The rule costs nothing until it matches.

```markdown
---
description: No console.log in TypeScript files
condition: console\.log\(
scope: "tool:edit(*.ts), tool:write(*.ts)"
---

Use the logger from `src/log.ts` instead of `console.log`.
```

| Field | Description |
|-------|-------------|
| `condition` | Regular expression, or a list of them |
| `astCondition` | Code pattern instead of a regular expression, for example `console.log($$$ARGS)`. Works for file changes only |
| `question` | Yes or no question about a finished answer. A small model answers it, which uses your balance. A yes sends the rule as a reminder |
| `scope` | Where to look: `text`, `thinking`, `tool`, or one tool with a file pattern, such as `tool:edit(*.ts)`. For a folder, use `tool:edit(**/src/**)`. Default: answers and all tool calls |
| `interruptMode` | When to stop the agent: `always` (default), `prose-only` (only in answers and thinking), `tool-only` (only in tool calls), or `never`. With `never`, the agent finishes first and then gets the rule |

These settings apply to all rules with a condition:

| Setting | Default | Effect |
|---------|---------|--------|
| `ttsr.enabled` | `true` | Use these rules at all |
| `ttsr.interruptMode` | `always` | `interruptMode` for rules that don't set their own |
| `ttsr.contextMode` | `discard` | What happens to the unfinished text: `discard` removes it, `keep` leaves it in the conversation |
| `ttsr.repeatMode` | `once` | `once` applies each rule one time per session. `after-gap` lets it apply again |
| `ttsr.repeatGap` | `10` | With `after-gap`: how many messages must pass first |
| `ttsr.judge` | `auto` | `off` never asks a model about rules with a `question` |

Check your rules from the terminal:

```sh
puq ttsr list                 # all rules with a condition
puq ttsr test src/app.ts      # which rules match this file
puq ttsr scan src/            # search a folder for matches
puq ttsr scan -r .puq/rules/no-console.md src/   # only this rule
```

Add `-v` to see more. `test` then also lists the rules that don't match, and `scan` lists the files and the conditions that match.

puq comes with 27 such rules for TypeScript, Rust, and Go. For example, one stops the agent from using `any` in TypeScript. They only match when the agent writes files in these languages. To turn off one rule, or all of them:

```yaml
ttsr:
  disabledRules:
    - ts-no-any
  # builtinRules: false   # turns off all built-in rules
```

`/omfg <complaint>` writes such a rule for you, for example `/omfg stop adding comments to every line`.

---

## Instructions for one model

Files in a `model-instructions` folder are added to the instructions only while a matching model is active:

```markdown
---
models: puq/openai/*
---

Answer in short sentences and don't repeat the question.
```

| Location | Scope |
|----------|-------|
| `~/.puq/agent/model-instructions/<name>.md` | You, in every project |
| `<project>/.puq/model-instructions/<name>.md` | This project, if you [trust the folder]({% link puq-code/security-and-privacy.md %}#project-trust) |

- `models` is required. It takes a model name or a pattern, or a list of them. Put a pattern that starts with `*` in quotes.
- `exclude` leaves out models that would match otherwise.
- `at` chooses the part of the instructions where the text is added: `engineering`, `skills_rules`, `tools`, `general`, `tool_io`, `specialized_tools`, `exploration`, `delegation`, `before_editing`, `verify`, `cleanup`, `delivery`, `critical`, or `append`. The default is `append`, the end.
- With any other field at the top, puq ignores the file.
- Run `/reload` after you change a file.

---

## Skills

A skill is a folder with a `SKILL.md` file that teaches the agent a specific workflow (for example, releasing a package or working with PDFs). The agent sees each skill's name and description and loads the full content only when it is relevant.

### Where to put skills

| Location | Scope |
|----------|-------|
| `~/.puq/agent/skills/<name>/SKILL.md` | You, in every project |
| `<project>/.puq/skills/<name>/SKILL.md` | This project |
| `<project>/.claude/skills/`, `.agents/skills/`, `.codex/skills/`, `.opencode/skills/`, or `.github/skills/` | This project (also read by other tools) |
| `~/.agents/skills/<name>/SKILL.md` | You, in every project |

Skills must be exactly one folder below `skills/`. Nested folders like `skills/team/<name>/SKILL.md` are not discovered.

In a subfolder of your repository, puq also finds the skills in `.puq/`, `.claude/`, and `.agents/` of the parent folders.

To use skills from another folder, add the folder that contains them:

```yaml
skills:
  customDirectories:
    - /Users/me/team-skills
```

To see which skills puq finds in the current folder, run `puq skill list`.

### `SKILL.md` format

```markdown
---
name: release
description: Steps for publishing a new version of this package to npm.
---

# Release

1. Run `bun test`.
2. Update `CHANGELOG.md`.
3. Run `scripts/publish.sh`.
```

- `description` tells the agent when to use the skill. Always write one: without it, puq does not load skills from `.puq/skills/` and `.github/skills/`. The full text is part of every request, so keep it short.
- Keep scripts and templates inside the skill folder. The agent can read them with `skill://<name>/<path>`, for example `skill://release/scripts/publish.sh`.
- `name` is optional. Without it, the folder name is used.
- `hide: true` or `disable-model-invocation: true` removes the skill from the automatic list but keeps it available by name. `enabled: false` turns the skill off. For a skill that you can't edit, add its name to `skills.manualSkills` in `config.yml` instead.

### Using skills

- The agent picks relevant skills automatically.
- Run a skill yourself with `/skill:<name>`, optionally followed by instructions: `/skill:release patch version`. You can also write it in the middle of a message.
- Filter skills for a run with `--skills "git-*,docker"`, or disable them with `--no-skills`.
- Load a skill from any folder for one run with `--skill <path>`.
- If two skills have the same name, one of them gets a prefix, for example `/skill:claude/release`. `puq skill list` shows the names.
- `/skill:<name>` works in interactive sessions. With `puq -p`, ask for the skill in your own words.

More settings for skills:

| Setting | Default | Effect |
|---------|---------|--------|
| `skills.enabled` | `true` | `false` turns off all skills |
| `skills.includeSkills` | not set | Load only skills with these names. Patterns such as `git-*` work |
| `skills.ignoredSkills` | not set | Never load skills with these names |
| `skills.manualSkills` | not set | Don't show these skills to the agent. You can still run them by name |
| `skills.enableSkillCommands` | `true` | `false` removes the `/skill:<name>` commands |

puq code includes one skill, `puq-workflow`, which helps the agent build [puq workflows]({% link puq-code/built-in-tools.md %}#puq-apps-and-workflows). To turn it off, add `skill:puq-workflow` to `disabledExtensions`.

---

## Turning sources off

Disable a whole source (its context files, skills, MCP servers, and settings):

```yaml
# .puq/config.yml
disabledProviders:
  - claude
```

Disable only one context file:

```yaml
disabledExtensions:
  - context-file:project:copilot-instructions.md
```

This turns off every project file with that name, including those in subfolders such as `.claude/`. Use `user` instead of `project` for a file in your home folder, for example `context-file:user:CLAUDE.md`.

To use an item in one project although your global config turns it off, list it under `enabledExtensions` in that project's `.puq/config.yml`.

Use `/extensions` in a session to see every discovered file and toggle it.
