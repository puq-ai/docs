---
title: Slash Commands
description: Every built-in command you can use in a puq code session.
parent: puq code
nav_order: 8.5
last_modified_date: 2026-12-29
---

# Slash Commands

Type `/` in a session to see all commands. Keep typing to filter the list. You can add your own with [custom commands]({% link puq-code/customization.md %}#custom-slash-commands) and [skills]({% link puq-code/context-files-and-skills.md %}#skills).

`<name>` is required and `[name]` is optional.

Some commands have a second name: `/worktree` for `/wt`, `/models` for `/model`, `/subagents` for `/hub`, `/plugin` for `/plugins`, `/status` for `/extensions`, `/providers` for `/setup`, and `/q` for `/quit`.

---

## Sessions

| Command | Description |
|---------|-------------|
| `/new` | Start a new session |
| `/clear` | Empty the conversation but keep the session |
| `/resume [id]` | Open another session. Use `@claude` or `@codex` as the ID to import a session from Claude Code or Codex |
| `/fork` | Copy this session into a new one and continue there |
| `/branch` or `/rewind` | Go back to an earlier message. The old path stays available in `/tree` |
| `/tree` | Move between the branches of this session |
| `/rename [title]` | Rename the session. Without a title, puq writes one |
| `/pin [id]`, `/unpin [id]` | Keep a session at the top of the resume list, or remove it from there |
| `/move [path]` | Move the session to another folder |
| `/wt [branch]` | Move the session to a new git worktree and copy your uncommitted changes there |
| `/add-dir <path>`, `/remove-dir <path>` | Add or remove another folder the agent can work in |
| `/dirs` | List the folders of this session |
| `/export [path]` | Save the session as an HTML file |
| `/dump` | Copy the conversation as text |
| `/session info` | Show details about the session |
| `/delete` | Delete the session and start a new one |
| `/restart` | Restart puq and continue this session |
| `/exit` or `/quit` | Quit |

See [Sessions & Shortcuts]({% link puq-code/sessions-and-shortcuts.md %}).

---

## Conversation

| Command | Description |
|---------|-------------|
| `/btw [question]` | Ask a side question. Without a question, show earlier ones |
| `/queue <message>` | Send a message when the agent is done |
| `/retry` | Try the last failed response again |
| `/undo`, `/redo` | Take back your last prompt with its file changes, or bring it back |
| `/copy` | Copy text or code from the conversation. `/copy code` copies the last code block, `/copy cmd` the last command, and `/copy link` the last link |
| `/open` | Open the last link in your browser |
| `/history [session, project, or all]` | Search your earlier prompts |
| `/todo` | Show or edit the agent's task list |
| `/context` | Show what fills the context window |
| `/compact [what to keep]` | Shorten the older part of the conversation to free up context |
| `/shake` | Remove long tool output from the context. `images` and `thinking` remove only those |
| `/handoff [focus]` | Replace the conversation with a handoff document |

See [Working in a Session]({% link puq-code/working-in-a-session.md %}).

---

## Models

| Command | Description |
|---------|-------------|
| `/model` | Choose the model for each role |
| `/switch [model]` | Choose a model for this session only |
| `/modelpreset` | [Save and switch model setups]({% link puq-code/model-presets-and-routing.md %}#model-presets) |
| `/automodel` | Show what [auto model]({% link puq-code/model-presets-and-routing.md %}#auto-model) chose |
| `/advisor` | Turn the [advisor]({% link puq-code/model-presets-and-routing.md %}#advisor) on or off |
| `/prewalk [model]` | [Hand over to a cheaper model]({% link puq-code/model-presets-and-routing.md %}#prewalk) at the next file change |
| `/optimizer` | Show the state of the [optimizer]({% link puq-code/security-and-privacy.md %}#optimizer). `on` and `off` switch it |
| `/fast`, `/slow` | Ask for faster or slower processing. Of the puq models, only OpenAI models, such as GPT-5.4, offer it |
| `/extended-context` | Use a larger context window, if the model offers it |

---

## Plans, agents, and long tasks

| Command | Description |
|---------|-------------|
| `/plan [prompt]` | Turn [plan mode]({% link puq-code/plan-mode-and-subagents.md %}#plan-mode) on, pause it, or leave it |
| `/plan-review` | Open the review of the current plan again |
| `/goal <objective>` | [Work toward a goal]({% link puq-code/long-running-work.md %}#goals) |
| `/guided-goal [idea]` | Define a goal by answering questions |
| `/loop` | [Repeat a prompt]({% link puq-code/long-running-work.md %}#loops) |
| `/schedule <time> <prompt>` | [Send a prompt later]({% link puq-code/long-running-work.md %}#scheduled-prompts) |
| `/tan <task>` | [Do a side task]({% link puq-code/long-running-work.md %}#side-tasks) in the background |
| `/ps` | Show or stop [background work]({% link puq-code/long-running-work.md %}#background-work) |
| `/pause` | Pause all agents |
| `/hub` | Watch and control running subagents |
| `/agents` | Choose the model for each kind of agent |
| `/vibe [prompt]` | Let the main agent direct several workers instead of doing the work itself |

---

## Code

| Command | Description |
|---------|-------------|
| `/review` | Review your changes, a commit, or a pull request |
| `/annotate` | [Add comments]({% link puq-code/working-in-a-session.md %}#commenting-on-a-reply-or-a-file) to a reply, file, or diff, and send them to the agent |
| `/green` | Fix CI failures until the branch passes |
| `/cleanse [request]` | Find and fix errors reported by the project's checks |
| `/git [revision]` | Open the git view for diffs, staging, and commits |
| `/autoresearch [goal]` | Improve something you can measure, such as speed, through repeated experiments |

---

## Browser, media, and voice

| Command | Description |
|---------|-------------|
| `/browser` | Show or hide the [browser window]({% link puq-code/browser-and-media.md %}#built-in-browser) |
| `/computer` | Turn [computer use]({% link puq-code/browser-and-media.md %}#computer-use) on or off |
| `/image`, `/voice`, `/music`, `/video`, `/transcribe` | Choose a [media model]({% link puq-code/browser-and-media.md %}#images-speech-music-and-video) |
| `/live` | Talk with the agent |
| `/record` | Record the screen. Play it back with `puq play` |

---

## Setup

| Command | Description |
|---------|-------------|
| `/settings` | Open the settings |
| `/init` | Write an [`AGENTS.md`]({% link puq-code/context-files-and-skills.md %}) for this project |
| `/login [provider]`, `/logout [provider]` | Save or remove an API key |
| `/setup` | Set up login and web search |
| `/mcp` | Manage [MCP servers]({% link puq-code/mcp.md %}) |
| `/extensions` | Show loaded context files, skills, and extensions |
| `/plugins`, `/marketplace` | Manage [plugins]({% link puq-code/customization.md %}#plugins-and-marketplaces) |
| `/reload` | Load changed skills, commands, agents, context files, and MCP servers. New hooks and tools need `/restart` |
| `/skill:<name>` | Use a skill |
| `/skillful` | Include or leave out the skill list in this session |
| `/memory` | Show or manage [memory]({% link puq-code/memory.md %}) |
| `/secrets` | Manage [saved secrets]({% link puq-code/security-and-privacy.md %}#saved-secrets) |
| `/omfg <complaint>` | Turn a complaint into a rule, so the agent stops repeating a mistake |
| `/ssh` | Manage SSH hosts |

---

## Information

| Command | Description |
|---------|-------------|
| `/usage` | Show your balance and usage |
| `/stats` | Open a dashboard with your local usage |
| `/trace` | Open this session in the dashboard |
| `/tools` | Show the tools the agent can use now |
| `/hotkeys` | Show all keyboard shortcuts |
| `/changelog` | Show the release notes that come with puq. See also [What's New]({% link puq-code/whats-new.md %}) |
| `/debug` | Open diagnostic tools |
| `/local [name]` | Open a file that the agent saved for this session |
| `/force <tool> [prompt]` | Make the agent use a certain tool next |
| `/fresh` | Reset the connection to the model without changing the conversation |
