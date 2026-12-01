# LEARNED — Upwork Profile Visibility Went Private (auto-hide by inactivity policy)

**Date:** 2026-12-01 · **Card:** `t_38c3c680` (Consulting Income 07 — REVIVE Upwork lane)
**Source:** live read, agent-owned Brave CDP profile (`:9222`), anonymous session, read-only.
**Supersedes:** `LEARNED_UPWORK_PROFILE_STATE.md` §"Canonical facts (verified, reusable)" — the
`$85.00/hr` public rate and the public portfolio item are **no longer publicly verifiable**.

---

## The finding

`https://www.upwork.com/freelancers/~01ed56d48e006aa3b7` now returns the Upwork
customer-only gate instead of the profile:

> "This freelancer's profile is only available to Upwork customers. Please login or sign up
> to view their profile."

Observed page state (2026-12-01, anonymous):

| Signal | Value |
|---|---|
| `<title>` | `Upwork Freelancer` |
| `og:title` / `og:description` | **absent** |
| `og:product:price:amount` / `og:product:price:currency` | **absent** (Nov 6 read: `85` / `USD`) |
| JSON-LD | **none** (Nov 6 read: JobPosting-shaped profile JSON-LD present) |
| `<meta name="robots">` | `noindex,nodir,noydir,noarchive` |
| `<link rel="canonical">` | `https://www.upwork.com/freelancers/~01ed56d48e006aa3b7` (correct) |
| Body length | 677 chars (gate notice + footer only) |

## This is NOT a platform-wide change — control-tested

Same browser session, same moment, two different freelancer profiles:

| Profile | Result |
|---|---|
| `~01ed56d48e006aa3b7` (Marcelo D.) | **GATED** — customer-only notice, no metadata, `noindex` |
| `~013d9b6d4cacfa5b77` (Gabriela S., control) | **PUBLIC** — full profile, `$30.00/hr`, title, JSS, work history rendered |

The control profile renders every field. Therefore the gate is **specific to Marcelo's
profile**, not an Upwork-wide block on anonymous profile reads. Upwork's job-search and
talent-search pages remain fully readable anonymously.

Also confirmed: the talent-search result cards still leak rates for *other* freelancers
(`$30/hr`, `$85/hr`, `$85/hr`, `$85/hr`, `$60/hr`, `$65/hr`, `$75/hr` …), so the search
surface itself is not gated — only this profile's detail page is.

## Cause — most consistent with Upwork's auto-private by inactivity

Upwork support: *"Upwork sets inactive freelancer profiles to private to maintain search
result relevance. This applies after two years of no earnings for established users or
**90 days of inactivity for new users**."* Source:
`support.upwork.com/hc/en-us/articles/115003975967-Why-was-my-profile-changed-to-private`

Upwork's own framing of the new-freelancer rule: *"New freelancers have a 90-day grace period
to build up a successful stream of work before their profile visibility is set to private…
you just won't appear in search results."* And: *"We'll notify you by email if we change your
profile visibility to private."*

**What an anonymous session can prove:** the profile is not publicly visible. **What it cannot
prove:** *why*. Two causes produce the identical anonymous render:

| Cause | How it would have happened | Distinguishable anonymously? |
|---|---|---|
| **A. Upwork auto-private by inactivity** | New freelancer, 90 days with no proposal and no earnings → Upwork flipped visibility automatically | No |
| **B. Manually set to Private / "Only Upwork users"** | Marcelo (or someone with the account) changed the visibility setting | No |

Cause A is the better fit: no agent action and no Marcelo action touched the profile (the
agent has no credential path and only ever read public pages), the profile was verified and
public on 2026-11-06, and no proposal was ever submitted — so the 90-day-new-freelancer
clock was running unopposed. **The account-creation date is not observable from the anonymous
session, so the 90-day count cannot be confirmed arithmetically** — treat "cause A" as the
supported hypothesis, not a verified fact.

**This distinction does not change the fix.** Both A and B are corrected by the same action:
*Find Work → avatar → Settings → Profile Settings → Visibility → Public*. Log out and back in
restores the previous setting in case A. Check Marcelo's Upwork email for Upwork's
"we changed your profile visibility" notice to confirm which cause applies.

Corroborating signal: the profile does **not appear in public talent search** for
`AI Operations Process Improvement Consultant`, `property operations consultant`, or
`Marcelo` (20 cards each, none is `~01ed56d48e006aa3b7`). Upwork's own doc: *"Your profile
won't appear in search results when clients search for freelancers."*

## What this breaks (and does not break)

**Broken — inbound discovery:**
- Clients browsing freelancer search cannot find him.
- The profile is `noindex` — dropped from Google/Bing. Any SEO value from the profile URL is gone.
- **The `$85.00/hr` public rate is no longer publicly verifiable.** Any claim citing it as
  "verified current on the public profile" must now be dated to 2026-11-06 or earlier.
- The published portfolio item ("AI-Powered Property Operations Triage System") is no longer
  publicly visible, so it cannot be linked as a work sample from a proposal.
- Profile-completeness signals a client sees before opening a proposal are degraded.

**Not broken:**
- **Proposals still work.** Upwork: *"they'll still see your profile if you submit a proposal
  or share your profile link with them."* A private profile still receives proposal responses
  — the client sees the profile from the proposal context.
- Job search and posting pages remain readable anonymously (verified today, 95 unique postings
  harvested).
- Nothing was lost, deleted, or corrupted. Visibility is a setting, not a deletion.

## The fix (owner action, ~30 seconds, zero cost)

Per Upwork support, **log out and back in** resets visibility to the previously chosen
setting. Or set it manually: *Find Work → avatar → Settings → Profile Settings → Profile
Visibility*. Choose **Public** (or "Only Upwork users" — still findable by clients, but not
indexed by Google).

**Alternative if Marcelo wants to stay hidden:** submit a proposal and share the profile link
directly; the client still sees it. Trade-off: no inbound discovery, no search-engine presence.
Also note Upwork's *Freelancer Plus* membership prevents auto-private from being applied.

**This requires Marcelo's own login.** The agent has no credential path
(`browser_vault` list is empty; the CDP profile holds only anonymous cookies), and per the
operating rules the agent never types, requests, or guesses a password or 2FA code.

## Operating rule going forward

> **Re-verify Upwork profile visibility before citing any public-profile fact.** A "private"
> profile and a "deleted" profile look identical from an anonymous reader. Always run the
> two-part check:
> 1. fetch the profile URL → is it the customer-only gate?
> 2. fetch a **control** freelancer profile in the same session → does it render publicly?
>
> Only if (1) is gated and (2) renders is the gate profile-specific. If both are gated, it
> is a platform-wide change. **Never record "profile not found" as "profile deleted"** — the
> gate is a visibility state, and the profile still exists.

## Artifacts

- Probe JSON: `~/.hermes/cache/scratch/upwork-revisit/account_state_probe.json`
- Control probe JSON: `~/.hermes/cache/scratch/upwork-revisit/control_probe.json`
- Talent-listing probe JSON: `~/.hermes/cache/scratch/upwork-revisit/talent_listing.json`
- Scripts: `~/.hermes/cache/scratch/upwork-revisit/{cdp,account_state,control_test,talent_check}.py`

## Related

- `LEARNED_UPWORK_PROFILE_STATE.md` — the 2026-11-06 baseline (rate $85/hr verified then).
  Read it as history, not as current state.
- `LEARNED_UPWORK_POSTING_CURRENCY.md` — `datePosted` is the only age signal; the visible
  "Posted N days ago" label is a bucket. Still valid, still required.
