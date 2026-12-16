# Brief: Getting Vesper pinged again

**For:** Helen Achebe (decision) · **From:** Rook Dispatch PM · **Date:** Dec 2026 · **Status:** Draft for decision

## The problem, from Vesper's side
- **Fact:** Before 4.2, Vesper got about 14 pings a week (data to 6 Sep 2026) (a ping is one callout offered to one responder's phone) and took 81% of them. That's a better record than The Gale's 78%.
- **Fact:** In the first days after 4.2 (12 Aug), Vesper missed several pings under the new 60-second ping wait, the time a ping stays on the phone before it counts as missed. Vesper missed 9 of 17 pings after 4.2.
- **Fact:** Since then, Vesper has been getting 0–1 pings a week while still marked available. The same happened to Farlight, The Undertow and Meteor Mite.
- **Fact:** Nobody told Vesper or their handler why. There is no ticket for Vesper, so support doesn't know.

## Why it happens
- **Fact (code):** A **missed** ping lowers routing priority (the score that decides who gets pinged first) exactly as much as a **turned-down** ping (−0.12).
- **Fact (code):** The score only goes back up when a ping is taken (+0.08). It never recovers over time. A 2019 note in `history.py` asks whether scores should recover over time, and argues against it: *"if somebody has stopped taking work, we probably want that to stick."* It was left as is.
- **Fact (our rebuild of the ping log):** Vesper's score went from 0.96 to 0.00. At 0, Vesper sits at the bottom of the list and is almost never offered a ping, so Vesper can't earn the score back.

## What we propose (must-haves)

| # | Feature | What changes for Vesper |
|---|---|---|
| 1 | **A miss is not a "no."** A missed ping costs much less than a turned-down one, or nothing. | Not reaching the phone in time no longer pushes Vesper down the list. |
| 2 | **Scores recover over time.** While a responder is available, their score drifts back toward the starting value (0.5). | A bad week stops being a permanent sentence. |
| 3 | **One-off reset at launch** for the 4 stuck responders | Vesper is pinged again right away, without waiting for the recovery in #2. |

## Nice to have (later, not needed to fix the problem)
- **Show the drop.** Tell the handler (on the console) and Vesper (on the phone) when their place in the list falls, and why. For example: "3 missed pings this week, you may be offered fewer callouts."

## Not included in this brief
- **Changing the 60s ping wait.** This is a separate decision and needs Ravi's time-to-accept data first.
- **Proximity weighting** (0.60) and the overloaded responders (The Gale +62%).
- **The Dipped two** (Corporal Ashgrove, Halfmoon). Their cause isn't confirmed.
- Handler phone app, shared cover, and Availability Confidence.

## How we'll know it worked
- Vesper and the other 3 are back near their own pre-4.2 level (about 12 a week on average; Vesper about 14) within 2 weeks.
- No available responder sits at a score of 0.
- No new "phone gone quiet" tickets.

## Open before build
- **Unknown:** Rook's real stored score for Vesper. Our numbers are a rebuild, so Wen Li needs to confirm.
- **Unknown:** Whether "miss = no" was ever intended. Wen Li needs to confirm. The Glossary (4 Aug) documents that a missed ping lowers the score, but not that it should cost as much as a turn-down.
- **Unknown:** The exact miss penalty and how fast scores should recover. Wen Li and Marcus need to agree these.

## Decision needed from Helen
1. Approve must-haves #1–3 for the next release.
2. Agree that the nice-to-have and the ping-wait question are separate follow-ups.
