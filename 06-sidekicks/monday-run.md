# Monday brief review

**Run:** 16 Dec 2026 (first run, by hand; later runs by the Monday scheduled task) · **Skill:** `review-checklist` · **Briefs:** `06-sidekicks/briefs/` (4)
**Sources checked:** rook-wiki Releases, Q3 roadmap (last reviewed 30 Jun), Team directory (updated 2 Sep), Glossary, Customer interviews (Halloran, Aunt Dot); rook-database `support_tickets`; `00-rook/code/dispatch-routing/CHANGELOG.md`. Security Policy 4.1 is not in rook-wiki.

Labels: **Fact** = confirmed by a source · **Opinion** = someone's view (reviewer's own calls marked "Opinion (reviewer)") · **Unknown** = not answered.

## Send back first

| Rank | Brief | Verdict | Blocking fails | Main reason | Top fix |
|---|---|---|---|---|---|
| 1 | Bulk Callout (12 Jan) | Send back | 4 | **Already shipped in 4.1** (16 Jun), but says "nobody's picked it up yet" | Archive it as shipped; write a short follow-up only if there's a post-launch question |
| 2 | Requisition Approval Chains (14 Jul) | Send back | 3 | Core ask **contradicted by customer evidence**, heavy scope creep, and **committed to 4.3**, a locked release | Re-base on the real complaint (approvals too slow, priority field ignored), cut scope, name an owner |
| 3 | Routing Override Audit Log (5 Mar) | Send back | 3 | **Already shipped in 4.0** (7 Apr), but says "ready to build"; no success measure | Archive it as shipped |
| 4 | Handler Phone App (8 Sep) | Send back | 2 | No decision maker or decision; success measure has no baseline or timeframe | Add "who decides what, by when"; set a baseline metric |

**By the skill's rule** (most blocking fails first): send back **Bulk Callout** first, because it describes shipped work as unstarted.
**Opinion (reviewer):** Requisition Approval Chains is the riskier one. It's committed to a locked release, and as written it would add a second approval step to a queue customers already say is too slow. Bulk Callout only needs archiving.

---

## 1. Bulk Callout (`bulk-callout.txt`, 12 Jan 2026, owner: none)

| # | Check | Result | Evidence | Fix |
|---|---|---|---|---|
| 1 | Decision & owner | **Fail** | "Flagging this for whoever picks it up next quarter… nobody's picked it up yet." No owner or decision maker | Name an owner, or archive |
| 2 | Still current | **Fail** | **Fact:** Releases, 4.1 (16 Jun 2026): "Bulk callout". CHANGELOG 4.1: "Bulk callout." | Mark as shipped in 4.1 |
| 3 | Evidence & labels | **Fail** | "Halloran mentioned it too, on the Supply side". Halloran's interview (5 Sep) doesn't mention it, and no ticket says a handler "just started calling people directly" | Cite a source, or remove the claim |
| 4 | Scope & success | **Fail** | Scope is clear (same job, several people). Success: "we don't have a clean baseline" and no timeframe | Baseline plus a dated target |
| 5 | Customer point of view | Pass | Written from the handler's side during multi-responder incidents | — |
| 6 | Confidentiality | Pass | No identity data | — |
| 7 | Rook terms | Pass | "accept/decline" is close to taken / turned down | Use "taken / turned down" (minor) |
| 8 | One page | Pass | Short | — |

**Verdict: Send back.** **Top fix:** archive it as shipped in 4.1.

## 2. Requisition Approval Chains (`requisition-approval-chains.txt`, 14 Jul 2026, owner: "Rook Supply team")

| # | Check | Result | Evidence | Fix |
|---|---|---|---|---|
| 1 | Decision & owner | **Fail** | Owner is "the Rook Supply team" (no person). Q3 roadmap owner: **Priya, who left 21 Aug**. No decision maker or decision asked | Name a person as owner, plus the decision maker (changes to committed work go "through Product": Helen) |
| 2 | Still current | Can't tell | Roadmap: Committed, target 4.3, last reviewed 30 Jun. Releases lists nothing after 4.2, so whether 4.3 has shipped is **Unknown** | Confirm 4.3 status with Helen |
| 3 | Evidence & labels | **Fail** | "Halloran's asked more than once for a second set of eyes." **Fact:** Halloran's interview says the opposite: a requisition "sat waiting on a quartermaster signature for eleven days", "one queue… doesn't matter if it's laces or plate". **Fact:** tickets #3025, #3071, #3082, #3136 complain about slow approvals and a priority field that does nothing. No source asks for a second approval | Re-base the problem on slow approvals and priority |
| 4 | Scope & success | **Fail** | "That's the whole ask. And while we're building… also" routing around approvers, a dashboard for all three sites, handler status view, replacing the spreadsheet. Phasing "TBD". Success ("zero >$2,000 ship without a second sign-off") is true by construction once the feature exists | Cut to one ask; give a success measure tied to the real complaint (e.g. time to approval) |
| 5 | Customer point of view | Fail | Cites Halloran, but misstates what he said | Quote him accurately |
| 6 | Confidentiality | Pass | No identity data | — |
| 7 | Rook terms | Pass | requisition, quartermaster, handler used correctly | — |
| 8 | One page | Pass | Short | — |

**Verdict: Send back.** **Top fix:** the evidence points the opposite way. Customers want faster approvals, not a second step.

## 3. Routing Override Audit Log (`routing-override-audit-log.txt`, 5 Mar 2026, owner: engineering manager's team)

| # | Check | Result | Evidence | Fix |
|---|---|---|---|---|
| 1 | Decision & owner | **Fail** | The builder is named (engineering manager's team) but there's no decision maker or decision | Moot if archived |
| 2 | Still current | **Fail** | **Fact:** Releases, 4.0 (7 Apr 2026): "Audit log for routing overrides." But the brief says "Small, contained, ready to build" | Mark as shipped in 4.0 |
| 3 | Evidence & labels | Can't tell | "The support lead's team has hit this more than once". No override tickets in `support_tickets` (29 Jun to 7 Sep), but that period is after it shipped | Cite the earlier tickets |
| 4 | Scope & success | **Fail** | Scope is tight (overrides only). **No success measure** | Add one if it's ever revisited |
| 5 | Customer point of view | Pass | Support's and handlers' complaint about a responder who was passed over | — |
| 6 | Confidentiality | Pass | Logs handler actions, not identities | — |
| 7 | Rook terms | Pass | "routing", "recommended responder" | — |
| 8 | One page | Pass | Short | — |

**Verdict: Send back.** **Top fix:** archive it as shipped in 4.0.

## 4. Handler Phone App (`handler-phone-app.txt`, 8 Sep 2026, owner: product designer)

| # | Check | Result | Evidence | Fix |
|---|---|---|---|---|
| 1 | Decision & owner | **Fail** | Owner: the product designer (Sofia Marino, in the Team directory). **But** the Q3 roadmap still lists **Priya** as owner. No decision maker or decision asked | Name what Helen should approve (e.g. "staff a Q4 exploration") and update the roadmap owner |
| 2 | Still current | Pass | Roadmap: Exploring, Q4; brief: "exploring for Q4… not yet staffed" | — |
| 3 | Evidence & labels | Pass | **Fact:** the Aunt Dot quote is exact (interview, 3 Sep) | **Opinion (reviewer):** her quote supports notifications, not "one-tap contact"; add evidence for that or drop it |
| 4 | Scope & success | **Fail** | Scope is clear (3 features; mirroring the console is a separate project). Success: "No baseline number yet", no timeframe | Set a baseline now, plus a dated target |
| 5 | Customer point of view | Pass | Built around a real handler (Aunt Dot) | — |
| 6 | Confidentiality | Can't tell | "One-tap contact… call or message" may need responder contact details on a phone. Security Policy 4.1 is not in rook-wiki | Check with Security Policy 4.1 before design |
| 7 | Rook terms | Pass | — | — |
| 8 | One page | Pass | Short | — |

**Verdict: Send back** (lightest fixes of the four). **Top fix:** add the decision asked and a baselined success measure.
**Opinion (reviewer):** Aunt Dot's quote comes from the 4.2 "gone before he could answer" problem. A handler app would tell her sooner, but it wouldn't stop the ping moving on.

## Cross-brief findings
- **Fact:** the Q3 roadmap (last reviewed 30 Jun) still lists **Priya** as owner of every item, and she left 21 Aug. Every brief that touches the roadmap inherits a stale owner.
- **Fact:** 2 of 4 briefs describe work that shipped months ago. The Product briefs page has no "shipped" status.
