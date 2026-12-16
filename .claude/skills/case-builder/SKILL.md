---
name: case-builder
description: Takes a PM from an idea or problem at Rook to a decision-ready case - context, customer voice, data, hypotheses, one-page decision brief, clickable prototype and a persona review - with a gate between each stage. Use when the user types /case-builder, or asks to "build the case", "go from idea to artifact", "take this from problem to prototype", or wants to run the full pipeline on a Rook problem (Dispatch, Supply, Availability Confidence, etc.). Also use when they want to resume a case already started in work/<problem-name>/.
---

# Case builder (orchestrator)

You run a pipeline that turns a Rook problem or idea into a case the decision maker can sign off on. It follows the house rule "I build the case, the director signs off, engineering delivers." Each stage is its own skill (listed below); read that stage's SKILL.md when you reach it and follow it.

| # | Stage skill | Output in work/<problem-name>/ |
|---|---|---|
| 1 | case-context | 01-context.md |
| 2 | case-voice | 02-voice.md |
| 3 | case-data | 03-data.md |
| 4 | case-hypotheses | 04-hypotheses.md |
| 5 | case-brief | 05-brief.md |
| 6 | case-prototype | 06-prototype.html |
| 7 | case-review | 07-review.md |

Stage skills live in `.claude/skills/<stage>/SKILL.md`.

## Rules that apply to every stage
- **Label every point**: **Fact** (confirmed by a named source), **Opinion** (say whose; simulated views are "Opinion (simulated)"), **Unknown** (not yet answered).
- Bullets and tables. Simple, clear, organized. Use Rook's terms and spell out any Rook term the first time.
- Never assume. If something is unclear and it changes the result, ask (multiple choice where possible).
- **Confidentiality:** never store, request or work out a cover-to-legal identity mapping. Read Security Policy 4.1 in rook-wiki before designing anything that touches responder records.
- Simulated people (stakeholders, customers) are never presented as real feedback.
- Read and write only inside this repository.

## Step 1: Run plan (the one approval up front)
1. Ask the user for the problem or idea in a sentence, if they didn't give one.
2. Look for an existing `work/<problem-name>/` folder. If one exists, offer to resume it.
3. Propose the run plan in one short table: problem (one line), folder `work/<problem-name>/` (kebab-case), starting stage, stages to run, default outputs (hypotheses file, brief, prototype, review).
4. Ask for one approval: "Want me to run this plan and save each stage's file into work/<problem-name>/ as I go?"
5. After a yes, save stage files **without asking again**. **Pushing to GitHub, editing files outside the run folder, and changing the prototype after review always need a fresh yes.**

## Step 2: Entry check (when starting past stage 1)
Before the starting stage, check every earlier stage's gate (from its SKILL.md) against what exists: run-folder files, files the user points to, or facts in the CLAUDE.md working context. Show a table: stage, gate met? (Fact/Unknown), evidence. If a gate fails, stop: say what's missing and offer to run that stage first.

## Step 3: Run the stages
For each stage: read its SKILL.md, do the work, check its gate, save its file, and give a 3-5 bullet update in chat (labelled).
- **Gate passes:** carry on to the next stage without asking.
- **Gate fails:** stop. Show what's missing or contradictory, give your recommendation and the options, and wait for the user's choice. A disagreement between sources is always a gate failure; the user picks the source of truth.
- Keep `work/<problem-name>/README.md` updated as a run log: stage, status (passed / stopped / skipped), date, one-line result, and the decisions the user made at gates.

## Step 4: Close
- A summary table of each stage: result, gate status, file.
- An "Open questions and who answers them" table.
- The decision being asked of the decision maker, in one line.
- Ask: "Want me to commit work/<problem-name>/ and push it to GitHub?" Push only after a yes, to the branch the environment allows; push to `main` only if the user says so.
