---
name: handoff
description: Write a handoff packet so a new chat can continue the current work, or resume work from an existing packet. Use when the user asks to hand off, wrap up for another session or device, or continue, resume or pick up from a handoff.
---

# Handoff

Two modes:

- **Write:** the user wants to continue this work in a new chat.
- **Resume:** the user wants to continue from an existing handoff.

If the request doesn't say which, resume when the conversation has only just
started; otherwise write.

## Write

Create a handoff packet that preserves the important context, nuance, decisions,
and current direction of this conversation, so a new chat can pick it up with
minimal loss. This is a practical restart brief, not a generic summary.

Save it as `handoffs/YYYY-MM-DD-<topic>.md`, with these sections:

1. **Core goal**
   - What we are actually trying to do, in plain language.
2. **Current state**
   - Where the work stands, what is done, and what remains unresolved.
   - Paths of the files that matter.
3. **Key context and constraints**
   - Background facts, assumptions, definitions, preferences, and boundaries
     that matter to the task. Only what is still relevant.
4. **Decisions made**
   - Each main decision or conclusion, with the reasoning behind it.
5. **Rejected paths / dead ends**
   - What we considered and ruled out, and why.
   - Mistakes, false starts, and approaches that caused problems.
6. **Important nuance**
   - Subtle framing, tradeoffs, tone requirements, edge cases, and "this only
     works if you remember X" details that a normal summary would lose.
7. **Open questions**
   - What is undecided, ambiguous, or needs checking next.
8. **Best next step**
   - What the new chat should do first, based on everything above.
9. **Ready-to-paste restart prompt**
   - A clean prompt that tells the new chat exactly how to continue without
     repeating work. Include the path of this handoff file.

Rules:

- Separate confirmed facts from guesses and working assumptions.
- Preserve nuance over brevity, but stay concise enough to be practical.
- Don't flatten disagreements or uncertainty into fake certainty.
- Include exact wording, examples, or snippets briefly where they matter.
- Write it so a new chat can continue the work, not just understand it.
- Say where a secret is kept; never copy its value into the packet.
- If a section has nothing in it, write "None".

Then commit and push the packet, along with any unsaved work it depends on,
using the sync routine in `AGENTS.md`. Reply with the file path and the restart
prompt. If the push failed, say so: the packet won't be visible elsewhere yet.

## Resume

1. Pull the latest, as in `AGENTS.md`.
2. Find the packet: the one the user pasted or named, otherwise the best match
   in `handoffs/`. With no topic given, use the newest. If several fit equally
   well, ask which one.
3. Read it carefully, and the files it points to. Treat it as a handoff, not as
   background trivia: preserve its decisions and constraints. If the files have
   moved on since it was written, trust the files and mention the difference.
4. Reply by briefly confirming the goal, current state, and next step. Flag
   anything genuinely ambiguous.
5. Continue the work from the best next step.

Don't re-summarise everything unless needed, and don't suggest starting over.
