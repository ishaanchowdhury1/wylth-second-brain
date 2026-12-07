---
name: reel-script
description: Write a 30–45 second vertical reel script for Wylth that opens with Kallaway's three aligned hooks (visual, spoken, text). Use when asked for a reel, short, or video script about Wylth or MFDs.
---

# Skill: Wylth Reel Script

## When to use
Any request like "write a reel", "make a short", "video script" about
Wylth, MFDs, or a Wylth feature.

## Inputs (ask only if missing)
1. **Angle / pain point** (default: pick the strongest from
   `context/mfd-pain-points.md` → "Strongest angles").
2. **Length** (default: 35–40 seconds).
3. **Format** (default: talking head + screen recordings + text overlays).
4. **Language** (default: simple English, light Hinglish allowed).

## Steps
1. **Load context.** Read, in this order:
   - `context/wylth.md` (only source of product claims)
   - `context/mfd-pain-points.md`
   - `context/brand-voice.md`
   - `wiki/kallaway-hooks.md`
2. **Pick ONE subject and ONE question.** Write them down in one line each.
   Example: Subject = an MFD losing clients silently.
   Question = how can I see it coming?
3. **Write 3 hook options.** For each, fill all three:
   visual hook, spoken hook (≤12 words), text hook (3–5 words).
   Run the hook checklist from `wiki/kallaway-hooks.md` on each.
   Pick the best one and say why in one line.
4. **Build the story** using this structure:
   | Time | Beat |
   |------|------|
   | 0–3s | HOOK (all three aligned) |
   | 3–12s | PAIN: the "before" day of the MFD |
   | 12–30s | TURN + PROOF: 2–3 Wylth features that fix that pain (from context/wylth.md only) |
   | 30–38s | TRANSFORMATION: the "after" feeling |
   | 38–42s | CTA: one clear action |
5. **Compliance check.** Run the rules in `context/brand-voice.md`.
   Remove any return promise. Mark any unsupported claim `[VERIFY]`.
6. **Save the output** to `projects/<project-name>/script.md`.
7. **Log it.** Add the decision to `context/decisions-log.md` and the
   prompt to `prompts.md`.

## Output format (always in this order)
1. **Subject + question** (2 lines)
2. **Hook options table** (3 options) + chosen hook with reason
3. **Full script table:** Time | Visual (what's on screen) | Spoken line | On-screen text
4. **Shot list:** numbered, with where to get each shot
   (phone camera, screen recording, stock, motion graphic)
5. **Caption + 5–8 hashtags**
6. **Word count + estimated duration** (≈2.5 spoken words per second)

## Quality checklist (must pass before returning)
- [ ] Visual, spoken and text hooks all say the same idea
- [ ] One subject, one curiosity question
- [ ] Every Wylth feature mentioned exists in `context/wylth.md`
- [ ] No return promises, no "guaranteed"
- [ ] Total duration 30–45 seconds
- [ ] Captions/text readable on mute
- [ ] Ends with one clear CTA
