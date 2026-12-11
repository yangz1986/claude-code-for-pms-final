# Release 4.2: four possible causes

**For:** Helen Achebe, Marcus Oyelaran, Wen Li, Nadia Hoffmann, Ravi Menon, Sofia Marino
**From:** Rook Dispatch PM · December 2026
**Purpose:** Explain what may be causing the problems seen since Release 4.2, and what we still need to check. This page doesn't recommend a fix yet.

Every point is labeled:
- **Fact:** confirmed by a source
- **Opinion:** someone's view, and it says whose
- **Unknown:** not yet answered

---

## Summary

Release 4.2 (12 Aug 2026) changed two things in Dispatch at once:
- It cut the **ping wait** from 90s to 60s. A **ping** is one callout offered to one responder's phone. The **ping wait** is how long the ping stays on the phone before it counts as **missed**.
- It changed **routing priority**, the score that decides who gets pinged first, so that proximity counts more and recent acceptance counts less.

Since then:
- Handlers report two problems: **"gone before I could answer"** and **"my responder's phone has gone quiet."**
- Support tickets went up about 3.6x, and most are still open.

Of the four hypotheses below:
- The first two are best supported, and together they explain most of what we see.
- The third may explain why some responders got busier.
- The fourth, a seasonal dip, doesn't fit the data well.

| # | Hypothesis | In one line | Evidence |
|---|---|---|---|
| H1 | The 60s ping wait is too short | Pings move to someone else before responders can answer | **Strong** |
| H2 | The miss spiral | A few early misses sent 4 responders to the bottom of the list, and they can't climb back | **Strong** (for 4 responders) |
| H3 | Proximity now counts more | Pings shifted toward the closest responders, so some are overloaded | **Medium** |
| H4 | August seasonal dip | Nothing is broken, it's just a slow month | **Weak** |

---

## What we see (the symptoms)

| What | Number | Source | Label |
|---|---|---|---|
| Share of pings missed | 2.3% before 12 Aug → **18.0%** after, for all 16 responders | rook-database `pings`, 29 Jun–6 Sep | Fact |
| Total pings | Flat, about 170 a week, before and after | rook-database `pings` | Fact |
| Support tickets | About 7.6 a week → **27.7 a week** (about 3.6x). 83 of 107 tickets since 4.2 are still open, with no reply on file | rook-database `support_tickets` | Fact |
| "Gone before he could answer" | 15 tickets covering 11 responders. Also in the interviews. 13 or more responders affected in total | Tickets and Sofia's 4 handler interviews | Fact |
| "Phone gone quiet" | 30 tickets. 6 responders affected in total | Tickets and interviews | Fact |
| Neither problem before 12 Aug | Both start the week of 12 Aug | Tickets and pings | Fact |
| Acceptance rate (share of pings taken) | 76.6% → 64.0% | Our own count from rook-database. **Not Ravi's official numbers** | Fact (unofficial) |

After 4.2 the responders split into three groups:

| Group | Who | What happened to their pings |
|---|---|---|
| **Lost** | Vesper, Farlight, The Undertow, Meteor Mite | About 12 a week → **0–1 a week** |
| **Dipped** | Corporal Ashgrove, Halfmoon | Down 27–30% |
| **Gained** | The other 10 | Up. For example The Gale +62% and Sgt. Falkirk +60% |

---

## H1: The 60s ping wait is too short

**In plain words:** Responders get 60 seconds to answer instead of 90. Many can't reach their phone in time, so the ping goes to someone else.

**Evidence for**
- **Fact:** Missed pings went up about 8x (2.3% → 18.0%), and this happened to **all 16** responders, not just a few.
- **Fact:** The code waits `OFFER_TIMEOUT_SECONDS = 60` (it was 90) and then moves on (`config.py`, `offer.py`).
- **Fact:** Handlers say the same thing in tickets and in interviews, which are mostly independent sources: "gone before I could answer."
- **Opinion (Nadia, 26 Aug):** She linked this ticket theme to the 60s ping wait.

**Evidence against or gaps**
- **Unknown:** How long responders actually take to answer (time-to-accept) before and after 4.2. This would show how many answers would have arrived between 60s and 90s.

**What would confirm it:** Time-to-accept data. If many pings taken before 4.2 were taken between 60s and 90s, H1 is confirmed.

**Who to ask:** Ravi (time-to-accept data), Wen Li (why 60s was chosen)

---

## H2: The miss spiral

**In plain words:** Each responder has a "do you usually say yes?" score. In the code, a **missed** ping lowers that score exactly as much as a **turned-down** ping does. Four responders missed several pings right after 4.2. Their score fell to zero, they dropped to the bottom of the list, and they almost never get pinged now. The only way back up is to take a ping, and they aren't being offered any.

**How the score works** (from `history.py`)

| Event | Score change |
|---|---|
| Ping taken | +0.08 |
| Ping turned down | −0.12 |
| Ping **missed** | −0.12 (the same as turned down) |
| Time passing | **No change.** The score never recovers on its own |

**Evidence for**
- **Fact (code):** A miss costs the same as a turn-down (`offer.py:30`, `history.py:35-39`). A code note from 2019 asked whether scores should recover over time, and nothing was changed (`history.py:30-34`).
- **Fact (code):** People lower on the list are only pinged if everyone above them doesn't take it.
- **Fact (data):** Before 4.2, the Lost four were as reliable as anyone. Vesper took 81% of pings, The Gale 78%. Each of the Lost four missed 4–5 pings in 12–16 Aug. Nobody else missed more than 3.
- **Fact (rebuilt scores):** We replayed every ping from 29 Jun to 6 Sep through the code's own rules:

| Responder | Score on 12 Aug | Score on 6 Sep |
|---|---|---|
| Vesper | 0.96 | **0.00** |
| Farlight | 0.84 | **0.00** |
| The Undertow | 1.00 | **0.00** |
| Meteor Mite | 1.00 | **0.00** |
| The other 12 (lowest) | 0.80–1.00 | 0.72–1.00 |

- **Fact (code arithmetic):** A score of 0 instead of about 0.95 costs a responder as much as being **about 18 minutes farther away**.
- **Fact (data):** The other responders also missed pings, 4–9 each. But they kept taking pings in between, so their scores recovered.

**Evidence against or gaps**
- **Unknown:** The scores above are **our rebuild** from the ping log, not Rook's real stored scores.
- **Unknown:** *Why* these four missed a cluster of pings at the very start. It could be their phones, their schedules, or chance.
- **Unknown:** Whether misses were *meant* to count against priority. This is Marcus's open question from 14 Aug. The code says "same either way."

**What would confirm it:** Wen Li confirms that the real stored scores for the Lost four are at or near 0.

**Who to ask:** Wen Li (real scores, and whether this was intended), Marcus

---

## H3: Proximity now counts more

**In plain words:** 4.2 made "how close are you?" count more and "do you usually say yes?" count less. The closest responders now get pinged first more often, so some are much busier and others get fewer pings.

| Part of the routing priority score | Before 4.2 | In 4.2 |
|---|---|---|
| Proximity (travel time) | 0.45 | **0.60** |
| Recent acceptance | 0.40 | **0.25** |
| Capability match | 0.15 | 0.15 |

**Evidence for**
- **Fact (code):** The weights changed as shown above (`config.py`, CHANGELOG 4.2).
- **Fact (data):** 10 responders got busier, some by about 60% (The Gale, Sgt. Falkirk), while total pings stayed flat. The pings moved between people.
- **Fact (interviews):** Overload came up in the interviews (The Gale). It doesn't appear in the tickets.
- **Opinion (mine):** This could explain the Dipped two (Corporal Ashgrove, Halfmoon). The miss spiral doesn't: their scores dipped only briefly and recovered fully.

**Evidence against or gaps**
- **Unknown:** Travel times per responder. They aren't in the data, so we can't yet show that the busier responders are the closer ones.
- **Fact (code arithmetic):** On its own, this change makes each miss hurt *less* than before 4.2, not more. It can't explain the Lost four alone.

**What would confirm it:** Compare each responder's typical travel time with how much their ping count changed.

**Who to ask:** Wen Li (travel-time data), Sofia (overload from the interviews)

---

## H4: August seasonal dip

**In plain words:** August is usually quiet, so the numbers would recover on their own.

**Evidence for**
- **Opinion (Priya, handoff and 4.2 comments):** "Mostly an August seasonal dip." She said to look at it properly in September and not to revert. This has not been checked against data.

**Evidence against**
- **Fact:** Total pings stayed flat at about 170 a week. Demand didn't drop.
- **Fact:** Both problems start in the same week as the release, and neither appears before 12 Aug.
- **Fact:** The Lost four were doing well before 4.2 and then fell to 0–1 pings a week.
- **Fact:** Ticket volume went up about 3.6x, which doesn't fit a quieter month.

**What would rule it out completely:** Ravi's official numbers for August in past years, and any data after 7 Sep.

**Who to ask:** Ravi

---

## How the hypotheses fit together

```
            Release 4.2 (12 Aug)
            /                   \
   Ping wait 90s → 60s     Proximity weight up
          |                       |
   More missed pings (H1)   Pings shift to the
          |                 closest responders (H3)
   Misses lower the score         |
   and it never recovers (H2)   Some responders
          |                    overloaded, some dipped
   4 responders stuck at
   the bottom: "phone gone quiet"
```

- **Opinion (mine):** H1 and H2 together explain both ticket themes. H3 may add to the picture. H4 doesn't fit the data.

---

## What we don't know yet

- **Unknown:** Rook's real stored routing scores (we have our rebuild only).
- **Unknown:** Why the Lost four missed so many pings in 12–16 Aug.
- **Unknown:** Whether misses were *meant* to count against priority (Marcus's question).
- **Unknown:** Ravi's official acceptance-rate numbers.
- **Unknown:** Time-to-accept data, and travel times per responder.
- **Unknown:** Anything after 7 Sep. Today is December, so we don't know whether these problems are still happening.
- **Unknown:** Responders' own view. We have only handlers' views.
- **Unknown:** Rook's replies to the 83 open tickets.

## Questions for each person

| Person | Questions |
|---|---|
| **Wen Li** | 1. What are the real scores for Vesper, Farlight, The Undertow and Meteor Mite? 2. Was it intended that a miss costs the same as a turn-down? 3. Should scores recover over time? 4. What lowered Corporal Ashgrove and Halfmoon? 5. Can we get travel times per responder? |
| **Marcus** | Do you agree with H2 as the answer to your 14 Aug question? |
| **Ravi** | 1. Official acceptance rates, before and after 12 Aug. 2. Time-to-accept. 3. Past Augusts. 4. Data after 7 Sep. |
| **Nadia** | Are the two ticket themes still coming in after September? |
| **Sofia** | What more do you know about the overload heard in the interviews (The Gale)? |
| **Helen** | Once the causes are confirmed, how should a fix be decided and prioritized? |

---

*Sources: rook-database (`pings`, `support_tickets`, 29 Jun–7 Sep 2026), `00-rook/code/dispatch-routing/`, Sofia's handler interviews (2–5 Sep 2026), the 4.2 comment thread, and Priya's handoff.*
