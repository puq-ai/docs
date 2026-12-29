---
title: Sessions & Shortcuts
description: Resume, fork, and export puq code sessions, and use keyboard shortcuts.
parent: puq code
nav_order: 8
last_modified_date: 2026-12-29
---

# Sessions & Shortcuts

## Sessions

puq code saves every session automatically under `~/.puq/agent/sessions/`. Use `--no-session` to run without saving. To revert file changes made by the agent, see [Undoing changes](/puq-code/working-in-a-session/#undoing-changes).

### From the command line

| Command | Description |
|---------|-------------|
| `puq --continue` | Continue the last session in this folder |
| `puq --resume` | Choose a session from a list |
| `puq --resume <id>` | Open a session by ID prefix or path |
| `puq --fork <id>` | Copy a saved session into a new one |
| `puq --session-id <uuid>` | Open the session with this ID, or start a new one under it |
| `puq --from-claude` / `--from-codex` | Import a Claude Code or Codex session |
| `puq --export <session.jsonl> [output.html]` | Export a session file to HTML. Without a name, puq writes `puq-session-<name>.html` in the current folder |

### Inside a session

| Command | Description |
|---------|-------------|
| `/new` | Start a new, empty conversation |
| `/clear` | Clear the conversation context (history stays on disk) |
| `/resume` | Switch to another session |
| `/resume @claude`, `/resume @codex` | Choose a Claude Code or Codex session and import it |
| `/fork` | Copy the current session into a new one |
| `/branch` or `/rewind` | Go back to an earlier message and branch from it |
| `/tree` | Move to another point in the current session |
| `/export [path]` | Save the session as an HTML file |
| `/dump` | Copy the session as text to the clipboard |
| `/rename [title]` | Rename the session. Without a title, puq writes one |
| `/pin`, `/unpin` | Keep the session at the top of the list, or remove it from there |
| `/delete` | Delete the current session |
| `/restart` | Restart puq and continue this session |

With several terminal windows, tabs, or panes, `puq --continue` opens the session that you last used in that window. In a new window, it opens the newest session of the folder.

If you open the same session in two terminals, the second one saves to a new file and shows a warning. Nothing is mixed up.

Text that you typed but did not send is saved when you quit. It is back in the prompt when you resume the session.

### Going back in a session

Press `Esc` twice on an empty prompt, or use `/rewind`, to go back to an earlier message and continue from there.

| Key | Effect |
|-----|--------|
| `↑`, `↓` | Move by one message |
| `←`, `→` | Move by one of your prompts. If other branches start here, move between the branches |
| `f` | Search |
| `Ctrl+O` | Show tool output and long messages in full. Press it again to shorten them |
| `Enter` | Go back to this point |

Nothing is lost when you go back. The part after this point stays in the session as another branch. `/tree` shows all branches, and you can switch between them:

| Key | Effect |
|-----|--------|
| `Enter` | Go to this point |
| `Shift+Enter` | Go to this point and add a summary of the branch that you leave |
| `Alt+↑`, `Alt+↓` | Move to the previous or next message from you or the agent |
| `Shift+L` | Give this point a name, so you find it again |
| `Ctrl+O` | Change what is shown: everything, only your prompts, only named points, and so on |
| Type text | Search |

To let `Esc` `Esc` open the tree instead, set `doubleEscapeAction` to `tree`.

### Sharing a session

Send the HTML file that `/export` saves. It contains code and command output from your project, so check it first.

### Choosing a session

`puq --resume` and `/resume` open a list of the sessions in this folder. Type to search it.

| Key | Effect |
|-----|--------|
| `Tab` | Switch between this folder and all folders |
| `Alt+K` | Pin the session to the top |
| `Alt+Shift+K` | Remove the pin |
| `Del`, or `Backspace` in an empty search | Delete |

To rename a session, open it and use `/rename`.

If the folder of a session no longer exists, puq offers to move the session to the current folder.

### Prompt history

Press `Up` in an empty prompt to get back your earlier prompts, or search all of them:

| Command | Opens |
|---------|-------|
| `Ctrl+R` | Prompts from all projects |
| `/history` | Prompts from this project |
| `/history session` | Prompts from this session |

Type to search and press `Tab` to change the scope. `Enter` puts the prompt into the editor without sending it.

### Moving a session

| Command | Effect |
|---------|--------|
| `/move [path]` | Move the session to another folder |
| `/wt [branch]` | Create a git worktree on a new branch, move the session there, and copy your uncommitted changes |
| `puq mv <from> <to>` | Move a project folder together with its sessions. Close puq in that folder first |

For more about worktrees, see [Work on two things at once]({% link puq-code/git-and-github.md %}#work-on-two-things-at-once).

### Recording the screen

`/record` starts a recording, and `/record` again stops it. Passwords and API keys that puq recognizes are removed.

```sh
puq play                 # play the last recording
puq play -o demo.gif     # convert it: .cast, .gif, or .mp4
```

For `.gif` you need [agg](https://github.com/asciinema/agg), and for `.mp4` also `ffmpeg`.

---

## Keyboard shortcuts

Run `/hotkeys` to see all shortcuts for your version.

| Shortcut | Action |
|----------|--------|
| `Enter` | Send the message |
| `Shift+Enter` or `Ctrl+J` | New line |
| `Ctrl+Enter` / `Ctrl+Q` | Queue a follow-up while the agent is working |
| `Esc` | Stop the current response |
| `Esc` `Esc` | On an empty prompt: go back to an earlier message |
| `Shift+Tab` | Cycle approval mode (Manual → Auto-edit → Plan → Yolo) |
| `Alt+Up` or `Shift+Up` | Take the last queued message back into the editor |
| `Alt+Shift+P` | Toggle plan mode |
| `Alt+M` | Open the model selector |
| `Alt+P` | Pick a model for this session |
| `Ctrl+P` / `Shift+Ctrl+P` | Cycle through the models of your [roles]({% link puq-code/models-and-providers.md %}#model-roles), such as `smol`, `default`, and `slow` |
| `Ctrl+N` | Cycle thinking level |
| `Ctrl+T` | Show or hide the model's thinking (hidden by default) |
| `Ctrl+O` | Expand or collapse tool output |
| `Ctrl+Shift+O` | Hide or show all tool calls |
| `Page Up`, `Page Down` | Scroll the conversation |
| `Ctrl+End` | Go to the latest message |
| `Ctrl+R` | Search [prompt history](#prompt-history) |
| `Ctrl+G` | Edit the prompt in your `$EDITOR` |
| `Alt+G` | Open a file that the agent saved for this session |
| `Ctrl+-`, `Ctrl+^` | Undo or redo an edit in the prompt |
| `Ctrl+.` | Show corrections for an underlined word (macOS) |
| `#` | Open a small menu for the prompt: copy a line or the whole prompt, undo, or move the cursor |
| `Ctrl+V` | Paste (images supported) |
| `Ctrl+Shift+V` | Paste long text as it is |
| `F5` or `Alt+R` | Retry the last failed response, or cut a stuck request and send it again |
| `Ctrl+L` | Start a voice conversation |
| `Alt+L` | Redraw the screen |
| `Alt+A`, `Ctrl+S`, or `←` `←` on an empty prompt | Open the Agent Hub (subagents) |
| `Alt+S` | Hide or show the answer to a [side question]({% link puq-code/working-in-a-session.md %}#side-questions) |
| `Ctrl+C` | Clear the prompt (press `Up` to recover it); twice to exit |
| `Ctrl+D` | Quit, if the prompt is empty |
| `Ctrl+Z` | Suspend puq. Run `fg` in the terminal to return |

### Editing the prompt

These keys work as in many shells and editors:

| Shortcut | Action |
|----------|--------|
| `Ctrl+A`, `Ctrl+E` | Go to the start or end of the line |
| `Alt+←`, `Alt+→` | Go one word back or forward |
| `Ctrl+W`, `Alt+Backspace` | Delete the word before the cursor |
| `Alt+D` | Delete the word after the cursor |
| `Ctrl+U`, `Ctrl+K` | Delete everything before or after the cursor in this line |
| `Ctrl+Y` | Put back what you deleted last |
| `Alt+Shift+L`, `Alt+Shift+C` | Copy the line, or the whole prompt |

If you prefer Vim keys, turn on [Vim mode]({% link puq-code/configuration.md %}#vim-mode).

Change shortcuts in `~/.puq/agent/keybindings.yml` — see [Configuration](/puq-code/configuration/#keybindings).

{: .note }
On Windows Terminal, `Ctrl+V` and `Ctrl+Enter` may be captured by the terminal. Use `Alt+V` to paste images and `Ctrl+Q` to queue a follow-up.
