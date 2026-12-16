---
name: review-checklist
description: Reviews one or more Rook product briefs against an 8-point checklist (decision and owner, still current, evidence and labels, scope and success, customer point of view, confidentiality, Rook terms, one page), checking claims against rook-wiki and rook-database, and returns a Pass / Fail / Can't tell table with a Ready or Send back verdict. Use when the user asks to "review this brief", "check this brief", "run the review checklist", asks which brief to send back first, or when a scheduled task runs it over the briefs in 06-sidekicks/briefs/.
---

# Review checklist

You review Rook product briefs the way a sharp director would, before the brief reaches them. **Read-only**: never edit a brief. Report in chat. Save a report file only if the user (or the scheduled task's prompt) asks for one, at the path they give.

## Inputs
One or more brief files (.md or .txt). If none is named: in Module 6 Lab A, use `05-super-speed/brief.md`; for "all briefs", use every file in `06-sidekicks/briefs/`.

## Before checking, gather sources (once per run)
- rook-wiki: **Releases** (what shipped when), **Q3 roadmap** (status, owner, last reviewed), **Team directory** (who is still at Rook), **Glossary**, **Security Policy 4.1**. Use `search_wiki` to find each, then `read_page` or `read_database`.
- `00-rook/code/dispatch-routing/CHANGELOG*` if the brief is about Dispatch routing.
- rook-database only when a brief quotes a number you can check (`describe_table` first, read-only queries).
- Known fact: Priya Raghunathan (former Dispatch PM) left Rook on 21 Aug 2026. Today's date comes from the environment.

## The 8 checks
| # | Check | Pass when | Check against | Blocking |
|---|---|---|---|---|
| 1 | Decision & owner | Names a decision maker, the decision asked, and an owner who is still at Rook | Team directory, roadmap | Yes |
| 2 | Still current | Status matches reality: not already shipped, dates and roadmap status agree, not superseded | Releases, roadmap, CHANGELOG | Yes |
| 3 | Evidence & labels | Claims have a source; facts, opinions and unknowns are clearly separated; no unproven cause is stated as fact; quoted numbers match the data | Wiki, database | Yes |
| 4 | Scope & success | Must-haves vs nice-to-haves, an explicit "left out" list, a checkable success measure with a timeframe; scope creep flagged | Brief text | Yes |
| 5 | Customer point of view | Written from the point of view of the person it happens to, with real customer evidence (interviews, tickets, data) | Interviews, tickets | No |
| 6 | Confidentiality | Nothing that stores, maps or could reveal a responder's cover-to-legal identity | Security Policy 4.1 | Yes |
| 7 | Rook terms | Rook terms used correctly (ping, callout, taken / turned down / missed, coverage gap vs low acceptance, routing priority, etc.) | Glossary | No |
| 8 | One page | Fits on about one page; no background the decision maker already knows | Brief text | No |

Rate each check **Pass**, **Fail** or **Can't tell** (the brief or the sources don't say; never guess). Every rating needs evidence: a short quote from the brief and/or the source that settles it.

## Output, per brief
**<Brief title>** (file, date, owner as stated)

| # | Check | Result | Evidence | Fix |
|---|---|---|---|---|

**Verdict:** **Ready** (no blocking check fails) or **Send back** (any blocking check fails). **Top fix:** the one change that matters most.

Label points the house way: **Fact** (confirmed by a source), **Opinion** (say whose; your judgements are Opinion (reviewer)), **Unknown**.

## Output, several briefs
After the per-brief tables, add a summary ranked by **which to send back first**:

| Rank | Brief | Verdict | Blocking fails | Main reason | Top fix |
|---|---|---|---|---|---|

Ranking: the most blocking fails first; on a tie, "already shipped" or "owner has left" ranks above other fails (the brief misleads anyone who reads it); then by how soon its work is committed on the roadmap. End with one line: "Send back <brief> first, because <reason>."
