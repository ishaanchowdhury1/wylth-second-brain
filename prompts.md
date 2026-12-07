# Prompt Log

> Every prompt used to build and use this second brain, as requested by Wylth.
> Format: # — date — prompt — what it produced.
> Tool: Claude (claude.ai chat). Files were committed through GitHub's website.

## Phase 1 — Building the second brain (7–8 Dec 2026)

| # | Date | Prompt | Output |
|---|------|--------|--------|
| 1 | 2026-12-07 | *(Pasted the full Wylth assignment email from Sheetal Shaikh)* | Claude researched Wylth, Kallaway's three hooks and Nate Herk's second-brain setup, then proposed a plan: GitHub repo brain + reel script |
| 2 | 2026-12-07 | "start building it then live it on github only" | Repo `wylth-second-brain` created; `CLAUDE.md` router written |
| 3 | 2026-12-07 | "done" (next step) | `context/about-me.md` |
| 4 | 2026-12-07 | "done" | `context/wylth.md` (facts checked against wylth.com) |
| 5 | 2026-12-07 | "done" | `context/mfd-pain-points.md` |
| 6 | 2026-12-07 | "done" | `context/brand-voice.md` (tone + compliance) |
| 7 | 2026-12-07 | "done" | `context/decisions-log.md` |
| 8 | 2026-12-07 | "done" | `wiki/kallaway-hooks.md` |
| 9 | 2026-12-07 | "done" | Fixed the hook example so all three hooks align; `wiki/nate-herk-second-brain.md` |
| 10 | 2026-12-07 | "done" | `wiki/index.md` |
| 11 | 2026-12-07 | "done" | `.claude/skills/reel-script/SKILL.md` |
| 12 | 2026-12-08 | "done" | `projects/wylth-reel/brief.md` |
| 13 | 2026-12-08 | "done" | `prompts.md` (this file) |

## Phase 2 — Using the brain to make the reel

| # | Date | Prompt | Output |
|---|------|--------|--------|
| 14 | 2026-12-08 | "Read CLAUDE.md. Use the reel-script skill for the project in projects/wylth-reel/brief.md. Give me 3 hook options, pick the best, then the full script, shot list and caption. Save it to projects/wylth-reel/script.md." | 3 hook options, chose Hook A (silent client loss); full 38s script, shot list, caption → `projects/wylth-reel/script.md` |

## Reusable prompts (copy-paste)

**Write a reel**
> Read CLAUDE.md. Use the reel-script skill for the project in
> projects/wylth-reel/brief.md. Give me 3 hook options, pick the best,
> then the full script, shot list and caption. Save it to
> projects/wylth-reel/script.md.

**Ingest a new source into the wiki**
> Ingest this into the wiki: [link / transcript]. Paraphrase it, add a
> Related line, and update wiki/index.md.

**Check a script**
> Check projects/wylth-reel/script.md against the hook checklist in
> wiki/kallaway-hooks.md and the compliance rules in
> context/brand-voice.md. List problems and fix them.

**New reel on a different pain point**
> Using the reel-script skill, write a new reel on pain point #[number]
> from context/mfd-pain-points.md. Create a new folder in projects/.
