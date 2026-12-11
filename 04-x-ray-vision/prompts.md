# 04 · X-Ray Vision: prompts

**Context:** You joined Rook two weeks ago as PM on Dispatch.
Release 4.2 shipped on 12 August, just before you arrived, and
landed badly.

Last session you checked what people said against the pings.

At the end of this session, type `wrap up`. Claude Code saves the
prompts you wrote yourself and, below, your main findings from the
code: your group's theory for what is happening to responders, your
answer to Marcus, and your verdict on what the code does to responders.
It then saves your work to GitHub.

---

### 1.

recap what i have done until now and what is the next steps?

### 2.

please walkthrough the routing code. explain to me like im a 5th grader

### 3.

yes, please line it up against module 3

### 4.

help me build 4 hypothesis of all the finding we have now so that i can present this to my stakeholder to explain to them the pausible causes of 4.2 release. output into a file which can help my stakeholder understand the situation easily

### 5.

lets start to address lab A

### 6.

lets address lab b bow

### 7.

lets start lab C

---

## What I found

**Lab A, the code:** Our theory for what is happening to responders is a miss spiral: under the 60s ping wait, missed pings count exactly like turn-downs and the score never recovers over time, so the four responders who missed several pings early on (Vesper, Farlight, The Undertow, Meteor Mite) sank to the bottom of the list and stopped getting pings, because `offer.py` and `history.py` take −0.12 off for a miss (same as a turn-down) and only a taken ping raises the score, and replaying the ping log through those rules drops those four from 0.84–1.00 to 0.00, matching their fall from ~12 pings/week to 0–1.

**Lab B, Marcus's question:** Our answer to Marcus is that it most likely fell out that way rather than being a decision, because the 4.2 release notes say the change was meant to help wide-area responders by weighting proximity up (and it actually made recent acceptance count less, 0.40 → 0.25), while the harm comes from an older rule in `history.py` that counts a missed ping the same as a turn-down and never recovers, which the 60s ping wait set off far more often (missed pings 2.3% → 18.0%); Wen Li still needs to confirm nobody intended it.

**Lab C, how the code scores responders:** Our verdict on what the code does to responders is that it quietly sidelines them (the code says it only sets the order, but a low score works like being removed), because a missed ping costs the same as a deliberate "no", points drop faster than they rise (−0.12 vs +0.08), and the score never recovers over time while responders at the bottom rarely get a ping they could take to earn points back, which is how the Lost four went from ~12 pings/week to 0–1 while still marked available, with nothing telling them or their handlers why.
