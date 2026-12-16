---
name: case-prototype
description: Stage 6 of case-builder. Builds a single-file clickable HTML prototype from a Rook decision brief - the affected person's view today vs with the fix, a step-through story, try-it buttons, and real vs illustrative labels - then checks it in a browser. Use when the user asks for a clickable prototype, a mockup or a demo of a brief, or as stage 6 of /case-builder.
---

# Stage 6: Clickable prototype

Goal: let the decision maker *see* the fix from the affected person's point of view before anyone touches the code.

## Build (one self-contained HTML file, no external assets)
1. **Title** names everyone the fix covers, not just the story's person (e.g. "Getting the four stuck responders pinged again: Vesper's story").
2. **First screen**, before anything else:
   - **"Read this first: what this fix does not do"**: the limits from the brief's "left out" list, each open question with its owner, and the cause labelled "most likely, not confirmed; <confirmer> to confirm" unless confirmed.
   - **"Who this covers"**: every affected group from 03-data.md. Mark which are covered, which are NOT fixed by this (with next step and owner), and the likely trade-off for everyone else.
3. **Modes**: "Today" vs "With the fix (must-haves)". Nice-to-haves sit behind a toggle tagged "later".
4. **Views**: the affected person's device (e.g. responder phone) and the other user's view (e.g. handler console), **both visible by default**, with large readable text.
5. **Story**: 5-7 steps per mode, plus try-it buttons that apply the real rules (today) and the proposed rules (fix). Show the effect on the ranking/list and the person's numbers.
6. **Labels**: tag everything that's real data or real code as "real", and everything made up (fix values, other people's scores, future outcomes) as "illustrative". Real cover names next to made-up numbers must carry an illustrative tag.
7. **Change notices**: if the fix changes anything for users (e.g. a reset), show a notice on both views: what changed, no blame, and a named contact (use "TBD" if unknown, and list it as an open question).
8. Footer: what's simplified, and the real data points with their source and dates.

## Check before saving
Run it in Playwright (Chromium is pre-installed): step through every story step in both modes, with the toggle on and off. Log the numbers shown and check:
- [ ] The story text and the live numbers agree at every step.
- [ ] No notice blames the user for something that didn't happen at that step.
- [ ] No console errors.
Fix any failures, then save `06-prototype.html` and send it to the user to view.

## Gate (stop and ask if any fails)
- [ ] Every must-have in the brief is shown; nothing beyond the brief is in the "fix" mode.
- [ ] The checks above pass.
- [ ] The limits and "who this covers" are on the first screen.
