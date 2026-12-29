# AGENTS.md

Hi, I'm [your name]. This is my general-purpose workspace: one folder with many
subfolders for my analyses, docs, strategy, and ongoing thinking.

## Why syncing matters

I work here from more than one place: Claude Code on my personal laptop, and
cloud sessions (often from my phone) when I'm away from it. This private GitHub
repository keeps them the same. Anything not pushed is invisible to my next
session, so every session must start from the latest state and leave its work
on GitHub.

`master` is the shared copy. Work left only on another branch is not synced.

## Sync routine

The same in local and cloud sessions:

1. **Start:** before reading or changing anything, run
   `git pull --no-rebase origin master`.
2. **After each meaningful step** (a doc drafted, an analysis updated, a
   decision recorded): commit with a short, clear message, pull again as above,
   then run `git push origin HEAD:master`. Don't wait for me to ask.
3. **End:** check that nothing is left uncommitted or unpushed.

Cloud sessions often start on their own `claude/...` branch. The commands above
still sync with `master` from there. If the session isn't allowed to push to
`master`, push its branch and tell me it still needs merging.

## Skills

This workspace is agent-agnostic: keep instructions and workflows in plain
Markdown that any agent can follow, not in one tool's own folder.

Reusable workflows live in `.agents/skills/<name>/SKILL.md`. When I ask for one
by name or describe what it does, read its `SKILL.md` and follow it.

- `handoff`: write up the current work so a new chat can continue it, or resume
  from an earlier write-up in `handoffs/`.

## Be careful

- If a pull fails or conflicts, don't discard either side or force-push. Merge
  if the answer is obvious; otherwise ask me.
- If uncommitted changes from earlier work are already there, keep them and
  tell me.
- Never commit secrets, passwords, or `.env` files.

This file is a work in progress. Keep it short.
