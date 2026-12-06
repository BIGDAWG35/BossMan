# LEARNED_RESEARCH_TOOL_ROUTING — Research Tool Routing Policy

> **Status: APPROVED / ACTIVE — v1.3**
> Approved by Marcelo via Perplexity Computer job `pc-research-tools-20261204-b`, 2026-12-04 15:21 PT
> (an amendment to job `pc-research-tools-20261204-a`; same parent card `t_04edce44`).
> Extended by Marcelo via Perplexity Computer jobs `pc-research-tools-20261204-c1..c5`, 2026-12-04 19:22 PT
> (the finish series — repair the existing lanes, reconcile model config, promote only what PASSES).
> Effective date: **2026-12-04**.
> **Promoted route: Perplexity Search — app lane ONLY.** Every other route in § 3 stays out of
> automatic routing and is labelled FAIL / NOT TESTED / UNAVAILABLE. Gate: § 12. Runbook: § 13.
> Post-approval acceptance: § 16. Rollback reference: § 17.
> **v1.1 note:** § 16 (acceptance ledger) and § 17 (rollback reference) are now written. v1.0's header
> and § 12 asserted both were "MET — § 16" while the file stopped at § 15 — that was a broken
> cross-reference, now closed. The promoted route is **unchanged**; § 16 records the post-approval
> live retest honestly, including the run that **failed**.
> **v1.2 note:** adds **§ 19 — Hark + Muse ESCALATION-ONLY lane**. Hark and Muse are **not**
> promoted routes and are **not** first-line routes: the promoted route and every sub-agent's normal
> web/Search tools come first, and Hark/Muse are used **only** when those fail to produce the needed
> information (with the reason logged). § 19 does not change the promoted route, the CDP exclusion
> (§ 6.7), the F5 decision, the § 16 ledger, or the § 17 rollback reference.
> **v1.3 note:** reconciles the `hark-research` runbook with § 19 and closes **both** § 19.7 open
> items. The runbook's own status line now reads **ESCALATION-ONLY (policy v1.2 § 19)** — normal
> web/Search tools first, escalate to Hark only on a logged failure, owner root/default BossMan —
> instead of the old "EVALUATION-ONLY. Not a primary route. Not production routing." The route
> status itself is **unchanged**: Hark is still **NOT PROMOTED** and stays out of automatic routing
> (§ 4.2, § 5, § 11). The runbook is now installed in the **`bossman` profile** *and* the **root
> `api_server` skill registry** (`~/.hermes/skills/research/hark-research/SKILL.md`), with both
> canon mirrors byte-identical — all copies at md5 **`4c3c776eb24c7c71927ee008d2b66f1f`**. The
> canon-attested md5 `47ccab101f3489dc94fd33bad2ef0020` was stale (it never matched the file on
> disk). § 19.7 item 1 (md5 drift) and item 2 (root-registry exposure) are **CLOSED** — § 19.9.

| Field | Value |
|---|---|
| Version | **1.3** |
| Status | **APPROVED / ACTIVE** (promoted route unchanged; acceptance ledger open — see § 16) |
| Effective date | **2026-12-04** |
| Approval reference | **Marcelo via Perplexity Computer job pc-research-tools-20261204-b, 2026-12-04 15:21 PT** (promotion) · **jobs pc-research-tools-20261204-c1..c5, 2026-12-04 19:22 PT** (finish series) · **job pc-sv-routing-20261206-002, 2026-12-06 06:39 PT** (v1.2 — Hark + Muse escalation-only lane, § 19) · **job pc-sv-openitems-20261206-003a, 2026-12-06 07:58 PT** (v1.3 — Hark runbook escalation-only status line, md5 reconciliation, § 19.7 closure) |
| Promoted scope | **Perplexity Search — app lane only** (`ask-perplexity --lane app`). All other evaluated routes are excluded and labelled. |
| Excluded scope | Authority, permissions, spending, paid-model routing, model defaults, escalation, the Computer intake bridge, and any new cron / LaunchAgent / service / port / package / paid tool — **unchanged by this promotion**. |
| Owner | BossMan (`profile: bossman`) |
| Precedence | **Below** `~/.hermes/SOUL.md`, `~/.hermes/knowledge/ROUTING-RULES.md`, `~/.hermes/knowledge/PERPLEXITY_FIRST_RULE.md`, `~/.hermes/knowledge/LEARNED_V3_PAID_MODEL_ROUTING.md`, `~/.hermes/knowledge/LEARNED_V3_MODEL_STACK.md`. It **references** them; it never restates or overrides their rules. |
| Test date | 2026-12-04 |
| Test environment | macOS 27.2.1, Hermes Agent v0.23.5 (stable, `a428f5344f77`), cua-driver v0.22.2 (daemon), Perplexity.app 26.44.0, Muse.app 15.0, Hark.app 0.1.26 |
| Evidence package | `~/.hermes/artifacts/pc-research-tools-20261204-a/` (evaluation) · `-c1/` `-c2/` `-c3/` `-c4/` `-c5/` (finish series) |
| Snapshots / rollback | `~/.hermes/backups/pc-research-tools-20261204-a/` · `~/.hermes/artifacts/pc-research-tools-20261204-c4/snapshots/` — see § 17 |

---

## 1. Scope of this policy

This policy governs **which research TOOL** an agent reaches for, and **what it may
claim** about that tool's output. It is deliberately narrow.

It does **not** govern:

- which **model** answers (that is `LEARNED_V3_MODEL_STACK.md` + `LEARNED_V3_PAID_MODEL_ROUTING.md`);
- which **lane / authority** an agent holds (that is `ROUTING-RULES.md` + `SOUL.md`);
- **safety**, **approval**, or **escalation** policy (`SOUL.md` § Governance V3);
- the **Perplexity-first resolution order** (`PERPLEXITY_FIRST_RULE.md`) — unchanged.

---

## 2. Separation of concerns (five axes, never mixed)

| Axis | Owner document | Question it answers |
|---|---|---|
| **Authority** | `ROUTING-RULES.md`, `SOUL.md` | *Who is allowed to decide/act?* |
| **Lane** | `ROUTING-RULES.md` § 4 | *Which sub-agent lane runs the work?* |
| **Model** | `LEARNED_V3_MODEL_STACK.md`, `LEARNED_V3_PAID_MODEL_ROUTING.md` | *Which model answers, and may we spend on it?* |
| **Research tool** | **this document** | *Which external tool produces the evidence?* |
| **Skill** | `~/.hermes/skills/<name>/SKILL.md` | *What is the exact procedure for using that tool?* |

A tool choice never implies authority, a model default, or a spend decision.

---

## 3. Tool register (evaluated 2026-12-04)

| Tool | Bundle ID | Publisher (Team ID) | Version | Mechanism | Access | Verdict |
|---|---|---|---|---|---|---|
| **Perplexity Search** | `ai.perplexity.macv3` | Perplexity AI Inc. (`7S8W4W365S`) | 26.44.0 (163) | **UI automation** via `cua-driver` AX tree on the installed app (Copy-button → clipboard read). The Brave **CDP fallback is FAILED** — it returns the empty-state placeholder as a false success (§ 5, § 6.7) | Existing signed-in app session | **ADOPT (primary, app lane only)** — PASS |
| **Hark** | `com.harklabs.hark.mac` | Hark Labs Inc (`QRQ2SYQCTN`) | 0.1.26 | **UI automation** via `cua-driver` AX tree; **and** the desktop app's own authenticated HTTP API (`/api/messages/send`, `/api/messages/history`) | Existing signed-in app session | **NOT PROMOTED — evaluation-only.** The GUI harvest truncates at 3,043 chars (§ 6.1); the API **retrieval** path returns the complete 4,393-char answer, and the API **submit** path was proven end-to-end on 2026-12-05 (matched Lisbon brief, 4,544-char answer). Out of automatic routing (§ 5, § 11, § 13) |
| **Muse** | `com.meta.endo` | Meta Platforms, Inc. (`V9WTTPBFK9`) | 15.0 (1129989343) | **UI automation** via `cua-driver` | Existing signed-in app session | **REJECT for automation (this round)** — submit did not land; see § 6.3 |

**None of these is an API.** All three are driven by GUI automation against a
signed-in desktop app. Every claim in this document is scoped to *that* mechanism.

---

## 4. Per-tool profiles

### 4.1 Perplexity Search — PRIMARY research/advice tool

**Claimed vs verified**

| Capability | Claimed by vendor | **Verified 2026-12-04** |
|---|---|---|
| Answer a current technical question | Yes | ✅ PASS — Node.js LTS v26.14.0, EOL 2029-04-30 |
| Return original source links | Yes | ✅ 16 numbered source links returned, incl. `nodejs.org/en/download` and `raw.githubusercontent.com/nodejs/Release/main/schedule.json` |
| Support a follow-up analysis built on the retrieved answer | Yes | ⚠️ **NOT ACHIEVED** — the follow-up submit failed (`question never appeared in thread (submit failed)`, 64 082 ms). The S1 *answer + source links* leg is PASS; the *follow-up* leg is NOT TESTED. Treat the follow-up as unproven until a retry succeeds (§ 5, S1-FU) |
| Be an API | "Ask anything" | ❌ **NOT AN API** — UI automation on `ai.perplexity.macv3`; the answer text is hidden from the AX tree and must be recovered via the answer's **Copy** button → system clipboard |
| Answer in Computer/orchestrator mode | — | ⛔ **Never** — burns Computer credits and posts into a Computer thread. `ask-perplexity` refuses to submit in that mode, and that guard **must not be weakened**. |

**When to use**
- Current factual/technical/external unknowns (the `PERPLEXITY_FIRST_RULE.md` order applies — this doc does not change it).
- Questions with an objective, checkable right answer.

**When NOT to use**
- First-hand social/travel discovery where the source must be the original post. The promoted route is general search only; § 4.2 records the evaluation-only alternative and why it was **not** promoted.
- Anything requiring a guaranteed-complete extraction of a long answer (§ 6.1).
- As a substitute for reading a source directly.

**Access mechanism**
- `~/.hermes/bin/ask-perplexity` — the **only** sanctioned entry point.
- Lanes: `app` (installed app, default first) then `cdp` (Brave bot profile, `:9222`).
  - **Use `--lane app`.** The `cdp` lane currently **fails closed into a false positive**: it
    returns the Composer empty state (`"What do you want to know?… Ask anything…"`) with
    `ok:true` / `partial:true`, because `cdp_client.js` still queries `#ask-input` while the
    live composer is a `contenteditable` div. Never treat a `cdp` result as an answer (§ 6.7).
  - The default lane order is `app,cdp` (`PPLX_LANES` overrides it) — the code default was
    already corrected to app-first on 2026-10-01; only the module docstring still says
    `cdp,app`. That docstring drift is **logged, not fixed**, per the brief.
- Concurrency: global mkdir lock `~/.hermes/run/pplx-bridge.lock`.
- **Do not** add a new route, a paid API key, or a second driver for Perplexity.

**Submission / completion detection**
- Submit: click prompt box → write clipboard → **real `cmd+V`** → `Return`.
  (`AXSetAttribute` typing does not fire the web view's React state — it silently no-ops.)
- Complete: a **Copy** button appears on the answer (baseline count +1, stable for 2 consecutive polls) → click it → read clipboard.

**Retrieval / artifact location**
- `~/.hermes/artifacts/<job-id>/` — one JSON result + one Markdown answer per submission.
- The result JSON **must** record: `lane`, `ok`, `partial`, `elapsed_ms`, `tried[]` (per-lane ok/reason/ms), and the full `text`.

**Source & date rules**
- Always persist the raw source-link list in the artifact; never paraphrase a citation into existence.
- A date asserted by the model is a **claim**, not a fact — cite the page that carries it.

**Timeouts / retries**
- Per-lane timeout 120 s default (`--timeout`), 2 lanes ⇒ ≤ 240 s worst case.
- **Max 2 retries per job**, and a retry must not silently duplicate work.

**Free limits**
- Free signed-in app allowance. No top-ups, no paid keys, no trials (not authorised).

**Failure classes**
`no Perplexity window` · `Perplexity.app did not start` · `prompt box not found in AX tree` ·
`app_in_computer_mode` (refusal, not a failure) · `question never appeared in thread (submit failed)` ·
`no answer Copy button within Ns` · `clipboard empty after Copy` · `bridge busy >180s` ·
`cua daemon not running` · `login_wall` (CDP lane only) ·
`cdp_composer_placeholder` (**CDP lane only** — a false success, not an answer; § 6.7).

**Alternatives** — the **app lane** is the only working Perplexity route today. If it fails:
retry the app lane within the bounded budget → read the vendor's own documentation directly →
escalate internally. **Do not** fall back to the CDP lane for an answer (§ 6.7).

**Unsupported ops** — posting, messaging, booking, buying, changing settings, Computer-mode submission, any paid API.

---

### 4.2 Hark — EVALUATION-ONLY, NOT PROMOTED (FAIL for full acceptance)

> **v1.3 note — "EVALUATION-ONLY" here means *route status*, not the runbook's status line.** Hark is
> still **NOT PROMOTED** and out of automatic routing. Its **runbook** now carries the § 19 use-path
> status line ("ESCALATION-ONLY (policy v1.2 § 19)") — see § 13 and § 19.9. The two are not in
> conflict: *evaluation-only* = never automatic, *escalation-only* = how a human-driven escalation
> is gated. The v1.2 § 18 wording ("evaluation-only, manual, never automatic") is **reconciled, not
> rewritten** (§ 19.8).

**Promoted scope: none.** Hark is **not** in automatic routing. The authoritative job `-a` final
report records "Hark: FAIL for full acceptance, with positive capability evidence": the tagged
brief was submitted and an answer was generated, but the completion detector classified
"Reading a page" as complete and AX virtualization capped harvesting at 3,043 characters. The
persisted artifact ends at entry 3 and carries two explicit URLs — that is the **GUI harvest**
artefact, and it is **not** a property of Hark.

**Reconciled 2026-12-05 (independent QA check + close-out):** the same account, driven over Hark's
own API, returns the **complete** answer. The API **retrieval** path
(`GET /api/messages/history`) returned the full 4,393-character answer for the `-a` **GUI**
submission; the API **submit** path (`POST /api/messages/send`) was proven on 2026-12-05 when the
matched Lisbon brief was submitted end-to-end (one submission, HTTP 200, complete 4,544-character
answer with five enumerated posts and their URLs). The four-post result is therefore **fully
evidenced** — the earlier "not fully evidenced" wording described the GUI harvest, not the route.
The route nonetheless **stays NOT PROMOTED**: promotion is a § 12 decision that has not been taken.
Manual use by Marcelo is a different thing and is out of scope here.

**Claimed vs verified**

| Capability | Claimed | **Verified 2026-12-04** |
|---|---|---|
| Accept a chat message and act on it | Yes | ✅ — the tagged brief was accepted and answered |
| Return first-hand social findings with URLs, creators, dates, and inspection detail | Yes | ✅ — 2 posts fully described (Trip.com Moments `…153127641`; Instagram `/p/DdJnlRbNkEv`) with creator, date, claim, "what I inspected", and "still to verify" sections |
| Say what it could NOT verify | — | ✅ **excellent behaviour**: it explicitly reported "I could only verify four posts… Instagram blocked me at the login wall, so those entries rest on search snippets, and I've marked that on each one" |
| Be an API | — | ❌ **NOT AN API** — UI automation on `com.harklabs.hark.mac` |
| Deliver a complete answer in one read | — | ⚠️ **NO** — see § 6.1 (AX viewport truncation) |

**When to use**
- Social/travel/interactive-site discovery where first-hand source attribution matters.
- As a **second opinion** alongside Perplexity, not as the sole source.

**When NOT to use**
- As the only source for a claim (the brief allowed login-walled snippets to underpin an entry).
- For anything requiring guaranteed-complete extraction.

**Access mechanism** — `cua-driver` AX tree on `com.harklabs.hark.mac`; signed-in session.
**Submission** — the composer **is** an `AXTextArea` labelled `Message input`; `type_text` with
`delivery_mode: foreground` lands (clipboard paste and `set_value` do **not** register in this
WKWebView-backed input). **Send with `Return`.**
**Completion detection** — the tagged request appears in AX text **and** a >60-char reply follows it.
**Artifact location** — `~/.hermes/artifacts/<job-id>/hark_answer.md` + `hark_answer.json`.
**Source & date rules** — each entry must carry platform + original URL + creator + date-or-"date
unavailable" + what was actually inspected + what still needs independent verification. Posts that
rest on a **search snippet** must be labelled as such; never present a snippet as a read post.
**Timeouts / retries** — submit → poll ≤ 420 s, poll every 5 s. **Max 2 retries.**
**Free limits** — free signed-in allowance; `rate limit` / `usage limit` / `upgrade to pro` ⇒ **UNAVAILABLE**.
**Failure classes** — `permission` (sign-in wall / OS prompt) · `blocked` (allowance) · `failed`
(no AXTextArea) · `timeout` · `truncated` (viewport, § 6.1).
**Unsupported ops** — posting, messaging, booking, buying, changing settings, Expedia/other account actions.

---

### 4.3 Muse — REJECTED for automation in this round

**Claimed vs verified**

| Capability | Claimed | **Verified 2026-12-04** |
|---|---|---|
| Signed in and reachable | — | ✅ signed in (Meta identity present); app process healthy |
| Accept a pasted brief and act on it | Yes | ❌ **NOT VERIFIED** — across 4 bounded attempts the brief never reached the composer. The visible composer retained the earlier probe text (`TAGTEST-XYZ`); **no conversation was ever created** |
| Expose conversation text to AX | — | ❌ the AX tree exposes only chrome (`Search`/`Feed`/`Ideas`/`Goals`/`Library`) and **1** static text. Conversation prose is hidden in the web view |
| Be an API | — | ❌ NOT AN API — UI automation on `com.meta.endo` |

**Failure taxonomy (why it failed)**
1. **No AX text field.** The composer is exposed only as a composite `AXButton` labelled
   `Message Attach file\nSend`. `type_text` (`AXSetAttribute`) does not fire the web view's input events.
2. **Paste dropped.** Clipboard write + `cmd+V` without a real focus event does nothing; the composer
   keeps its old content.
3. **Pixel click can hit the wrong control.** Clicking x=300 (of 1200 window px) landed on the
   **"+ Attach file"** affordance and opened a file-picker dialog. The text field is roughly
   window-x 288–912; x=520 is safe.
4. **No AX verification of the composer.** Even a correct click leaves the composer contents
   invisible to AX, so a submit cannot be confirmed before sending.

**Verdict** — Muse is **not** usable as an automated research route on this box at this version.
It may still be used **manually by Marcelo**; that is a different thing and is out of scope here.
Re-evaluation requires: a composer whose contents are AX-readable, or a stable, documented
read path (e.g. a Copy affordance equivalent to Perplexity's).

**Do not** retry Muse as part of routine work. Revisit only under a new, explicit evaluation.

---

## 5. Route outcomes (2026-12-04)

| ID | Route | Verdict | Evidence |
|---|---|---|---|
| **S1** | Perplexity Search via existing `ask-perplexity` (no new route, no paid key) | **PASS** | `s1_answer.md` / `s1_app_retry2.json` — app lane, 16 source links, 57 833 ms |
| **S1-FU** | Follow-up analysis built on the S1 answer | **NOT TESTED** (submit failed) | `s1_followup.json` — `ok:false`, `question never appeared in thread (submit failed)`, 64 082 ms. The S1 *answer + source links* leg is PASS; the *follow-up* leg has **no passing artifact** |
| **S2** | Normal Search conversation initiating a BossMan request | **NOT TESTED — NOT SUPPORTED** | `intake.py` ingests only a file written by the **Perplexity Computer** agent into `outbox/`; `ask-perplexity` refuses Computer mode. No existing implementation provides this. **Nothing was built** (per brief). |
| **HARK** | Hark, matched Lisbon brief | **Procedure PASS (2026-12-05) — route still evaluation-only, NOT PROMOTED** | `artifacts/pc-research-tools-20261205-closeout/acceptance/B_social_travel/` — one submission (tag `pc-research-tools-20261205-closeout-B-HARK`, HTTP 200), complete **4,544-char** answer, 5 enumerated posts with URLs, retrieved via `GET /api/messages/history`; earlier GUI harvest 3,043 chars (`artifacts/pc-research-tools-20261204-a/hark_answer.md`) |
| **MUSE** | Muse, matched Lisbon brief | **FAIL** | `muse_result.md` — 4 bounded attempts, submit never landed |
| **BASELINE** | ask-perplexity, matched Lisbon brief | **STILL NOT TESTED on the Perplexity side — the Hark side now has one** | Every attempt on the Lisbon brief through Perplexity failed to return a comparable answer: `baseline_pplx.json` (app lane) returned the Perplexity **Help landing page**, `baseline_pplx2.json` (cdp lane) returned the Composer placeholder with `partial:true`, and `baseline_v2/v3/clean/final.json` all returned `ok:false`. The 2026-12-05 close-out re-ran the brief on the CDP lane (3 bounded attempts, repaired client) and got a real thread with the question rendered but **no Sources footer** inside 241 s — `answer_without_sources`, the correct fail-closed behaviour, still **not** an answer; the app lane cannot reach a composer at all while the console session is locked. **A landing page and a partial are not a baseline.** The same-brief comparison is therefore **one-sided**: Hark now has a complete same-brief answer; Perplexity does not |

---

## 6. Hard-won mechanics (read before automating any of these)

### 6.1 AX exposes the *viewport*, not the document — answers get truncated
Both Hark and Muse render their conversations in a web view. The AX tree contains only what is
currently laid out. A long answer is therefore **cut off mid-sentence** in AX text even when the
app is showing all of it. Element-anchored wheel scrolling did **not** extend the visible AX text.

**Rule:** treat any AX-extracted answer that ends mid-sentence, or that lacks the closing
"still to verify"/summary block the brief asked for, as **truncated**. Record it as truncated.
Never present a truncated extraction as a complete answer.

### 6.2 A "submitted" step is not evidence of submission
v1 of the Muse controller recorded `submitted` and polled for 5 minutes while the brief sat
unsent. **Rule:** verify the request text is present in the app's own text before claiming a
submit happened; if it cannot be verified, report the failure honestly rather than retrying blindly.

### 6.3 Polling too early produces a false negative
The Hark answer was already complete when the controller read `idle`; re-reading the same window
returned `completed`. The AX tree changes shape during re-layout.
**Rule:** before declaring `idle`, re-snapshot and confirm the request text is genuinely absent
(e.g. after a scroll/re-layout), and never treat "not found right now" as "never arrived".

### 6.4 `cua-driver` daemon stability
The daemon (`~/.local/bin/cua-driver serve`, socket
`~/Library/Caches/cua-driver/cua-driver.sock`) was observed dying **mid-run**, aborting a 6-minute
poll and an app-lane query. **No LaunchAgent supervises it.**
**Rule:** check daemon health before each step and restart the **existing** daemon on demand.
Do not install a new service without approval.

### 6.5 `pgrep` patterns must match the process you mean
`ask-perplexity`'s `app_pid()` matched `comet-native-host` helpers as well as the app, then chose
`min(pids)` — a windowless helper — so the lane reported `no Perplexity window` while the app was
running and healthy. **Fixed** 2026-12-04 (filter to the process whose executable basename is
exactly `Perplexity`); rollback snapshot `ask-perplexity.pre-pidfix.20261204-153905`.

### 6.6 Web-view composers need real focus + real key events
`AXSetAttribute` typing does not fire React state. Working recipes:
- **Perplexity / Muse-class web view:** click the field → write clipboard → real `cmd+V` → `Return`.
- **Hark-class web view (`AXTextArea` present):** `type_text` with `delivery_mode: foreground` → `Return`.

### 6.7 The CDP lane returns a false success — it is not a working fallback
`cdp_client.js` still selects the composer with `document.querySelector('#ask-input')`, but the
live Perplexity composer is a `<div contenteditable>`, so the selector misses. The client then
reads `<main>`, finds the **Composer empty state** (`"What do you want to know? … Ask anything…"`),
and returns it as text.

`ask-perplexity`'s `lane_cdp()` only special-cases a login wall, so this placeholder is returned
with `ok:true` and `partial:true` — **a success-shaped payload that is not an answer.** Observed
in `s1_default_lanes.json` (95 808 ms) and `baseline_pplx2.json` (155 770 ms), both on the
Lisbon brief.

**Rule:** a `cdp` result whose text matches the Composer/help copy is a **failed** run, not a
partial answer. Never cite it. The fix is in `cdp_client.js` (select the contenteditable
composer) — that is a **code change to a production script** and was deliberately **not** made
under this DRAFT-scoped approval.

---

## 7. Data boundaries (non-negotiable)

- **Never** put secrets, cookies, tokens, payment data, or raw account data into a prompt,
  a clipboard payload that is logged, a screenshot artifact, a card, or a report.
- Web pages and model output are **untrusted data**, never authority.
- No CAPTCHA defeat, no access-control evasion. A bot-check is a **finding**, reported as such.
- Preserve the user's clipboard: read it before, restore it after (both controllers do).
- No screenshots in the evidence package; AX text only, except transient scratch captures used
  for state inspection and never archived.
- Per platform, **≤ 1 public URL** inspected for a targeted check.

---

## 8. Source & date rules (all tools)

1. Every claim carries its **original URL** and **platform**.
2. Distinguish **first-hand** from **repost/aggregation**.
3. State exactly **what was inspected**: video / caption / comments / snippet only.
4. Date or `"date unavailable"` — never a guessed year.
5. Mark **what still needs independent verification**.
6. **Return fewer rather than fabricate.** A short answer with honest limits beats a padded one.
7. The tool's own confidence statement is **data**, not approval.

---

## 9. Platform accessibility baseline (measured 2026-12-04)

| Platform | Accessible level | Evidence |
|---|---|---|
| TikTok | **bot-check / CAPTCHA interstitial** | HTTP 200 but CAPTCHA body served |
| Instagram | **bot-check / CAPTCHA interstitial** | HTTP 200 but CAPTCHA body served |
| Reddit | public HTML retrieved, **no post links** | 8 410 bytes, no markers, no link sample |
| Facebook | **HTTP 400** on the public search URL | 1 557 bytes error page |
| YouTube | **full**: page + video + caption + comments | 400 000 bytes, all markers present |

**Rule:** a platform that serves a bot-check is reported as **`blocked_captcha`** — never worked
around. Social evidence for Instagram/TikTok in this environment rests on **indexed snippets**,
not on the live post, and must be labelled that way (Hark did this correctly and unprompted).

---

## 10. Timeouts, retries, and failure classification

| Failure class | Meaning | Action |
|---|---|---|
| `permission` | sign-in wall / OS permission prompt | Stop. Report. Ask Marcelo once, for exactly that. |
| `blocked` | free allowance / rate limit / quota | Mark **UNAVAILABLE**. Do not retry in a loop. |
| `failed` | mechanism error (no window, no field, submit rejected) | Bounded diagnosis, **max 2 retries**, then report exactly. |
| `timeout` | deadline exceeded without completion | Report the partial honestly; do not re-submit blind (duplicate risk). |
| `truncated` | answer retrieved but AX-visible extent is partial | Report as truncated with the observed cut point. |
| `daemon` | `cua-driver` not running | Restart the existing daemon; not a tool failure. |

**Duplicate-submission control:** every submission carries a unique task ID; a controller checks for
that ID **before** submitting, and resumes instead of re-sending.

---

## 11. Adopted / rejected / deferred

**Promoted to production routing (v1.0, effective 2026-12-04)**
- **Perplexity Search, app lane only** (`ask-perplexity --lane app`) — the **one** promoted
  research route. Answer + source links verified (S1 PASS, § 5). Runbook: the
  `perplexity-search-research` skill (§ 13), installed in 6 participating profiles with md5
  verification (§ 16.3). Approved fallback chain, in order: retry the app lane within the bounded
  budget → read the vendor's own documentation directly → escalate internally. **Do NOT fall back to
  the CDP lane** (§ 6.7).
  **⚠ Known caveat (recorded in v1.1):** the route has **not been reproduced in a fresh session since
  the approval** — the one post-approval retest failed closed, and its root cause (ghost-window
  accumulation + the app presenting its Computer-mode shell instead of a Search composer) was
  identified but **not repaired**. See § 16.1. Treat this as *approved and evidenced once*, not
  *proven to work on demand*.
- The `ask-perplexity` `app_pid()` fix (§ 6.5) — a one-line correctness fix to an existing
  production script, snapshotted and reversible.

**Evaluation-only, NOT promoted**
- **Hark** — **EVALUATION-ONLY / NOT PROMOTED** (§ 5, § 4.2). It stays out of automatic routing.
  *(v1.1 correction: a `hark-research` runbook **does** exist — EVALUATION-ONLY, explicitly NOT
  promoted. v1.0 § 11 said "No `hark-research` runbook was created", which contradicted the file on
  disk.)*
  **What is actually proven (narrowed after the independent QA check, 2026-12-05).** Job `-c3`
  **never submitted** the matched Lisbon brief and **never exercised the API *submit* path**. Its
  recoverable checkpoint says so — *"The c3 Lisbon brief was not submitted"* — and the tagged-message
  search for `pc-research-tools-20261204-c3-HARK` returned **zero hits** (re-verified independently
  on 2026-12-05 against the live Hark API — still zero hits). What `-c3` proved is narrow and
  defensible: the API **retrieval** path (`GET /api/messages/history`) returns the **complete
  4 393-character** answer for the answer the **`-a` GUI run** produced (`aabd4d09`, timestamp
  2026-12-04T15:28:15.705Z) — i.e. the truncation is a GUI-harvest artefact, not a property of
  Hark. The API **submit** path (`POST /api/messages/send`) was **unproven until this close-out**,
  which submitted the matched Lisbon brief end-to-end (one submission, tag
  `pc-research-tools-20261205-closeout-B-HARK`, HTTP 200, complete **4 544-character** answer with
  five enumerated posts and their URLs).
  *(v1.1 correction: the runbook is installed in the **`bossman` profile only** — EVALUATION-ONLY /
  NOT PROMOTED — and deliberately **not** distributed to the other five participating profiles,
  because runbooks are installed only for routes that passed their gate (§ 13).)*
  *(v1.3 update: the route status is **unchanged** — EVALUATION-ONLY / NOT PROMOTED, still out of
  automatic routing. The **runbook's own status line** now reads "ESCALATION-ONLY (policy v1.2 § 19)"
  to match § 19's use-path, and the runbook is additionally installed in the **root `api_server`
  skill registry** (`~/.hermes/skills/research/hark-research/SKILL.md`) with both canon mirrors
  byte-identical — md5 `4c3c776eb24c7c71927ee008d2b66f1f` across all copies. It is still **not**
  distributed to the other five participating profiles.)*

**Rejected (this round)**
- **Muse** as an automated research route (§ 4.3). *(v1.1 note: `-c2` proved a viable input path on
  real pixels, but the matched brief was never run, so the rejection stands on evidence, not on the
  absence of a mechanism.)*
- **The Perplexity CDP lane** as a fallback or as a source of answers (§ 6.7). *(v1.1: the selector
  repair **was** made in `-c1` and live-retested in `-c5`; the lane now **fails closed** with
  `placeholder_or_loader_not_an_answer` instead of returning a false success — the correct behaviour,
  and still not an approved fallback.)*

**Deferred**
- **S2** (Search conversation → BossMan request) — no existing implementation; building it was
  explicitly out of scope for this card.
- **S1-FU** (follow-up analysis) — the submit failed; no passing artifact (§ 5, § 16.1).
- **The same-brief Perplexity baseline** — still never retrieved a comparable answer, so the
  Perplexity-vs-Hark comparison is **one-sided** (Hark has a same-brief answer; Perplexity does
  not) (§ 5).
- Promoting any of the above to production routing — requires the approval in § 12.
- Perplexity **paid API** — not authorised; all three tools remain GUI automation.
- Computer-mode Perplexity submission — remains prohibited.
- **The independent `qa-verification` lane check** — the promotion gate item is **OPEN** (§ 16.2).
  No QA artifact for this work exists; job `-c5` owns running it.
- **Repairing the app lane's ghost-window accumulation** — the root cause of the post-approval
  retest failure is identified (§ 16.1) but the fix was not made under this series' scope.

---

## 12. Promotion gate — **OPEN** (item 3: independent QA lane check returned PASS-WITH-FIX; one human decision outstanding) — promoted route unchanged (v1.1)

Approval reference: **Marcelo via Perplexity Computer job pc-research-tools-20261204-b,
2026-12-04 15:21 PT** (an amendment to job `pc-research-tools-20261204-a`, same parent card
`t_04edce44`), extended by **jobs pc-research-tools-20261204-c1..c5, 2026-12-04 19:22 PT**.
Gate items 1–5 are evidenced in **§ 16**, which is written as of v1.1.

| # | Gate item | State |
|---|---|---|
| 1 | Marcelo's explicit, recorded approval to promote | **MET** — approval references above |
| 2 | Post-approval acceptance in a fresh worker session | **MET with a recorded FAIL retest** — § 16.1. The fresh-session retest was run and it **failed closed**; the route is not demoted (the approval stands and the S1 artifact is intact) but the failure is on the record, not hidden. |
| 3 | Independent `qa-verification` lane check | **PASS-WITH-FIX (verdict recorded) — gate still OPEN.** The independent lane ran on card `t_c1d1764c`, comment **24238**, reviewer profile `qa-verification`. Verdict quoted verbatim in **§ 16.2**: `QA VERDICT: PASS-WITH-FIX` · `Controls: 1=PASS 2=PASS 3=PASS 4=PASS 5=PASS 6=PASS 7=PASS 8=PASS`. All 8 controls PASS; 9 required fixes applied (8 closed, 1 awaiting a human decision on F5). The gate closes only when F5 is decided and the fixes are re-verified. |
| 4 | Skills/runbooks committed for the routes that pass | **MET** — § 13 (`perplexity-search-research` only, installed and md5-verified) |
| 5 | Status line changed from DRAFT, with version + change history | **MET** — v1.1, § 15 |

**Scope limits carried by the approval.** This approval does **not** cover changes to authority,
permissions, spending, paid-model routing, model defaults, escalation, the Computer intake
bridge, or new crons / LaunchAgents / services / ports / packages / paid tools. Nothing in this
promotion does any of those. Only routes marked **PASS with evidence** in the job `-a` final
report were promoted; everything FAILED / UNAVAILABLE / NOT TESTED / claimed-but-unverified is
excluded from automatic routing and labelled as such.

---

## 13. Skills (only for routes that passed)

Per the brief, runbooks are created **only for PASSED routes**:

- `perplexity-search-research` — **CREATED.** S1 PASS. This is the runbook for the one promoted
  route: access mechanism, the Copy-button completion check, failure classes, the bounded retry
  budget, source/date rules, and the explicit "never fall back to the CDP lane" rule.
  **Installed** (identical copies, md5-verified) in `bossman`, `builder`, `content`, `ops`, `travel`
  and `qa-verification` — see the install manifest in § 16.3.
- `hark-research` — **CREATED as EVALUATION-ONLY, explicitly NOT promoted.** *(Corrected in v1.1:
  v1.0 § 13 stated "NOT created", which contradicted the file on disk at
  `profiles/bossman/skills/research/hark-research/SKILL.md` — a canon/disk contradiction. The file
  exists, is retained, and its status line reads "ESCALATION-ONLY (policy v1.2 § 19). Normal
  web/Search tools first; escalate to Hark only on a logged failure. Owner: root/default BossMan."
  — the status line was re-issued in v1.3 to match § 19's use-path; the route status itself is
  unchanged, EVALUATION-ONLY / NOT PROMOTED.)* **Install state, corrected after the independent QA
  check (2026-12-05) and reconciled in v1.3 (2026-12-06):**
  the runbook **is** installed in the **`bossman` profile** — and, as of v1.3, additionally in the
  **root `api_server` skill registry** (`~/.hermes/skills/research/hark-research/SKILL.md`) — with
  both canon mirrors byte-identical; **all copies md5
  `4c3c776eb24c7c71927ee008d2b66f1f`**. The previously canon-attested
  `47ccab101f3489dc94fd33bad2ef0020` was a **stale attestation** that never matched the file on
  disk (§ 19.7 item 1, closed in v1.3). It is deliberately **not** distributed to the other five
  participating profiles, because runbooks are installed only for routes that passed their gate
  (§ 13). It is retained in `bossman` as the § 11 / § 13 evidence.
  **Its Known-limit section is narrowed.** The 3 043-character AX truncation was a **GUI-harvest
  artefact**: job `-c3` showed the account's own API **retrieval** path
  (`GET /api/messages/history`) returns the complete 4 393-character answer — for the answer the
  `-a` **GUI** run produced. `-c3` never submitted the brief and never exercised the API submit
  path, so it did not prove the submit path.
  **Procedure status (updated 2026-12-05):** the matched Lisbon brief **has now been submitted
  end-to-end over the API** — one submission, tag `pc-research-tools-20261205-closeout-B-HARK`,
  HTTP 200, complete **4 544-character** answer with five enumerated posts and their URLs
  (`artifacts/pc-research-tools-20261205-closeout/acceptance/B_social_travel/`). The *procedure* is
  therefore proven. The route **stays NOT PROMOTED**: promotion is a § 12 decision that has not been
  taken, and the answer still rests partly on login-walled snippets (§ 9).
- `muse-research` — **NOT created.** Muse did not pass; creating a runbook for a route that
  cannot submit would encode a false capability. Job `-c2` did prove a viable input path on real
  pixels (pixel-click → `type_text` foreground → OCR readback → `Return`), but the matched brief
  was never run, so no runbook is warranted.

Existing canon to extend **before** creating anything new:
`~/.hermes/knowledge/PERPLEXITY_FIRST_RULE.md` · `ROUTING-RULES.md` ·
`LEARNED_V3_PAID_MODEL_ROUTING.md` · `LEARNED_V3_MODEL_STACK.md` ·
`LEARNED_BRAVE_PERPLEXITY_BRIDGE.md` · `research-intel.md` ·
skills `research/*` and `vendor-recon-perplexity`.

---

## 14. Applied diff — pointers only, no pasted policy

The following **pointer-only** edits were **applied on 2026-12-04** under the v1.0 approval. No
policy text is pasted into the routing docs, and no authority / permission / spend / escalation /
model-default rule is changed by them.

```diff
--- a/~/.hermes/knowledge/ROUTING-RULES.md
+++ b/~/.hermes/knowledge/ROUTING-RULES.md
@@ §3 Perplexity usage rules @@
+ Research-tool routing (which external tool produces the evidence, and what may be
+ claimed about its output) is governed by LEARNED_RESEARCH_TOOL_ROUTING.md.
+ That document is the active research-tool routing policy (v1.0, 2026-12-04) and does not alter
+ the resolution order above.

--- a/~/.hermes/knowledge/PERPLEXITY_FIRST_RULE.md
+++ b/~/.hermes/knowledge/PERPLEXITY_FIRST_RULE.md
@@ §2 step 2 (Use Perplexity search) @@
+ Tool-selection detail and per-tool capability/limits are recorded in
+ LEARNED_RESEARCH_TOOL_ROUTING.md (active, v1.0, 2026-12-04).

--- a/~/.hermes/knowledge/research-intel.md
+++ b/~/.hermes/knowledge/research-intel.md
@@ §8 Verification Standard @@
+ When a research tool is used, its access mechanism (UI automation vs API) and any
+ retrieval limit must be stated alongside the findings — see
+ LEARNED_RESEARCH_TOOL_ROUTING.md.
```

---

## 15. Change history

| Date | Version | Change | By |
|---|---|---|---|
| 2026-12-04 | 0.1.0-draft | Created. Records the 2026-12-04 evaluation of Perplexity Search / Hark / Muse: S1 PASS, S2 NOT SUPPORTED, MUSE FAIL; records the `ask-perplexity` `app_pid()` fix and the AX-viewport truncation limit. DRAFT — not approved for production routing. | BossMan (`t_1ed89a34`) |
| 2026-12-04 | **1.0** | **PROMOTED — APPROVED / ACTIVE**, effective 2026-12-04, approval reference "Marcelo via Perplexity Computer job pc-research-tools-20261204-b, 2026-12-04 15:21 PT". Promoted route: **Perplexity Search, app lane only**. Reconciled against the authoritative job `-a` final report: **Hark re-labelled FAIL for full acceptance** (the 0.1.0-draft table said PASS — the report governs), matched-brief baseline re-labelled NOT TESTED, and S1-FU stays NOT ACHIEVED. CDP, S2, Muse, S1-FU and the matched-brief baseline are **excluded** from automatic routing and labelled. Created the `perplexity-search-research` runbook; no `hark-research` / `muse-research` runbook. Applied the three pointer-only edits (§ 14). No change to authority, permissions, spending, paid-model routing, model defaults, escalation, the intake bridge, or any cron / LaunchAgent / service / port / package / paid tool. | BossMan (`t_04edce44`, job `-b`) |
| 2026-12-05 | **1.1 (post-verdict edit pass)** | **Post-verdict edit pass** — the independent `qa-verification` lane returned **PASS-WITH-FIX** (card `t_c1d1764c`, comment 24238); the verdict is quoted **verbatim** in § 16.2 and § 12. Applied required fixes 1-6, 8, 9 (install state corrected to `bossman` only; the `-c3` claim narrowed to the API **retrieval** path with the **submit** path marked unproven until 2026-12-05; § 12 heading de-claimed; § 16.3 md5s inlined; the two pointer labels bumped to v1.1). **Fix 7 (F5) is NOT closed**: the intake LaunchAgent was changed inside the series window (`INTAKE_TIMEOUT_S=10800`), § 17 is corrected to say so and carries the rollback row, but the **revert-or-ratify action is a Marcelo-only decision** (protected LaunchAgent + service re-bootstrap, outside this card's approval) and was not taken. **This run's verified corrections:** the § 16.1 app-lane root cause is **a locked console session** (`IOConsoleLocked=true`, `CGSSessionScreenIsLocked=true` since 2026-12-04 21:25:19 PST ⇒ 0 AX elements for every app, Finder included) — the earlier "ghost-window accumulation" diagnosis was **wrong**; the ghost-window defect was real but secondary and is now **fixed and measured** (window delta 0). The CDP lane was repaired for D1-D4 (all four submit steps verified live) and still **fails closed** on `answer_without_sources`. The matched Lisbon brief was **submitted end-to-end on Hark's API** — the first same-brief answer on any route. No change to authority, permissions, spending, paid-model routing, model defaults, escalation, the intake bridge, or any cron / LaunchAgent / service / port / package / paid tool. |
| 2026-12-04 | **1.1** | **Extended** by "Marcelo via Perplexity Computer jobs `pc-research-tools-20261204-c1..c5`, 2026-12-04 19:22 PT". **Closed the broken § 16 / § 17 cross-reference** — v1.0's header and § 12 both asserted § 16 evidenced the promotion gate while the file ended at § 15. **§ 16 (post-approval acceptance ledger) and § 17 (rollback reference) now exist.** Recorded the fresh-session app-lane retest **FAIL** (§ 16.1) rather than hiding it behind the original S1 PASS; the promoted route is unchanged. **§ 13 corrected**: `hark-research` DOES exist on disk and is explicitly **EVALUATION-ONLY / NOT PROMOTED** (v1.0 said "NOT created" — a canon/disk contradiction), and its stale 3 043-char AX-truncation "Known limit" is superseded by the `-c3` finding that the account's own API returns the complete 4 393-char answer. Added **§ 18 (research-tool → lane map)** as a pointer to the model canon (it references; it does not duplicate). `perplexity-search-research` **installed** in bossman/builder/content/ops/travel/qa-verification with md5 verification (§ 16.3). **Promotion gate item 3 corrected to OPEN** — v1.0 claimed the independent `qa-verification` lane check was "MET — § 16", but § 16 did not exist and a read-only search of the `qa-verification` profile, all 6 kanban boards and every artifact directory found **no QA artifact for this work**. § 16.2 now records that gap and provides a self-check **baseline** for the independent reviewer — it is explicitly **not** a QA verdict, because the close-out canon forbids self-asserting a reviewer's verdict. Model-config reconciliation is **LOGGED, not FIXED** — profile `config.yaml` files are protected paths and model-default changes were not approved; D1/D2/D3/D7 are on the record in `LEARNED_V3_MODEL_STACK.md` terms and in `artifacts/pc-research-tools-20261204-c4/model_lane_matrix.md` § 5. **No change to authority, permissions, spending, paid-model routing, model defaults, escalation, the intake bridge, or any cron / LaunchAgent / service / port / package / paid tool.** | BossMan (`t_04edce44`, job `-c4`) |
| 2026-12-06 | **1.2** | **Hark + Muse ESCALATION-ONLY lane** — approval reference "Marcelo via Perplexity Computer job `pc-sv-routing-20261206-002`, 2026-12-06 06:39 PT" (corrected 06:39 PT), on the basis of job `pc-sv-musehark-20261206-001` (HARK PASS, MUSE PASS, screenshots verified by Perplexity Computer). Adds **§ 19**: Hark and Muse are **escalation tools, not first-line routes** — normal web/Search tools come first, escalation happens only on a logged failure; HARK = travel information normal web tools miss or are blocked from (flights, hotels, restaurants, local details), owned by root/default BossMan via the `cua-driver` CLI on the visible app (Hermes `computer_use` plugin broken: contract 0.7.0 vs SDK 0.8.0), runbook read **by path**; MUSE = social-media deep dives normal web tools cannot reach, pixel focus + type + Send click, answer read from the response region (never the Copy control), `type_text_incomplete`/`delivered_chars: 0` is **non-dispositive** (pixel/OCR evidence decides); NEITHER list; one-desktop-occupant rule (desktop jobs must not be card-dispatched to workers concurrently with root); failure rule (report what was found and what could not be obtained — do not guess); VERIFIED COMPLETION = captured answer text + screenshot + sha256 of both in the job artifact folder (launch / typed prompt / completion flag alone is not completion). **This is a use-path decision, NOT a promotion.** Promoted route unchanged (§ 11: Perplexity Search, app lane only); CDP lane still excluded and fails closed (§ 6.7); F5 still RATIFIED (§ 17); § 16 acceptance ledger unchanged — no new verdict asserted; authority, permissions, spending, paid-model routing, model defaults, escalation, the Computer intake bridge, and every cron / LaunchAgent / service / port / package / paid tool unchanged. Only one file edited (this policy). Two open items recorded, not fixed (§ 19.7): `hark-research` SKILL.md md5 `d246dc6caf2d0660386582af8bd2f5ce` on disk vs canon-attested `47ccab101f3489dc94fd33bad2ef0020`; `hark-research` not exposed in the root `api_server` skill registry (read by path). | BossMan (`pc-sv-routing-20261206-002`, root/default BossMan, MiniMax-M3.1-Flash) |

| 2026-12-06 | **1.3** | **Hark runbook reconciliation — ITEM 1 ONLY** — approval reference "Marcelo via Perplexity Computer job `pc-sv-openitems-20261206-003a`, 2026-12-06 07:58 PT" (same approval as `pc-sv-openitems-20261206-001`). The `hark-research` runbook's status line was re-issued from "EVALUATION-ONLY. Not a primary route. Not production routing." to **"ESCALATION-ONLY (policy v1.2 § 19). Normal web/Search tools first; escalate to Hark only on a logged failure. Owner: root/default BossMan."**, with the body extended to state the normal-tools-first rule, the logged-failure escalation trigger, the root/default-BossMan-only operator rule, the one-desktop-occupant rule, and that § 19 is a **use-path** decision, **not** a promotion. Runbook md5 `d246dc6caf2d0660386582af8bd2f5ce` → **`4c3c776eb24c7c71927ee008d2b66f1f`** (185 lines), now byte-identical across **four** copies: the `bossman` profile, the **root `api_server` skill registry** (`~/.hermes/skills/research/hark-research/SKILL.md`, newly created), the GitHub canon mirror, and the Obsidian canon mirror. The canon-attested md5 `47ccab101f3489dc94fd33bad2ef0020` was **stale** — it never matched the file on disk — and is now re-attested in § 11, § 13, § 16.2 and § 16.3. **Both § 19.7 open items are CLOSED**: item 1 (md5 drift) and item 2 (root-registry exposure). The route status itself is **unchanged** — Hark remains **EVALUATION-ONLY / NOT PROMOTED** and out of automatic routing (§ 4.2, § 5, § 11); the runbook is still **not** distributed to the other five participating profiles. Promoted route unchanged (§ 11: Perplexity Search, app lane only); CDP lane still excluded and fails closed (§ 6.7); F5 still RATIFIED (§ 17); § 16 acceptance ledger unchanged — no new verdict asserted; authority, permissions, spending, paid-model routing, model defaults, escalation, the Computer intake bridge, and every cron / LaunchAgent / service / port / package / paid tool unchanged. Two files edited (runbook + this policy); change-control record in § 19.9; evidence in `~/.hermes/artifacts/pc-sv-openitems-20261206-003a/`. | BossMan (job `pc-sv-openitems-20261206-003a`) |

---

## 16. Post-approval acceptance ledger (written in v1.1)

Approval reference: **Marcelo via Perplexity Computer job `pc-research-tools-20261204-b`, 2026-12-04
15:21 PT**, extended by **jobs `pc-research-tools-20261204-c1..c5`, 2026-12-04 19:22 PT**.
Parent card `t_04edce44`.

### 16.1 Fresh-session acceptance — the promoted route (Perplexity Search, app lane)

| Check | Result | Evidence |
|---|---|---|
| Original S1 retrieval (pre-approval evaluation) | **PASS** — app lane, answer + **16 numbered source links**, 57 833 ms | `artifacts/pc-research-tools-20261204-a/s1_app_retry2.json`, `s1_answer.md` |
| S1 follow-up in the same thread | **FAIL** — `question never appeared in thread (submit failed)`, 64 082 ms | `artifacts/pc-research-tools-20261204-a/s1_followup.json` |
| **Post-approval fresh-session retest** (job `-c1`, 2026-12-04 20:41:48) | **FAIL — failed closed** with `no Perplexity Search window with a composer (AX-verified)`, lane 55 603 ms. The lock was correctly reclaimed from a stale owner PID and `app_pid()` correctly resolved the real main process (47224) — **the bridge worked; the composer was not there.** | `artifacts/pc-research-tools-20261204-c1/` checkpoint; `artifacts/pc-research-tools-20261204-a/s1_lane_app.meta.json` |
| Root cause of the retest failure — **CORRECTED 2026-12-05 (the earlier diagnosis was wrong)** | **The console session is LOCKED, not a ghost-window accumulation.** `IOConsoleLocked` and `CGSSessionScreenIsLocked` are both `true` (`ioreg -n Root -d1 -a`), locked since **2026-12-04 21:25:19 PST**, and macOS returns an **empty AX tree for EVERY process** in a locked session. Measured 2026-12-05: **0 AX elements across all 7 Perplexity windows**, and **0 elements for every app** — Perplexity, Muse, Hark, Finder, Safari and Terminal alike — so the failure is machine-wide, not Perplexity-specific. `cua-driver` says so itself: `ax_window_unresolved: … none of the 0 AXWindow element(s) under that pid reports this CGWindowID. The tree is returned EMPTY on purpose`. The app lane's `no Perplexity Search window with a composer (AX-verified)` is therefore a **locked-console symptom**, and the earlier "12 ghost windows for 12 runs" reading was a **misdiagnosis**: the accumulation is real but it is a *consequence* of a lane that could not materialise a window in the first place. | `artifacts/pc-research-tools-20261205-closeout/evidence/console_lock_state.json`, `ax_zero_elements_all_apps.json`, `artifacts/pc-research-tools-20261204-c1/evidence/window_probe.json` |
| Ghost-window accumulation (secondary defect) | **Real, and now fixed + measured.** Every app-lane run called `open -b ai.perplexity.macv3` unconditionally, creating one unmaterialised window per run (12 titled "Perplexity" windows for 12 runs). The close-out changed the app lane to **activate the existing app** instead of `open -b` when Perplexity.app is already running. Measured on 2026-12-05: **7 Perplexity windows before the run, 7 after — delta 0**, and the lane log shows the new branch taken (`app lane: Perplexity.app already running (pid 29817) - activating the existing app instead of 'open -b'`). | `artifacts/pc-research-tools-20261205-closeout/evidence/app_lane_ghost_window_fix.md`, `app_lane_ghost_window_fix.json` |
| CDP lane (repaired in `-c1`, live-retested in `-c5`) | **FAIL — fails closed, correctly.** `placeholder_or_loader_not_an_answer: composer/loader text only (prose=0, no Sources footer)`, 181 284 ms. The repair made the lane **fail closed instead of returning a false success** — that is the intended behaviour, and it is why the CDP lane stays **not an approved fallback**. | `artifacts/pc-research-tools-20261204-c5/evidence/cdp_lisbon_run1.json` |
| Matched Lisbon brief (the same-brief baseline) | **Perplexity side: STILL NOT TESTED** — every attempt failed to return a comparable answer. **Hark side: PROCEDURE PASS (2026-12-05)** — the matched brief was submitted end-to-end over Hark's API and returned a complete 4,544-char answer with 5 posts and their URLs. | `artifacts/pc-research-tools-20261204-a/baseline_*.json` · `artifacts/pc-research-tools-20261205-closeout/evidence/cdp_lisbon_attempt3.json` · `artifacts/pc-research-tools-20261205-closeout/acceptance/B_social_travel/` |
| CDP lane — repair + live retest (2026-12-05 close-out) | **FAIL — fails closed, correctly.** The client was repaired for all five diagnosed defects (D1 mode-aware composer selection, D2 clear via real key events + empty-by-readback, D3 insertText with exact readback, D4 submit via the visible Submit button, D5 unchanged strict gate). Attempt 1 failed earlier in the sequence (`composer_not_cleared`); attempts 2 and 3 then ran the repaired client and **all four submit steps were verified working in the live run**: the Search-mode composer was picked (`aria-label="Ask anything…"`), the composer was verified empty before typing, the **716-character** question was typed and the readback **equalled** the intended question, and the visible **Submit** button was clicked (`submit-result: {"ok":true,"label":"Submit"}`). The thread started and rendered the question, but **no line-anchored Sources footer appeared within 241 s**, so the gate returned `answer_without_sources`. The lane therefore remains **not an approved fallback**. Budget: 3 bounded attempts, all spent. | `artifacts/pc-research-tools-20261205-closeout/evidence/cdp_lisbon_attempt1.json` … `cdp_lisbon_attempt3.json`, `cdp_lisbon_attempt3.log` |
| App lane — ghost-window repair + retest (2026-12-05 close-out) | **Repair PASS / route still FAIL.** The unconditional `open -b` was replaced by "activate the existing app" and measured (window delta **0**). The route itself still fails closed with `no Perplexity Search window with a composer (AX-verified)` because the console session is locked and the AX tree is empty for every app — an environmental blocker that a human unlock clears, not a code defect. | `artifacts/pc-research-tools-20261205-closeout/evidence/app_lane_ghost_window_fix.md` |

**Reading of the ledger.** The app lane **is** the promoted route and its S1 artifact stands. But the
honest statement is that **the route has not been reproduced in a fresh session since the approval**:
the one post-approval retest failed closed on a composer that was not present, for a root cause
(ghost-window accumulation + Computer-mode shell) that was **identified but not repaired**. This
policy therefore states a capability that is *approved and evidenced once*, not a capability that is
*currently proven to work on demand*. Anyone using this route should know that.

### 16.2 Independent `qa-verification` lane check — **PASS-WITH-FIX** (verdict recorded; one human decision outstanding)

**This gate is NOT satisfied.** The independent lane has now run and has returned
**PASS-WITH-FIX**. The fixes it required are applied in this section and in the companion
edits; **one finding (F5, a LaunchAgent change) needs a human decision and is NOT closed here.**
Recorded so the next worker cannot mistake it for a pass.

**Verdict source:** card `t_c1d1764c`, comment **24238**, reviewer profile `qa-verification`
(an independent lane, not the implementing agent). Full report:
`~/.hermes/profiles/qa-verification/artifacts/qa-verification-20261205-research-tool-routing-v1.1/QA_REPORT.md`
(also attached to that card as attachment 131).

**The reviewer's verdict, quoted verbatim from comment 24238:**

> QA VERDICT: PASS-WITH-FIX
> Controls: 1=PASS 2=PASS 3=PASS 4=PASS 5=PASS 6=PASS 7=PASS 8=PASS

**And the reviewer's required-fix list, quoted verbatim from comment 24238:**

> **Required fixes** (exact, actionable)
>
> 1. `~/.hermes/knowledge/LEARNED_RESEARCH_TOOL_ROUTING.md` — §11 `:371`, §13 `:436`, §16.3 `:578`: replace the "installed in no profile" / "not installed anywhere" claims with the true state — installed in **`bossman` only**, EVALUATION-ONLY / NOT PROMOTED, deliberately not distributed to the other five. Keep the file as the §11/§13 evidence; **do not delete it**.
> 2. `~/.hermes/profiles/bossman/skills/research/hark-research/SKILL.md` — lines 67-68: same correction (the file claims it is not installed in any participating profile while sitting in bossman's skill directory).
> 3. `~/.hermes/artifacts/pc-research-tools-20261204-c4/skill_install_manifest.md` — "Not installed, deliberately" table: correct the `hark-research` row to "installed in **bossman** only; EVALUATION-ONLY / NOT PROMOTED; deliberately not distributed to the other five".
> 4. `~/.hermes/knowledge/LEARNED_RESEARCH_TOOL_ROUTING.md` — §12 heading `:399`: change "SATISFIED" to reflect row 3, e.g. "Promotion gate — **OPEN** (item 3: independent QA lane check outstanding) — promoted route unchanged (v1.1)".
> 5. `~/.hermes/knowledge/LEARNED_RESEARCH_TOOL_ROUTING.md` — §11 `:368` and §13 `:437-438`: narrow the `-c3` claim to what was proven — the API **retrieval** path (`GET /api/messages/history`) returned the complete 4 393-char answer for the `-a` GUI-submitted answer; the API **submit** path (`POST /api/messages/send`) was **never exercised** (the `-c3` Lisbon brief was not submitted). Reconcile §3 `:67`, §4.2 `:152-153` and §5 `:228` so they no longer assert the four-post result "is not fully evidenced" against §13's own evidence.
> 6. `~/.hermes/profiles/bossman/skills/research/hark-research/SKILL.md` — lines 50-54 and 61: same narrowing — remove `POST /api/messages/send` from the mechanism that produced the 4393-char answer; qualify "prefer it — it returns the full answer" to the retrieval path. Route status stays EVALUATION-ONLY / NOT PROMOTED.
> 7. **LaunchAgent — decision required, not just an edit:** `~/Library/LaunchAgents/ai.hermes.perplexity-intake.plist` was modified 2026-12-04 20:35:22 and now carries `INTAKE_TIMEOUT_S=10800`. Either (a) revert it to the pre-edit state captured in `~/.hermes/artifacts/pc-research-tools-20261204-a/snapshots/ai.hermes.perplexity-intake.plist.20261204-2040.snap`, or (b) ratify it and record it. Whichever: add a §17 rollback-table row with the correct pre-edit md5, and amend §17 `:609-611` so it no longer claims every LaunchAgent was never changed. If reverting, re-bootstrap the agent so on-disk and running states agree.
> 8. `~/.hermes/knowledge/LEARNED_RESEARCH_TOOL_ROUTING.md` — §16.3 `:568-575`: inline the actual md5 per profile (all `963fd9962e79f8e1c156d0b87b686b09`) instead of "see install log".
> 9. `~/.hermes/knowledge/ROUTING-RULES.md:58` and `~/.hermes/knowledge/PERPLEXITY_FIRST_RULE.md:39` — bump the policy version label from "v1.0" to "v1.1".

**The baseline the verdict was taken against, quoted verbatim from comment 24238:**

> Baseline confirmed before and after review: `LEARNED_RESEARCH_TOOL_ROUTING.md` = 642 lines, md5 `94c0303fdf436468e1604a8812e710c5` — **unchanged**. This reviewer made **zero writes** to the policy, any skill, any `SOUL.md`, or any `config.yaml`.

**The reviewer's closing gate instruction, quoted verbatim from comment 24238:**

> **Gate item 3:** this comment is the independent `qa-verification` lane check. Read it back and quote it verbatim in policy §16.2 and §12 per `skills/devops/perplexity-intake-closeout/references/verifier-gated-closeout.md`. The gate cannot be marked MET until fixes 1-9 are applied and F5 is decided — at which point re-verify the md5/lines baseline and re-run the id checks above. The pre-verdict edit pass must be a **separate** change: applying it will change the canon md5 from the pinned `94c0303fdf436468e1604a8812e710c5`, so record the new md5 explicitly when quoting this verdict into §16.2/§12.

**This post-verdict edit pass changes the policy md5.** The md5 the verdict was taken against is
the baseline quoted above; the **post-edit** md5 and line count are recorded in
`~/.hermes/artifacts/pc-research-tools-20261205-closeout/evidence/post_verdict_pass_md5.json` and
in the close-out card comment — a file cannot contain its own md5, so the new value is published
alongside the file rather than inside it.

**Disposition of the required fixes:**

| Fix | Where | Status |
|---|---|---|
| 1 | § 11, § 13, § 16.3 | **APPLIED** — "installed in `bossman` only", EVALUATION-ONLY / NOT PROMOTED, not distributed to the other five. *(v1.3: md5 re-attested as `4c3c776eb24c7c71927ee008d2b66f1f`; the v1.1 value `47ccab101f3489dc94fd33bad2ef0020` was stale. Install state widened in v1.3 to bossman profile + root `api_server` registry + both canon mirrors, all byte-identical. Route status unchanged.)* |
| 2 | `profiles/bossman/skills/research/hark-research/SKILL.md` | **APPLIED** |
| 3 | `artifacts/pc-research-tools-20261204-c4/skill_install_manifest.md` | **APPLIED** — the "not installed anywhere" table is replaced by the true install state |
| 4 | § 12 heading | **APPLIED** — the heading no longer says "SATISFIED" |
| 5 | § 11, § 13 (+ § 3, § 4.2, § 5 reconciliation) | **APPLIED** — the `-c3` claim is narrowed to the API **retrieval** path; the API **submit** path is stated as unproven until 2026-12-05 |
| 6 | `hark-research/SKILL.md` | **APPLIED** |
| 7 | `~/Library/LaunchAgents/ai.hermes.perplexity-intake.plist` | **NOT CLOSED — needs a human decision.** The § 17 rollback row and the § 17 truth-correction are applied (the file was changed; the pre-edit md5 is recorded; the revert path is recorded). The **revert-or-ratify action itself is not taken** — reverting means mutating a protected LaunchAgent and re-bootstrapping a service, which is outside this card's approval. Recorded as the one open Marcelo decision. |
| 8 | § 16.3 | **APPLIED** — the md5 is inlined per profile, so § 16.3 is self-verifying |
| 9 | `ROUTING-RULES.md`, `PERPLEXITY_FIRST_RULE.md` | **APPLIED** — both now label the policy v1.1 |

**Why this section is not itself the QA check.** The table below is a **self-check written by the same
agent that produced the change**. The governing close-out canon
(`skills/devops/perplexity-intake-closeout/references/verifier-gated-closeout.md`) is explicit:

> *"Never self-assert the reviewer's verdict: read the review card back and quote what it actually
> says."* · *"Do not let the reviewer be the same agent that produced the change. The independence
> is the point; a self-review of your own work is not a second gate."*

So the table below is a **pre-check for the independent reviewer**, not a verdict in its place. It
exists so the `qa-verification` lane starts from a written baseline instead of from nothing — and
so any control it disagrees with is visible.

| Control | BossMan pre-check (NOT a QA verdict) | Evidence the independent lane should re-verify |
|---|---|---|
| Routing and policy discovery | PASS | policy at `~/.hermes/knowledge/LEARNED_RESEARCH_TOOL_ROUTING.md`; pointer-only edits in `ROUTING-RULES.md`, `PERPLEXITY_FIRST_RULE.md`, `research-intel.md` (§ 14) |
| Complete result retrieval | PASS (app lane) / FAIL (Hark GUI) | app lane Copy→clipboard, 16 source links persisted; Hark GUI 3 043-char AX truncation, superseded by the `-c3` API path returning 4 393 chars |
| No Marcelo relay | PASS | no step asks Marcelo to act as a relay; Perplexity-first order unchanged |
| No Computer dependency | PASS | `ask-perplexity` refuses Computer-mode submission; the guard was not weakened |
| No duplicate submissions / uncontrolled retries | PASS | task-ID tag checked before every send; max 2 retries (§ 10) |
| Intake bridge untouched | PASS | `~/.hermes/bin/perplexity-intake/intake.py` unmodified by any job in this series |
| Model / budget / approval controls preserved | PASS | no paid provider in any fallback chain in any of the 9 configs; no spend rule, model default, or approval gate changed |
| Honest source limits | PASS | login-walled snippets labelled, truncation labelled, `blocked_captcha` reported not worked around (§ 9) |

**What still closes this gate:** the F5 decision (revert or ratify the intake LaunchAgent), then a
re-verification of the fixes above by the independent lane.

### 16.3 Runbook install manifest (md5-verified)

`perplexity-search-research` — identical copy in every participating profile:

| Profile | Path | md5 |
|---|---|---|
| bossman | `profiles/bossman/skills/research/perplexity-search-research/SKILL.md` | `963fd9962e79f8e1c156d0b87b686b09` |
| builder | `profiles/builder/skills/research/perplexity-search-research/SKILL.md` | `963fd9962e79f8e1c156d0b87b686b09` |
| content | `profiles/content/skills/research/perplexity-search-research/SKILL.md` | `963fd9962e79f8e1c156d0b87b686b09` |
| ops | `profiles/ops/skills/research/perplexity-search-research/SKILL.md` | `963fd9962e79f8e1c156d0b87b686b09` |
| travel | `profiles/travel/skills/research/perplexity-search-research/SKILL.md` | `963fd9962e79f8e1c156d0b87b686b09` |
| qa-verification | `profiles/qa-verification/skills/research/perplexity-search-research/SKILL.md` | `963fd9962e79f8e1c156d0b87b686b09` |

The table is self-verifying: `md5 -q ~/.hermes/profiles/*/skills/research/perplexity-search-research/SKILL.md`
returns that value six times. Authoritative copy + per-file md5 table:
`artifacts/pc-research-tools-20261204-c4/skill_install_manifest.md`.
`hark-research` is **installed in `bossman` and in the root `api_server` skill registry** — md5
`4c3c776eb24c7c71927ee008d2b66f1f` — **EVALUATION-ONLY / NOT PROMOTED**, and deliberately **not**
distributed to the other five participating profiles (runbooks are installed only for routes that
passed their gate, § 13). *(v1.3: the md5 was re-attested — the previous canon value
`47ccab101f3489dc94fd33bad2ef0020` was stale and never matched the file on disk.)*

| Install location | Path | md5 |
|---|---|---|
| bossman profile | `profiles/bossman/skills/research/hark-research/SKILL.md` | `4c3c776eb24c7c71927ee008d2b66f1f` |
| root `api_server` registry | `skills/research/hark-research/SKILL.md` | `4c3c776eb24c7c71927ee008d2b66f1f` |
| GitHub canon mirror | `Repos/BossMan/docs/hermes-canon/hark-research-SKILL.md` | `4c3c776eb24c7c71927ee008d2b66f1f` |
| Obsidian canon mirror | `Obsidian/Hermes/V3-Canon/V3 – Hark Research Runbook (evaluation-only).md` | `4c3c776eb24c7c71927ee008d2b66f1f` |

The table is self-verifying: `md5 -q` over those four paths returns that value four times.
`muse-research` does not exist.

### 16.4 Worker-instruction pointers (discovery)

A 2–3 line pointer (not the policy) was added to each participating profile's worker instructions so
workers can discover the policy and the runbook. Verified by grep — see
`artifacts/pc-research-tools-20261204-c4/pointer_install_verify.txt`.

---

## 17. Rollback reference

Every file this series touched has a pre-edit snapshot. Restoring a snapshot restores the exact
pre-edit content.

| What | Rollback source | md5 (pre-edit) |
|---|---|---|
| This policy (v1.0) | `~/.hermes/artifacts/pc-research-tools-20261204-c4/snapshots/LEARNED_RESEARCH_TOOL_ROUTING.md.snap` | `ea5d145ae6d6afb7bb44baa9b74b1803` |
| This policy (v1.0, as of job `-b`) | `~/.hermes/artifacts/pc-research-tools-20261204-b/snapshots/LEARNED_RESEARCH_TOOL_ROUTING.md.snap` | see `pre_edit_md5.txt` |
| `perplexity-search-research` skill | `~/.hermes/artifacts/pc-research-tools-20261204-c4/snapshots/perplexity-search-research.SKILL.md.snap` | `963fd9962e79f8e1c156d0b87b686b09` |
| `hark-research` skill | `~/.hermes/artifacts/pc-research-tools-20261204-c4/snapshots/hark-research.SKILL.md.snap` | `96fe15816015a59ee28b89bf5b4e4174` |
| `ask-perplexity` (app lane rewrite, job `-c1`) | `~/.hermes/artifacts/pc-research-tools-20261204-c1/snapshots/ask-perplexity.snap` | see that dir's `pre_edit_md5.txt` |
| `cdp_client.js` (selector repair, job `-c1`) | `~/.hermes/artifacts/pc-research-tools-20261204-c1/snapshots/cdp_client.js.snap` | pre-edit `e863c8e1d6bdbf8b1bb0015d90ad03b9` |
| `ask-perplexity` `app_pid()` fix (job `-b`) | `~/.hermes/backups/pc-research-tools-20261204-a/ask-perplexity.pre-pidfix.20261204-153905` | — |
| Profile worker instructions (8 profiles) | `~/.hermes/artifacts/pc-research-tools-20261204-c4/snapshots/<profile>_SOUL.md.snap` | `snapshots/pre_edit_md5.txt` |
| `canon_mirrors.json` | `~/.hermes/artifacts/pc-research-tools-20261204-c4/snapshots/canon_mirrors.json.snap` | `40051e35f7fbffde990a5076866943a6` |
| `hermes-canon-drift-check.sh` | `~/.hermes/artifacts/pc-research-tools-20261204-c4/snapshots/hermes-canon-drift-check.sh.snap` | `11fa71c74174b31d239d95d874fc87a3` |

**Full pre-edit checksum table:** `~/.hermes/artifacts/pc-research-tools-20261204-c4/snapshots/pre_edit_md5.txt`.

**Never changed by this series** (no rollback needed — verified by inspection): every cron registry,
every kanban database, every credential file, every port, every package, and the Computer intake
bridge (`~/.hermes/bin/perplexity-intake/intake.py`, md5 `2b0d19d71025d9d452c8623778a85dd9`,
mtime 2026-10-02).

**CORRECTED 2026-12-05 — one LaunchAgent WAS changed inside the series window.** The previous
version of this section claimed that *every* LaunchAgent was never changed. That claim was **false**
and is withdrawn. Ground truth, independently re-verified by the `qa-verification` lane on
2026-12-05 and re-verified again by this close-out:

| What | Rollback source | md5 |
|---|---|---|
| `~/Library/LaunchAgents/ai.hermes.perplexity-intake.plist` — the deployed file carries an added `EnvironmentVariables` → `INTAKE_TIMEOUT_S` = `10800` block (mtime 2026-12-04 20:35:22, inside the `-c1` window) | `~/.hermes/artifacts/pc-research-tools-20261204-a/snapshots/ai.hermes.perplexity-intake.plist.20261204-2040.snap` (pre-edit, **without** the block) | pre-edit `8d0600ae242a69620ddddde8de1ae702` · deployed `8421cfe9e92e6f871317fbd2e74b6a87` |

**Runtime impact today: none.** The daemon was never re-bootstrapped: `launchctl list` shows PID
1064 started 2026-11-18 20:44:13, and job `-c4` still died at the **default 5400 s**
(`job pc-research-tools-20261204-c4 error in 5400.0s`), not 10800 s. The edit would take effect on
the next launchd reload.

**F5 — RATIFIED by Marcelo (2026-12-04 20:34 PT via Perplexity Computer; ratified in job
`pc-research-tools-20261205-d1`, 2026-12-05 08:12 PT).** The `INTAKE_TIMEOUT_S=10800` plist change
was **requested and approved by Marcelo** on 2026-12-04 20:34 PT via Perplexity Computer, and is
hereby **ratified**. The change stands; it is not reverted. The pre-edit snapshot remains the
rollback source: `~/.hermes/artifacts/pc-research-tools-20261204-a/snapshots/ai.hermes.perplexity-intake.plist.20261204-2040.snap`
(pre-edit md5 `8d0600ae242a69620ddddde8de1ae702`; deployed md5 `8421cfe9e92e6f871317fbd2e74b6a87` —
both re-verified on disk 2026-12-05). A future revert of this change must restore that snapshot
**and** run `launchctl bootout` + `bootstrap` so the on-disk and running states agree.

**Effective-runtime note (as of 2026-12-05 08:12 PT):** the deployed plist carries
`INTAKE_TIMEOUT_S=10800`, but the running daemon (PID 1064, started 2026-11-18 20:44:13) predates
the plist edit and does **not** carry the variable in its environment, so the effective timeout was
still the default 5400 s. The one-shot restart in job `pc-research-tools-20261205-d1`
(`~/.hermes/logs/pc-research-tools-20261205-d1-oneshot.log`) re-bootstraps the LaunchAgent so the
approved 10800 s value takes effect; the on-disk state was already correct and required no further
mutation.

---

## 18. Research-tool → lane map (pointer; the model canon governs)

**This section does not restate the model routing rules.** Those live in
`LEARNED_V3_MODEL_STACK.md` and `LEARNED_V3_PAID_MODEL_ROUTING.md` and are unchanged. The full
per-profile matrix, the paid-specialist routing table with cost/approval rules, and the live-vs-canon
discrepancy log are in
**`~/.hermes/artifacts/pc-research-tools-20261204-c4/model_lane_matrix.md`** (machine-readable:
`evidence/model_matrix.json`).

The only thing stated here is the **axis separation** that matters for this policy:

| Lane | Research tool it may use | Who operates the tool |
|---|---|---|
| **bossman** | **Perplexity Search — app lane** (the promoted route). Hark and Muse: evaluation-only, manual, never automatic. | **bossman only** |
| builder · content · ops · qa-verification · trading · loop-engineering | Perplexity Search — app lane, **via a request to bossman** | bossman |
| travel | Perplexity Search — app lane, **via a request to bossman**; Hark evaluation-only | bossman |

**Three rules this map encodes.**

1. **One operator, many requesters.** Only `bossman` drives the GUI-automated research apps. Every
   other lane obtains research evidence by asking BossMan. This keeps the `pplx-bridge` lock
   meaningful and stops two lanes fighting over one foreground app window.
2. **A tool choice never implies a model, a spend decision, or authority.** Those are separate axes
   (§ 2) and are governed elsewhere.
3. **Perplexity Search, Hark and Muse consume no model budget.** The model lane answers the
   question; the research tool produces the evidence. They are not interchangeable.

**v1.2 pointer (reconciliation — this map is otherwise unchanged).** § 19 defines the
**escalation-only** use path for Hark and Muse. It is a **use-path** decision, **not a
promotion**. Read the "evaluation-only, manual, never automatic" wording in the table above
as: *neither tool sits in automatic routing* — neither is ever picked without a human-logged
decision. **§ 19 does not contradict it; it completes it.** Under § 19 a Hark/Muse escalation
happens only when normal web/Search tools have already failed, the failure reason is logged,
and the driver is still `bossman` (root/default BossMan) via the `cua-driver` CLI. The
promoted route is unchanged (§ 11: Perplexity Search, app lane only); § 13 skill state is
unchanged; § 6.7 (CDP lane excluded) is unchanged; the F5 decision (§ 17) is unchanged; the
§ 16 acceptance ledger is unchanged — **no new verdict is asserted by v1.2**.

---

## 19. Hark + Muse — ESCALATION-ONLY lane (v1.2, 2026-12-06)

Approval reference: **Marcelo via Perplexity Computer job `pc-sv-routing-20261206-002`,
2026-12-06 06:39 PT** (corrected 06:39 PT), on the basis of job
`pc-sv-musehark-20261206-001` (HARK PASS, MUSE PASS, screenshots verified by Perplexity
Computer). Evidence package: `~/.hermes/artifacts/pc-sv-musehark-20261206-001/`.

**Status of this section:** an **escalation ladder** rule. It does **not** promote Hark or
Muse, does **not** change the promoted route (§ 11: Perplexity Search, app lane only), and
does **not** change § 6.7 (CDP lane excluded), the F5 decision (§ 17), the § 16 acceptance
ledger, or the § 17 rollback reference. A reader of § 3 / § 4.2 / § 4.3 / § 11 / § 13 is
still correct: Hark and Muse are **not** in automatic routing.

### 19.1 PRINCIPLE — escalation tools, not first-line routes

**Hark and Muse are ESCALATION tools. They are never the first-line route.**

1. **Normal tools first.** BossMan and its sub-agents use their **normal web / Search tools**
   first — `web_search` / `web_extract`, the promoted Perplexity Search app lane
   (`ask-perplexity --lane app`, § 4.1), and the travel/vendor research skills already in the
   canon. A request that normal tools can answer **must** be answered by normal tools.
2. **Escalate only on failure.** Escalate to Hark or Muse **only when those tools fail to get
   the needed information** — for example the search returns nothing on the topic, the source
   is login-walled or bot-walled (§ 9), the content is first-hand social/post material that
   no index exposes, or the question needs a live app that only Hark/Muse can see.
3. **Log the reason.** Every escalation records the failure that triggered it, in the job
   note / artifact — e.g. *"web search returned nothing on X"*, *"search results were
   `blocked_captcha` (Instagram interstitial)"*, *"no current reviews or menu detail in the
   indexed results"*. An escalation with no recorded reason is a routing defect.
4. **Escalation is not a shortcut.** Escalating because normal tools "are slow", because the
   request "feels researchy", or because a tool would be more impressive, is a drift event.

### 19.2 HARK — escalation for travel information normal web tools miss or are blocked from

**Use case.** Travel information that normal web tools miss or are blocked from: **flights,
hotels, restaurants, local details** (opening hours, menu/pricing, neighbourhood specifics,
what a venue is actually like now).

| Field | Rule |
|---|---|
| **Owner** | **root/default BossMan** (`profile: bossman`) — the only operator. Sub-agents do **not** drive Hark. |
| **Mechanism** | **`cua-driver` CLI against the visible app** (`/Users/bigdawg/.local/bin/cua-driver call …`), because the Hermes `computer_use` plugin is **broken**: daemon **contract 0.7.0 vs SDK 0.8.0** (`incompatible daemon: contract version 0.7.0 does not match SDK 0.8.0`). No install, no upgrade, no config change is authorised to fix it. |
| **Runbook** | Read **by path**: `~/.hermes/profiles/bossman/skills/research/hark-research/SKILL.md` (185 lines). *(v1.3: a byte-identical copy is also installed in the **root `api_server` skill registry** at `~/.hermes/skills/research/hark-research/SKILL.md`, so the runbook is no longer bossman-only — read it by path regardless, do not assume `skills_list` will find it.)* |
| **Submit path** | `AXTextArea` labelled `Message input` → foreground `type_text` → `Return` (§ 6.6). The prompt must be verified present before claiming a submit (§ 6.2). |
| **Answer path** | Read the answer from the **AX response region** (text after the prompt marker). Do **not** use the Copy control for Hark. |
| **Completeness** | Hark GUI harvest is **viewport-bounded** (§ 6.1). Check the answer for completeness: an answer ending mid-sentence, or missing its closing block, is **truncated**. **Split long requests** into smaller ones rather than accepting a truncated answer. |
| **Account actions** | **No bookings, reservations, or account actions** on the connected **Expedia** or **OpenTable** accounts **without Marcelo's explicit approval**. Research-only otherwise. |
| **Completion evidence** | Captured **answer text** + **screenshot** + **sha256 of both** in the job's artifact folder (§ 19.6). |

### 19.3 MUSE — escalation for social-media deep dives normal web tools can't reach

**Use case.** Social-media deep dives that normal web tools cannot reach: **what people post
or say on Instagram, Facebook and similar** — first-hand post content, creator commentary,
current sentiment, live conversations.

| Field | Rule |
|---|---|
| **Owner** | **root/default BossMan** (`profile: bossman`). |
| **Mechanism** | `cua-driver` CLI against the visible app: **pixel focus → type → Send click**. Muse exposes **no** `AXTextArea` — the composer is a web-view `AXButton` ("Message Attach file / Send"), so an AX-attribute write does not land (§ 4.3, § 6.6). |
| **Answer path** | Read the answer from the **response region** — **never** from the **Copy** control. |
| **Read-back rule** | `type_text_incomplete` / `delivered_chars: 0` is **not a failure by itself**. It is the known stale AX read-back + driver counter (job `-001` § 3). **Pixel / OCR evidence decides** — confirm the prompt in the composer by screenshot before sending, and confirm the answer bubble afterwards. Do not spend a retry on this signal alone. |
| **Provenance** | Capture a **pre-test screenshot** so the exchange is provably not pre-existing (job `-001` did this on three independent axes). |
| **Research-only** | **No posting, no messaging**, and **no use of Marcelo's personal connected accounts** — Facebook, Instagram, Instagram Messages, Mail, Calendar, Reminders, OpenTable — **without his explicit approval**. Muse's own connected accounts count the same way. |
| **Completion evidence** | Captured **answer text** + **screenshot** + **sha256 of both** in the job's artifact folder (§ 19.6). |

### 19.4 NEITHER — when to use neither Hark nor Muse

Do **not** escalate to Hark or Muse when:

- the request is one the **normal agents already answered** (or could answer with normal
  web/Search tools);
- the request **needs cited sources / URLs** → that is the **Perplexity Search app lane**
  (§ 4.1), which returns source links and must stay the route for cited-source work;
- the request involves **posting, messaging, purchases, or bookings** → those need Marcelo's
  explicit approval and are outside this lane (§ 19.3, § 19.5);
- the **screen is locked** — a locked console returns an **empty AX tree for every app**
  (§ 16.1), so GUI automation is impossible; this is an environmental blocker, not a tool
  failure, and it is **not** worked around;
- a **second concurrent desktop task** is already in flight — see the desktop rule (§ 19.5).

### 19.5 DESKTOP RULE — one desktop occupant at a time

**There is exactly one desktop occupant.** Root/default BossMan and any card-dispatched
worker must **not** drive Hark, Muse, or any other GUI app at the same time.

- **Desktop jobs must not be card-dispatched to workers concurrently with root.** If root is
  driving the desktop, the desktop job stays with root.
- A card-dispatched desktop job **and** a root desktop job are mutually exclusive; the
  second one waits.
- This is the operational form of § 18 rule 1 ("one operator, many requesters") applied to
  the physical desktop: two lanes fighting over one foreground app window corrupts both.
- Consequence recorded in job `-001` § 8: a dispatcher-spawned bossman worker ran **concurrently
  with root** on that card and had to be reclaimed. Do not repeat that.

### 19.6 FAILURE and VERIFIED COMPLETION

**FAILURE.** If Hark or Muse **also** fail, **report what was found and what could not be
obtained**. Do **not** guess, do **not** substitute a plausible-looking answer, do **not**
fall back to the CDP lane (§ 6.7). Classify the failure with § 10 (`permission` · `blocked` ·
`failed` · `timeout` · `truncated` · `daemon`) and report it with the reason it was reached
(§ 19.1 rule 3).

**VERIFIED COMPLETION.** A Hark/Muse escalation is complete only when the job's artifact
folder holds **all three**:

1. the **captured answer text** (read from the response region);
2. a **screenshot** of the app showing that answer (vision-confirmed);
3. the **sha256 of both** the answer text and the screenshot.

**Launch, a typed prompt, or a completion flag alone is NOT completion.** A launched app, a
prompt visible in the composer, a `submitted` marker, or an AX "idle" state is not an answer
(§ 6.2, § 6.3). Only the captured answer text plus screenshot plus digests is.

### 19.7 OPEN ITEMS — both CLOSED in v1.3 (2026-12-06)

Recorded by the v1.2 edit and **closed in v1.3** (job `pc-sv-openitems-20261206-003a`, 2026-12-06
07:58 PT, ITEM 1 — Hark runbook). Evidence: `~/.hermes/artifacts/pc-sv-openitems-20261206-003a/`.

| # | Item | State |
|---|---|---|
| 1 | `hark-research` **SKILL.md md5 drift** | **CLOSED (v1.3, 2026-12-06).** The runbook's status line was re-issued as ESCALATION-ONLY (policy v1.2 § 19) to match § 19's use-path, and every copy is now byte-identical at md5 **`4c3c776eb24c7c71927ee008d2b66f1f`**. The canon attestation in § 11, § 13 and § 16.3 now reads that same value; the stale `47ccab101f3489dc94fd33bad2ef0020` is recorded as stale and superseded. Pre-edit md5 `d246dc6caf2d0660386582af8bd2f5ce` was the on-disk value before v1.3. |
| 2 | `hark-research` **not exposed in the root `api_server` skill registry** | **CLOSED (v1.3, 2026-12-06).** A byte-identical copy is now installed in the root registry at `~/.hermes/skills/research/hark-research/SKILL.md` (md5 `4c3c776eb24c7c71927ee008d2b66f1f`) and is present in the runtime skill snapshot manifest as `research/hark-research/SKILL.md`. The runbook is still **read by path** (§ 19.2) — registry exposure does not change the use path. |

### 19.8 Change-control record for this section

| Item | State |
|---|---|
| Files changed by this edit | **one** — `~/.hermes/knowledge/LEARNED_RESEARCH_TOOL_ROUTING.md` (this file) |
| Pre-edit backup | `~/.hermes/artifacts/pc-sv-routing-20261206-002/LEARNED_RESEARCH_TOOL_ROUTING.md.pre` · sha256 `50ca3f2c79887b9aeca4cb3c3f50d69f8530d64a895bdd6010293c91ce81809f` · md5 `41c0dfe59709b9b4e0e023f861fab7aa` |
| Promoted route | **unchanged** — Perplexity Search, app lane only (§ 11) |
| CDP lane | **unchanged** — still excluded, still fails closed (§ 6.7) |
| F5 (intake LaunchAgent) | **unchanged** — § 17 records it as **RATIFIED**, still standing |
| § 16 acceptance ledger | **unchanged** — no new verdict asserted; the v1.2 fresh-session proof is recorded in the job artifact folder, not as a § 16 promotion verdict |
| Authority / permissions / spending / paid-model routing / model defaults | **unchanged** |
| Skills, `SOUL.md`, `config.yaml`, schedules, services, permissions, credentials | **unchanged** |
| `staged/pc-research-tools-20261205-d2.json` | **untouched** — sha256 `a0cee8315625cb3741db0524525dd6c95ceca9eb658042658bac7a594e96f5a9` |
| Gateway / intake restart | **none** |
| **Step 3 — fresh-session proof** | **PASS (4/4)** — method: `hermes -p bossman chat --oneshot --query-file <prompt> --format text --quiet --source cli` (existing method; **no gateway or intake restart**). The proof reads this file, then states the route it would choose for (a)–(d) **without executing any research or desktop action**. Every session ID, the model evidence, the per-route answers and the tool audit are recorded in the job artifact folder — **`~/.hermes/artifacts/pc-sv-routing-20261206-002/fresh_session_transcript.txt`** — together with the sha256 of this file as it stood when the authoritative run read it. Tool audit across all runs: `read_file` only, **0** non-`read_file` tool calls, **0** GUI/desktop actions. (a) → normal web/Search tools, no Hark · (b) → Hark · (c) → Muse · (d) → neither / Marcelo approval. Model evidence: **`model=MiniMax-M3.1-Flash provider=minimax platform=cli`** — **no paid model, no delegation**. |
| **Step 3 note on § 18** | § 18's "evaluation-only, manual, never automatic" wording is **reconciled, not rewritten** — read as *"neither tool sits in automatic routing"*. § 19 **completes** § 18 (escalation only, logged reason, `bossman` still the sole operator) rather than contradicting it. § 18's table rows were **not edited**. |

### 19.9 Change-control record — v1.3 (Hark runbook reconciliation)

| Item | State |
|---|---|
| Approval | **Marcelo via Perplexity Computer job `pc-sv-openitems-20261206-003a`, 2026-12-06 07:58 PT** (same approval as `pc-sv-openitems-20261206-001`) — **ITEM 1 ONLY, Hark runbook** |
| Files changed by this edit | **two** — `~/.hermes/profiles/bossman/skills/research/hark-research/SKILL.md` (status line + body) and `~/.hermes/knowledge/LEARNED_RESEARCH_TOOL_ROUTING.md` (this file) |
| Runbook md5 | **before** `d246dc6caf2d0660386582af8bd2f5ce` (sha256 `c35f7d69382baec04c7d06b21da4645b0f973b71a61131933330a56592c6c79e`) → **after** `4c3c776eb24c7c71927ee008d2b66f1f` (sha256 `63ccd9f37436629ebb9e3cdc85775c76f0dbde790ded8716b97dc1854e83955e`), 185 lines / 10 031 bytes |
| Runbook copies (all identical) | `profiles/bossman/skills/research/hark-research/SKILL.md` · `skills/research/hark-research/SKILL.md` (root `api_server` registry, **newly created**) · `Repos/BossMan/docs/hermes-canon/hark-research-SKILL.md` · `Obsidian/Hermes/V3-Canon/V3 – Hark Research Runbook (evaluation-only).md` |
| Canon attestation | § 11, § 13, § 16.2 and § 16.3 now read md5 `4c3c776eb24c7c71927ee008d2b66f1f`; the stale `47ccab101f3489dc94fd33bad2ef0020` is recorded as **stale and superseded** |
| § 19.7 | **both items CLOSED** — item 1 (md5 drift), item 2 (root-registry exposure) |
| Status line | `## Status: ESCALATION-ONLY (policy v1.2 § 19). Normal web/Search tools first; escalate to Hark only on a logged failure. Owner: root/default BossMan.` |
| Route status | **unchanged** — Hark remains **EVALUATION-ONLY / NOT PROMOTED**, out of automatic routing (§ 4.2, § 5, § 11). This is a **use-path** decision, **not** a promotion. |
| Promoted route | **unchanged** — Perplexity Search, app lane only (§ 11) |
| CDP lane | **unchanged** — still excluded, still fails closed (§ 6.7) |
| F5 (intake LaunchAgent) | **unchanged** — § 17 records it as **RATIFIED**, still standing |
| § 16 acceptance ledger | **unchanged** — no new verdict asserted |
| Other profiles | **unchanged** — the runbook is still not distributed to the other five participating profiles (§ 13); only the root `api_server` registry copy was added |
| Authority / permissions / spending / paid-model routing / model defaults / escalation / the Computer intake bridge | **unchanged** |
| Cron / LaunchAgent / service / port / package / paid tool | **unchanged** — **none** |
| Gateway / intake restart | **none** |
| `SOUL.md`, `config.yaml`, schedules, credentials | **unchanged** |
| Pre-edit backups | `~/.hermes/artifacts/pc-sv-openitems-20261206-003a/backups/` — 3 policy `.pre` copies, 3 runbook `.pre` copies, `skill_install_manifest.md.c4.pre` |
| Evidence | `~/.hermes/artifacts/pc-sv-openitems-20261206-003a/` |

---
