---
name: hark-research
description: "Escalation-only travel/social discovery via Hark app (policy v1.2 §19)."
tags: [research, hark, social, travel, escalation-only, gui-automation, bossman]
related_skills: [perplexity-search-research, programmatic-search-api, candidate-tool-evaluation]
metadata:
  hermes:
    tags: [research, hark, social, travel, escalation-only, gui-automation, bossman]
    category: research
    related_skills: [perplexity-search-research, programmatic-search-api, candidate-tool-evaluation]
---

# Hark — supplemental social/travel discovery route

## Status: ESCALATION-ONLY (policy v1.2 § 19). Normal web/Search tools first; escalate to Hark only on a logged failure. Owner: root/default BossMan.

Hark is a **supplemental** tool for social / travel / interactive-site research
where the desired evidence is **first-hand posts and replies** rather than a
synthesised answer with citations. It does **not** replace Perplexity Search as
the primary research/advice tool, and it is not part of routine routing.

## Escalation rule (policy v1.2 § 19)

**Hark is an escalation tool, never a first-line route.**

1. **Normal tools first.** Use `web_search` / `web_extract`, the promoted Perplexity Search app
   lane (`ask-perplexity --lane app`), and the travel/vendor research skills already in the canon.
   A request that normal tools can answer **must** be answered by normal tools.
2. **Escalate only on failure.** Escalate to Hark only when normal tools fail to get the needed
   information — search returns nothing on the topic, the source is login-walled or bot-walled, the
   content is first-hand social/post material no index exposes, or the question needs a live app
   only Hark can see.
3. **Log the reason.** Every escalation records the failure that triggered it in the job note /
   artifact. An escalation with no recorded reason is a routing defect.
4. **Escalation is not a shortcut.** Escalating because normal tools are slow, because the request
   "feels researchy", or because a tool would be more impressive is a drift event.

**Owner: root/default BossMan** (`profile: bossman`) — the only operator. Sub-agents do **not**
drive Hark. One desktop occupant at a time (§ 19.5): root and a card-dispatched worker must never
drive the desktop GUI at the same time.

**Automation, not an API.** Hark (`Hark.app`, bundle `com.harklabs.hark.mac`,
version `0.1.26`, Developer ID `Hark Labs Inc (QRQ2SYQCTN)`) is driven through
`cua-driver` accessibility-tree automation: submit via the AX text area, then
harvest the answer by reading the AX tree. **No API.** `api=False` in the
verified run.

It is **session-dependent**: it needs a signed-in app and a healthy `cua-driver`
daemon. Treat it as an assistive route.

## When to use

- Recent first-hand social posts about a place, product, event, or topic.
- Travel discovery where the signal is in local social discussion.
- Interactive-site research where a logged-in web view is the only access path.

**Not** for: objective factual/technical questions (use
`perplexity-search-research`); anything where a citation-backed synthesised
answer is required; anything requiring guaranteed-complete extraction (see
"Known limit" below).

## Known limit — retrieval truncation (read this before trusting an answer)

**Status: this section describes the GUI harvest only, and the limit is avoidable.**

The AX-tree harvest is **window-bounded**. On the verified 2026-12-04 GUI run the answer was
captured at **3 043 characters** and cut **mid-line** partway through the third of four requested
posts.

**Superseded 2026-12-04 (job `pc-research-tools-20261204-c3`):** this is a **GUI-harvest artefact,
not a property of Hark**. The same signed-in account, driven over Hark's own authenticated API
**retrieval** path (`GET /api/messages/history`), returned the **complete 4 393-character** answer
with all four enumerated posts and their URLs — validated against the `-a` GUI answer, which was the
truncated one.

**Narrowed 2026-12-05 (after the independent QA check, card `t_c1d1764c`):** `-c3` did **not**
submit the brief and did **not** exercise `POST /api/messages/send`. It re-retrieved the answer the
**`-a` GUI run** had produced. The retrieval path is proven; the **submit** path was unproven until
the 2026-12-05 close-out, which submitted the matched Lisbon brief end-to-end over the API (one
submission, tag `pc-research-tools-20261205-closeout-B-HARK`, HTTP 200, complete **4 544-character**
answer — `artifacts/pc-research-tools-20261205-closeout/acceptance/B_social_travel/`).

Consequences you must respect:

- If you harvest via the GUI AX tree, an answer that ends mid-sentence, or that lacks the closing
  "still to verify"/summary block the brief asked for, is **truncated**. Record it as truncated.
- Never present a truncated extraction as a complete enumeration.
- Where the API path is available, prefer it — it returns the full answer.
- The limit is a **retrieval-completeness defect of the GUI path**, not a submit failure — the
  submit and the answer both succeeded either way.

**Route status:** ESCALATION-ONLY, **NOT PROMOTED** (policy v1.2 § 19). The matched Lisbon brief
**has now been submitted end-to-end** through this route (2026-12-05), so the *procedure* is
proven; **promotion is a separate decision that has not been taken**
(`LEARNED_RESEARCH_TOOL_ROUTING.md` § 12). § 19 is a **use-path decision, NOT a promotion** — the
promoted route is unchanged (§ 11: Perplexity Search, app lane only).
**Install state, reconciled 2026-12-06 (job `pc-sv-openitems-20261206-003a`):** this runbook is
installed in the **`bossman` profile**, in the **root/default registry**
(`~/.hermes/skills/research/hark-research/SKILL.md` — root/default BossMan is the § 19.2 owner),
and in the canon mirrors (`~/Repos/BossMan/docs/hermes-canon/hark-research-SKILL.md` and the
Obsidian `V3 – Hark Research Runbook (evaluation-only).md`). It is deliberately **not** distributed
to the other five participating profiles — the § 19.2 owner is root/default BossMan and
sub-agents do not drive Hark. **Its md5 is published in the canon, not inside this file** (a file
cannot contain its own md5): see `LEARNED_RESEARCH_TOOL_ROUTING.md` § 13 / § 16.3.

## Input contract

- One question naming the **number of items** wanted, the **platforms** wanted,
  the **date window**, and the **evidence fields** required (author, date, URL).
- Embed a unique **task ID** as a leading tag so a submission can be identified
  and never duplicated, e.g. `pc-research-tools-20261204-a-HARK`.
- Nothing sensitive in the prompt.

## Permitted actions

- Submit one question, harvest the AX tree, persist the raw answer and its
  per-item evidence.
- **Never**: post, reply, like, follow, DM, sign in/out, change settings, or
  read a logged-in account beyond the research question itself. Use only the
  user's own session — never another person's.

## Procedure

1. **Check the daemon.** `cua-driver` must be up (`cua get_window_state`).
   Restart the **existing** daemon on demand; do not install a new service.
2. **Launch / focus** `Hark.app` and confirm the composer is present in the AX
   tree.
3. **Submit**: `AXTextArea` present → `type_text` with
   `delivery_mode: foreground` → `Return`. Foreground delivery is required; AX
   attribute-setting does not fire the web view's state.
4. **Harvest**: poll the AX tree for the assistant response; scroll the
   conversation to load the remainder; read the response text.
   `cua-driver` exposes the AX tree but **not** the DOM, so the answer cannot
   be copied via a DOM selector — it must be read from AX nodes.
5. **Persist** the raw answer **verbatim** under
   `~/.hermes/artifacts/<job-id>/` — e.g. `<job-id>/hark_answer.md` (raw text)
   and `<job-id>/hark_result.json` (structured: `state`, `mechanism`, `api`,
   `answer_chars`, `items[]` with per-item URLs).
6. **Report honestly**: number of items actually evidenced, which were fully
   readable, which were snippet-only (login wall), and whether the harvest was
   truncated.

## Evidence quality gate

- Each claimed post needs a **source URL** and enough context to identify it
  (author + date + quoted detail) to be counted as evidenced.
- A **snippet** behind a login wall is **not** a fully-readable post — label it
  as such. On the verified run, Instagram items were snippet-only for this
  reason.
- If a post is described as "clean, first-hand, fully readable, and inside the
  requested date window", that claim must be checkable from the harvested text.

## Timeout and retry budget

- **Max 2 retries per job.**
- A retry must not duplicate a submission: check the task-id tag is already in
  the thread before re-sending.

## Failure classes (observed on this box)

| Reason | Meaning | Action |
|---|---|---|
| `cua daemon not running` | daemon died mid-run | restart the existing daemon, retry within budget |
| `no Hark window` | app not running | relaunch, retry within budget |
| `AXTextArea not found` | composer not in AX tree | focus the window, retry within budget |
| `answer truncated` | harvest cut mid-line | **not a failure** — record the truncation (§ Known limit) |

## Approved fallback

If Hark fails: retry within budget → fall back to `perplexity-search-research`
for a citation-backed answer on the same topic → if first-hand social evidence
is still required, record the route as unavailable. Do **not** substitute a
login-walled or snippet-only source for a first-hand post and call it evidenced.

## Cleanup / resume

Restore any user clipboard content the harvest touched. To resume a job, look
for the task-id tag in the existing thread first and **continue** that thread
rather than starting a new submission.

## Canon

`~/.hermes/knowledge/LEARNED_RESEARCH_TOOL_ROUTING.md` — research-tool routing
policy (§ 19 Hark escalation-only lane: escalation boundary, per-tool limits,
failure taxonomy, platform-accessibility baseline).
