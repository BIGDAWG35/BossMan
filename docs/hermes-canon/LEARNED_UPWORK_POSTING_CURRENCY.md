# LEARNED: Upwork Posting Currency — Read `datePosted`, Not the Relative Label

**Date:** 2026-11-06 · **Card:** `t_8cc85686` (Consulting Income 03) · **Status:** LEARNED — reuse on every Upwork research run
**Scope:** Upwork job-search research, posting-currency filtering, ranking, proposal prep.

---

## The rule

**A posting's age is the `datePosted` field in the page's own JSON-LD metadata. The visible
"Posted N days ago" label is a bucket, not a date — never filter on it.**

---

## The evidence (2026-11-06, two real cases)

Both postings below rendered as **"Posted last week"** on the page. Both were being treated as
current under a ≤7-day rule. Both were actually outside the window:

| Posting | Visible label | Actual `datePosted` | Actual age | Verdict |
|---|---|---|---|---|
| Senior Business Analyst (Consultant) `~022115461599063348` | "Posted last week" | `2026-10-28T15:11:52.373Z` | **9 days** | REJECTED — outside 7d |
| Part-Time Community Association Manager (Condo/HOA) `~022116273188984141387` | "Posted last week" | `2026-10-30T20:57:01.835Z` | **7 days + ~1.5 h** | REJECTED — outside 7d |

Using the label would have ranked a 9-day-old posting as current. The label also collapses
"last week" across a 7-day span, so a posting at 7 days + 1 hour and a posting at 6 days are
indistinguishable from it.

By contrast, label "3 days ago" resolved to `2026-11-03T16:12:12Z` and "6 days ago" to
`2026-11-01T01:56:34Z` — those agreed with the label, which is exactly why the labels are
plausible enough to be trusted by mistake.

---

**Read the client block from the agent-owned CDP browser, not from a server-side
text fetch.** A server-side `web_extract`/HTML fetch of the same page returned
`Member since Sep 28, 2025` / `Jul 29, 2023` / `Jul 26, 2021`, while the
agent-owned browser rendered the same three pages as `Sep 27, 2025` /
`Jul 28, 2023` / `Jul 25, 2021` — a one-day shift in all three, i.e. a
**timezone/edge-cache difference between the fetch origin and the rendered
page**, not a different fact. The CDP browser reading is the canonical one
because it is what a signed-in human sees. When a client-block date is
disputed between two tools, **re-read in the agent-owned browser and trust
that**, and record the disagreement rather than silently picking one.

## How to get the exact date

The Upwork posting page embeds JSON-LD. From the browser (agent-owned CDP profile), read the
rendered DOM and pull the field:

```python
html = js("document.documentElement.outerHTML") or ""
date_posted = re.findall(r'"datePosted"\s*:\s*"([^"]+)"', html)   # -> ['2026-11-03T16:12:12.488Z']
```

This works on the posting page itself, with no login, from the anonymous session.
Confirm the value belongs to the posting by checking the posting ID (`~02…`) also appears in
the same HTML.

**Fallback if `datePosted` is ever absent:** use the URL form
`…/freelance-jobs/apply/<Slug>_~<id>/` — the apply-path URLs carry a fully resolved slug and
render identically. Where the label and metadata disagree, **the metadata wins** and the
disagreement must be recorded.

---

## Procedure for a currency-filtered research run

1. Search with `&sort=recency` across several focused queries (see below).
2. Harvest candidates from the search result cards.
3. **Open each candidate's posting page** — never rank from search-snippet data.
4. Pull `datePosted` from page metadata. Compute age against the exact UTC check time.
5. Accept ≤7 days. Reject older, and record the exact `datePosted` and computed age.
6. Only then score, rank, and write a proposal.
7. Re-open the rank-1 posting once more immediately before finalizing, to confirm it is still
   OPEN and still shows the age you recorded.

### Two traps that cost real accuracy

- **"This job is a private listing"** — a posting can appear in search results and rank well,
  but resolve to a private listing on open (observed: *Part-Time Real Estate Operations Manager*,
  `~022114528246569678968`, a $50–75/hr Expert real-estate-operations role that would otherwise
  have ranked top-3). Always open before ranking.
- **"This job is no longer available"** — closed postings still render full text and budget.
  Check for the notice explicitly; do not assume a page that loads is open.

---

## Search queries that worked (22 queries, 2026-11-06)

Each was run as `https://www.upwork.com/nx/search/jobs/?q=<query>&sort=recency`.
57 unique postings harvested; the two highest-value finds came from **broad, non-vertical**
queries that a narrow property-management query set would have missed entirely:
`property management`, `real estate operations`, `process improvement consultant`,
`operations consultant small business`, `real estate admin operations`.

Vertical-specific queries that paid off: `property management consultant`,
`property management operations consultant`, `property management software implementation consultant`,
`rental operations consultant`, `property management reporting dashboard`,
`workflow documentation SOP`, `AI workflow automation real estate`,
`business process analyst documentation`, `maintenance work order triage property`,
`virtual assistant property management`, `landlord operations workflow automation`,
`real estate process documentation`, `lease abstraction workflow`,
`property management technology implementation`, `HOA community manager part time`,
`fair housing compliance property management`, `property operations workflow`.

**Lesson: do not over-narrow.** The strongest posting found (`~022118803532931254485`, a
$40–68/hr ops-consulting role posted 1 hour before the check, from a $9.8K-spend client) was
found by `operations consultant small business`, a query with no property-management terms in it.

---

## What is NOT observable anonymously

- **Connects cost** — not visible on any logged-out posting page. Upwork renders it only to a
  signed-in talent account. Record as `NOT VISIBLE`; never estimate it. It must be checked
  in a signed-in session before any submission.
- **Upwork account state** — profile rate, portfolio, Connects balance: UNKNOWN without a
  login. The `$85/hour` standard rate in the consulting offer sheet is a **historical** profile
  display (2026-10-22) and is not confirmed as the live rate. Say so in any proposal.
- Plain `curl` against Upwork search returns **HTTP 403** (bot filtering). Use the browser tool.

---

## Reuse pointers

- Canonical opportunity table: `/Users/bigdawg/Projects/consulting-income/OPPORTUNITIES_2026-11-06.md`
- Rank-1 tailored proposal (UNSENT): `/Users/bigdawg/Projects/consulting-income/UNSENT_PROPOSAL_workflow_optimization_maintenance_business.md`
- Offer/terms canon (read-only source): `~/.hermes/profiles/ops/closures/propertyops/sales/OFFER_SHEET.md`,
  `POSITIONING_BRIEF.md`, `PROPOSAL_TEMPLATE.md`
