---
name: case-brief
description: Stage 5 of case-builder. Writes a one-page decision brief for a Rook director, from the point of view of the person the problem happens to - the decision asked, must-haves, nice-to-haves, what's left out, success measures and open questions. Use when the user asks for a brief, a one-pager, a decision doc or a proposal for a fix, or as stage 5 of /case-builder.
---

# Stage 5: Decision brief

Goal: one page the decision maker can say yes or no to.

## Steps
1. Pick **one affected person** (a real customer from 03-data.md, by cover name) to tell the story through. Write the problem as what happens to them, with their numbers.
2. Propose the fix as **must-haves** (numbered, the smallest set that solves the strong hypotheses) and **nice-to-haves (later)**.
3. **Left out, and why**: everything plausible that isn't in this brief (e.g. needs more data, a separate decision, out of scope), each with an owner.
4. **Success measures**: 2-4 checkable outcomes with a timeframe, based on the number to defend.
5. **The decision asked**: one sentence naming the decision maker and exactly what they approve.
6. **Open questions**: who answers, and whether they block the decision.
7. Check the constraints from 01-context.md: release train, existing commitments, Security Policy 4.1 (no identity mapping).
8. Keep it to one page. Cut background the decision maker already knows.

## Output: 05-brief.md
Title · For (decision maker), date · The decision asked · What happens to <person> today · Why (strong hypotheses, labelled) · Must-haves · Nice-to-haves (later) · Left out, and why · Success measures · Open questions · Sources.

## Gate (stop and ask if any fails)
- [ ] Decision maker and decision named in one sentence.
- [ ] Must-haves trace back to strong hypotheses; nothing unproven is presented as fact.
- [ ] Scope is cut: "left out" is not empty.
- [ ] Success measures are checkable and dated.
- [ ] No cover-to-legal identity mapping; Security Policy 4.1 respected.
- [ ] It fits on one page.
