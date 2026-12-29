---
title: Models & Providers
description: Connect puq code with your puq API key and choose models from the puq catalog.
parent: puq code
nav_order: 3
last_modified_date: 2026-12-29
---

# Models & Providers

puq code works with a **puq API key**. It gives you access to the **puq model catalog**, with models from Anthropic, OpenAI, Google, xAI, DeepSeek, Mistral, and others, all charged to your puq balance. API keys and logins of other model providers are not supported.

Model names start with `puq/`. Claude models have a short name, such as `puq/claude-sonnet-5`. Other names include the provider, such as `puq/openai/gpt-5.4`. Run `puq models` to see them all.

[Web search]({% link puq-code/configuration.md %}#web-search) can also use optional search-provider keys.

---

## Logging in

```sh
puq login puq
```

Inside a session, use `/login puq` and `/logout`. puq checks the key and saves it in `~/.puq/agent/agent.db`. Each [profile]({% link puq-code/configuration.md %}#profiles) has its own login.

Create an API key in puq.ai under **Settings → API Keys**. See [API Keys]({% link account/api-keys.md %}).

---

## Using the key without logging in

For scripts and CI, pass the key for a single run with `--api-key`. It is not saved. Select a model explicitly, for example with `--model`:

```sh
puq -p --model puq/claude-sonnet-5 --api-key "your-api-key-here" "Summarize the README"
```

Keep the key in your shell or CI secret store and pass it through, for example `--api-key "$PUQ_API_KEY"`. puq does not read `PUQ_API_KEY` by itself, unless you [set it up in `models.yml`](#use-an-environment-variable-or-a-command).

### puq credential order

When several credentials exist, puq code uses the first match:

1. `--api-key` flag
2. `providers.puq.apiKey` in [`models.yml`](#use-an-environment-variable-or-a-command)
3. API key saved with `puq login puq` or `/login puq`

### Use an environment variable or a command

To let puq read the key from an environment variable, create `~/.puq/agent/models.yml`:

```yaml
providers:
  puq:
    apiKey: PUQ_API_KEY
```

`apiKey` can be:

- the name of an environment variable. If it is not set, puq uses the name itself as the key, and requests fail
- a command that starts with `!`, for example `"!op read op://work/puq/key"`. puq uses its output
- the key itself

If puq can't read `models.yml`, for example because of a wrong indentation, it ignores the whole file. Your key is then missing too, and puq asks you to log in. To see what is wrong, run `puq models`.

---

## Choosing a model

puq has no default model of its own. Until you choose one, it uses the first model in your catalog.

**On the command line:**

```sh
puq --model puq/claude-sonnet-5
puq --model puq/claude-sonnet-5 --thinking high
```

**Inside a session:**

| Shortcut | Action |
|----------|--------|
| `/model` or `Alt+M` | Open the model selector and set roles |
| `Alt+P` | Pick a model for this session only |
| `Ctrl+P` | Cycle through your role models |
| `Ctrl+N` | Cycle the thinking level |

**List available models:**

```sh
puq models                 # list all chat models
puq models find claude     # search by name
puq models refresh         # refresh the model catalog
puq models --kind image    # other kinds: tts, stt, video, search, ... or all
```

puq loads the list from your account at every start, so new models appear without an update.

### Model roles

Roles let puq code use different puq models for different jobs. Set them under `modelRoles` in `config.yml`:

```yaml
# ~/.puq/agent/config.yml
modelRoles:
  default: puq/claude-sonnet-5
  smol: puq/claude-haiku-4-5
  slow: puq/claude-sonnet-5:high
  plan: "@slow"
```

| Role | Used for |
|------|----------|
| `default` | Main conversation |
| `smol` | Fast, lightweight tasks |
| `slow` | Deep reasoning |
| `plan` | Plan mode |
| `vision` | Image and screenshot questions |
| `commit` | Commit messages |
| `task` | Subagents |
| `tiny` | Background chores such as session titles |
| `memory` | Memory |
| `advisor` | The [advisor]({% link puq-code/model-presets-and-routing.md %}#advisor), which reviews the agent's work |
| `web` | Web search |

If you don't set a role, puq uses another one:

- `tiny` and `commit` use `smol`.
- `memory` uses `tiny`.
- `advisor` uses `slow`.
- The other chat roles use `default`.

`/model` also shows the models for images, speech, and dictation. See [Images, speech, music, and video]({% link puq-code/browser-and-media.md %}#images-speech-music-and-video).

- `@role` points one role at another (quote it in YAML).
- A suffix from `:off` to `:max`, such as `:high`, sets the thinking level for that role.

{: .important }
Set `smol` as well. Without it, small tasks run on your `default` model and cost more.

By default, `/model` saves your choice for all projects. To save it in `.puq/config.yml` of the current project instead, run `puq config set modelRoleStorage project`.

To switch between several setups, use [model presets]({% link puq-code/model-presets-and-routing.md %}#model-presets).

### Thinking level

The thinking level sets how much a model reasons before it answers. Higher levels take longer and cost more. The default is `high`.

| To change it for | Use |
|------------------|-----|
| This session | `Ctrl+N` |
| One run | `puq --thinking medium` |
| Every session | `puq config set defaultThinkingLevel medium` |

The levels are `off`, `minimal`, `low`, `medium`, `high`, `xhigh`, and `max`. If a model doesn't offer a level, puq uses the nearest one. `defaultThinkingLevel` accepts all of them except `off`. With `auto`, puq [chooses the level for each prompt]({% link puq-code/model-presets-and-routing.md %}#auto-thinking).

### Limit the model list

To show only certain models in `/model` and `Alt+P`, list them in `config.yml`:

```yaml
enabledModels:
  - puq/claude-*
  - puq/openai/gpt-5.4
```

`puq models` still lists every model, and `--model` accepts any of them. `Ctrl+P` always switches between your role models.
