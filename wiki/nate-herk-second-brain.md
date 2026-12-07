# Nate Herk — Second Brain Setup (Wiki Note)

> Sources: Nate Herk | AI Automation (YouTube)
> - Channel: https://www.youtube.com/@nateherk
> - https://www.youtube.com/watch?v=yysILVsfLFM
> - https://www.youtube.com/watch?v=9KOtMsZ9I28 (building skills)
> - "Every Level of a Claude Second Brain Explained"
> Notes are paraphrased in my own words.
> Related: [[kallaway-hooks]], [[index]]

## 1. What a second brain is
A folder of markdown files that an AI agent (Claude Code, Codex, etc.)
can read, so you stop re-explaining yourself in every chat. The files hold
your context, notes and workflows; the agent uses them to do real work.

## 2. The key idea: CLAUDE.md is a router
- `CLAUDE.md` loads automatically when Claude opens the folder.
- It says **who the agent is** and **exactly where each kind of info lives**.
- The agent does not search everything by itself. If the router doesn't
  point to a file, the agent may ask for info that already exists.
- Keep a dated **decisions log** and tell the agent to append to it.

## 3. The five levels (pick the lowest that solves your pain)
1. **Router + folders:** CLAUDE.md + `context/` + `projects/`.
2. **LLM wiki + memory:** linked markdown notes built from sources
   (videos, meetings) + an auto-updated memory file.
3. **Semantic / vector search:** for large collections.
4. **Knowledge graph:** for complex relationships between notes.
5. **Full autonomy:** agents act on their own.
Higher is not better. Only move up when retrieval actually hurts.

## 4. The Four C's (from brain → AI operating system)
| C | Meaning | In this repo |
|---|---------|--------------|
| **Context** | Static knowledge about you and the business | `context/`, `wiki/` |
| **Connections** | Live data via MCP tools (email, tasks, finance) | Not needed for this assignment; future: Wylth CRM/data |
| **Capabilities** | Skills, subagents, pipelines built on the above | `.claude/skills/reel-script/` |
| **Cadence** | Capabilities that run on a schedule | Future: weekly reel ideas from new Wylth features |
Context + Connections = **Second Brain**.
Capabilities + Cadence = **AI Operating System**.

## 5. Skills (from the skills video)
- A skill is a folder with a `SKILL.md` that teaches the agent one
  repeatable workflow, step by step.
- Good skills have: a clear trigger (when to use), inputs, numbered steps,
  an output format and a quality checklist.
- Skills should point to context files instead of repeating the knowledge.

## 6. How I applied this here
- **Level chosen:** Level 1–2 (router + context + small wiki). The brain is
  small, so no vector search is needed.
- **Router:** `CLAUDE.md`
- **Context:** about-me, Wylth facts, MFD pain points, brand voice, decisions log
- **Wiki:** this note + Kallaway hooks
- **Capability:** `reel-script` skill that writes a hook-first Wylth reel
- **Prompt log:** `prompts.md` (every prompt used, as Wylth asked)
