---
title: Plan Mode & Subagents
description: Plan changes before editing, and let puq code split work across subagents.
parent: puq code
nav_order: 9
last_modified_date: 2026-12-29
---

# Plan Mode & Subagents

## Plan mode

In plan mode the agent explores your code and writes a plan **without changing anything**. You review the plan, and only after you approve it does the agent start implementing.

Use plan mode for larger changes, refactors, or when you want to agree on an approach first.

### Turning plan mode on

| How | Description |
|-----|-------------|
| `/plan` or `Alt+Shift+P` | Turn plan mode on. Again: pause it. Once more: leave it |
| `/plan <prompt>` | Turn plan mode on and send the prompt |
| `Shift+Tab` | Cycle modes: Manual → Auto-edit → Plan → Yolo |
| `plan.defaultOnStartup: true` | Start every new interactive session in plan mode |

While plan mode is active, subagents can only read and search (`read`, `grep`, `glob`, `web_search`).

Plan mode can't run together with a [goal]({% link puq-code/long-running-work.md %}#goals) or with [director mode](#director-mode).

### Reviewing the plan

When the agent proposes a plan, a **Plan Review** screen opens. Read the plan, add notes to sections, and approve it or send it back with feedback. If you close the screen, `/plan-review` opens it again while plan mode is on.

| Option | What happens |
|--------|--------------|
| Approve and execute | Implement the plan in a fresh context that contains only the plan |
| Approve and compact context | Summarize the conversation, then implement |
| Approve and keep context | Implement with the whole conversation |
| Refine plan | Send your notes back and get a new plan |
| Save and quit | Save the plan to a file, leave plan mode, and start a new session |

**Approve and keep context** is not available when the context window is more than 95% full.

Keys on the Plan Review screen:

| Key | Effect |
|-----|--------|
| `a` | Add a note to a section |
| `e` | Edit a section |
| `d`, `u` | Delete the selected section, or undo |
| `c` | Copy the plan |
| `Tab` | Move between the options, the list of sections, and the plan |
| `1` to `9` | Select an option |

To keep a copy of every approved plan in `.puq/plans/`, run `puq config set plan.autosave true`.

### Planning model

Use a stronger model for planning:

```yaml
# ~/.puq/agent/config.yml
modelRoles:
  plan: puq/claude-opus-4-6
```

Or per run: `puq --plan <model>`.

After you approve the plan, puq implements it with your `default` model. To use another one, press `←` or `→` on the Plan Review screen before you approve.

### Headless plan-then-build

`--plan-yolo` starts in plan mode, approves the plan automatically, then switches to a faster model to implement it:

```sh
puq -p --plan-yolo --plan-yolo-into @smol "Add pagination to the users API"
```

---

## Subagents

For larger tasks the agent can start **subagents**: separate agents that work on parts of the task in parallel (for example, exploring different folders or reviewing several files), then report back.

You don't need to do anything to use them; the agent decides when it helps. You can also ask directly:

> Use subagents to review every file in `src/api/` for missing error handling.

### Watching subagents

Subagents work in the background. While they run, a short list of them is shown above the prompt, and each result goes to the main agent when it is ready.

Press `Alt+A` (or `Ctrl+S`) to open the **Agent Hub**. It shows each running subagent's status, current activity, model, and usage. Select one to read its transcript or send it a message. `x` stops an agent, and `2` shows a live list of what all agents do.

A finished subagent stays in the list. If you send it a message, it continues from where it stopped.

### What subagents know

A subagent does not see your conversation. It gets the task from the main agent, `RULES.md` and other rules, your skills, and your MCP servers. It does not get `AGENTS.md`. Context files with other names, such as `CLAUDE.md`, still reach it.

Subagents run in `yolo` mode and never ask you. See [Subagents and approvals]({% link puq-code/security-and-privacy.md %}#subagents-and-approvals).

### Limits

| Setting | Default | Description |
|---------|---------|-------------|
| `task.maxConcurrency` | `32` | Subagents that can run at the same time |
| `task.maxRecursionDepth` | `2` | How many levels deep subagents can start their own subagents. `0` turns subagents off |
| `task.maxRuntimeMs` | `0` | Time limit for each subagent in milliseconds. `0` means no limit |
| `task.completionProbeMs` | `120000` | How often puq asks a subagent how far it is, in milliseconds. This uses tokens. `0` turns it off |
| `task.capEffortAtParent` | `true` | Subagents never think harder than your session |
| `task.softRequestBudget` | `200` | After this many model requests, a subagent is asked to finish. It is stopped when it needs half as many again. `0` means no limit |
| `task.eager` | `default` | How readily the agent uses subagents: `default`, `preferred`, or `always` |
| `task.enableLsp` | `false` | Let subagents use [language servers]({% link puq-code/built-in-tools.md %}#language-servers) |
| `task.isolation.enabled` | `false` | Allow [separate copies](#separate-copies-of-the-project) |

### Separate copies of the project

By default, all agents work in the same folder. If several of them change the same files, turn on isolation:

```sh
puq config set task.isolation.enabled true
```

Then ask for it, for example `Try three designs for the start page with isolated subagents`. Each subagent works in its own copy of the project. When it is done, puq brings its changes back into your folder.

By default, the changes arrive uncommitted. To get one commit for each subagent instead, set `task.isolation.merge` to `branch`.

### Custom agents

Define your own agents as Markdown files:

| Location | Scope |
|----------|-------|
| `~/.puq/agent/agents/<name>.md` | You, in every project |
| `<project>/.puq/agents/<name>.md` | This project |

```markdown
---
name: api-reviewer
description: Review a change to the public API.
model: "@review"
tools: read, grep, glob
---

Review the assigned change and report concrete findings with file and line references.
```

| Field | Description |
|-------|-------------|
| `name` | Agent name (required) |
| `description` | When to use the agent (required) |
| `model` | Model or role, e.g. `@review` or `puq/openai/gpt-5.4`. With a list, puq uses the first model that is available |
| `tools` | Built-in tools that the agent can use (default: all). MCP tools are not affected |
| `thinking` | Thinking level |
| `spawns` | Agents that this agent can start: a list of names, or `*` for all |
| `blocking` | `true` makes the main agent wait for the result |
| `mcp` | MCP servers that the agent can use: a list of names, or `none` (default: all) |
| `skills` | Skills that the agent sees, for example `review-*`. `[]` means none (default: all) |
| `autoloadSkills` | Skills that the agent reads at the start |
| `prewalk` | `true` starts on this agent's model and [hands over to a cheaper one]({% link puq-code/model-presets-and-routing.md %}#prewalk) at the first file change. You can also name the cheaper model |
| `advisor` | `true` adds an [advisor]({% link puq-code/model-presets-and-routing.md %}#advisor) to this agent. You can also name the model of the advisor |
| `output` | JSON Schema for the agent's answer |

If a project agent and a user agent have the same name, the project agent wins. Agents in `.claude/agents/` are not loaded; copy them to `.puq/agents/`.

Map the `@review` role to a model in `config.yml`:

```yaml
modelRoles:
  review: puq/openai/gpt-5.4:high
```

Then ask: *"Use the api-reviewer agent to check my latest changes."*

### Built-in agents

puq code ships with ready-made agents:

| Agent | Used for |
|-------|----------|
| `task` | Any part of a larger task |
| `scout` | Exploring code without changing it |
| `sonic` | Simple, repetitive changes |
| `reviewer` | Code review |
| `security-reviewer` | Security review without changing anything |

An agent of your own with the same name replaces the built-in one. Copy the built-in agents into your config to read or customize them:

```sh
puq agents unpack             # to ~/.puq/agent/agents
puq agents unpack --project   # to ./.puq/agents
```

### Managing agents

Run `/agents` to see every agent, turn one off, choose its model, or create a new one from a description.

### Director mode

With `/vibe`, the main agent becomes a director. It can only read files and keep the todo list. It starts workers, gives them tasks, and checks their results:

- **Fast** workers use your `smol` model for simple work.
- **Good** workers use your `task` model for harder work and for checking.

```text
/vibe Add dark mode to the settings page
```

A worker starts without knowledge of your conversation, but it remembers its own work, so the director can send it back to improve something.

Run `/vibe` again to leave. This stops all workers. While director mode is on, plan mode, goals, and `/new` are not available.

### Asking a specific model

Type `^` in the prompt and choose a model from the list. Then finish your request, for example:

> Have **GPT-5.4** review this change.

The agent then starts a subagent with that model. Without the list, type the full name, such as `^puq/openai/gpt-5.4`. If the model is not available, the request fails instead of using another model.
