---
title: Git & GitHub
description: Review changes, write commits, work in separate folders, and use GitHub issues and pull requests with puq code.
parent: puq code
nav_order: 9.7
last_modified_date: 2026-12-29
---

# Git & GitHub

puq code works in any folder, but it can do more in a git repository. For everything about GitHub issues and pull requests, install the [GitHub CLI](https://cli.github.com) and run `gh auth login` once.

---

## The git view

Look at your changes, stage them, and commit, all in one full-screen view:

```sh
puq git            # your current changes
puq git HEAD~2     # one commit
```

In a session, `/git` opens the same view. You can use the mouse or these keys:

| Key | Action |
|-----|--------|
| `Tab` | Switch between the changes and the file list |
| `Space` | In the file list: stage or unstage a file or a folder |
| `s`, `u` | Stage or unstage. In the changes, this works for the whole file, for the lines you selected, or for one block in view `4` |
| `Shift+↑`, `Shift+↓` | Select lines |
| `Alt+↓`, `Alt+↑` | Go to the next or previous block |
| `]`, `[` | Go to the next or previous file |
| `1` to `4` | Change the view: new file, side by side, one column, or only the changed blocks |
| `x` | Discard the selected lines, or one block in view `4`. Press it twice to confirm |
| `Delete` | Discard all changes in a file, or in a folder of the file list. New files are deleted. Press it twice to confirm. On a Mac, press `Fn+Delete` |
| `w` | Wrap long lines |
| `b` | Hide changes in spaces, then also in formatting and imports |
| `t` | In the file list: show the files as a list or as a tree |
| `c` | Go to the commit form |
| `r` | Reload |
| `q` | Close |

{: .warning }
You can't get discarded changes back with puq.

In the commit form, write a message and select **Commit**. If you leave the form empty, puq writes the message and puts it into the form. Then select **Commit** again.

The **✦** button next to **Stage All** stages by description. Type what you want, for example `only the login changes`, and puq stages the changes that match.

---

## Commits

Commit your staged changes with a generated message:

```sh
puq commit             # create the commit
puq commit --dry-run   # only show the message
```

- If nothing is staged, puq stages all changes first, even with `--dry-run`.
- If the changes belong to different topics, puq can suggest more than one commit. It asks you before it creates them.
- If your project has a `CHANGELOG.md`, puq adds an entry. To leave it alone, use `--no-changelog`.

| Option | Description |
|--------|-------------|
| `--push` | Push after the commit |
| `-c "<note>"` | Tell the model more about the change |
| `-m <model>` | Use another model |

{: .note }
If you see `No model available for commit generation`, select a default model with `/model` first. You can also set a model only for commits with the `commit` [role]({% link puq-code/models-and-providers.md %}#model-roles).

---

## Review changes

### Let puq review

`/review` finds problems in a change before you merge it. Choose what to review:

| Choice | Reviews |
|--------|---------|
| Review against a base branch | Everything on your branch, like a pull request |
| Review uncommitted changes | Your staged and unstaged changes. New files count only after `git add` |
| Review a specific commit | One commit |
| Review a specific PR | A pull request on GitHub. You can search the open ones |
| Custom review instructions | What you describe |

You can also add a link and a wish, for example `/review https://github.com/acme/shop/pull/42 look for security problems`.

The review runs in `reviewer` [subagents]({% link puq-code/plan-mode-and-subagents.md %}#subagents). Large changes are split among several of them. Each problem gets a priority from `P0` (fix before the release) to `P3` (nice to have). Lock files, build output, images, and similar files are skipped.

### Comment on the changes yourself

`/annotate code-review` shows the same changes, and you add notes to single lines:

1. Choose what to review, as above.
2. Press `Enter` on a file, go to a line, and press `a`. Type your note and press `Enter`. `A` adds a note to the whole file.
3. Press `Tab` to go to the buttons:
   - **Paste annotations into prompt** puts your notes into the editor, so you can send them to the agent.
   - **Continue with LLM review** starts a review that includes your notes.

`/annotate` also works for [replies and files]({% link puq-code/working-in-a-session.md %}#commenting-on-a-reply-or-a-file).

---

## Work on two things at once

A git worktree is a second folder of the same repository on another branch. With it, you can work on two tasks at the same time without mixing the changes.

```text
/wt new-login
```

This creates the branch `new-login` in a new folder and moves the session there. Your uncommitted changes come along, and so do ignored files such as `node_modules` and `.env`, if your file system supports fast copies (for example APFS on macOS). The original folder stays as it is.

From the terminal:

| Command | What it does |
|---------|--------------|
| `puq wt add ../feature` | Create a worktree with a new branch in this folder. It starts from your last commit |
| `puq wt add -b fix ../fix main` | The same, with your own branch name and starting point |
| `puq wt` | List the worktrees in `~/.puq/wt`, where `/wt` creates them |
| `puq wt clear` | Remove leftovers that no repository uses anymore. `--dry-run` only shows them |

{: .warning }
`puq wt clear --all` removes every worktree in `~/.puq/wt`, including those with work that you have not committed.

When you are done, commit in the worktree and merge the branch as usual.

| Setting | Default | Description |
|---------|---------|-------------|
| `worktree.base` | not set | Another folder for worktrees instead of `~/.puq/wt` |
| `worktree.clone` | `true` | Bring ignored files along |
| `worktree.cleanSource` | `false` | After `/wt`, remove the uncommitted changes from the original folder. This also deletes new files that are not in git yet |

---

## Merge conflicts

When a merge, rebase, or cherry-pick stops with conflicts, ask the agent:

> Resolve the merge conflicts. Keep our version of the settings file.

The agent sees each conflict with both sides. It can take one side, combine both, or write new text. Check the result with `/git` before you commit.

---

## Issues and pull requests

The agent can read issues and pull requests. Paste a link, type `#123`, or use one of these addresses in your prompt:

| Address | Shows |
|---------|-------|
| `issue://123` | An issue with its comments |
| `pr://123` | A pull request with its comments and reviews |
| `pr://123/diff` | The files that changed |
| `pr://123/diff/2` | The changes in the second file |
| `pr://123/diff/all` | All changes |
| `pr://acme/shop/123` | A pull request in another repository |
| `issue://acme/shop?state=closed&limit=20` | A list. You can filter by `state`, `author`, and `label` |

Example:

> Read `issue://87`, find the cause, and write a test for it.

puq keeps a copy of the issues and pull requests it has read, so you can see an older version for a while. To always load the newest version, run `puq config set github.cache.enabled false`.

### The GitHub tool

For more than reading, turn on the `github` tool:

```sh
puq config set github.enabled true
```

Then the agent can:

- search issues, pull requests, code, commits, and repositories
- open a pull request, for example `Open a draft pull request for this branch`
- check out a pull request in its own worktree, change it, and push, for example `Check out PR 42 and fix the failing test`
- wait for GitHub Actions and read the logs of failed jobs, for example `Watch the checks for this commit`

### Answer comments on GitHub

To let puq work in GitHub itself when someone writes `/puq` in an issue or pull request, see [GitHub Actions]({% link puq-code/automation-and-integrations.md %}#github-actions).
