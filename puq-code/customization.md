---
title: Customization
description: Custom slash commands, system prompt changes, hooks, and plugins for puq code.
parent: puq code
nav_order: 10
last_modified_date: 2026-12-29
---

# Customization

## Custom slash commands

Save a prompt you use often as a Markdown file and run it as a slash command.

| Location | Scope |
|----------|-------|
| `<project>/.puq/commands/<name>.md` | This project |
| `~/.puq/agent/commands/<name>.md` | You, in every project |

The file name becomes the command name. Example `.puq/commands/audit.md`:

```markdown
Check $1 for security problems.
Focus on: $2
```

Run it:

```
/audit src/api/users.ts "error handling"
```

Don't use the name of a [built-in command]({% link puq-code/slash-commands.md %}), such as `review`. The built-in command runs instead of yours.

| Placeholder | Replaced with |
|-------------|---------------|
| `$1`, `$2`, … | First, second, … argument |
| `$ARGUMENTS` or `$@` | All arguments, including the first one |
| `$@[2]` | The second argument and everything after it |
| `$@[2:3]` | Three arguments, starting with the second |

Use quotes to keep spaces inside one argument. If the file uses no placeholder, the arguments are appended to the end.

Optional settings go at the top of the file:

```markdown
---
description: Check a file for security problems
argument-hint: <file> <topic>
side: true
---

Check $1 for security problems.
```

| Field | Effect |
|-------|--------|
| `description` | Text shown in the command list. Without it, puq shows the first line of the file |
| `argument-hint` | Reminder of the arguments, shown while you type |
| `side: true` | Answer in a [side question]({% link puq-code/working-in-a-session.md %}#side-questions), without adding anything to the conversation |

puq reads `.puq/commands/` only in the folder where you start it. If a project command and a user command have the same name, the project command wins.

Project commands in `.claude/commands/`, `.codex/commands/`, `.opencode/commands/`, `.agent/commands/`, and `.agents/commands/` are also loaded. To load the ones in `~/.claude/commands/` or `~/.codex/commands/` too, add `claude` or `codex` to [`enabledProviders`]({% link puq-code/context-files-and-skills.md %}#files-from-other-tools).

Files in `.puq/prompts/` and `~/.puq/agent/prompts/` work the same way. If a command and a prompt have the same name, the command wins.

Some folders have their own naming rules:

- Subfolders of `.claude/commands/` are searched too. `.claude/commands/git/sync.md` runs as `/sync` or `/git:sync`. puq does not search subfolders of `.puq/commands/`.
- In `.codex/commands/` and `.opencode/commands/`, a `name` field at the top of the file replaces the file name.
- Commands from a marketplace plugin start with the plugin name: `/<plugin>:<command>`.

If you type a command that does not exist, puq sends the text to the agent as a normal message.

A command can also be a small program, for example to put the output of a script into the prompt. See [Slash commands in TypeScript]({% link puq-code/extensions.md %}#slash-commands).

---

## Changing the system prompt

| File or flag | Effect |
|--------------|--------|
| `APPEND_SYSTEM.md` / `--append-system-prompt` | **Adds** your text to the default prompt (recommended) |
| `SYSTEM.md` / `--system-prompt` | **Replaces** the default instructions |

Put the files in `<project>/.puq/` or `~/.puq/agent/`. The project file wins. In these files, `@path` includes the content of another file.

{: .warning }
`SYSTEM.md` removes puq code's built-in instructions for tool use and workflow. Context files, skills, and rules are still included. To add a few instructions, prefer `APPEND_SYSTEM.md`.

For short rules that must always apply, use [`RULES.md`](/puq-code/context-files-and-skills/#rulesmd--rules-that-always-apply) instead.

Two more files change smaller parts:

| File | Effect |
|------|--------|
| `~/.puq/agent/PERSONALITY.md` | Replaces the text of the [`personality`]({% link puq-code/settings-reference.md %}#models-and-thinking) that you chose, so you can describe the tone in your own words. It has no effect with `personality: none`, and subagents don't use it |
| `TITLE_SYSTEM.md` in `.puq/` or `~/.puq/agent/` | Replaces the instructions for naming sessions, for example to get titles in your language |

---

## Hooks

Hooks run your own scripts when something happens — for example, before a tool runs or when a session starts. Use them to block risky commands, run a formatter after edits, or add context.

puq code runs **Claude Code–format command hooks**, so existing hooks keep working. Define them in one of these files:

| File | Scope |
|------|-------|
| `~/.puq/agent/config.yml`, under `hooks:` | You, in every project |
| `<project>/.puq/config.yml`, under `hooks:` | This project |
| `<project>/.claude/settings.json` or `.claude/settings.local.json` | This project |
| `~/.claude/settings.json` | You, if `claude` is in [`enabledProviders`]({% link puq-code/context-files-and-skills.md %}#files-from-other-tools) |

In `config.yml`:

```yaml
hooks:
  PreToolUse:
    - matcher: Bash
      hooks:
        - type: command
          command: ./scripts/check-command.sh
```

In `settings.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [{ "type": "command", "command": "./scripts/check-command.sh" }]
      }
    ]
  }
}
```

`matcher` is a regular expression for the tool name. puq uses the names from Claude Code: `Bash`, `Edit`, `Write`, `Read`, `Grep`, `Glob`, `WebSearch`, `Task`, and `mcp__<server>__<tool>`. Other tools have their puq name, such as `browser`. Without a `matcher`, the hook runs for every tool.

Supported events: `PreToolUse`, `PostToolUse`, `UserPromptSubmit`, `SessionStart`, `SessionEnd`, `Stop`, `PreCompact`.

`matcher` is used only for `PreToolUse` and `PostToolUse`. If several hooks match, puq runs them at the same time.

### What a hook receives

The hook gets the details of the event as JSON on stdin, and the path of the project in the `CLAUDE_PROJECT_DIR` variable.

| Field | Events |
|-------|--------|
| `session_id`, `transcript_path`, `cwd`, `hook_event_name` | All |
| `tool_name`, `tool_input` | `PreToolUse`, `PostToolUse` |
| `tool_response` | `PostToolUse` |
| `prompt` | `UserPromptSubmit` |
| `stop_hook_active` | `Stop` |

Example `scripts/check-command.sh`, which stops the agent from pushing:

```sh
#!/bin/sh
if jq -r .tool_input.command | grep -q "git push"; then
  echo "Pushing is not allowed here. Ask the user to do it." >&2
  exit 2
fi
```

### What a hook can do

With exit code `0` the agent continues. Exit code `2` depends on the event. Any other code only shows a warning.

| Event | When | Exit code `2` |
|-------|------|---------------|
| `PreToolUse` | Before a tool runs | The tool does not run. The agent gets stderr as the reason |
| `PostToolUse` | After a tool ran | stderr is added to the tool result |
| `UserPromptSubmit` | You send a prompt | The prompt is not sent. You see stderr as the reason |
| `Stop` | The agent has finished | The agent continues, with stderr as its next task |
| `SessionStart`, `SessionEnd`, `PreCompact` | A session starts, ends, or is about to be compacted | No effect |

{: .warning }
A `Stop` hook that always returns `2` keeps the agent running without end. When the agent has already continued because of a hook, the input contains `"stop_hook_active": true`. Check for it and return `0`.

With exit code `0`, a hook can also print JSON to give the agent more information:

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PostToolUse",
    "additionalContext": "Run the linter before you finish."
  }
}
```

This works for `UserPromptSubmit`, `SessionStart`, and `PostToolUse`.

Printing `{"decision": "block", "reason": "…"}` has the same effect as exit code `2`. A `PreToolUse` hook can also block the tool call this way:

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "deny",
    "permissionDecisionReason": "Use the staging database."
  }
}
```

Only `deny` has an effect. puq ignores `allow` and `ask`. To allow a tool or to be asked, use [approval rules]({% link puq-code/configuration.md %}#tool-approval).

A hook is stopped after 60 seconds, and the agent continues. To change this, set `timeout` (in seconds) next to `command`.

{: .note }
Project hooks run only after you trust them. puq code asks once for each set of project hooks. `puq -p` skips hooks that you have not trusted. To allow them there, run `puq config set hooks.trustProject true`. This applies to every project on the machine. The same setting in the project's own `.puq/config.yml` is ignored.

To turn all command hooks off, run `puq config set hooks.claudeCompat false`.

To change a command before it runs, or to react to other events, write an [extension]({% link puq-code/extensions.md %}) instead.

---

## Plugins and marketplaces

Plugins bundle skills, slash commands, agents, rules, MCP servers, and extensions. puq code is compatible with Claude Code plugin marketplaces. One part of Claude Code plugins does not work in puq: hooks in `hooks/hooks.json` do not run. To use such a hook, copy it to one of the [hook files](#hooks) above.

**Inside a session:**

```
/marketplace                                            # browse and install
/marketplace add anthropics/claude-plugins-official     # add a marketplace
/marketplace install code-review@claude-plugins-official
/marketplace help                                       # all marketplace commands
/plugins list
```

**From the terminal:**

```sh
puq plugin marketplace add anthropics/claude-plugins-official
puq plugin install code-review@claude-plugins-official
puq plugin install --scope project name@marketplace   # this project only
puq plugin list
puq plugin upgrade
puq plugin doctor --fix                                # find and fix problems
puq plugin disable code-review@claude-plugins-official  # turn off, or enable
puq plugin uninstall code-review@claude-plugins-official
puq plugin marketplace list                            # also: remove, update
```

After installing, run `/reload` to load new skills, commands, agents, and MCP servers. For new tools, hooks, and extensions, run `/restart`.

| Scope | Where it applies |
|-------|------------------|
| `user` (default) | All projects |
| `project` | Only the current project |

puq does not tell you when a plugin has an update. Run `puq plugin upgrade` from time to time, or set `marketplace.autoUpdate` to `auto`.

### Plugins without a marketplace

`puq install` also takes a folder, an npm package, or a git repository:

```sh
puq install ./my-plugin             # links the folder, so your changes apply at once
puq install some-package@1.2.3      # npm
puq install github:owner/repo       # git
```

A local folder needs a `package.json` with a `name`. Packages from npm and git need [Bun](https://bun.sh) on your computer. So do plugins from a marketplace that use npm packages.

Some packages have optional parts and settings:

```sh
puq plugin features my-plugin                       # list the optional parts
puq plugin features my-plugin --enable reports      # or --disable
puq plugin config list my-plugin                    # list the settings
puq plugin config set my-plugin language de         # also: get, delete
```

To turn a package off in one project only, create `<project>/.puq/plugin-overrides.json`:

```json
{ "disabled": ["my-plugin"] }
```

### Make your own marketplace

A marketplace is a git repository or a folder with a `.claude-plugin/marketplace.json` file. Each plugin is a folder next to it:

```json
{
  "name": "my-company",
  "owner": { "name": "Platform team" },
  "plugins": [
    { "name": "release-tools", "source": "./release-tools", "description": "Our release steps" }
  ]
}
```

A plugin folder can contain `skills/`, `commands/`, `agents/`, `rules/`, and `.mcp.json`. The names are the same as in `.puq/`. Describe the plugin in `.claude-plugin/plugin.json` with a `name` and a `version`.

Your team adds the marketplace with `puq plugin marketplace add <owner>/<repo>`. A git URL or a local folder works too.

---

## Extensions

Extensions are TypeScript files that add tools, slash commands, keyboard shortcuts, and event handlers. Load one for a single run:

```sh
puq -e ./my-extension.ts
```

See [Extensions & Custom Tools]({% link puq-code/extensions.md %}) for where to put them and how to write one. Use `/extensions` to see and toggle the ones that puq found in its folders. Files that you load with `-e` are not listed there.
