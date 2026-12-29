---
title: Settings Reference
description: Commonly used puq code settings, their default values, and environment variables.
parent: puq code
nav_order: 4.2
last_modified_date: 2026-12-29
---

# Settings Reference

This page lists the settings you are most likely to need. To see all of them with their current values, run `puq config list`. You can change most settings in `/settings` too.

```sh
puq config set undo.enabled false   # change a setting
puq config get undo.enabled         # show the current value
puq config reset undo.enabled       # return to the default
```

In `config.yml`, each dot in a name starts a new level:

```yaml
undo:
  enabled: false
```

See [Configuration]({% link puq-code/configuration.md %}) for where these files are and which one takes precedence. The default values below are those of puq 1.8.1.

---

## Models and thinking

See [Model roles]({% link puq-code/models-and-providers.md %}#model-roles) and [Model Presets & Routing]({% link puq-code/model-presets-and-routing.md %}).

| Setting | Default | Description |
|---------|---------|-------------|
| `modelRoles` | empty | Model for each role |
| `modelRoleStorage` | `global` | Where `/model` saves your choice: `global` or `project` |
| `cycleOrder` | `smol`, `default`, `slow` | Roles that `Ctrl+P` switches between |
| `enabledModels` | empty | Models to show in the model picker, for example `puq/claude-*`. Empty shows all |
| `defaultThinkingLevel` | `high` | `minimal`, `low`, `medium`, `high`, `xhigh`, `max`, or `auto` |
| `providers.autoThinkingMaxEffort` | `xhigh` | Highest level that `auto` can choose: `medium`, `high`, `xhigh`, or `max` |
| `providers.cacheRetention` | `auto` | How long the provider keeps repeated input in its cache: `auto`, `short`, `long`, or `none` |
| `hideThinkingBlock` | `true` | Hide the model's thinking. `Ctrl+T` switches it |
| `modelPresets` | empty | Your saved model setups |
| `modelPreset` | not set | Preset for new sessions |
| `autoModel.enabled` | `false` | Choose the model by how hard the work is |
| `prewalk.enabled` | `false` | Hand over to a cheaper model at the first file change |
| `prewalk.into` | `@smol` | Model or role that takes over |
| `prewalk.from` | `@default` | Model or role that `/prewalk restart` returns to |
| `advisor.enabled` | `false` | Let a second model review the work |
| `advisor.reviewMode` | `turn` | `turn` reviews every turn, `agent-end` only finished work. Not used with a `WATCHDOG.yml` |
| `advisor.reviewInterval` | `1` | Review every second turn with `2`, every third with `3`, and so on |
| `advisor.syncBacklog` | `off` | Pause the agent while the advisor has this many open reviews: `1`, `3`, or `5`. This takes 30 seconds at most. `strict` waits for all of them |
| `retry.enabled` | `true` | Retry failed requests |
| `retry.maxRetries` | `10` | How often puq tries again before it gives up |
| `retry.maxDelayMs` | `300000` | Longest wait before the next try, in milliseconds. If the provider asks for a longer wait and no fallback works, the request fails. `0` means no limit |
| `retry.modelFallback` | `true` | Allow fallback models |
| `retry.fallbackChains` | empty | Models to use when a model keeps failing |
| `retry.fallbackRevertPolicy` | `cooldown-expiry` | Return to the main model when it is available again. `never` stays on the fallback model |
| `providers.streamIdleTimeoutSeconds` | `-1` | Seconds a model may stay silent. `-1` means 15 minutes, `0` no limit |
| `extendedContext` | `false` | Use a larger context window where a model offers it |
| `model.toolCallLoopGuard.enabled` | `true` | Tell the agent to try something else when it repeats the same tool call |
| `model.toolCallLoopGuard.threshold` | `5` | Repeats in a row before that happens |
| `temperature`, `topP` | `-1` | How varied the answers are, from 0 to 1. `-1` uses the model's default. Newer models ignore both, and so do Claude models while thinking is on |

---

## Approvals and security

See [Tool approval]({% link puq-code/configuration.md %}#tool-approval) and [Security & Privacy]({% link puq-code/security-and-privacy.md %}).

| Setting | Default | Description |
|---------|---------|-------------|
| `tools.approvalMode` | `yolo` | `always-ask`, `write`, `auto`, or `yolo` |
| `tools.approval` | empty | Rules for single tools and actions: `allow`, `prompt`, or `deny` |
| `tools.autoApproveThreshold` | `0.8` | How sure `auto` mode must be to approve a command, from 0 to 1 |
| `bash.patterns` | empty | Rules for shell commands that match a pattern |
| `bash.allowCompoundCommands` | `false` | Check each part of `a && b` on its own |
| `bash.sandbox` | `off` | Limit what shell commands can write: `off`, `workspace`, or `strict` |
| `bash.sandboxNetwork` | `auto` | Network access in the sandbox: `auto`, `allow`, or `deny` |
| `bash.sandboxWritablePaths` | empty | More folders that sandboxed commands can write to |
| `toolInterceptor.enabled` | `false` | Use your rules in `toolInterceptor.rules` to redirect the agent |
| `hooks.trustProject` | `false` | Run a project's command hooks in `puq -p` without asking |
| `hooks.claudeCompat` | `true` | Run command hooks |
| `secrets.enabled` | `auto` | `auto` hides secrets you paste or save, `on` also looks for others, `off` hides none |

---

## Context files, skills, and MCP

See [Context Files & Skills]({% link puq-code/context-files-and-skills.md %}) and [MCP Servers]({% link puq-code/mcp.md %}).

| Setting | Default | Description |
|---------|---------|-------------|
| `enabledProviders` | empty | Also load user files of other tools, such as `claude` |
| `disabledProviders` | empty | Tools whose files are not loaded |
| `disabledExtensions` | empty | Single files, skills, and rules that are not loaded |
| `enabledExtensions` | empty | Exceptions to `disabledExtensions` |
| `includeWorkspaceTree` | `false` | Show the folder tree to the agent, and make it read `AGENTS.md` files in subfolders |
| `workspace.additionalDirectories` | empty | More folders that the agent can work in |
| `skills.enabled` | `true` | Load skills |
| `skills.customDirectories` | empty | More folders with skills |
| `skills.manualSkills` | empty | Skills that only run when you call them with `/skill:<name>` |
| `skills.ignoredSkills` | empty | Skills that are not loaded |
| `skills.includeSkills` | empty | Load only these skills |
| `skills.enableSkillCommands` | `true` | Offer each skill as `/skill:<name>` |
| `skillful` | `true` | Tell the agent which skills exist |
| `ttsr.enabled` | `true` | Use [rules that correct the agent while it writes]({% link puq-code/context-files-and-skills.md %}#rules-that-correct-the-agent-while-it-writes) |
| `ttsr.builtinRules` | `true` | Use the built-in rules for TypeScript, Rust, and Go |
| `ttsr.disabledRules` | empty | Rules that are turned off |
| `ttsr.repeatMode` | `once` | Apply each rule `once` per session, or again `after-gap` |
| `ttsr.repeatGap` | `10` | Messages before a rule can apply again with `after-gap` |
| `ttsr.interruptMode` | `always` | Stop the agent at once (`always`), only for text (`prose-only`), only for tool calls (`tool-only`), or `never` |
| `ttsr.contextMode` | `discard` | `keep` leaves the stopped text in the conversation |
| `ttsr.judge` | `auto` | `off` never asks a model about rules with a `question` |
| `mcp.enableProjectConfig` | `true` | Load the project's MCP servers |
| `mcp.notifications` | `false` | [Tell the agent when data on a server changes]({% link puq-code/mcp.md %}#resources-and-prompts) |
| `marketplace.autoUpdate` | `notify` | Plugin updates at startup: `off`, `notify`, or `auto` |
| `extensionHandlers.toolCallTimeoutMs` | `30000` | Time limit for an [extension]({% link puq-code/extensions.md %}) that checks a tool call, in milliseconds |
| `context.applyToolChangesImmediately` | `false` | Send changed tools and skills to the model at once. The next request then costs more |

---

## Tools

See [Built-in Tools]({% link puq-code/built-in-tools.md %}).

### Web and browser

| Setting | Default | Description |
|---------|---------|-------------|
| `web_search.enabled` | `true` | Search the web |
| `fetch.enabled` | `true` | Open web pages with the `read` tool |
| `exa.searchMode` | `lite` | Exa results: `lite` or `full` |
| `providers.webSearchTimeoutSeconds` | `60` | Seconds before the next search service is tried |
| `searxng.endpoint` | not set | Address of [your own SearXNG server]({% link puq-code/configuration.md %}#web-search) |
| `browser.enabled` | `true` | Use the [browser]({% link puq-code/browser-and-media.md %}) |
| `browser.headless` | `true` | Run the browser without a window |
| `browser.idleCloseSec` | `1800` | Close tabs of puq's own invisible browser that were not used for this many seconds. `0` keeps them open |
| `browser.relay` | `false` | Use your own Chrome |
| `browser.relayUrl` | not set | Address of the relay for your own Chrome, if you changed its port |
| `browser.cdpUrl` | not set | Address of a browser that is already running |
| `browser.connectedOnly` | `false` | Refuse every browser except the one in `browser.cdpUrl` |
| `browser.screenshotDir` | not set | Folder for screenshots |
| `computer.enabled` | `false` | Control desktop apps |

### Files and code

| Setting | Default | Description |
|---------|---------|-------------|
| `read.summarize.enabled` | `true` | Give the agent an outline of a long code file first |
| `find.enabled` | `off` | Let the agent find code by meaning: `on`, `off`, or `auto` |
| `find.timeoutMs` | `20000` | Time limit for one such search, in milliseconds |
| `astGrep.enabled` | `false` | Search code by syntax |
| `astEdit.enabled` | `true` | Change code by syntax |
| `edit.mode` | `hashline` | How the agent edits files |
| `edit.blockAutoGenerated` | `true` | Protect generated files |
| `edit.autoRepair.enabled` | `false` | Let your `smol` model fix an edit that broke the syntax of a file |
| `format.onWrite` | `auto` | Keep files formatted: `auto` or `off` |
| `lsp.enabled` | `true` | Use [language servers]({% link puq-code/built-in-tools.md %}#language-servers) |
| `lsp.diagnosticsOnWrite` | `true` | Show the agent errors after it writes a file |
| `lsp.diagnosticsOnEdit` | `false` | Show them after an edit too |
| `lsp.formatOnWrite` | `false` | Format files with the language server |
| `lsp.shared` | `true` | Use one language server per project for all open puq windows |
| `debug.enabled` | `true` | Use a [debugger]({% link puq-code/built-in-tools.md %}#debugger) |
| `github.enabled` | `false` | Give the agent a [tool for GitHub]({% link puq-code/git-and-github.md %}) |
| `github.cache.enabled` | `true` | Keep issues and pull requests that were read, so they load faster |

### Shell and code execution

| Setting | Default | Description |
|---------|---------|-------------|
| `bash.autoBackground.enabled` | `true` | Move long commands to the background |
| `bash.autoBackground.thresholdMs` | `60000` | Time before that happens, in milliseconds |
| `bash.direnv` | `auto` | Load approved `.envrc` files: `auto` or `off` |
| `bashInterceptor.enabled` | `false` | Refuse shell commands that a tool can do better, such as `cat` instead of `read` |
| `shellMinimizer.enabled` | `true` | Shorten the output of common commands |
| `eval.py` | `true` | Run Python |
| `eval.js` | `true` | Run JavaScript |
| `eval.autoProvision` | `true` | Set up the JavaScript environment by itself when it is first needed |
| `python.interpreter` | not set | Path of the Python to use |
| `python.kernelMode` | `session` | `session` keeps variables between runs. `per-call` starts fresh each time |

### Images and media

| Setting | Default | Description |
|---------|---------|-------------|
| `images.autoResize` | `true` | Shrink large images |
| `images.blockImages` | `false` | Never send images to the model |
| `images.describeForTextModels` | `true` | Let a vision model describe images when your model can't see them |
| `generate_image.enabled` | `true` | Create images |
| `speechgen.enabled` | `true` | Create speech files |
| `puq.tools.enabled` | `true` | Use puq apps, workflows, music, video, and transcription |

### All tools

| Setting | Default | Description |
|---------|---------|-------------|
| `ask.enabled` | `true` | Let the agent ask you questions |
| `checkpoint.enabled` | `false` | Let the agent use [checkpoints]({% link puq-code/built-in-tools.md %}#checkpoints) |
| `vault.enabled` | `false` | Read and change notes in Obsidian |
| `tools.maxTimeout` | `0` | Longest time limit that the agent can set for a tool, in seconds. `0` means [only the tool's own limit]({% link puq-code/built-in-tools.md %}#long-commands-and-long-output) |
| `tools.artifactSpillThreshold` | `50` | Output above this size, in KB, is saved to a file and shortened |
| `tools.outputMaxColumns` | `768` | Longer lines of output are cut. `0` never cuts them |
| `tools.xdev` | `true` | Send rarely used tools to the model only when the agent needs them. `false` sends all tools with every request |

---

## Subagents

See [Subagents]({% link puq-code/plan-mode-and-subagents.md %}#subagents).

| Setting | Default | Description |
|---------|---------|-------------|
| `task.maxConcurrency` | `32` | Subagents that can run at the same time |
| `task.maxRecursionDepth` | `2` | How many levels deep subagents can start their own subagents |
| `task.maxEffort` | `high` | Highest thinking level the agent can request for a subagent |
| `task.capEffortAtParent` | `true` | Subagents never think harder than your session |
| `task.maxRuntimeMs` | `0` | Time limit for each subagent in milliseconds. `0` means no limit |
| `task.softRequestBudget` | `200` | Model requests after which a subagent is asked to finish. `0` means no limit |
| `task.eager` | `default` | How readily the agent uses subagents: `default`, `preferred`, or `always` |
| `task.enableLsp` | `false` | Let subagents use language servers |
| `task.isolation.enabled` | `false` | Let subagents work in their own copy of the project |
| `task.isolation.merge` | `patch` | How their changes come back: `patch` or `branch` |
| `task.agentIdleTtlMs` | `420000` | How long a finished subagent stays ready, in milliseconds. Later it is saved to disk, and a message wakes it up again |
| `task.maxIdleAgents` | `16` | How many finished subagents stay ready. `0` means no limit |
| `task.pendingJobs` | `handoff` | Background commands of a finished subagent: `handoff` passes them to the main agent, `block` lets the subagent wait for them |
| `task.completionProbeMs` | `120000` | How often puq asks a subagent how far it is, in milliseconds. This uses tokens. `0` turns it off |
| `task.disabledAgents` | empty | Agents that are not available |
| `task.agentModelOverrides` | empty | Model for each agent |
| `task.agentMcp` | empty | MCP servers for each agent |
| `plan.enabled` | `true` | Use plan mode |
| `plan.defaultOnStartup` | `false` | Start every session in plan mode |
| `plan.autosave` | `false` | Save approved plans in `.puq/plans/` |
| `plan.autosaveDir` | not set | Another folder for saved plans |

---

## Sessions and long-running work

See [Working in a Session]({% link puq-code/working-in-a-session.md %}) and [Long-Running Work]({% link puq-code/long-running-work.md %}).

| Setting | Default | Description |
|---------|---------|-------------|
| `autoResume` | `false` | Continue the last session in this folder when you run `puq` |
| `session.warnCost` | not set | Warn once this many US dollars are spent |
| `session.maxCost` | not set | Stop once this many US dollars are spent |
| `compaction.enabled` | `true` | Summarize long conversations automatically |
| `compaction.thresholdPercent` | `-1` | Summarize when this much of the context is used, from 1 to 99. `-1` uses the default |
| `compaction.thresholdTokens` | `-1` | Summarize at this number of tokens. `-1` uses the default |
| `compaction.methodOrder` | `remote`, `snapcompact`, `handoff`, `shake`, `soft` | [How puq shortens a long conversation]({% link puq-code/working-in-a-session.md %}#long-sessions), in this order. `["soft"]` always writes a summary |
| `compaction.idleEnabled` | `false` | Shorten a long conversation while you are away |
| `compaction.idleThresholdTokens` | `200000` | Only above this number of tokens |
| `compaction.idleTimeoutSeconds` | `300` | Seconds without activity before it starts |
| `undo.enabled` | `true` | Take snapshots for `/undo` |
| `undo.maxFileBytes` | `2000000` | Largest untracked file in a snapshot, in bytes |
| `todo.enabled` | `true` | Use the agent's task list |
| `todo.eager` | `default` | How readily the agent makes a task list: `default`, `preferred`, or `always` |
| `todo.reminders` | `true` | Remind the agent to finish its task list |
| `recap.enabled` | `true` | Show a short recap after a break |
| `recap.idleSeconds` | `240` | Seconds without activity before the recap |
| `goal.enabled` | `true` | Use goals |
| `goal.continuationModes` | `interactive` | Where goals continue by themselves. Add `rpc` for programs that control puq |
| `loop.mode` | `prompt` | Between rounds of `/loop`: `prompt`, `compact`, or `reset` |
| `loop.conditionTimeoutMs` | `30000` | Time limit for the command of `--until` and `--while`, in milliseconds |
| `wait.idleTimeout` | `30m` | How long the agent waits for silent background work. `none` means no limit |
| `async.enabled` | `true` | Run long commands and subagents in the background |
| `async.printWake` | `false` | Let `puq -p` wait for background work |
| `worktree.base` | not set | Folder for git worktrees. Without it, puq uses `~/.puq/wt` |
| `worktree.clone` | `true` | Start new worktrees as a copy of your folder, so that files such as `node_modules` are already there |
| `worktree.cleanSource` | `false` | Remove your open changes from the original folder after `/wt` has moved them |
| `power.sleepPrevention` | `idle` | Keep the computer awake: `off`, `idle`, `display`, or `system` |

---

## Prompt and keyboard

See [Keybindings]({% link puq-code/configuration.md %}#keybindings).

| Setting | Default | Description |
|---------|---------|-------------|
| `tui.vimMode` | `false` | Use Vim keys in the prompt |
| `doubleEscapeAction` | `rewind` | What `Esc` `Esc` opens: `rewind`, `tree`, or `none` |
| `input.confirmExit` | `off` | `Ctrl+D` quits at once (`off`), when pressed twice (`double`), or after a question (`confirm`) |
| `input.bareSlashCommands` | `false` | Run commands without `/`, for example `model` |
| `steeringTarget` | `steer` | Where a message goes while the agent works: `steer` or `aside` |
| `steeringMode` | `one-at-a-time` | Send waiting messages `one-at-a-time` or `all` together |
| `followUpMode` | `one-at-a-time` | Send messages queued for later `one-at-a-time` or `all` together |
| `interruptMode` | `immediate` | Your message interrupts running tools (`immediate`) or waits for them (`wait`) |
| `paste.largeMenuThreshold` | `100` | Lines from which a paste opens a menu. `0` turns the menu off |
| `paste.autoFileThreshold` | `2000` | Lines above which a paste is saved to a file. `0` turns this off |
| `magicKeywords.enabled` | `true` | Use words such as `ultrathink` |
| `spelling.typoDetection` | `true` | Underline typos (macOS) |
| `spelling.autocomplete` | `true` | Suggest the rest of a word. `Tab` accepts it (macOS) |
| `spelling.autocorrect` | `false` | Correct typos while you type (macOS) |
| `emojiAutocomplete` | `true` | Suggest emoji after `:` |
| `ask.timeout` | `0` | Seconds without a key press before a question of the agent answers itself. `0` means never |

---

## Appearance and notifications

See [Appearance]({% link puq-code/appearance.md %}).

| Setting | Default | Description |
|---------|---------|-------------|
| `theme.dark` | `titanium` | Theme for dark terminals |
| `theme.light` | `light` | Theme for light terminals |
| `symbolPreset` | `unicode` | Symbols: `unicode`, `nerd`, or `ascii` |
| `colorBlindMode` | `false` | Use blue instead of green for added lines |
| `composer.shape` | `claude` | Look of the prompt box |
| `statusLine.preset` | `default` | `default`, `minimal`, `compact`, `full`, `nerd`, `ascii`, or `custom` |
| `statusLine.modeRow` | `true` | Show the approval mode below the status line |
| `statusLine.separator` | `powerline-thin` | What stands between the parts of the status line |
| `statusLine.segmentOptions` | empty | Options for single parts |
| `statusLine.sessionAccent` | `true` | Give each session its own color, on the prompt box and in the status line |
| `statusLine.transparent` | `false` | Use the background of the terminal |
| `terminal.showProgress` | `false` | Show in the tab or taskbar that the agent is working |
| `tui.titleState` | `true` | Show in the window title whether the agent works or waits for you |
| `tui.tight` | `false` | Use the full width, without empty columns at the sides |
| `tui.hyperlinks` | `auto` | Make paths and URLs clickable: `auto`, `off`, or `always` |
| `tui.renderMermaid` | `true` | Draw Mermaid diagrams as text |
| `tui.mouse` | `false` | Open a running agent with a click |
| `tui.reactions` | `true` | Let the agent react to your messages with an emoji |
| `display.quietToolActivity` | `true` | Show each tool call in one short row |
| `display.hideToolActivity` | `false` | Hide tool calls |
| `display.showTokenUsage` | `false` | Show the tokens used by each answer |
| `display.showTurnTime` | `false` | Show how long each answer took |
| `composer.tokenRate` | `false` | Show tokens per second while the agent answers |
| `display.collapseCompacted` | `true` | Hide the part of the conversation that was shortened |
| `display.pinnedAgents` | `collapsed` | List of running agents above the prompt: `off`, `collapsed`, or `full` |
| `terminal.showImages` | `true` | Show images in the terminal |
| `startup.quiet` | `false` | Skip the welcome screen |
| `startup.changelogMode` | `summary` | News after an update: `summary`, `expanded`, or `hidden` |
| `display.mascot` | `off` | Show the puq mascot: `on`, `static`, or `off` |
| `personality` | `default` | The agent's tone: `default`, `friendly`, `pragmatic`, or `none` |
| `completion.notify` | `on` | Notify you when the agent is done |
| `ask.notify` | `on` | Notify you when the agent has a question |
| `error.notify` | `off` | Notify you when the agent stops with an error |

---

## Voice and memory

See [Voice]({% link puq-code/working-in-a-session.md %}#voice) and [Memory]({% link puq-code/memory.md %}).

| Setting | Default | Description |
|---------|---------|-------------|
| `stt.enabled` | `false` | Dictate by holding `Space` |
| `stt.submitTrigger` | `never` | Send dictated text by itself: `never`, `release`, `release-complete` (after a complete sentence), or `say-submit` (when you say "submit") |
| `speech.enabled` | `false` | Read answers aloud |
| `speech.mode` | `assistant` | What is read: `assistant` (answers), `all` (also thinking), or `yield` (only the last answer) |
| `speech.voice` | `af_heart` | Voice for reading aloud |
| `speech.enhanced` | `false` | Let a small model rewrite the text so that it sounds natural |
| `live.voice` | not set | Voice for `/live` |
| `live.idleStopMinutes` | `10` | Minutes of silence before `/live` ends. `0` keeps it open |
| `memory.backend` | `off` | `off`, `local`, `mnemopi`, `sharpshooter`, or `hindsight` |
| `memories.minRolloutIdleHours` | `12` | `local`: hours before a session is used for memory |
| `mnemopi.scoping` | `per-project` | `mnemopi`: `per-project`, `per-project-tagged`, or `global` |
| `hindsight.apiUrl` | `http://localhost:8888` | `hindsight`: address of the server |
| `autolearn.enabled` | `false` | Let the agent save what it learned as skills |
| `autolearn.autoContinue` | `false` | Let it do this by itself after longer work |

---

## Updates and housekeeping

See [Updates]({% link puq-code/getting-started.md %}#updates).

| Setting | Default | Description |
|---------|---------|-------------|
| `update.auto` | `true` | Install updates in the background |
| `update.channel` | `stable` | `stable` or `latest` |
| `update.minimumVersion` | not set | Never install a version older than this |
| `usage.refreshInterval` | `5m` | How often your balance is refreshed: `30s`, `1m`, `5m`, or `off` |
| `gc.coldArchiveAfterDays` | `30` | `puq gc --archive`: archive sessions older than this many days |
| `gc.retainNewestGlobal` | `20` | Newest sessions that are always kept |
| `gc.retainNewestPerCwd` | `10` | Newest sessions that are always kept in each folder |
| `git.avatars` | `true` | Show author photos from Gravatar and GitHub in the git view |
| `telemetry.otlpExportEnabled` | `true` | Allow [traces and metrics]({% link puq-code/automation-and-integrations.md %}#traces-and-metrics). Nothing is sent until you set an address |

---

## Environment variables

Set these in your shell. puq also reads `.env` files; see [Project `.env` files]({% link puq-code/security-and-privacy.md %}#project-env-files).

| Variable | Effect |
|----------|--------|
| `PUQ_CODE_PROFILE` | Profile to use, like `--profile` |
| `PUQ_CODE_CODING_AGENT_DIR` | Use this folder instead of `~/.puq/agent` |
| `PUQ_CODE_CODING_AGENT_SESSION_DIR` | Folder for saved sessions, like `--session-dir` |
| `PUQ_CODE_CONFIG_FILES` | More config files, separated with `:`, like `--config` |
| `PUQ_CODE_SMOL_MODEL`, `PUQ_CODE_SLOW_MODEL`, `PUQ_CODE_PLAN_MODEL` | Model for the `smol`, `slow`, or `plan` role, like `--smol`, `--slow`, and `--plan` |
| `PUQ_CODE_MCP_TIMEOUT_MS` | Time limit for MCP requests in milliseconds (default `30000`). `0` means no limit |
| `PUQ_CODE_MCP_REQUIRE_READY` | `1` makes `puq -p` fail if an MCP server is not ready |
| `PUQ_CODE_BASH_NO_CI` | `1` stops puq from setting `CI=true` for the agent's commands |
| `PUQ_CODE_SHELL_PREFIX` | Command to put in front of every shell command that the agent runs |
| `PUQ_CODE_WORKTREE_DIR` | Folder for git worktrees. Takes precedence over `worktree.base` |
| `PUQ_CODE_NO_TITLE` | `1` turns off automatic session titles, like `--no-title` |
| `PUQ_CODE_NOTIFICATIONS` | `off` turns off desktop notifications |
| `PUQ_CODE_FORCE_IMAGE_PROTOCOL` | How the terminal shows images, if puq guesses wrong: `kitty`, `iterm2`, `sixel`, or `off` |
| `PUQ_CODE_DISABLE_AUTOUPDATER` | `1` turns automatic updates off. `puq update` still works |
| `PUQ_CODE_DISABLE_UPDATES` | `1` turns all updates off, including `puq update` |
| `PUQ_CODE_LOG_LEVEL` | What is written to the log: `error`, `warn`, `info`, or `debug` |
| `PUQ_CODE_LOGS_DIR` | Folder for logs (default `~/.puq/logs`) |
| `PUPPETEER_EXECUTABLE_PATH` | Chrome or Chromium for the built-in browser |
| `NODE_EXTRA_CA_CERTS` | File with more trusted certificates, for example of a company proxy |
| `HTTPS_PROXY` | Proxy server with an `http://` or `https://` address. SOCKS is not supported. `HTTP_PROXY`, `ALL_PROXY`, and `NO_PROXY` work too |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | Address for [traces and metrics]({% link puq-code/automation-and-integrations.md %}#traces-and-metrics) |
| `VISUAL`, `EDITOR` | Editor for `Ctrl+G` |
