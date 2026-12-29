---
title: Appearance & Terminal
description: Change the theme, prompt box, status line, and notifications of puq code.
parent: puq code
nav_order: 4.3
last_modified_date: 2026-12-29
---

# Appearance & Terminal

The easiest way to change how puq looks is `/settings` → Appearance. Type to search. When you move over a theme, a prompt box, or a status line, you see a preview.

You can also set everything on this page in [`config.yml`]({% link puq-code/configuration.md %}#settings-files) or with `puq config set`.

---

## Themes

puq comes with about 100 themes. It uses two of them: one for dark terminals and one for light terminals. puq checks the background of your terminal and switches by itself.

```sh
puq config set theme.dark dark-dracula
puq config set theme.light light-catppuccin
```

Most names start with `dark-` or `light-`, for example `dark-nord`, `dark-gruvbox`, `dark-tokyo-night`, `dark-github`, and `light-github`.

### Your own theme

Save it as `~/.puq/agent/themes/<name>.json` and select it in `/settings`. A theme must define every color. If one is missing, puq does not use the theme. So it is easiest to let puq write it:

> Create a dark puq theme called "ocean" with blue accents and save it in my themes folder.

If you have just selected your theme, run `/restart` once. From then on, puq loads the file again each time you save it, so you can see your changes right away.

---

## Prompt box

`composer.shape` changes the prompt box:

| Value | Look |
|-------|------|
| `claude` (default) | A line above and below the prompt |
| `rule` | A line above the prompt |
| `borderless` | No lines |
| `rail` | A line on the left |
| `field` | A filled field |
| `band` | The status line as a bar above the prompt |
| `box` | A box around the prompt, with the status line in its top edge |

---

## Status line

The status line shows the model, folder, cost, git branch, and more. Choose what it shows with `statusLine.preset`: `default`, `minimal`, `compact`, `full`, `nerd`, `ascii`, or `custom`.

With `custom`, you choose the parts yourself:

```yaml
statusLine:
  preset: custom
  leftSegments: [model, mode, path, git]
  rightSegments: [time, cost, context_pct]
```

With the default prompt box, the right parts appear in the line above the prompt.

| Part | Shows |
|------|-------|
| `model` | Model and thinking level |
| `mode` | The active mode, such as plan mode, a goal, or a loop. Without one, the approval mode, if it is not `yolo` |
| `path` | Working folder |
| `git` | Branch and the number of changed files |
| `pr` | Pull request of the branch |
| `subagents` | Number of running subagents |
| `cost`, `turn_cost` | Cost of the session, cost of the last turn |
| `context_pct`, `context_total` | How full the context window is, and its size |
| `token_in`, `token_out`, `token_total` | Tokens of the session |
| `cache_read`, `cache_write`, `cache_hit` | Use of the prompt cache |
| `token_rate` | Speed in tokens per second |
| `time_spent`, `time` | Working time of the agent, clock |
| `session_name`, `session` | Title and ID of the session |
| `hostname` | Name of your computer |
| `vim` | Vim mode |

Parts without a value are hidden.

| Setting | Default | Description |
|---------|---------|-------------|
| `statusLine.separator` | `powerline-thin` | What stands between the parts: `powerline`, `powerline-thin`, `slash`, `pipe`, `block`, `ascii`, or `none` |
| `statusLine.segmentOptions` | not set | Details of a part, for example `time: { format: 12h, showSeconds: true }` or `git: { showUntracked: false }` |
| `statusLine.modeRow` | `true` | Show the approval mode below the status line |
| `statusLine.transparent` | `false` | Use the background of your terminal |
| `statusLine.sessionAccent` | `true` | Give each session its own color, based on its title. You see it on the prompt box and in the status line |

---

## Notifications

puq tells you when the agent is done and when it has a question. This is useful while you work in another window.

| Terminal | What you get |
|----------|--------------|
| Ghostty, iTerm2, WezTerm, Kitty, Warp | A desktop notification |
| Other terminals, such as Terminal.app and VS Code | The terminal bell. On Linux, also a desktop notification |

| Setting | Default | Notifies you when |
|---------|---------|-------------------|
| `completion.notify` | `on` | The agent is done |
| `ask.notify` | `on` | The agent has a question |
| `error.notify` | `off` | The agent stops with an error |

To turn off all notifications, set the variable `PUQ_CODE_NOTIFICATIONS=off`.

The title of your terminal tab shows the state too: a moving symbol while the agent works, `>` when it is your turn, and `!` when the agent waits for an answer. To turn this off, set `tui.titleState` to `false`. Some terminals can also show a progress bar in the tab. Turn it on with `terminal.showProgress`.

---

## More display settings

| Setting | Default | Description |
|---------|---------|-------------|
| `symbolPreset` | `unicode` | Use `nerd` if your terminal has a Nerd Font, and `ascii` if symbols are not displayed correctly |
| `colorBlindMode` | `false` | Show added lines in blue instead of green |
| `tui.mouse` | `false` | Open a running agent with a click |
| `tui.reactions` | `true` | Let the agent react to your messages with an emoji |
| `tui.tight` | `false` | Use the full width, without empty columns at the sides |
| `display.showTurnTime` | `false` | Show how long each answer took |
| `display.showTokenUsage` | `false` | Show the tokens used by each answer |
| `composer.tokenRate` | `false` | Show the speed while the agent writes |
| `display.mascot` | `off` | Show Puqqy, the puq mascot: `on` (moving) or `static` |
| `startup.quiet` | `false` | Skip the welcome screen |

For the rest, see the [Settings Reference]({% link puq-code/settings-reference.md %}#appearance-and-notifications).
