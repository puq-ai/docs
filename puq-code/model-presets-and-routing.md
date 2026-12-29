---
title: Model Presets & Routing
description: Switch between model setups, let puq choose the thinking level and model, and add a second model that reviews the work.
parent: puq code
nav_order: 3.5
last_modified_date: 2026-12-29
---

# Model Presets & Routing

The features on this page are optional. They build on [model roles]({% link puq-code/models-and-providers.md %}#model-roles).

| You want to | Use |
|-------------|-----|
| Switch between whole model setups | [Model presets](#model-presets) |
| Let puq decide how long the model thinks | [Auto thinking](#auto-thinking) |
| Use a cheaper model for easy work | [Auto model](#auto-model) |
| Plan with one model and implement with another | [Prewalk](#prewalk) |
| Let a second model review the work | [Advisor](#advisor) |
| Keep working when a model fails | [Fallback models](#fallback-models) |

---

## Model presets

A preset saves your role models and thinking level under a name:

```
/modelpreset save deep
/modelpreset switch deep
```

| Command | Effect |
|---------|--------|
| `/modelpreset` | Choose a preset from a list |
| `/modelpreset save <name>` | Save the current models and thinking level |
| `/modelpreset switch <name>` | Use a preset in this session and in new sessions |
| `/modelpreset clear` | Return to the models in your config |
| `/modelpreset list` | List your presets |
| `/modelpreset delete <name>` | Delete a preset |

To use a preset for one session, start puq with `--preset`:

```sh
puq --preset deep
```

You can also write presets in `config.yml`:

```yaml
modelPresets:
  deep:
    modelRoles:
      default: puq/claude-opus-4-6
      smol: puq/claude-haiku-4-5
    defaultThinkingLevel: high
```

- Roles that the preset does not mention keep the model from your config.
- `--model`, `--smol`, `--slow`, and `--plan` take precedence over the preset.
- A name starts with a letter and can contain letters, digits, `-`, and `_`.
- If you change a model while you use a preset, the change stays in this session. To keep it, run `/modelpreset save <name>`.
- A preset belongs to the session. Other open sessions keep their own.

---

## Auto thinking

With auto thinking, puq chooses the thinking level for each of your prompts:

```sh
puq config set defaultThinkingLevel auto
```

| Work | Level |
|------|-------|
| Mechanical, such as a rename | `low` |
| Clearly described | `medium` |
| Open-ended | `high` |
| Hard or far-reaching | `xhigh` |

- puq decides with a small extra request, which is charged to your puq balance.
- Write `ultrathink` in a prompt to use the highest level for it.
- To limit the level that puq can choose, set `providers.autoThinkingMaxEffort`, for example to `high`.
- In long sessions the level goes up but not down, because changing it makes the next request more expensive.

For one session, use `puq --thinking auto`.

---

## Auto model

Auto model starts easy work on your `smol` model and other work on your `default` model. It needs auto thinking, and a `smol` model that costs less than `default`:

```yaml
defaultThinkingLevel: auto
modelRoles:
  default: puq/claude-sonnet-5
  smol: puq/claude-haiku-4-5
autoModel:
  enabled: true
```

- puq chooses the model with your first prompt. If a later prompt is hard, the session moves to `default` and stays there.
- `--model`, a fixed `--thinking` level, or a model chosen with `Alt+P` turns auto model off for that session.
- `/automodel` shows which model was chosen, and why. `/new` starts over.

### Work routes

Some kinds of work can go to a model of their own: `analysis`, `docs`, `explore`, `images`, `infra`, and `ui`. These routes are on by default and can use models that are not in your config. `/automodel` lists the model for each route.

To choose the model yourself, add a role with the route's name:

```yaml
modelRoles:
  docs: puq/claude-haiku-4-5
```

To use routes of your own, describe the work and give each route a model. Your list replaces the built-in routes:

```yaml
autoModel:
  enabled: true
  routes:
    translations: Translating text or checking a translation
modelRoles:
  translations: puq/claude-haiku-4-5
```

Route names contain lowercase letters, digits, and `-`. To turn all routes off, write `routes: {}`.

---

## Prewalk

With prewalk, your main model reads the code, writes a task list, and makes the first file change. Then a cheaper model takes over:

```sh
puq --prewalk                                  # hand over to your smol model
puq --prewalk-into puq/claude-haiku-4-5        # hand over to this model
```

| Command or setting | Effect |
|--------------------|--------|
| `/prewalk [model]` | Hand over in this session, at the next file change after there is a task list |
| `/prewalk restart [from] [into]` | Return to the planning model and prepare another handover. You can name both models |
| `prewalk.enabled` | Use prewalk in every session. `--no-prewalk` turns it off for one run |
| `prewalk.into` | The model that takes over. Default: `@smol` |
| `prewalk.from` | The planning model for `/prewalk restart`. Default: `@default` |

The handover happens once. If puq can't use the second model, it shows a warning and continues without prewalk.

---

## Advisor

The advisor is a second model that reviews the agent's work after each turn and adds short notes. The agent sees the notes and can correct itself.

```yaml
modelRoles:
  advisor: puq/claude-opus-4-6
advisor:
  enabled: true
```

| Command | Effect |
|---------|--------|
| `/advisor on`, `/advisor off` | Turn it on or off for this session |
| `/advisor status` | Show its state |
| `/advisor dump` | Copy the advisor's conversation to the clipboard |
| `puq --advisor` | Turn it on for one run |

- Without an `advisor` model, puq uses the `slow` model from your config. If you set neither, puq picks one of the strongest models in your catalog. Set `advisor` to control the cost.
- Each review is an extra request. To review only finished work, set `advisor.reviewMode` to `agent-end`. To review less often, set `advisor.reviewInterval`: with `3`, the advisor reviews every third turn. If you use [`WATCHDOG.yml`](#more-than-one-advisor), set both there instead.
- The agent doesn't wait for the advisor. To make it wait until all reviews are done, set `advisor.syncBacklog` to `strict`.
- By default, the advisor can read and search files but not change them.

### Review rules

Write what the advisor should watch for in `WATCHDOG.md`:

```markdown
- Never edit a migration that is already merged.
- Point out new dependencies.
```

puq reads `~/.puq/agent/WATCHDOG.md`, and `WATCHDOG.md` or `.puq/WATCHDOG.md` in your project. In a git repository, it also reads the ones in parent folders up to the root. All of them apply. Only the advisor sees these files.

### More than one advisor

To use several advisors, create `WATCHDOG.yml` in the same places:

```yaml
advisors:
  - name: security
    model: puq/claude-opus-4-6
    instructions: Look for injection, missing permission checks, and leaked secrets.
  - name: tests
    instructions: Check that changed behavior has a test.
    reviewMode: agent-end
```

| Field | Effect |
|-------|--------|
| `model` | Model for this advisor. Without it, the `advisor` role is used |
| `instructions` | What this advisor looks for. At the top of the file, `instructions` applies to all advisors |
| `reviewMode` | `turn` (default) or `agent-end` |
| `reviewInterval` | `3` reviews every third turn |
| `tools` | Tools it can use. Default: `read`, `grep`, and `glob` |
| `enabled` | `false` turns this advisor off |

`/advisor configure` opens an editor for this file.

{: .warning }
Each advisor sends its own requests. If you give an advisor tools such as `bash` or `edit`, it can change your project.

---

## Fallback models

puq repeats failed requests by itself and shows a countdown. Press `Esc` to cancel it. If the model keeps failing, puq can continue with another one:

```yaml
retry:
  fallbackChains:
    default:
      - puq/openai/gpt-5.4
      - puq/claude-haiku-4-5
```

| Setting | Default | Description |
|---------|---------|-------------|
| `retry.fallbackChains` | empty | Models to try, in this order. Instead of a role such as `default`, you can name a model, such as `puq/claude-sonnet-5` |
| `retry.fallbackRevertPolicy` | `cooldown-expiry` | Return to the main model when it is available again. `never` stays on the fallback model |
| `retry.modelFallback` | `true` | Allow puq to use fallback models |
| `retry.maxRetries` | `10` | How often puq tries again before it gives up |
| `retry.enabled` | `true` | Retry failed requests |
