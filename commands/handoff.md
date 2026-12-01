---
description: Write HANDOFF.md so a fresh session can pick up exactly where this one left off
---

We are about to end this session and start a fresh one. Write a handoff file called `HANDOFF.md` in the project root (replace it if it already exists). A new session with no memory of this chat will read it and continue the work, so it must stand on its own.

Be specific. Use real file paths, function names, commands and error messages, not vague summaries. Only write what is true right now.

Use exactly these six sections:

## 1. Goal
What we are trying to achieve, in one or two sentences, and how we will know it is done.

## 2. Where things stand
What works, what is still broken, and the exact current behaviour. Paste the latest error or failing test output if there is one.

## 3. Files involved
Every file that matters, with one line on why it matters.

## 4. What changed
What we changed in this session and why, in order.

## 5. What failed and why (DO NOT REPEAT)
Every approach we tried that did not work. For each one, write what we tried, what happened, and why it failed. Start each line with FAILED. Also list every wrong assumption we made and what turned out to be true instead. If you are not sure why something failed, say so.

## 6. Next step
The one next action, specific enough to start right away. Then any open questions.

Rules:
- Do not call anything fixed unless we checked that it works.
- Do not soften failures. The next session must not try them again.
- Keep it under 150 lines.

Extra notes from me (may be empty): $ARGUMENTS

When the file is written, show me sections 5 and 6 so I can check them before I clear this session.
