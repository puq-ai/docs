---
title: Getting Started
description: Install puq code, log in with your puq API key, and run your first session.
parent: puq code
nav_order: 1
last_modified_date: 2026-12-29
---

# Getting Started with puq code

## 1. Install and verify

puq code runs on macOS and Linux, on x64 and arm64 processors. Install it with the official script:

```sh
curl -fsSL https://puq.sh/install.sh | sh
```

On Linux you need glibc 2.31 or newer, for example Ubuntu 20.04 or Debian 12. Alpine Linux is not supported.

To review the script before running it:

```sh
curl -fsSL https://puq.sh/install.sh -o install.sh
less install.sh
sh install.sh
```

You can also download a binary from the [release repository](https://github.com/puq-ai/code/releases). Make it executable, and on macOS remove the quarantine flag:

```sh
chmod +x puq-darwin-arm64
xattr -d com.apple.quarantine puq-darwin-arm64   # macOS only
```

The script installs `puq` in `~/.local/bin`. Check that it works:

```sh
puq --version
```

This prints the version, for example `puq/1.8.1`. If your terminal can't find `puq`, add this line to `~/.zshrc` or `~/.bashrc` and open a new terminal:

```sh
export PATH="$HOME/.local/bin:$PATH"
```

### Updates

puq installs new versions in the background and uses them the next time it starts. To update right away:

```sh
puq update            # update puq
puq update --plugins  # update installed plugins
```

There are two release channels:

| Channel | Versions |
|---------|----------|
| `stable` | Versions that were tried on `latest` first, usually for about a week (default) |
| `latest` | Every version as soon as it is released |

```sh
puq config set update.channel latest   # change the channel
puq config set update.auto false       # turn off automatic updates
```

The install script can also install a channel or a version of your choice:

```sh
curl -fsSL https://puq.sh/install.sh | sh -s -- latest
curl -fsSL https://puq.sh/install.sh | sh -s -- 1.8.1
```

If you name a channel, it is also saved as your `update.channel`. If you name a version, automatic updates still replace it with a newer one. To stay on that version, set `PUQ_CODE_DISABLE_UPDATES=1` in your shell.

To install `puq` in another folder, set `PUQ_CODE_INSTALL_DIR` before you run the script.

### Setup

The first time you run `puq`, a short setup helps you log in, choose a default model and a web search service, and adjust how puq looks. You can run it again at any time:

```sh
puq setup                  # run the setup again
puq setup python --check   # show which Python the agent uses
```

Shell completion scripts are available for bash, zsh, and fish. Load them from your shell config:

```sh
eval "$(puq completions zsh)"                          # zsh (~/.zshrc)
eval "$(puq completions bash)"                         # bash (~/.bashrc)
puq completions fish > ~/.config/fish/completions/puq.fish
```

---

## 2. Log in with your puq API key

A puq API key gives you access to the models in the puq catalog, including models from Anthropic, OpenAI, Google, and other providers. Create one under **Settings → API Keys** in puq; see [API Keys]({% link account/api-keys.md %}).

**Log in from the terminal:**

```sh
puq login puq
```

**Log in inside a session:**

```
/login puq
```

**Or pass the key for a single run** (useful in scripts and CI):

```sh
puq -p --model puq/claude-sonnet-5 --api-key "your-api-key-here" "Summarize the README"
```

See [Models & Providers](/puq-code/models-and-providers/) for details.

---

## 3. Start a session

Open your project directory and run `puq`:

```sh
cd path/to/your/project
puq
```

You can also pass an initial prompt, and attach files or images with `@`:

```sh
puq "Explain how authentication works in this project"
puq @screenshot.png "Why does this page look broken?"
```

Inside the session, type your request and press **Enter**. The agent reads files, runs commands, and edits code to complete the task.

Useful first commands inside a session:

| Command | What it does |
|---------|--------------|
| `/login` | Add or change your puq API key |
| `/model` | Choose the model |
| `/settings` | Open the settings panel |
| `/hotkeys` | Show all keyboard shortcuts |
| `/mcp` | Manage MCP servers |
| `/new` | Start a new conversation |
| `/resume` | Switch to a previous session |
| `/undo` | Take back your last prompt and its file changes |

See [Slash Commands]({% link puq-code/slash-commands.md %}) for the full list.

---

## 4. Run without the interactive UI

Use print mode (`-p`) for scripts, automation, and CI. puq code processes the prompt, prints the result, and exits:

```sh
puq -p "List every TODO in src/"
git diff | puq -p "Review this diff"
```

See [CLI Reference](/puq-code/cli-reference/) for all flags.

---

## 5. Continue later

Sessions are saved automatically.

```sh
puq --continue     # continue the last session in this folder
puq --resume       # pick a session from a list
```

See [Sessions & Shortcuts](/puq-code/sessions-and-shortcuts/) for more.
