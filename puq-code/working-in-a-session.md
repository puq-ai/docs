---
title: Working in a Session
description: Everyday use of puq code — giving context, steering the agent, undoing changes, and managing long sessions.
parent: puq code
nav_order: 7
last_modified_date: 2026-12-29
---

# Working in a Session

## Giving the agent context

| In the prompt | What it does |
|---------------|--------------|
| `@path/to/file` | Attach a file |
| `@path/to/file#5-10` | Attach only these lines |
| `Ctrl+V` | Paste an image or text (screenshots work) |
| Drag a file into the terminal | Attach an image or a video. From a video, the agent sees one picture with several frames. This needs `ffmpeg` |
| `/skill:<name>` | Use a [skill](/puq-code/context-files-and-skills/#skills) |
| `^` | Pick a model to handle part of the request (see [Subagents](/puq-code/plan-mode-and-subagents/#asking-a-specific-model)) |
| `#123` | Mention a GitHub issue or pull request of this repository |

You can also run commands yourself without asking the agent:

| Prefix | What it does |
|--------|--------------|
| `!` | Run a shell command, e.g. `!git status` |
| `$ ` | Run Python code, e.g. `$ 2**10`. Type a space after `$` |
| `!!` or `$$ ` | Run a command or code without showing the output to the agent |

While a `!` command runs, your keystrokes go to it, so you can answer its questions. This works if your login shell is zsh or fish. With Bash, the command gets no input. Press `Esc` to stop a command.

`!cd <folder>` changes the working folder of the session, like `/move`.

### While you type

- Type `:` and a name, such as `:tada`, and press `Tab` to insert an emoji. Smileys such as `:D` change into emojis by themselves. To turn this off, set `emojiAutocomplete` to `false`.
- On macOS, puq suggests the rest of a word in gray. Press `Tab` to accept it. Typos are underlined. To turn this off, set `spelling.autocomplete` or `spelling.typoDetection` to `false`.

### Pasting long text

A long paste is shown as a small marker, and the agent still gets the whole text. From 100 lines, puq asks whether to attach the text, save it to a file, or paste it as it is. Pastes of more than 2,000 lines are saved to a file right away.

---

## Steering while the agent works

You don't have to wait for the agent to finish.

| Key | Effect |
|-----|--------|
| `Enter` | Send a message now; the agent reads it at its next step |
| `Enter` on an empty prompt | Stop the current answer, so the agent reads your waiting message right away |
| `Ctrl+Enter` / `Ctrl+Q` | Queue a message for after the current task finishes |
| `Alt+Up` or `Shift+Up` | Take the last queued message back into the editor |
| `Esc` | Stop the current response. If the answer has not started yet, your message returns to the prompt |
| `F5` | Cut a stuck request and send it again |

After you stop the agent, send a single `.` or `c` to let it continue where it stopped.

puq shows each tool call in one short row. Press `Ctrl+O` for the details and `Ctrl+T` for the model's thinking.

To get an answer without steering the agent, set `steeringTarget` to `aside`. Messages that you send while the agent works are then answered in a side conversation, and passed on only if the agent must act on them. `Alt+S` hides or shows these answers.

### Queue several messages

Start with `->` to queue a message, just as with `Ctrl+Q`. Write a numbered list to queue several messages at once:

```text
-> 1. Run the tests
2. Fix the failures
3. Write a short summary
```

puq sends them one after the other, each when the previous one is done. To start a new line, press `Shift+Enter`.

### Side questions

Ask something without disturbing the main conversation:

```
/btw what does the retry option in fetchUser do?
```

The answer uses the current session's context but is not added to the conversation. It can read and search your files, but never change them. Run `/btw` alone to see earlier side questions.

While an answer is shown and the prompt is empty, press:

| Key | Effect |
|-----|--------|
| `f` | Ask a follow-up question |
| `s` | Pass the answer on to the agent |
| `c` | Copy the answer |
| `b` | Continue in a new branch of the conversation |

---

## Questions from the agent

When the agent needs a decision, it shows a window with answers to choose from.

| Key | Effect |
|-----|--------|
| `↑`, `↓`, `Enter` | Choose an answer. **Other** lets you type your own |
| `Space` | Select more than one answer, if the question allows it |
| `n` | Add a note to an answer |
| `Tab` | Go to the next question |
| `Esc` | Close the window and stop the agent |

With several questions, you see all your answers at the end and can change them before you submit.

By default, puq waits until you answer. To continue without you, set a time in seconds, for example `puq config set ask.timeout 60`. If you press no key for that long, puq chooses the recommended answer, or the first one if none is recommended. In plan mode, puq always waits. To stop the agent from asking, set `ask.enabled` to `false`.

---

## What answers can show

- Mermaid diagrams are drawn as text. To see the source instead, set `tui.renderMermaid` to `false`.
- Formulas between `$$` are drawn with fractions, roots, and matrices.
- File paths and web addresses are links, if your terminal supports them. To turn this off, set `tui.hyperlinks` to `off`.
- Images are shown in terminals that support them, such as Kitty, Ghostty, WezTerm, iTerm2, and Warp. If they don't appear, set the variable `PUQ_CODE_FORCE_IMAGE_PROTOCOL` to `kitty`, `iterm2`, or `sixel`.

---

## Scrolling and copying text

The prompt stays at the bottom of the terminal, and the conversation scrolls above it.

| Action | What it does |
|--------|--------------|
| Mouse wheel, `Page Up`, or `Page Down` | Scroll the conversation |
| `Ctrl+End`, or a click on **Jump to bottom** | Go to the latest message |
| Drag over text | Copy it as Markdown |
| Double-click or triple-click | Copy a word or a paragraph |
| `Esc` | Remove the highlight |
| Click a group of tool calls | Show each call and its output. A click anywhere else closes the group |

To select text with your terminal instead of puq, hold `Shift` while you drag.

`/copy` opens a list of all messages. `Enter` copies a message. `→` shows its parts, such as code, quotes, and links, so you can copy only one of them. These commands copy without the list:

| Command | Copies |
|---------|--------|
| `/copy code` | The last code block |
| `/copy cmd` | The last command that the agent ran |
| `/copy link` | The last link. `/open` opens it in your browser |

The scrollback and the search of your terminal do not show the conversation. After you quit, only the last screen stays in the terminal. To read the rest, open the session again with `puq -c`, or save it with `/export`.

### Commenting on a reply or a file

With `/annotate`, you add notes to single lines and send them to the agent. This is easier than describing which part you mean.

| Command | Add notes to |
|---------|--------------|
| `/annotate last` | The last answer |
| `/annotate session` | A message or code block that you choose |
| `/annotate docs/plan.md` | A file |
| `/annotate code-review` | [Code changes]({% link puq-code/git-and-github.md %}#comment-on-the-changes-yourself) |

Go to a line, press `a`, type your note, and press `Enter`. `A` adds a note to the whole text. When you are done, press `Tab` and `Enter`. Your notes appear in the prompt, and you can send them. With `/annotate code-review`, press `↓` before the last `Enter`. Otherwise puq starts a review that includes your notes.

---

## Undoing changes

puq code takes a snapshot of your files before each message you send. This works in git repositories.

| Command | Effect |
|---------|--------|
| `/undo` | Take back your last message: restore the files, remove the message and its answer from the conversation, and put the text back in the prompt |
| `/redo` | Bring back what `/undo` took back. This works until you send the next message |

Snapshots are stored in your project's git repository under a separate internal ref. They never touch your branches, staging area, or commit history.

{: .note }
Snapshots don't include files that git ignores, or new files larger than 2 MB that are not in git yet. You can still use `git` directly (`!git diff`, `!git checkout -- file`) at any time.

To go back further, press `Esc` twice on an empty prompt, or use `/branch`, and pick an earlier message. If files changed since then, puq asks whether to restore the conversation, the files, or both. See [Sessions & Shortcuts]({% link puq-code/sessions-and-shortcuts.md %}).

---

## Tracking progress

For multi-step work the agent keeps a todo list, shown above the prompt.

| Command | Effect |
|---------|--------|
| `/todo` | Show the list |
| `/todo edit` | Edit the list in your editor |
| `/todo expand` | Show every item |
| `/todo collapse` | Show a short preview |
| `/todo append "<task>"` | Add a task. Put it in quotes |
| `/todo start <task>` | Mark a task as the current one |
| `/todo done [task or phase]` | Mark a task, a phase, or everything as done |
| `/todo drop [task or phase]` | Mark a task, a phase, or everything as dropped |
| `/todo rm [task]` | Remove a task from the list |
| `/todo copy` | Copy the list as Markdown |
| `/todo export [path]` | Save the list as a Markdown file |
| `/todo import [path]` | Replace the list with one from a Markdown file (default `TODO.md`) |

---

## Long sessions

Every model has a limited context window. When a session gets long, puq code automatically **compacts** it, so the agent can keep working. The older messages then disappear from the screen, but the saved session keeps them. To keep them on the screen too, set `display.collapseCompacted` to `false`.

By default this happens when about 85% of the context window is used, and at 690,000 tokens at the latest. With the [optimizer]({% link puq-code/security-and-privacy.md %}#optimizer) on, large context windows are compacted at about 400,000 tokens. To choose the limit yourself, set `compaction.thresholdPercent` or `compaction.thresholdTokens`. Your own limit always wins.

You can also do it yourself at any time:

| Command | What happens to the older messages |
|---------|------------------------------------|
| `/compact` | If the model can see images, puq saves them as images that the model can still read. This needs no extra request. For other models, the model writes a summary |
| `/compact keep the database migration details` | The model writes a summary and keeps what you asked for |
| `/compact soft` | The model writes a summary |

To always use summaries, run `puq config set compaction.methodOrder '["soft"]'`.

puq can also compact while you are away. Set `compaction.idleEnabled` to `true`. It then starts after 5 minutes without activity (`compaction.idleTimeoutSeconds`) if the session is larger than 200,000 tokens (`compaction.idleThresholdTokens`) and the prompt is empty.

Other ways to free up space:

| Command | Effect |
|---------|--------|
| `/context` | Show what fills the context window |
| `/shake` | Remove long tool output, but keep the conversation. `/shake images` removes images, and `/shake thinking` removes the model's thinking |
| `/handoff [focus]` | Replace the conversation with a document that describes the state of the work |

If the agent is working, send `/compact` with `Ctrl+Q` to run it when the agent is done.

Some models offer a larger context window. Turn it on with `/extended-context on`. Requests in the larger window can cost more.

Tips:
- Start a new conversation with `/new` when you switch to an unrelated task.
- `/clear` empties the conversation but keeps the session on disk.
- Put rules that must survive long sessions in [`RULES.md`](/puq-code/context-files-and-skills/#rulesmd--rules-that-always-apply).

---

## Magic keywords

Some words in your prompt give the agent extra instructions for that message:

| Keyword | Effect |
|---------|--------|
| `ultrathink` | Think carefully step by step; uses the highest reasoning level when thinking is on `auto` |
| `orchestrate` | Split the work into parts, delegate to subagents in parallel, and verify each part |
| `workflowz` | Run the work as a fixed series of steps with subagents |
| `judgify` | Sort or rate many items with quick yes/no checks |

```
ultrathink about the failure modes before changing this API
orchestrate the migration described in docs/plan.md
```

Keywords must be lowercase, standalone words. Words inside code (`` `ultrathink` ``) or file names are ignored. Turn them off in `/settings` → Interaction → Magic Keywords, or with `puq config set magicKeywords.enabled false`.

---

## Voice

| Action | How |
|--------|-----|
| Dictate a prompt | Hold `Space`, speak, release |
| Live voice conversation | `Ctrl+L` or `/live` |

Dictation is off by default. Turn it on with:

```sh
puq config set stt.enabled true
```

The first time you dictate, puq downloads a speech model (about 680 MB). Your voice is processed on your machine. The model understands English and 24 other European languages. Turkish is not one of them.

The text appears in the prompt, and you press `Enter` to send it. To send it as soon as you release `Space`, set `stt.submitTrigger` to `release`. A dictation of a single word is not sent this way.

Live conversation needs a puq login. It uses puq speech models, which are charged to your puq balance. Press `Space` to mute your microphone and `Esc` to end the conversation. After 10 minutes of silence it ends by itself; change this with `live.idleStopMinutes`.

### Read answers aloud

puq can read the answers to you:

```sh
puq config set speech.enabled true
```

The first time, puq downloads about 260 MB. This takes a few minutes, and puq does not show the progress. After that, the voice runs on your machine. The voices speak English only.

| Setting | Default | Description |
|---------|---------|-------------|
| `speech.mode` | `assistant` | What to read: `assistant` (all answers), `yield` (only the last answer of a turn), or `all` (also the thinking) |
| `speech.voice` | `af_heart` | The voice. Choose one in `/settings` |
| `speech.enhanced` | `false` | Let a model rewrite the answer first, so that it sounds natural. Uses extra requests |

---

## Other useful commands

| Command | Description |
|---------|-------------|
| `/model` | Choose the model and set model roles |
| `/settings` | Open the settings panel |
| `/review` | Review your changes, a commit, or a pull request |
| `/copy` | Copy a message or code block |
| `/hotkeys` | Show all keyboard shortcuts |
| `/extensions` | Show loaded context files, skills, and extensions |
| `/exit` | Quit puq code. In a new session, you can also just type `exit`, `quit`, or `q` |

See [Slash Commands]({% link puq-code/slash-commands.md %}) for the full list.
