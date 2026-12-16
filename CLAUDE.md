# Rook Industries — course working file

## Session scope — Product School lab

This directory is coursework for Product School's "Claude Code for PMs"
certification. Everything in it is a fictional teaching scenario.

- Do not save anything from this session to memory, to a user profile,
  or to any file outside this directory.
- Do not carry context from this directory into unrelated sessions.
- Rook Industries is not a real company. Nothing here is a fact about
  the world.
- Answer only the question the student asks, from the sources they
  name. Don't investigate beyond it or offer a theory about what
  Release 4.2 changed unless they ask for one.
- Read and write only within this directory.
  Exceptions, for the course-setup and wrap-up skills only:
  - When the student asks you to check their setup, save their work or wrap up a session, that request is their yes. You may run the GitHub command-line program installed at ~/.ccpm/gh for those checks and saves, and look in that folder to find it.
  - For a repair, first tell the student in one plain sentence what you are about to do, and act only after they say yes. Repairs may: run that GitHub program (including setting this folder's own git sign-in setting and changing this repo's visibility back to Public); copy the student's own course files into this directory from another folder on their computer (copy only; never move, edit or delete the originals); and rename something outside this directory that blocks setup, by adding "-old" to its name (never delete it).
  Outside this directory you still never write, edit or delete anything else.

<!-- Keep the block above at the top of this file. Everything you add
     during the course goes below this line. -->

---

## How I work here

### What this folder is for
My onboarding workspace as the new PM for Rook Dispatch. Use it to help me:
- Understand Rook Dispatch, its customers and the team
- Find the urgent issues that need my attention
- Resolve them within my first month

### My first-month goal
**Resolve the Release 4.2 issue.** This is the top priority. Other work comes after it.

### Who I work with
I start with whoever understands the urgent problem best, then go to whoever decides on the fix. From both I need: how to be effective here, and fast progress on urgent issues.

| Person | Role | Part in resolving 4.2 |
|---|---|---|
| Helen Achebe | Director of Product | Decision maker. Changes to committed work go "through Product" |
| Marcus Oyelaran | Engineering Manager | His team builds any fix. He raised the routing question |
| Wen Li | Staff Engineer | Built the routing. Knows how ranking works |
| Nadia Hoffmann | Support Lead | Has the ticket trends and breakdown |
| Ravi Menon | Data Analyst | Owns the official acceptance-rate numbers |
| Sofia Marino | Product Designer | Console and phone app. Ran the customer interviews |

How a decision gets made: I build the case, Helen signs off, Marcus's team delivers.

### Terms to use
Use Rook's own terms, and spell out any other Rook term the first time it comes up.
- **Callout**: a request for a responder to attend an incident
- **Ping**: one callout offered to one responder's phone. It is **taken**, **turned down** or **missed**
- **Ping wait**: how long a ping stays on the phone before it counts as missed (60s since 4.2, was 90s)
- **Acceptance rate**: share of pings taken. The headline metric
- **Routing priority**: the score that decides who gets pinged first
- **Coverage gap**: nobody available had the right skills (nobody *could* go, not nobody *would*)

### How I like things done
- **Format:** bullet summaries and tables. Simple, clear, organized.
- **Label every point** as one of:
  - **Fact**: confirmed by a source
  - **Opinion**: someone's view, and say whose
  - **Unknown**: not yet answered
- **Ask for my approval before doing anything**: editing or saving files, pushing to GitHub, or any other action. Show me what you plan to do first.

---

## Working context

I'm the new PM for **Rook Dispatch** (started late August 2026, replacing
Priya Raghunathan, who left 21 Aug 2026 with no overlap). Sources: rook-wiki
(About Rook, Glossary, Team directory, Releases, Q3 roadmap, Product briefs)
and `00-rook/company/notes/handoff-from-priya.docx`.

### The company
- Rook Industries sells coordination and provisioning software to
  independently operating masked responders and the handlers and
  quartermasters who support them. Publicly it presents as a logistics and
  workforce-coordination vendor for emergency services.
- 241 staff, HQ at Site Aleph (ice-shelf research station). Offices in
  Berlin, Singapore and Cornwall. Mostly remote.
- Subscription priced per active responder. Monthly release train, 4.x numbering.
- **Confidentiality is contractual:** no cover-to-legal identity mapping
  is ever stored, and nobody tries to work one out. Read Security Policy 4.1
  before designing anything that touches responder records.

### The products
| Product | What it does | Main users |
| --- | --- | --- |
| **Rook Dispatch** (mine, flagship) | Availability, proximity, who gets pinged for a callout, and whether they take it | Handlers (console, desktop only); responders (phone) |
| **Rook Supply** | Requisitions, maintenance, field failure reports | Handlers, quartermasters |
Both read and write the shared Responder Availability Record. Dispatch writes it and Supply reads it.

### The people (Dispatch team; 4.2 comments use these roles)
| Role in comments | Name | Location | Notes |
| --- | --- | --- | --- |
| Engineering manager | Marcus Oyelaran | Site Aleph | Runs Dispatch eng. Priya: "start here", straight talker, can pull rough numbers |
| Staff engineer | Wen Li | Berlin | Built the routing (who gets pinged). Only real source on how ranking works, since there's no doc. Was away 14–24 Aug |
| Product designer | Sofia Marino | Site Aleph | Console and phone app. Ran the September interviews |
| Support lead | Nadia Hoffmann | Berlin | Owns tickets. Hears handler pain first. Priya suggested a standing 15 min |
| Director of Product | Helen Achebe | Site Aleph | My director. Owns roadmap and commitments |
| Data analyst | Ravi Menon | Singapore | Owns the official weekly acceptance-rate numbers |
| (former PM) | Priya Raghunathan | — | Left 21 Aug. Marcus has her number |

### Vocabulary (Rook-specific meanings)
- **Responder**: takes callouts. Not an employee. In the system only as capability tags and availability.
- **Handler**: looks after a responder or a small group of them. Usually the person actually using the product.
- **Quartermaster**: owns equipment stock and approvals (Supply).
- **Cover identity**: a responder's public persona. Rook never maps it to a legal identity.
- **Callout**: a request to attend an incident, and the unit of work in Dispatch.
- **Ping**: one callout offered to one responder's phone. Outcomes: **taken**, **turned
  down**, or **missed** (the ping wait ran out). Turned down and missed are recorded separately,
  and both pass the callout on.
- **Ping wait**: how long a ping stays on the phone before it counts as missed. Set per release and the same for everyone.
- **Acceptance rate**: share of pings taken. This is the headline metric. **Time-to-accept**: median
  seconds from ping to taken.
- **Coverage gap**: no available responder had the required tags. This means nobody *could*
  go, which is different from low acceptance, where nobody *would*.
- **Routing priority**: the score that ranks responders. Inputs are proximity (travel time),
  availability, capability match, and recent acceptance history. Turning down or missing a ping lowers
  a responder's place for later callouts.
- **Capability tags**: flight, structural-entry, hazmat-tolerant, cold-weather, aquatic,
  crowd-management, de-escalation.
- **Mutual aid / shared cover**: responders covering for each other across areas. Not supported today. Q4 exploration.
- Supply terms: **requisition**, **field failure report**, **service interval**.

### Releases
- **4.0** (7 Apr 2026): new console navigation, responder profile redesign, routing override audit log.
- **4.1** (16 Jun): proximity uses a travel-time estimate, bulk callout, better phone push reliability.
- **4.2** (12 Aug): change to who gets pinged (proximity weighted up relative to recent
  acceptance history), ping wait cut from 90s to 60s, console filters persist, three defect fixes.

### Where things stand: 4.2 (facts from the page and the handoff, no conclusions)
- Shipped clean (Marcus). Since then fewer pings are taken and callout tickets
  are running about 3x normal (Nadia, 18 Aug). Two ticket themes, split about 2/3 to 1/3 (26 Aug):
  "phone never goes off anymore" and "gone before I could answer". Nadia linked
  the second theme to the 60s ping wait and said she couldn't explain the first. A handler emailed
  support directly, which almost never happens.
- Open question from Marcus (14 Aug), still unanswered on the page: was the routing change
  *meant* to apply to responders who've been turning jobs down, or did it "just fall out that way"? He said
  the config doesn't distinguish between them. Wen Li said she'd look after 24 Aug, and there is no follow-up on the page.
- Priya's view, in the handoff and the comments: it's mostly an August seasonal dip, two changes shipped at
  once, look at it properly in September, don't revert. This is her opinion. It hasn't been checked against data.
- Only "rough" numbers have been offered (by Marcus). Ravi's official weekly numbers don't appear in the thread.
- Marcus and Nadia agreed (28 Aug) to give the new PM a week, then regroup on 4.2. Nadia
  is holding a ticket breakdown.

### Where things stand: roadmap and briefs
- The Q3 roadmap was last reviewed 30 Jun and still lists Priya as owner of every item.
- Committed to 4.2: change to who gets pinged (shipped), ping timeout tuning (shipped as the
  90→60s cut), **Availability Confidence** (a confidence score next to stated availability), which is
  **not in the 4.2 release notes** but is still marked Committed.
- Committed to 4.3: requisition approval chains (Supply). Exploring for Q4: handler phone app, shared cover.
- Handoff asks: (1) talk to Helen about which items squeezed out of 4.2 are still Q3 commitments
  (that conversation never happened); (2) write the missing doc on how Dispatch decides who gets
  pinged; (3) expect filter-persistence tickets, which Priya called cosmetic noise.
- Briefs vs. reality:
  - *Bulk Callout* (Jan): says nobody has picked it up yet, but it shipped in 4.1.
  - *Routing Override Audit Log* (Mar): says it's ready to build, but it shipped in 4.0.
  - *Handler Phone App* (8 Sep): owned by Sofia, exploring, not staffed, scope limited to
    notifications, status view and one-tap contact. The roadmap still names Priya as owner.
  - *Requisition Approval Chains* (Jul, Supply team): the core ask is a 2nd approval over $2,000,
    with a lot of scope creep tacked on and phasing TBD.

### Repo pointers
- `00-rook/code/dispatch-routing/`: routing code (routing, offer, availability, history, config) + CHANGELOG.
- Module folders `01-`–`06-` each have a `prompts.md`. Briefs as text are in `06-sidekicks/briefs/`.

- The 4.2 comment thread and Priya's handoff mattered most. The thread ends 28 Aug with no follow-up, so it's unknown whether the planned regroup happened or the problems are still live (today is Dec 2026).
- Suggested first conversations: Marcus + Wen Li (routing question, how ranking works), Nadia + Ravi (ticket trend, official acceptance numbers), Helen (which roadmap items are still committed).
- Still open: Marcus's routing question, official acceptance numbers, Availability Confidence status, an owner for the stale roadmap.
- Repo is Public. Work is saved on `main`.
- Module 2: the only customer interviews are 4 handler calls (Sofia, 2–5 Sep 2026) in rook-wiki → Research → Customer interviews. They were console research; the 4.2 problems came up unprompted.
- Interview finding (Lab A): callouts go to someone else before responders can answer (Aunt Dot, Mr. Ambrose, Halloran), and some responders get almost no callouts while others get too many (Aunt Dot, Kip).
- Ping data (rook-database, 29 Jun–6 Sep) backs this up: missed pings rose for all 16 responders (2.3% → 18.0% after 12 Aug); 4 responders went from ~12 to 0–1 pings/week (Vesper, Meteor Mite, Farlight, The Undertow) while 10 got busier; total pings stayed flat (~170/week). Unofficial acceptance 76.6% → 64.0%, not Ravi's numbers.
- Before 4.2, those 4 quiet responders' turn-down rates (15–29%) were in the same range as everyone else's. Why they were ranked down is still unknown (Marcus's question for Wen Li).
- Lab B (rook-database `support_tickets`, 155 tickets, 29 Jun–7 Sep): volume ~7.6/week before 12 Aug → ~27.7/week after (~3.6x); 83 of 107 post-4.2 tickets still open, none with a reply on file.
- Ticket themes after 4.2: "gone before he could answer" 15 tickets / 11 responders; "phone gone quiet" 30 tickets / 4 responders (Farlight, The Undertow near zero; Corporal Ashgrove, Halfmoon down ~25–35%), handlers say availability and tags are set correctly. Neither theme appears before 12 Aug.
- Filter persistence (4.2): welcomed, but resets without warning and is saved per computer not per person (14 tickets). The three 4.2 defect fixes produced no repeat tickets.
- Lab C (interviews vs tickets): same two problems, mostly independent sources (only Mr. Ambrose in both). Combined: pings move on too fast for at least 13 responders; 6 responders gone quiet. Overload (The Gale) only in interviews. Cause of the quiet responders still unknown (needs Wen Li).
- Lab C: on every 4.2 topic the interviews and tickets agree. Discrepancies: tickets show "gone quiet" as bigger (30 vs 15 tickets, matches Nadia's 2/3 : 1/3); interviews alone caught overload; Mr. Ambrose's incident is dated 12 Aug in ticket #3051 but "two weeks ago" (~19 Aug) in his interview (Captain Vantage missed pings on both dates).
- Handlers' own ping counts in 16 "gone quiet" tickets match rook-database within 1–2 pings, so ticket numbers are reliable.
- Source of truth used: tickets for how widespread, interviews for overload and customer experience, ping data to settle disagreements.
- Vesper, Meteor Mite, The Gale and Sgt. Bulwark have no tickets, so ticket counts undercount. Still needed: responders' own voice, Rook's replies to 83 open tickets, Ravi's official numbers, anything after 7 Sep, and the cause (Wen Li).
- Module 3 (rook-database `pings`, `support_tickets`): the number to defend is missed pings 2.3% → 18.0% for all 16 responders, with total pings flat (~170/week). Don't lead with acceptance (76.6% → 64.0%) until Ravi confirms it.
- Pings back up the tickets: both themes start the week of 12 Aug, and 15 of 15 handler day counts ("not gone off in 6 days") match the ping log exactly. Tickets undercount (no tickets for Vesper, Meteor Mite, or any responder who got busier).
- Three patterns after 4.2, not two: Lost (Vesper, Farlight, The Undertow, Meteor Mite, ~12 → 0–1 pings/week), Dipped (Corporal Ashgrove, Halfmoon, −27–30%), Gained (the other 10; The Gale +62%, Sgt. Falkirk +60%).
- Before 4.2 Vesper had a better record than The Gale (81% taken vs 78%). The 4 Lost responders each missed 4–5 pings in 12–16 Aug; nobody else missed more than 3.
- Opinion, not confirmed: misses under the 60s ping wait lowered routing priority and caused a spiral. It doesn't explain the Dipped two (only 1–2 early misses) or The Drift (40% early misses, still gained). Questions for Wen Li: do misses count against priority, and what ranked down Corporal Ashgrove and Halfmoon?
- The responder I picked: Vesper
- Module 4 (code in `00-rook/code/dispatch-routing/`): routing priority = 0.60 proximity + 0.25 recent acceptance + 0.15 capability (4.2; was 0.45/0.40/0.15). Recent acceptance score: +0.08 taken, −0.12 turned down OR missed (same penalty), clamped 0–1, never recovers over time (2019 TODO in `history.py`).
- Replaying the ping log through those rules: the Lost four (Vesper, Farlight, The Undertow, Meteor Mite) go from 0.84–1.00 on 12 Aug to 0.00; everyone else recovers (lowest end 0.72). Our rebuild, not Rook's stored scores. Starting value doesn't change the result.
- 4.2 release notes: proximity change was "long requested by responders who cover wide areas". Answer to Marcus: most likely fell out that way, not a decision; trigger is the old miss = turn-down rule plus the 60s ping wait. Wen Li to confirm.
- Dipped two (Corporal Ashgrove, Halfmoon) only partly explained (scores dipped to ~0.6 and recovered); proximity weight (H3) may matter, travel times not in data.
- Stakeholder file `04-x-ray-vision/release-4.2-hypotheses.md` (on main): H1 60s ping wait too short (strong), H2 miss spiral (strong for Lost four), H3 proximity weighted up (medium), H4 seasonal dip (weak).
- Module 5: Helen's request (`05-super-speed/director-request.txt`): engineering says the fix is a quick number change, but she wants to see what we'd build from the point of view of the person it happens to, as a one-pager plus something clickable, before anyone touches the code.
- Brief `05-super-speed/brief.md` (for Vesper, for Helen's decision). Must-haves: #1 a missed ping costs much less than a turn-down (or nothing), #2 scores drift back toward 0.50 over time while available, #3 one-off reset at launch for the 4 stuck responders. Nice to have (later): "show the drop" notice to the responder's phone and the handler console.
- Brief leaves out: changing the 60s ping wait (needs Ravi's time-to-accept data), proximity weighting/overload, the Dipped two, handler phone app, shared cover, Availability Confidence. Success: the Lost four back near ~12 pings/week within 2 weeks, no available responder at score 0, no new "phone gone quiet" tickets.
- Prototype `05-super-speed/prototype.html`: phone view of Vesper, Today (4.2) vs With the fix, step-through story plus try-it buttons. Fix values (−0.02 per miss, +0.05/day recovery, reset to 0.50) are illustrative; Wen Li and Marcus must agree the real ones.
- Decision asked of Helen: approve must-haves #1–3 for the next release; nice-to-have and the ping-wait question are separate follow-ups.
- Prototype review (Dec 2026): simulated review by 5 responder + handler pairs (responders on Sonnet, handlers on Haiku, Opus moderating); both groups signed off on 7 must-fixes after 3 rounds. All 7 are now in `05-super-speed/prototype.html` (number bugs fixed, "what this fix does not do" + "who this covers" panels, illustrative tags, launch-day notice, console always visible). Placeholders still open: owner for the Dipped two's next step, and the named support contact.
- Precondition before customers see anything: replies to the 83 open tickets (Farlight, Meteor Mite told what happened).
- Glossary (4 Aug) already says missing a ping lowers the recent-acceptance part of routing priority, so "miss = no" is documented. The brief's "Wen flagged this in 2019" isn't supported: `history.py`'s TODO(2019) names nobody and argues for keeping it. Fixed in the brief (Dec 2026): it now quotes the TODO instead.
- Module 6: built `/case-builder` (orchestrator + 7 stage skills, idea to artifact with gates) and `review-checklist` (8 checks). Monday scheduled task (8:40 Singapore time) writes `06-sidekicks/monday-run.md`; first automatic run 21 Dec, not yet confirmed that it can reach rook-wiki/rook-database or push to main.
- Brief review: all 4 briefs in `06-sidekicks/briefs/` need sending back. Bulk Callout (shipped 4.1) and the Audit Log (shipped 4.0) only need archiving. Requisition Approval Chains (Committed for 4.3) is contradicted by Halloran's interview and 4 tickets (approvals too slow, priority field ignored). The Handler Phone App brief has no decision asked. Roadmap still names Priya as owner of every item.
- Vesper's own pre-4.2 level was about 14 pings/week (13–15, rook-database); the Lost four average about 12. Brief, prototype and Module 3 now all use these numbers.
- `final-presentation.html` (7 slides, dark, on main) holds a built-in copy of the prototype so slide 6 works when the deck is opened alone. If `prototype.html` changes, re-sync the deck.
- Course check (16 Dec 2026): all Modules 1–6 deliverables are complete on main (prompts, every "What I found" line, brief, prototype, review-checklist skill, monday-run.md, final-presentation.html); repo is Public. Only open item: confirm the Monday scheduled task's first automatic run (21 Dec).
