---
title: Extensions & Custom Tools
description: Write TypeScript extensions, tools, and slash commands for puq code.
parent: puq code
nav_order: 10.5
last_modified_date: 2026-12-29
---

# Extensions & Custom Tools

With TypeScript you can give the agent new tools, add slash commands, and react to what happens in a session. You don't need a build step or any packages. puq runs the files as they are.

{: .tip }
You can ask puq to write these files for you, for example: `Write a puq extension that blocks "git push"`.

For simpler cases you don't need code: use a [Markdown command]({% link puq-code/customization.md %}#custom-slash-commands), a [hook]({% link puq-code/customization.md %}#hooks), or an [MCP server]({% link puq-code/mcp.md %}).

---

## Where files go

| What | You, in every project | This project |
|------|-----------------------|--------------|
| Extension | `~/.puq/agent/extensions/<name>.ts` | `.puq/extensions/<name>.ts` |
| Tool | `~/.puq/agent/tools/<name>.ts` | `.puq/tools/<name>.ts` |
| Slash command | `~/.puq/agent/commands/<name>/index.ts` | `.puq/commands/<name>/index.ts` |

An extension or a tool can also be a folder with an `index.ts` file. After you add or change a file, run `/restart`.

To load an extension from another place, use `puq -e <file>` for one run, or list it in `config.yml`:

```yaml
extensions:
  - /Users/me/shared/policy.ts
```

{: .warning }
These files run on your computer with your own rights, and without asking. puq loads the files of a project only after you [trust the folder]({% link puq-code/security-and-privacy.md %}#project-trust). Read a file before you use it.

---

## Extensions

An extension exports one function. puq calls it at the start of a session. This example blocks a command and adds `/hello`:

```ts
import type { ExtensionAPI } from "@puq-code/coding-agent";

export default function (puq: ExtensionAPI) {
  puq.on("tool_call", async (event) => {
    if (event.toolName === "bash" && String(event.input.command).includes("git push")) {
      return { block: true, reason: "Pushing is not allowed here." };
    }
  });

  puq.registerCommand("hello", {
    description: "Say hello",
    handler: async (args, ctx) => ctx.ui.notify(`Hello ${args}`, "info"),
  });
}
```

The first line gives your editor the types. You can leave it out.

### What an extension can do

| Function | Effect |
|----------|--------|
| `puq.on(event, handler)` | React to an [event](#events) |
| `puq.registerTool(tool)` | Add a [tool](#custom-tools) for the agent |
| `puq.registerCommand(name, options)` | Add a slash command. `args` is the text after the command |
| `puq.registerShortcut(key, options)` | Add a keyboard shortcut, for example `alt+k` |
| `puq.registerFlag(name, options)` | Add a flag to the `puq` command. Read it with `puq.getFlag(name)` |
| `puq.sendUserMessage(text)` | Send a prompt, as if you had typed it |
| `puq.exec(command, args)` | Run a program. The result has `stdout`, `stderr`, and `code` |

Handlers get a second value, `ctx`:

| Field | Description |
|-------|-------------|
| `ctx.cwd` | The project folder |
| `ctx.ui.notify(text, type)` | Show a message. `type` is `info`, `warning`, or `error` |
| `ctx.ui.confirm(title, text)` | Ask a yes or no question |
| `ctx.ui.select(title, options)`, `ctx.ui.input(title)` | Let the user choose or type something |
| `ctx.ui.setStatus(key, text)` | Show a line of text under the status bar |
| `ctx.hasUI` | `false` when there is no interactive screen, such as with `puq -p` |

### Events

| Event | When | What the handler can return |
|-------|------|-----------------------------|
| `session_start`, `session_shutdown` | A session starts or ends | – |
| `input` | You send a prompt in the interactive screen, not with `puq -p` | `{ text }` changes the prompt |
| `before_agent_start` | Before the agent works on a prompt | `{ message: { customType, content, display } }` adds information for the agent |
| `tool_call` | Before a tool runs | `{ block: true, reason }` stops it. `{ input }` changes what it runs with |
| `tool_result` | After a tool ran | `{ content }` replaces the result |
| `turn_end`, `agent_end` | The agent finished a step or its whole answer | – |
| `session_stop` | The agent is about to stop | `{ continue: true, additionalContext }` makes it continue |

If a `tool_call` handler fails or takes longer than 30 seconds, the tool does not run. You can change this time with `extensionHandlers.toolCallTimeoutMs`.

### Turning an extension off

Use `/extensions` to see the extensions from your `extensions/` folders and to turn single items off. In `config.yml`, write `extension-module:` and the name of the extension. This is the file name without `.ts`, or the folder name if the file is an `index.ts`:

```yaml
disabledExtensions:
  - extension-module:policy
```

This does not work for files that you load with `-e` or list under `extensions`. Remove them there instead.

To start puq without any extensions, use `puq --no-extensions`.

---

## Custom tools

A tool is a function that the agent can call. The file exports a function that returns the tool:

```ts
export default (puq) => ({
  name: "ticket",
  label: "Ticket",
  description: "Read a support ticket by its number.",
  parameters: puq.zod.object({ id: puq.zod.string().describe("Ticket number") }),
  approval: "read",
  async execute(toolCallId, params) {
    const response = await fetch(`https://support.example.com/api/tickets/${params.id}`);
    return { content: [{ type: "text", text: await response.text() }] };
  },
});
```

| Field | Description |
|-------|-------------|
| `name` | Name of the tool. It can't be the name of a [built-in tool]({% link puq-code/built-in-tools.md %}) |
| `label` | Name on the screen |
| `description` | Tells the agent when to use the tool |
| `parameters` | The values that the agent must give, described with `puq.zod` |
| `approval` | How risky the tool is: `read`, `write`, or `exec` (default). It decides when [puq asks you]({% link puq-code/configuration.md %}#tool-approval) |
| `execute` | Does the work and returns the result for the agent |

Only TypeScript and JavaScript files work here. puq does not run shell scripts, Python files, or Markdown files in `tools/`. To use an existing script, call it with `puq.exec`:

```ts
const result = await puq.exec("python3", ["scripts/report.py", params.month]);
```

---

## Slash commands

A TypeScript command can run code first and then send a prompt to the agent. Example `.puq/commands/deploy/index.ts`:

```ts
export default (puq) => ({
  name: "deploy",
  description: "Deploy the current branch",
  async execute(args, ctx) {
    const target = args[0] ?? "staging";
    if (!(await ctx.ui.confirm("Deploy", `Deploy to ${target}?`))) return;
    const result = await puq.exec("./deploy.sh", [target]);
    return `The deployment printed this output. Check it for problems:\n\n${result.stdout}`;
  },
});
```

Run it with `/deploy production`. If `execute` returns text, puq sends it as your prompt. Without a return value, nothing is sent to the agent, and the command costs nothing.

---

## TypeScript hooks

Small event handlers can also go to `.puq/hooks/pre/*.ts` and `.puq/hooks/post/*.ts` (project), or `~/.puq/agent/hooks/pre/*.ts` and `~/.puq/agent/hooks/post/*.ts` (you). They are written like an extension, with `puq.on(…)`. Files placed directly in `hooks/` are ignored.

For hooks as shell scripts, see [Hooks]({% link puq-code/customization.md %}#hooks).
