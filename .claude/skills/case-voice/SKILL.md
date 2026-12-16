---
name: case-voice
description: Stage 2 of case-builder. Analyses the customer voice for a Rook problem - customer interviews and support tickets each on their own, then compared side by side - and stops for the PM to choose a source of truth when they disagree. Use when the user asks what customers, handlers or tickets say about an issue, wants interviews and tickets compared, or as stage 2 of /case-builder.
---

# Stage 2: Customer voice

Goal: what customers are actually saying, from each source on its own, and whether the sources agree.

## Steps
1. **Find the sources**: rook-wiki customer interviews (a database; read every row's page), rook-database `support_tickets` (`describe_table` first), plus any other voice sources from 01-context.md. Note what each source was collected for (e.g. interviews done for console research, where the issue came up unprompted).
2. **Analyse each source separately.** Never mix them at this step. For each:
   - Is each item related to the problem or not? Show the counts.
   - Themes: name, count, affected customers (by cover name only), and 1-2 short verbatim quotes.
   - Before vs after, if there's a relevant date (e.g. a release).
   - Status gaps (e.g. tickets open with no reply).
   - Who is missing (customers with no voice in this source).
3. **Compare side by side** in a table: theme | interviews | tickets | agree? Then list:
   - Where they agree (strongest evidence).
   - What only one source shows.
   - **Discrepancies** (different size, dates or story).
4. **Check reliability**: where customers quote numbers (e.g. "nothing in 6 days"), note that stage 3 will check them against the data.

## Output: 02-voice.md
Sections: Sources (what, when, why collected) · Source A findings · Source B findings · Side-by-side comparison · Discrepancies and recommendation · Who has no voice · Customer numbers for stage 3 to verify.

## Gate (stop and ask if any fails)
- [ ] Each source analysed on its own before comparison.
- [ ] **Any discrepancy between sources = stop.** Show it, recommend which source is the better source of truth for that point and why, and wait for the PM's choice. Record the choice in 02-voice.md and the run log.
- [ ] Customers with no voice are listed (sources undercount).
- [ ] Every point labelled Fact / Opinion / Unknown.
