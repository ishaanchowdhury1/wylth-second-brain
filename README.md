# 🧠 Wylth Second Brain

A small **Claude second brain**, built the way Nate Herk sets one up, and
used to make a 30–45 second reel on **how Wylth can change a mutual fund
distributor's life**.

Built by **Ishaan Chowdhury** for the Wylth AI Implementation Intern assignment.

---

## How it works

Claude opens this folder and reads **`CLAUDE.md`** first. That file is a
**router**: it tells Claude its role and exactly where every piece of
knowledge lives, so it never guesses or re-asks.

```
wylth-second-brain/
├── CLAUDE.md                         ← router: role, map, rules
├── prompts.md                        ← every prompt used (as requested)
├── .claude/skills/
│   └── reel-script/SKILL.md          ← capability: writes hook-first reels
├── context/                          ← who, what, why
│   ├── about-me.md
│   ├── wylth.md                      ← only source of product claims
│   ├── mfd-pain-points.md            ← the "before Wylth" story
│   ├── brand-voice.md                ← tone + compliance rules
│   └── decisions-log.md              ← dated decisions
├── wiki/                             ← reference knowledge
│   ├── index.md
│   ├── kallaway-hooks.md             ← visual + spoken + text hooks
│   └── nate-herk-second-brain.md     ← levels, Four C's, skills
└── projects/
    └── wylth-reel/
        ├── brief.md                  ← the assignment as a brief
        └── script.md                 ← final reel script (skill output)
```

## Design choices

| Nate Herk idea | How it's used here |
|----------------|--------------------|
| **CLAUDE.md as a router** | Maps every need to one file + 9 rules |
| **Pick the lowest level that works** | Level 1–2 (router + context + wiki); no vector DB needed |
| **Context** (Four C's) | `context/` + `wiki/` |
| **Capabilities** (Four C's) | `reel-script` skill with steps, output format and checklist |
| **Decisions log** | `context/decisions-log.md`, appended by Claude |

**Guardrails built in:**
- Product claims only from `context/wylth.md` (checked against wylth.com); anything else is marked `[VERIFY]`
- Compliance rules: no return promises, sample data only
- Every reel must pass Kallaway's hook checklist (all three hooks aligned)

## Use it yourself

1. Clone this repo and open it in **Claude Code** (or upload the files to a
   Claude Project).
2. Send:
   > Read CLAUDE.md. Use the reel-script skill for the project in
   > projects/wylth-reel/brief.md.
3. More ready-made prompts are in [`prompts.md`](prompts.md).

## Output

- 🎬 **Reel script:** [`projects/wylth-reel/script.md`](projects/wylth-reel/script.md)
- 🎥 **Final reel:** *(link added after upload)*

## What's next (Four C's roadmap)
- **Connections:** connect Wylth's CRM / feature updates via MCP
- **Cadence:** a weekly scheduled run that drafts new reel ideas from
  new features and MFD pain points
