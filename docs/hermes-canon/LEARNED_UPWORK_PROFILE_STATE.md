# LEARNED — Upwork public profile state (verified live)

> **⚠️ SUPERSEDED IN PART — 2026-12-01.** The profile
> `~01ed56d48e006aa3b7` now returns Upwork's customer-only gate: it is set to
> **PRIVATE** (Upwork auto-private by inactivity), so the `$85.00/hr` public rate and
> the published portfolio item are **no longer publicly verifiable**. A control
> freelancer profile still renders publicly in the same session, so the gate is
> profile-specific, not platform-wide. **Read the facts below as the 2026-11-06
> BASELINE (history), not as current state.** Current facts, the control test, the
> cause, and the 30-second owner fix are in
> **`LEARNED_UPWORK_PROFILE_VISIBILITY.md`** — read that file first.

**Owner:** bossman · **Card:** t_b190337e (Consulting Income 01) · **Verified:** 2026-11-06T22:20:43Z (14:20:43 PST)
**Source:** live HTTP GET on the public Upwork freelancer profile, agent-owned Brave CDP browser, read-only.
**Baseline as of:** 2026-11-06 (see supersession note above)

## Canonical facts (verified, reusable)

| Fact | Value |
|---|---|
| Public profile URL | `https://www.upwork.com/freelancers/~01ed56d48e006aa3b7` |
| Upwork internal user id | `2113377292493959753` |
| Display name | Marcelo D. |
| Identity badge | **Verified** |
| Profile title | AI Operations & Process Improvement Consultant |
| **Public hourly rate** | **$85.00/hr** (also `og:product:price:amount=85`, `og:product:price:currency=USD`) |
| **Portfolio** | **(1) item — "AI-Powered Property Operations Triage System"** (tags: Business Process Automation, Artificial Intelligence, +3) |
| Location | Orange, CA, USA |
| Availability | **Status: Offline** |
| Public skills (13) | Management Consulting; Business Process Management; Business Analysis; Process Improvement; Business Process Automation; Business Process Modeling; Operations Management Software; Strategic Planning; Market Research; Industry & Competitor Analysis; Artificial Intelligence; AI Consulting; Project Management (+ "Clear Communicator" badge) |

The October 22 2026 screenshots' two claims — **$85/hour** and a **published Property Operations Triage portfolio item** — are therefore **VERIFIED CURRENT on the public surface**, not merely historical. The portfolio item title is exactly "AI-Powered **Property Operations** Triage System"; "Property Operations Triage" is the shorthand for the same item.

## Correction

The parent sprint `t_10e5837c` recorded the rate as **"5/hr"**. Both the Oct 22 screenshots and the live public profile read **$85.00/hr**. Treat "5/hr" as a **transcription slip**; the live public rate is authoritative. Downstream Consulting Income artifacts repeating "5/hr" should be corrected.

## NOT VERIFIED — unauthenticated agent session

Absence is **not proven**; record these as unknown, never as zero/empty/absent.

- Connects balance
- Private/editable profile rate (the *public* rate above IS verified)
- Applications / active proposals
- Contracts
- Invoices
- Earnings / payments
- Job Success Score, client reviews, total spent

### Live probe results (2026-11-06)

| URL | Result |
|---|---|
| `/nx/plans/` | 302 → `/ab/account-security/login?redir=%2Fnx%2Fplans%2F` |
| `/nx/plans/connect/` | 302 → `/ab/account-security/login?redir=%2Fnx%2Fplans%2F` |
| `/ab/proposals/` | 302 → `/ab/account-security/login?redir=%2Fnx%2Fproposals%2F` |
| `/ab/contracts/` | 302 → `/ab/account-security/login?redir=%2Fab%2Fcontracts%2F` |
| `/ab/invoices/` | 404 — path retired by Upwork, **not** an auth signal |
| `/ab/payments/` | 404 — path retired by Upwork, **not** an auth signal |

## Operating rules

1. The agent-owned browser (`brave-cdp-profile`) carries **only anonymous Upwork cookies**. There is no credential path (`browser_vault` list = empty). Never type, request, or guess a password/2FA. Never point the browser tool at Marcelo's personal Chrome.
2. **Public Upwork surfaces are readable without auth** — profile pages under `/freelancers/~<id>`, job search under `/nx/search/jobs/?q=...`, and `/hire/...` category pages. Use these first.
3. Closure path for the authenticated subset is Marcelo-only: a manual Upwork login check supplying the facts, or an approved Upwork connector. There is no agent-side path.
4. The canonical citable URL for a public rate/portfolio claim is the profile URL above plus the verification timestamp.

## Artifacts

- Card attachments 113–116 on `t_b190337e`: `UPWORK_ACCOUNT_STATE_2026-11-06.md`, `upwork_profile_header.png`, `upwork_profile_rate_85.png`, `upwork_profile_portfolio_triage.png`
- Durable: `/Users/bigdawg/.hermes/kanban/boards/bossman/attachments/t_b190337e/`

## Related

- Offering definition for the portfolio item: `~/.hermes/profiles/ops/closures/propertyops/sales/POSITIONING_BRIEF.md`, `PRICING_TIERS.md` (synthetic demo only; human approval on every outbound; no automated housing eligibility/screening/pricing).
