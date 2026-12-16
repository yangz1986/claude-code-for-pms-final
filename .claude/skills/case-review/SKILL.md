---
name: case-review
description: Stage 7 of case-builder. Runs a simulated customer review of a Rook prototype - personas built from real interviews, tickets and data; one customer group on Sonnet, the other on Haiku, Opus moderating and fact-checking - for up to 3 rounds until they agree, then returns a prioritised MUST / SHOULD / LATER improvement list. Use when the user asks for customer, persona, responder or handler feedback on a prototype or brief, or as stage 7 of /case-builder.
---

# Stage 7: Persona review

Goal: rehearse how real customers would react before the prototype is shared, and get a prioritised fix list both customer groups can sign.

**Everything the personas say is Opinion (simulated).** Never present it as customer feedback.

## Setup (confirm with the user only if it's not already in the run plan)
- **Who reviews**: 5 pairs that **span the patterns** from 03-data.md (e.g. 2 hit hardest, 1 hit by the side effect, 1 partly affected, 1 who gained or is overloaded). Pair each affected person with the person who supports them (e.g. responder + handler).
- **Models**: group A (e.g. responders) on **sonnet**, group B (e.g. handlers) on **haiku**. You (the main session, Opus) moderate.
- **Stop rule**: at most 3 rounds.

## Steps
1. **Grounding file** (scratchpad, not the repo): Rook terms, the prototype and brief paths, and for each pair the real facts with short verbatim quotes from interviews and tickets, plus their pattern and numbers. Note who has no voice in the sources ("their words are invented"). Rules: stay in character, mark invented detail "(invented)", read-only.
2. **Round 1**: launch both groups in parallel (Agent tool, `model` set, read-only). Each gives 2-4 points per persona tied to a specific part of the prototype, a ranked list of up to 8 items tagged MUST/SHOULD/LATER with who backs each one, and any disagreements.
3. **Moderate**: **fact-check every factual claim** the personas make (bugs, numbers, "invented" flags) against the prototype code and the database. Correct the ones that are wrong. Merge the two lists into one draft with the open disagreements (A, B, C...).
4. **Round 2**: each group answers AGREE/CHANGE per item and takes a position on each disagreement, aiming for something both sides can sign.
5. **Round 3 (if needed)**: send a proposed final list; each group replies SIGN, or OBJECT with the smallest change that would let them sign. Make the calls on any remaining gaps yourself and state them.
6. Separate **preconditions** that aren't prototype changes (e.g. replying to open tickets before customers see anything).

## Output: 07-review.md
Who reviewed (pairs, patterns, models) · Prioritised list (MUST / SHOULD / LATER, why, who backs it, label) · Preconditions · How they converged (a table per round) · The moderator's fact-checks and corrections · Unresolved disagreements.

## Gate
- [ ] Both groups SIGN, or every remaining disagreement is listed with the moderator's call.
- [ ] Every factual claim from the personas has been checked.
- [ ] **Changing the prototype after review needs the user's explicit OK.** Show a change plan (item, change, where), then edit, then re-run the case-prototype checks.
