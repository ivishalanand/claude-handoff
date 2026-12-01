# claude-handoff

Stop Claude Code from making the same mistakes after `/compact`.

The longer a Claude Code session runs, the worse its answers get. `/compact` shrinks the chat into a summary, but that summary can carry the same mistakes and wrong assumptions into the next part of the chat. You end up arguing with Claude over the same bug again.

The fix: before you end a session, have Claude write a **handoff file** (`HANDOFF.md`). Then start a fresh session and have it read that file. The new session starts with a clear plan and a list of what has already failed.

## Install (30 seconds)

Run this in your terminal (Mac or Linux). It adds two commands to Claude Code: `/handoff` and `/pickup`.

```bash
mkdir -p ~/.claude/commands
curl -fsSL https://raw.githubusercontent.com/ivishalanand/claude-handoff/main/commands/handoff.md -o ~/.claude/commands/handoff.md
curl -fsSL https://raw.githubusercontent.com/ivishalanand/claude-handoff/main/commands/pickup.md -o ~/.claude/commands/pickup.md
```

Restart Claude Code if it is already open.

## Use it

1. When the session gets long or stuck, type **`/handoff`**. Claude writes `HANDOFF.md` and shows you the "what failed" and "next step" parts.
2. Check that every approach that failed is marked **FAILED**. Fix it if not.
3. Type **`/clear`** (or open a new session).
4. Type **`/pickup`**. Claude reads `HANDOFF.md`, checks the current files, and continues from the next step.

You can add notes to either command, for example `/handoff we also changed the database schema`.

## What goes in the handoff file

| # | Section | Why it matters |
|---|---|---|
| 1 | Goal | What "done" means |
| 2 | Where things stand | What works and what is still broken, with the real error |
| 3 | Files involved | So the new session looks in the right place |
| 4 | What changed | So nothing gets undone by accident |
| 5 | What failed and why | The most important part: the new session must not try these again |
| 6 | Next step | One clear action to start with |

See [`examples/HANDOFF.example.md`](examples/HANDOFF.example.md) for a real one.

## No install? Copy the prompts

**Before you end the session**, paste this:

```text
We are about to end this session and start a fresh one. Write a handoff file called HANDOFF.md in the project root (replace it if it already exists). A new session with no memory of this chat will read it and continue the work, so it must stand on its own.

Be specific. Use real file paths, function names, commands and error messages, not vague summaries. Only write what is true right now.

Use exactly these six sections:
1. Goal: what we are trying to achieve, and how we will know it is done.
2. Where things stand: what works, what is still broken, and the exact current behaviour. Paste the latest error or failing test output if there is one.
3. Files involved: every file that matters, with one line on why.
4. What changed: what we changed in this session and why, in order.
5. What failed and why (DO NOT REPEAT): every approach that did not work, what happened, and why it failed. Start each line with FAILED. Also list every wrong assumption and what turned out to be true instead.
6. Next step: the one next action, specific enough to start right away. Then any open questions.

Rules: do not call anything fixed unless we checked it works. Do not soften failures. Keep it under 150 lines.

When the file is written, show me sections 5 and 6 so I can check them.
```

**In the fresh session**, paste this:

```text
Read HANDOFF.md in the project root. Then check the current state of the files it lists. If the code does not match what it says, tell me what is different before you do anything else.

Treat everything under "What failed and why" as ruled out. Do not try those approaches again unless I ask.

Give me a three-line summary: the goal, where things stand, and the next step. Then continue from the next step.
```

## Tips

- Run `/handoff` **before** the session gets too long, not after Claude starts looping.
- If the project is a git repo, you can commit `HANDOFF.md` so teammates can pick up too, or add it to `.gitignore` if you'd rather keep it local.
- To install for one project only, put the two files in that project's `.claude/commands/` folder instead.

---

Made by Vishal Anand. More Claude Code tips on Instagram: [@vishal_anand.ai](https://www.instagram.com/vishal_anand.ai/)

MIT License.
