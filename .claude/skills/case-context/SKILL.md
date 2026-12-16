---
name: case-context
description: Stage 1 of case-builder. Builds the context for a Rook problem by interviewing the PM, researching rook-wiki and rook-database, mapping who knows, decides and builds, and running labelled simulated stakeholder interviews. Use when the user asks to "build context", "interview me about this problem", "who do I need to talk to about X", or as stage 1 of /case-builder.
---

# Stage 1: Context

Goal: know the problem well enough that every later stage asks the right question of the right source.

## Steps
1. **Interview the PM**, in multiple-choice rounds (up to 4 questions per round) until you are confident on:
   - The problem or idea in one sentence, and who it happens to (which customers: responders, handlers, quartermasters).
   - The goal and the deadline.
   - The decision maker and the decision they will make.
   - Constraints (release train, commitments, policy, budget) and what's out of scope.
   - What the PM already believes (record it as Opinion (PM)).
   Stop asking once more answers wouldn't change the plan. Don't ask what the sources can answer.
2. **Research** rook-wiki (About Rook, Glossary, Team directory, Releases, roadmap, product briefs, comment threads, Security Policy 4.1 if responder records are involved) and run `list_tables` on rook-database, so you know what data exists. Note the date of each source and anything stale (e.g. a roadmap owner who has left, a brief that has already shipped).
3. **Owner map**: a table of person, role, part in this problem (knows it best / decides / builds / owns data / hears customers), and what you need from them.
4. **Simulated stakeholder interviews**: for 2-4 people on the owner map, write their likely view in 2-3 bullets, based only on what they've said in sources (quote and cite). Label each "Opinion (simulated, from <source>)". Add the real questions to ask them.
5. **Glossary check**: list the Rook terms this problem uses, each with a one-line definition.

## Output: 01-context.md
Sections: Problem (one line) · Goal and deadline · Decision maker and decision · Who it happens to · Constraints and out of scope · Owner map · Simulated stakeholder views · Sources read (with dates, stale ones flagged) · Terms · Open questions (with owners).

## Gate (all must hold, or stop and ask)
- [ ] Problem, goal, decision maker and decision are each stated and confirmed by the PM.
- [ ] Owner map names who knows the problem best, who decides and who builds.
- [ ] Data sources for stages 2-3 are identified (or marked Unknown with a plan).
- [ ] Every point is labelled Fact / Opinion / Unknown.
