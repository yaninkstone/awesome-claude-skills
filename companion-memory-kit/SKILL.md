---
name: companion-memory-kit
description: Give an AI agent a durable, file-based long-term memory home for companion and long-term chat.
---

# Companion Memory Kit

A long-memory protocol for companion-style conversations. Instead of stuffing the whole chat history into the context window, the agent keeps a small home of plain Markdown files for one person: it reads the right parts at the start of a session, and writes down what matters at the end. No API keys, no network, no dependencies.

## When to Use This Skill

- The user wants a companion / long-term chat partner that remembers who they are.
- A user keeps re-explaining themselves to the agent across sessions.
- The user asks to "remember this", keep a journal, or follow up on something they mentioned before.

## What This Skill Does

1. Creates a small memory home (`SOUL.md`, `MEMORY.md`, `memory/`, `journal/`, `notes/wants.md`) for one person.
2. Reads only the relevant memory at session start (SOUL + index + at most 3 topic files).
3. Consolidates durable facts, dates, preferences and promises at the end of a session (~every 6 user turns).
4. Optionally drafts one natural proactive check-in from upcoming dates / unfinished threads.
5. Forgets on request and never edits `SOUL.md` without the user's explicit request.

## How to Use

### Basic Usage

```
Act as my long-term companion using the companion-memory-kit protocol. Keep a home in .companion-home/ and remember me across sessions.
```

Tell it your name, preferred language, the companion's name and tone, and topics to avoid; it writes `SOUL.md` with you.

### Advanced Usage

- Ask it to prepare a proactive check-in from the memory home.
- Point it at an existing home with `.companion-home/` already filled.
- For a runnable CLI/web version (Python 3.10+, optional), see https://github.com/yaninkstone/companion-memory-kit

## Example

**User**: "Remember that my interview is on 2026-01-14 and I'm nervous about the coding round."

**Output**: (after the session) appends to `MEMORY.md`:
`- 2026-01-05: interview on 2026-01-14 at 10:00; nervous about the coding round (details: memory/work.md)`
and adds the detail under `memory/work.md`.

## Tips

- Keep the index short and deduplicated; merge old lines into topic files.
- Never fabricate a memory — if unsure, leave it out.
- Ask before storing anything sensitive; respect a refusal.
- Memory files are the user's data: keep them local and let the user read/delete them.

## Common Use Cases

- An AI companion that remembers names, dates and plans across sessions.
- A journaling / check-in partner.
- A personal assistant with a human-readable, editable memory.
