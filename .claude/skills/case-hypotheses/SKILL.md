---
name: case-hypotheses
description: Stage 4 of case-builder. Turns the context, voice and data findings on a Rook problem into ranked hypotheses (strong / medium / weak), each with evidence for and against and a named person who can confirm it, written in plain language for stakeholders. Use when the user asks for hypotheses, plausible causes, root cause, "why did this happen", or as stage 4 of /case-builder.
---

# Stage 4: Hypotheses

Goal: plausible causes, ranked honestly, that a non-technical stakeholder can read in two minutes.

## Steps
1. List every candidate cause, including the popular ones from stakeholders (e.g. "seasonal dip") so they get tested rather than ignored.
2. For each one: evidence for, evidence against (cite 02-voice.md, 03-data.md, code and wiki), what it explains and what it does **not** explain.
3. If product logic is involved, read the code and explain it "like to a 5th grader": inputs, weights and rules, with file names. Replay the data through the rules if that would settle a hypothesis, and label the result "our rebuild".
4. Rate each one **strong / medium / weak** with a one-line reason.
5. Name the **confirmer** for each hypothesis (the person who can prove or rule it out) and the exact question to ask them.
6. Answer any open stakeholder question from 01-context.md directly (e.g. "was this intended?"), labelled Fact or Opinion.

## Output: 04-hypotheses.md
A stakeholder-friendly file: one-paragraph summary · a hypotheses table (ID, hypothesis, strength, evidence for, evidence against, explains / doesn't explain, confirmer and question) · answers to open questions · what we still don't know.

## Gate (stop and ask if any fails)
- [ ] At least one hypothesis rated strong; if none is, stop and tell the PM what data or conversation would get there.
- [ ] Every hypothesis has a named confirmer and a question.
- [ ] Nothing is stated as the cause unless confirmed; "most likely" is labelled Opinion.
- [ ] What each hypothesis does NOT explain is written down.
