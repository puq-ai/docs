---
title: Long-Running Work
description: Use goals, loops, scheduled prompts, background work, and spending limits in puq code.
parent: puq code
nav_order: 9.5
last_modified_date: 2026-12-29
---

# Long-Running Work

puq code can keep working while you do something else.

| You want to | Use |
|-------------|-----|
| Keep working until a goal is reached | [`/goal`](#goals) |
| Repeat the same prompt | [`/loop`](#loops) |
| Send a prompt later | [`/schedule`](#scheduled-prompts) |
| Do a side task at the same time | [`/tan`](#side-tasks) |
| See or stop servers and jobs | [`/ps`](#background-work) |
| Limit what a session can spend | [`--max-cost`](#spending-limits) |

{: .important }
Long runs use your puq balance while you are away. Set a [spending limit](#spending-limits) first.

---

## Goals

A goal is something the agent keeps working on, turn after turn, until it has checked that it is done:

```
/goal Make all tests pass without skipping any
```

| Command | Effect |
|---------|--------|
| `/goal <objective>` | Start a goal |
| `/guided-goal [idea]` | Answer a few questions first, then start a well-defined goal |
| `/goal show` | Show the current goal |
| `/goal pause`, `/goal resume` | Pause or continue |
| `/goal budget <tokens>` | Limit the tokens the goal can use, for example `/goal budget 200000`. `off` removes the limit |
| `/goal drop` | Give up the goal |
| `/goal set <objective>` | Replace the current goal |
| `/goal` | Open a menu for the current goal. Without a goal, puq asks for one |

To start a new session with a goal:

```sh
puq --goal "Make all tests pass without skipping any"
```

- The agent stops when the goal is reached, the token budget is used up, or a turn brings nothing new.
- `Esc` pauses the goal. So does closing and resuming the session. Continue with `/goal resume`.
- A goal can't run together with [plan mode]({% link puq-code/plan-mode-and-subagents.md %}#plan-mode) or [director mode]({% link puq-code/plan-mode-and-subagents.md %}#director-mode).
- `--goal` works only for new interactive sessions, not with `-p` or `--resume`.

---

## Loops

`/loop` sends the same prompt again each time the agent finishes:

```
/loop 5 Fix the next failing test
/loop --until 'npm test' Fix one failing test
```

| Command | The loop ends |
|---------|---------------|
| `/loop 5 <prompt>` | After 5 repeats |
| `/loop 30m <prompt>` | After 30 minutes |
| `/loop --until '<command>' <prompt>` | When the command succeeds |
| `/loop --while '<command>' <prompt>` | When the command fails |
| `/loop <prompt>` | When you stop it |

puq sends the prompt once right away, and repeats start after the first answer. `/loop 5` therefore sends it six times in total.

- You can combine a number with a condition, for example `/loop 20 --until 'npm test' Fix one failing test`.
- Enter `/loop` without a prompt to stop a running loop. If no loop runs, `/loop`, `/loop 5`, or `/loop --until '<command>'` repeats the next prompt you send.
- Press `Esc` to pause. The loop continues with the next prompt you send.
- A message you type during a loop applies once. `/loop <prompt>` changes the repeated prompt.
- The command after `--until` or `--while` runs after each round. It must end with exit code 0 (success) or 1 (failure) within 30 seconds. Anything else stops the loop. To allow more time, set `loop.conditionTimeoutMs` in milliseconds. `0` means no limit.

`loop.mode` sets what happens to the conversation between rounds:

| Value | Behavior |
|-------|----------|
| `prompt` | Keep the conversation (default) |
| `compact` | Summarize it first |
| `reset` | Start a new session for each round |

---

## Scheduled prompts

`/schedule` sends a prompt later:

```
/schedule 2h30m Run the full test suite and summarize the failures
/schedule 14:05 Check whether the deployment finished
```

| Command | Effect |
|---------|--------|
| `/schedule <time> <prompt>` | Send the prompt later. Use a duration (`45m`, `2h30m`, `1d`) or a time (`14:05`, `9pm`) |
| `/schedule` | List waiting prompts |
| `/schedule cancel <id>` | Cancel one prompt |
| `/schedule cancel all` | Cancel all of them |

- A prompt is sent only while the session is open. If puq was closed at that time, the prompt is sent when you resume the session.
- If the agent is busy, the prompt waits until it finishes.
- Scheduled prompts can contain text only.

---

## Side tasks

`/tan` gives a task to a second agent that starts with a copy of your conversation. You can keep working, and its report appears in the chat when it is done:

```
/tan Write a changelog entry for this change
```

Both agents work in the same folder, so avoid tasks that change the same files.

---

## Background work

The agent can keep development servers, watchers, and long commands running in the background. The status line shows how many are running.

| Command | Effect |
|---------|--------|
| `/ps` | List background work |
| `/ps <name>` | Show details and recent output |
| `/ps stop <name>` | Stop one |
| `/ps stop all` | Stop everything this session started |

You can manage servers and other named processes from another terminal too. `puq ps` opens a live list:

| Key | Action |
|-----|--------|
| `Enter` | Show the command, folder, and running time |
| `l` | Follow the output |
| `r` | Restart |
| `s`, `x` | Stop, or stop at once |
| `a` | Show the processes of all projects |
| `q` | Close |

Or use a command for one process:

```sh
puq ps logs web --follow          # follow the output of "web"
puq ps logs web --grep "error"    # only lines with "error"
puq ps restart web
puq ps stop web
puq ps --plain                    # print the list, for scripts
```

- A command that runs longer than one minute moves to the background by itself.
- Programs that the agent starts with `&` are listed as well.
- When the agent waits for background work and nothing new happens for 30 minutes, it checks in and decides what to do next. Change this with `wait.idleTimeout`, for example `1h` or `none`.
- `puq -p` cancels background work when it exits. To wait for it, see [Scripts and CI]({% link puq-code/automation-and-integrations.md %}#scripts-and-ci).

---

## Recap after a break

If the prompt is empty and you don't type anything for 4 minutes after the agent is done, puq writes a short recap: the goal, the current task, and the next step. This is one more request to the model of your session.

Set the time with `recap.idleSeconds`. To turn recaps off, set `recap.enabled` to `false`.

---

## If the agent repeats itself

When the agent makes the same tool call five times in a row, puq tells it to try something else. To change the number, set `model.toolCallLoopGuard.threshold`.

---

## Pause everything

`/pause` holds the agent and all subagents without cancelling anything. Use it to edit files yourself. Press `Esc`, `Enter`, or `Space` to continue.

---

## Spending limits

Set limits for one session:

```sh
puq --warn-cost 2 --max-cost 5
```

| Flag | Setting | Effect |
|------|---------|--------|
| `--warn-cost <usd>` | `session.warnCost` | Show a warning once this much is spent |
| `--max-cost <usd>` | `session.maxCost` | Send no more model requests once this much is spent |

To set them for every session, use `config.yml`:

```yaml
session:
  warnCost: 2
  maxCost: 5
```

- The limit counts model requests, including those of subagents, `/btw`, and automatic summaries. Web searches, media, and app or workflow runs are not counted.
- A request that is already running finishes, so the total can end up slightly above the limit.
- A resumed session continues from what it already spent. `/new` starts again at zero.
- `puq -p` exits with code `3` when it reaches the limit.

---

## Keep your computer awake

While the agent is working, puq keeps your computer from going to sleep. `power.sleepPrevention` changes this:

| Value | Behavior |
|-------|----------|
| `idle` | Keep the computer awake while the agent works (default) |
| `display` | Also keep the screen on |
| `system` | Also prevent system sleep |
| `off` | Let the computer sleep |

A session that only waits for background work does not keep the computer awake.
