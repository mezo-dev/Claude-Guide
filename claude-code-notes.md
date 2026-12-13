# Claude Code: My Learning Notes

My notes on **Claude Code**, Anthropic's AI coding assistant that runs in your terminal.
I'm learning it step by step and adding each feature here as I learn it.
I've tried to keep it simple so anyone can use it to learn too.

---

## Contents

- [Quick cheat sheet](#quick-cheat-sheet)
- [1. Rewind and checkpoints (`/rewind`)](#1-rewind-and-checkpoints-rewind)
- [2. The Esc key (single and double)](#2-the-esc-key-single-and-double)
- [3. Code review (`/code-review`)](#3-code-review-code-review)
- [4. Context management](#4-context-management)
- [Sources](#sources)

---

## Quick cheat sheet

| I want to...                          | Type this                               |
| ------------------------------------- | --------------------------------------- |
| Stop Claude while it is working       | `Esc`                                   |
| Clear the text I typed                | `Esc` `Esc` (when the box has text)     |
| Go back to an earlier point           | `Esc` `Esc` (when the box is empty) or `/rewind` |
| Review my code changes for bugs       | `/code-review`                          |
| See how full Claude's memory is       | `/context`                              |
| Shrink the conversation to save space | `/compact`                              |
| Start a fresh conversation            | `/clear`                                |
| Continue my last session              | `claude --continue`                     |

---

## 1. Rewind and checkpoints (`/rewind`)

### What is it?

Every time you send a message, Claude Code saves a **checkpoint**: a snapshot of the
conversation and of the files Claude edited at that moment.

`/rewind` lets you **go back** to any of those checkpoints. Think of it as an **undo button**
for Claude's work.

### How to open it

- Type `/rewind`. It also has two other names: `/undo` and `/checkpoint`.
- **Or** press `Esc` twice with an **empty** input box.

Pick the message you want to go back to, then choose what to do:

| Option                            | Your files      | The conversation                        | Use it when...                                     |
| --------------------------------- | --------------- | --------------------------------------- | -------------------------------------------------- |
| **Restore code and conversation** | Go back         | Goes back                               | Claude went the wrong way and you want to start again from there |
| **Restore conversation**          | Stay as they are | Goes back                              | You like the code but want to ask differently      |
| **Restore code**                  | Go back         | Stays as it is                          | You want to undo file changes but keep the chat    |
| **Summarize from here**           | Not changed     | Messages from this point on become a short summary | You want to free up space but keep the main idea |
| **Summarize up to here**          | Not changed     | Messages before this point become a short summary | Same as above, for the older part           |
| **Never mind**                    | -               | -                                       | Cancel                                             |

> The two "Restore code" options only show up if Claude changed files at that checkpoint.

### What checkpoints save, and what they don't

**Saved:**
- Edits Claude makes with its own file-editing tools.

**NOT saved:**
- Changes made by shell commands like `rm`, `mv` or `sed`, if they touch files Claude
  hadn't already edited with its own tools.
- Edits **you** make yourself in your editor. Restoring code can **overwrite** them.
- Edits that subagents make to other files (background subagents, by default).
- Symlinked or hard-linked files. They are skipped, with a warning.

### How long do they last?

- They are saved with the conversation, so `/rewind` still works after you `/resume` a session.
- Claude Code keeps the **100 most recent** checkpoints per session.
- They are deleted about **30 days** after the session last saved one. You can change this
  with the `cleanupPeriodDays` setting.

### Important

Checkpoints are for **quick undo inside a session**. They **do not replace Git**.
Keep committing your work as usual.

---

## 2. The Esc key (single and double)

| You press  | When...                     | What happens                                                         |
| ---------- | --------------------------- | -------------------------------------------------------------------- |
| `Esc`      | Claude is working           | Claude **stops**. The work done so far is kept, and any messages you queued are sent next |
| `Esc`      | A dialog is open            | The dialog closes                                                    |
| `Esc`      | Claude asks for permission  | The action is **declined**                                           |
| `Esc` `Esc` | The input box has text     | The text is cleared and saved to history. Press `Up` to get it back  |
| `Esc` `Esc` | The input box is empty     | The **rewind menu** opens (see [section 1](#1-rewind-and-checkpoints-rewind)) |

**Tips:**
- If Claude is going the wrong way, press `Esc` to stop it, then type a correction.
  Nothing is lost.
- In **vim mode**, double `Esc` opens the rewind menu from NORMAL mode.
- `Ctrl+C` also stops Claude. If nothing is running, the first press clears the prompt
  and the second press **exits** Claude Code.

---

## 3. Code review (`/code-review`)

### What is it?

`/code-review` asks Claude to check your code changes for **bugs**. Its other name is `/review`.

It runs **in the background**, so you can keep working. The results show up when it finishes.

### How to write it

```
/code-review [level] [target] [flags]
```

All three parts are optional. If you give a **level**, it must come **first**, before the target.

### Target: what gets reviewed

| Target                     | Example                     |
| -------------------------- | --------------------------- |
| Nothing (default)          | `/code-review` reviews your current changes (the diff) |
| A pull request number      | `/code-review 42`           |
| A branch                   | `/code-review my-feature`   |
| A file or folder           | `/code-review src/`         |

### Level: how deep it looks

| Level    | What you get                                                                 |
| -------- | ---------------------------------------------------------------------------- |
| `low`    | A few findings, only the ones it is **sure** about. Fastest and cheapest     |
| `medium` | More findings                                                                |
| `high`   | Even more findings                                                           |
| `xhigh`  | Even more findings                                                           |
| `max`    | The **most** findings, including some it is not sure about. Most expensive local level |
| `ultra`  | A deep review by **many agents in the cloud**. Costs extra (see below)      |

> If you don't give a level, it **reuses the last level you typed** (from `low` to `max`).
> Using `ultra` doesn't change that saved level.

### Flags: extra options

| Flag                       | What it does                                                        |
| -------------------------- | ------------------------------------------------------------------- |
| `--fix`                    | After the review, **applies the fixes** to your files. It still asks permission the normal way |
| `--comment`                | Posts the findings as **inline comments** on the pull request       |
| `--max-findings <n>`       | Shows at most `n` findings                                          |
| `--max-findings all`       | Shows **every** finding                                             |
| `--max-findings default`   | Goes back to normal. Your `--max-findings` choice is **remembered** until you do this |
| `--include-nits`           | Also shows small style issues ("nits"), which are hidden by default |
| `--include-pre-existing`   | Also shows bugs that were there **before** your change, which are hidden by default |
| `--post`                   | `ultra` only, on a GitHub PR: posts the review to the PR as **one comment** from your account |
| `--no-post`                | `ultra` only: hides the posting option                              |

> At the `max` level, nits and old bugs are already included.

### Examples

```bash
/code-review                                  # review my current changes
/code-review low                              # quick review, only sure findings
/code-review high --fix                       # deep review, then fix what it found
/code-review medium 42 --comment              # review PR #42 and comment on it
/code-review max --max-findings all           # show me everything
/code-review low --include-pre-existing       # also show bugs that were already there
/code-review ultra 42 --post                  # cloud review of PR #42, posted to the PR
```

### A real example from this repo

I ran `/code-review low` and it found a real bug in `240.py`. The function worked out a
sum but never **returned** it, and the result was never **printed**, so the program
printed nothing at all.

### Good to know about `ultra`

- `ultra` runs in the cloud with many agents. It is the slowest and most expensive option.
- You need to be signed in with your claude.ai account.
- Some plans include a few free runs, and after that it uses paid usage credits.
- `/ultrareview` is an older name for `/code-review ultra`. Use `/code-review ultra` instead.
- Use `max` and `ultra` only when you really need a deep review.

---

## 4. Context management

### What is "context"?

Context is **everything Claude can see right now**: your messages, its replies, the files it
read, command outputs and your `CLAUDE.md` file.

Think of it as Claude's **short-term memory**, or the space on its desk. It has a **size limit**.
When the desk gets full, older things have to be squeezed into a summary, and small details
can get lost. A clean, focused context gives you **better answers**.

### Commands

| Command                   | What it does                                                         |
| ------------------------- | -------------------------------------------------------------------- |
| `/context`                | Shows a colored grid of what is using the space, plus tips. Use `/context all` for the full list |
| `/compact`                | **Summarizes** the conversation to free up space                     |
| `/compact <instructions>` | Same, but tells it what to keep. Example: `/compact keep the list of bugs we found` |
| `/clear`                  | Starts an **empty** conversation. Its other names are `/reset` and `/new`. The old one can still be opened with `/resume` |
| `/memory`                 | Opens your `CLAUDE.md` and memory files for editing                  |
| `/resume`                 | Switches to one of your earlier sessions                             |

### Auto-compact

When the context gets full, Claude Code **compacts it automatically**. You don't need to do
anything.

- To turn it **off**, set the environment variable `DISABLE_AUTO_COMPACT=1` or the
  `autoCompactEnabled` setting. Manual `/compact` still works.
- To turn off **all** compacting, including `/compact`, set `DISABLE_COMPACT=1`.
- To change **when** it starts, use `/autocompact 500k` (or the `autoCompactWindow` setting).

### How big is the context?

It depends on the model. Most newer models have **1 million tokens** by default, and some
older ones have 200K. Run `/context` to see yours.

### `CLAUDE.md`: Claude's permanent notes

`CLAUDE.md` is a normal markdown file that Claude reads **at the start of every session**.
Put the things Claude should always know about your project in it:

- How to run and test the code
- Your code style rules
- Important folders and files

| Where                         | Who it's for                                          |
| ----------------------------- | ----------------------------------------------------- |
| `CLAUDE.md` in the project root | This project. You can commit it to share with your team |
| `~/.claude/CLAUDE.md`         | You, in **all** your projects                         |
| `CLAUDE.md` in a subfolder    | Loaded only when Claude works in that folder          |

- `/init` creates a starter `CLAUDE.md` for your project.
- It's loaded every time and uses context space, so **keep it short**.
- It's reloaded after compacting, so its rules are never lost.

### Continuing old sessions

| Command                          | What it does                                     |
| -------------------------------- | ------------------------------------------------ |
| `claude --continue`              | Opens your **most recent** session in this folder |
| `claude --resume` (or `-r`)      | Shows a list of sessions to choose from          |
| `claude --resume <name or id>`   | Opens a specific session                         |
| `/resume`                        | Switches sessions from inside Claude Code        |

> When you resume a session, your rewind checkpoints come back too.

### Tips for keeping the context clean

1. **Use `/clear` between unrelated tasks.** Don't make Claude carry old work it doesn't need.
2. **Use subagents for big searches.** A subagent reads lots of files in its **own** context
   and sends back only a short summary.
3. **Run `/compact <focus>`** before moving on to a new part of the same task.
4. **Use `/rewind` and pick "Summarize from here"** to shrink just one part of a long conversation.
5. **Keep `CLAUDE.md` short.** Every line in it is loaded in every session.
6. **Check `/context`** when answers start to get worse.

---

## Sources

Official Claude Code docs:

- Checkpointing and rewind: https://code.claude.com/docs/en/checkpointing
- Interactive mode and keyboard shortcuts: https://code.claude.com/docs/en/interactive-mode
- Commands: https://code.claude.com/docs/en/commands
- Code review: https://code.claude.com/docs/en/code-review-local
- Ultrareview: https://code.claude.com/docs/en/ultrareview
- Context window: https://code.claude.com/docs/en/context-window
- Sessions: https://code.claude.com/docs/en/sessions
- Best practices: https://code.claude.com/docs/en/best-practices

---

*More features coming as I keep learning.*
