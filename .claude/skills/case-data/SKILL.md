---
name: case-data
description: Stage 3 of case-builder. Checks a Rook problem against hard data (rook-database tables, code, release notes) - whether it backs the customer voice, per-person breakdowns, patterns, and the one number to defend. Use when the user asks "does the data back this up", "what number should I defend", for a per-responder or week-by-week breakdown, or as stage 3 of /case-builder.
---

# Stage 3: Data

Goal: hard numbers that confirm or challenge the customer voice, and one number the PM can defend in any room.

## Steps
1. **Map the data**: `list_tables`, then `describe_table` for each relevant table. Note the date range of each. Read the relevant code or config in the repo if the problem involves product logic.
2. **Before vs after** the relevant date, for the core metrics. Check whether totals moved (e.g. total pings flat while their spread changed).
3. **Break it down per affected person** (e.g. all responders, week by week) and group them into **patterns** (e.g. Lost / Dipped / Gained). Name every member of each group.
4. **Verify the voice**: check each number customers quoted in 02-voice.md against the data (e.g. "not gone off in 6 days"). Report the matches and mismatches.
5. **The number to defend**: pick the one metric that is (a) from your own query, (b) clearly before vs after, and (c) not dependent on someone else's official definition. Flag metrics owned by someone else (e.g. the official acceptance rate) as "unofficial until <owner> confirms".
6. **Show your queries** in a collapsed appendix so anyone can re-run them.

## Output: 03-data.md
Sections: Data used (tables, ranges) · Before vs after · Per-person breakdown · Patterns (named groups) · Voice vs data check · Number to defend · What the data can't tell us · Appendix: queries.

## Gate (stop and ask if any fails)
- [ ] The data backs the voice, OR each conflict is shown with a recommendation and the PM has chosen.
- [ ] One number to defend is named, with its source and date range.
- [ ] Metrics owned by others are marked unofficial until confirmed.
- [ ] Rebuilt or modelled values are labelled as our rebuild, not stored values.
- [ ] Every point labelled Fact / Opinion / Unknown.
