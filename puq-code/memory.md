---
title: Memory
description: Let puq code remember decisions and lessons from earlier sessions.
parent: puq code
nav_order: 5.5
last_modified_date: 2026-12-29
---

# Memory

By default, each session starts without knowledge of earlier ones. With memory, puq remembers lessons and decisions from a project and adds them to new sessions.

For rules that you already know, use [`AGENTS.md`]({% link puq-code/context-files-and-skills.md %}) instead. The agent always sees them, and you can share them with your team.

---

## Turn memory on

Memory is off by default. Choose one kind:

```sh
puq config set memory.backend local
```

| Value | What puq remembers | Good for |
|-------|--------------------|----------|
| `local` | A summary of your earlier sessions in this project | Most projects |
| `mnemopi` | Single facts, in a database that the agent can search | Long projects with many details |
| `sharpshooter` | Only decisions that the agent got wrong, or that the code does not show | An agent that repeats the same mistakes |
| `hindsight` | Memories on a Hindsight server | Teams that already run such a server |
| `off` | Nothing | |

Memory uses extra requests, mostly with your `smol` [model]({% link puq-code/models-and-providers.md %}#model-roles). The memory stays on your computer, except with `hindsight`.

### `local`

When puq starts, it reads your earlier sessions in the background and writes a summary. It uses sessions that have been idle for at least 12 hours and are not older than 30 days. So a lesson from today usually appears tomorrow. To shorten this time, set `memories.minRolloutIdleHours`.

### `mnemopi`

```yaml
memory:
  backend: mnemopi
mnemopi:
  noEmbeddings: true
```

puq saves new facts after every four of your messages, and when you end the session. When you start a new session, it adds the facts that fit your first message. You can also save something yourself:

> Remember that we deploy with `make ship-it`.

Keep the line `noEmbeddings: true`. puq then searches the memory by words. Without it, puq downloads about 90 MB more for a search by meaning, but this search does not work at the moment.

By default, each project has its own memory. To use one memory for all projects, set `mnemopi.scoping` to `global`.

### `sharpshooter`

puq checks each of your messages for a decision, for example `No, use pnpm, not npm`. About every 5 minutes, it sorts the new decisions into three short files: `architecture.md`, `product.md`, and `style.md`. One-time decisions that never caused trouble are left out.

This needs a `smol` model. Set one in `/model` first.

### `hindsight`

Set the address and the key of your server in `hindsight.apiUrl` and `hindsight.apiToken`.

---

## Commands

| Command | Effect |
|---------|--------|
| `/memory view` | Show what puq adds to new sessions |
| `/memory sync` | Update the memory. With `local`, this happens at the next start |
| `/memory queue` | Show the decisions that are not sorted yet (`sharpshooter`) |
| `/memory stats` | Show how much is saved (`mnemopi`, `sharpshooter`) |
| `/memory diagnose` | Check for problems (`mnemopi`, `sharpshooter`) |
| `/memory clear` | Delete the memory of this project |

---

## Where memory is saved

| Kind | Folder |
|------|--------|
| `local` | `~/.puq/agent/memories/<project>/` |
| `mnemopi` | `~/.puq/agent/memories/mnemopi/` |
| `sharpshooter` | `~/.puq/agent/memories/sharpshooter/<project>/` |

With `local` and `sharpshooter`, these are Markdown files. You can read and change them.

---

## Let the agent learn by itself

{: .note }
This feature is experimental.

```sh
puq config set autolearn.enabled true
```

The agent can then save a lesson when it finds something useful. It can also write its own [skills]({% link puq-code/context-files-and-skills.md %}#skills) for work that repeats, for example how to write your release notes. These skills are saved in `~/.puq/agent/managed-skills/`, separate from yours. To remove one, delete its folder.

Saving lessons needs `local`, `mnemopi`, or `hindsight`. Writing skills works without memory.

By default, the agent only does this when it thinks of it. To give it a chance after each larger piece of work, set `autolearn.autoContinue` to `true`. puq then runs one more short turn after an answer with 5 or more tool calls. This uses extra requests.
