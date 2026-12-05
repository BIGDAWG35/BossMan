**Version:** v4 · **Date:** 2026-12-05 · **Source:** `~/.hermes/knowledge/ROUTING-RULES.md` · **Status:** Current — auto-built from canon by build_spaces_v4.py; edit the source, not this copy

> Note: any LBC35/OpenClaw mention in this file is historical (retired 2026-09-30; BossMan does all delegation via kanban + route-card.sh). Health OS was deleted 2026-09-30. Where this file conflicts with "00 - Current State (2026-10-01).md", the Current State file wins.

# ROUTING-RULES.md — Hermes Routing Authority (V3 + Layer-2 closed-loop autonomy)


> **[RETIRED 2026-09-30]** LBC35/OpenClaw delegator + OpenClaw gateway retired per card `t_735da189`. Delegation is now BossMan via Kanban + `~/.hermes/bin/route-card.sh`. Historical references preserved for context.

> **CANONICAL SOURCE OF TRUTH** for Hermes routing.
> All mirrors (Obsidian `Hermes/V3-Canon/V3 – Model Stack and Routing.md`, GitHub `BIGDAWG35/BossMan` → `docs/hermes-canon/ROUTING-RULES.md`) are read-only views of this content.
> **Edit this file in `~/.hermes/knowledge/` only.**

**Date locked:** 2026-07-22 (Layer-2 closed-loop autonomy formalization)
**Source directive:** Marcelo — formalize the missing closed-loop autonomy layer; non-breaking canon update
**Status:** CANON — overrides any prior routing description in SOUL/AGENTS/OPERATINGBLUEPRINT where the topic overlaps

This is the **single canonical reference** for routing in Hermes. BossMan, every sub-agent, LBC35/OpenClaw, and every cron-driven workflow must read this before acting. V3 model roles + Perplexity Computer approval rules are unchanged; the new Layer-2 loop-enforcement sits on top of them.

---

## 1. Authority & ownership

| Layer | Owner | Does |
|---|---|---|
| Routing authority | **BossMan / Hermes** | ONLY orchestration authority. Routes work. Picks sub-agent lane. Picks model from V3 stack. |
| Delegator / router | **LBC35 / OpenClaw** | Designs plans, routes work — does NOT implement, test, or touch production secrets. |
| Lane owners | **builder, ops, trading, content, travel, qa-verification, research-intel, knowledge-canon, self-improvement, loop-engineering** | Execute tasks assigned by BossMan. Stay in their lane. Follow the 7-rule contract. Never pull Marcelo into the loop directly. |
| External intelligence | **Perplexity Search + Perplexity Computer** | Live web research, current facts, citations, multi-step browser workflows. Routed via `escalate_to_computer: yes` for Computer (10k credits/mo budget). |
| Single status surface | **BossMan only** | All operational updates, research summaries, opportunity alerts flow through BossMan to Marcelo. No other agent, cron, or LaunchAgent messages Marcelo directly. |

**Rule:** if anyone in the stack is about to ping Marcelo directly, route through BossMan first. If BossMan is the one pinging Marcelo, it must be a true V3 carve-out OR a verified final product ready for review.

---

## 2. V3 model roles (UNCHANGED — preserved verbatim)

| Model | When to use (canonical) |
|---|---|
| **Claude** (Anthropic, default + deep) | Deep architectural reasoning, complex cross-system troubleshooting, safety-sensitive work (auth / encryption / audit logging / PII), Step-5 QA on non-trivial changes touching money paths. **Mandatory for live-trade enablement and auth flows.** |
| **OpenAI** (GPT) | General reasoning, UI/marketing copy, polished prose, multi-modal tasks, Next.js/React/TypeScript code generation. |
| **DeepSeek** | Low-cost deep reasoning, technical validation, edge-case analysis, coding assistance, math/SQL, second opinion on architecture. **Mandatory for money paths and PII as secondary.** |
| **MiniMax-M3.1-Flash** | Default orchestrator + planner + router. Cheap bulk orchestration. SquarePayouts model/tool routing is owned by BossMan (see `LEARNED_SQUAREPAYOUTS.md` § "Model Selection — Task-Fit Routing", Permanent 2026-09-14): BossMan selects best-fit per task type, risk, privacy, cost, and quality; money-path/auth/PII/credentials/security/audit/public-financial work uses strongest appropriate model + Step-5 red-team QA. |
| **Llama / local (Ollama)** | Privacy-sensitive tasks, repeatable bulk work, summaries, first-pass code. Native Metal GPU acceleration on M4 Max. |

Detailed policy lives in `LEARNED_V3_MODEL_STACK.md`. This doc references it.

---

## 3. Perplexity usage rules (UNCHANGED — preserved verbatim)

| Tier | Tool | When | Cost discipline |
|---|---|---|---|
| Tier 1 — Cache & Reuse | `session_search`, `~/.hermes/knowledge/`, Obsidian, GitHub | Always check first. Reuse existing artifacts before any new model call. | Zero |
| Tier 2 — Local | Ollama + Llama | Summaries, drafts, extraction, cleanup, formatting, first-pass code | Zero |
| Tier 3 — General cloud | MiniMax-M3.1-Flash | Orchestration, routing, routine ops | MiniMax budget |
| Tier 4 — Specialist cloud | DeepSeek / OpenAI / Claude | When Tier 2/3 won't do (specialty work) | Pay-per-call |
| Tier 5 — Perplexity Computer | Computer Use / MCP | Multi-step browser workflows that genuinely justify credits. Requires `escalate_to_computer: yes` flag + 10k credits/mo budget. | Credits — track per use in kanban |

**Perplexity-first rule (permanent 2026-06-26):** "BossMan is stuck" means "BossMan needs Perplexity / search tools" — NOT "BossMan needs Marcelo." Apply to **every** agent in the stack.

**Research-tool routing (active, v1.1 — 2026-12-04):** which external tool produces the evidence, and what may be claimed about its output, is governed by `~/.hermes/knowledge/LEARNED_RESEARCH_TOOL_ROUTING.md`. It does not change the resolution order above.

### 3.1 Runtime cron/PM2 closure (Permanent 2026-09-15)

Unattended cron and PM2 jobs route to **M3 or Ollama only**. DeepSeek is helper-only and must NEVER be an automatic primary or fallback provider for cron/PM2. MiniMax must NEVER be an automatic fallback provider for cron/PM2 (M3 may be the explicit primary when chosen by BossMan, but the *fallback* chain for cron/PM2 runtime is Ollama-local only). Claude and OpenAI are interactive planning / architecture / quality / risk-gated review models — they are NOT unattended runtime defaults.

Each job in `~/.hermes/cron/jobs.json` carries an explicit `provider` + `model` and `fallback_chain: []`. Unapproved / unavailable routes fail LOUD with a kanban alert rather than silently consuming paid tokens. Risk-gated jobs (money paths, security, SquarePayouts state, Binance, MoneyPipeline, pmd-watchdog) are pinned to Ollama because Ollama never goes down — failure there means true infrastructure failure, not token spend. `reasoning_effort` is `false` in every dispatching profile (core + ops). Full policy lives in `LEARNED_V3_MODEL_STACK.md` §Drift Closure 2026-09-15.

---

## 4. The Layer-2 closed-loop autonomy rule (NEW — Permanent 2026-07-22)

This rule is **additive**. It does not change V3 model roles, Perplexity Computer approval, or LBC35's delegator-only role. It formalizes the closed-loop pattern that V3 already implies, so future agents don't drift back to "ask Marcelo to interpret" or "ask Marcelo to relay."

### 4.1 The enforced 7-stage loop

Every non-trivial request from Marcelo (or auto-triggered by the stack) MUST run through these stages. BossMan enforces them; sub-agents inherit them; no stage may be skipped unless the work is genuinely trivial (a direct question or a one-line patch).

```
1. INTAKE          → BossMan creates/updates a Kanban card. Captures: project tag, scope, deliverable, Marcelo-only decisions (none, ideally).
2. RESEARCH        → BossMan (or the assigned sub-agent) checks blueprint + LEARNED_* docs + Obsidian + kanban comments. If still uncertain, calls Perplexity via Brave / Computer Use. NEVER asks Marcelo to interpret external facts.
3. DESIGN / PLAN   → BossMan picks sub-agent lane from the V3 stack, picks model from LEARNED_V3_MODEL_STACK, produces a plan with: scope, schema/UI/API surface, phase breakdown, acceptance criteria, QA gates.
4. EXECUTE / BUILD → Sub-agent implements. BossMan tracks the run via the kanban dispatcher. Sub-agents do not autonomously message Marcelo.
5. STEP-5 VERIFY   → DeepSeek (default) or Claude (safety-sensitive) runs the Step-5 verifier on the implementation. Verdict file attached to the kanban card. FAIL → loop back to stage 4. PASS → continue.
6. KNOWLEDGE CAPTURE → Anything reusable (library quirk, vendor behavior, recurring fix pattern, Marcelo preference) gets saved to `~/.hermes/knowledge/LEARNED_*.md`, Obsidian, and the matching Perplexity Space. NOT left in chat-only reasoning.
7. FINAL DELIVERY  → Single 7-rule-format report to Marcelo. What I did → What is now true → Evidence → Marcelo-only decisions (ideally empty). No raw sub-agent output. No relay. No "should I verify this?" questions.
```

### 4.2 What Marcelo is NOT

Codified as a permanent negative rule — agents must never put Marcelo in any of these roles:

- ❌ **Relay** between BossMan and Perplexity / sub-agents / tools
- ❌ **Log interpreter** — stack reads logs, decides, acts
- ❌ **Glue** between BossMan and sub-agents (handoffs are stack-internal)
- ❌ **Step-by-step command operator** — BossMan writes + runs commands
- ❌ **Browser QA tester** — browser QA + Step-5 QA are agent-owned
- ❌ **Knowledge carrier** — durable lessons go to `~/.hermes/knowledge/`, not chat
- ❌ **Model picker** — model selection is automatic from `LEARNED_V3_MODEL_STACK.md`
- ❌ **Sub-agent picker** — lane selection is automatic from V3 sub-agent roster
- ❌ **"Go ask Perplexity" prompter** — Perplexity-first is automatic

### 4.3 The 8 implementation details that make the loop automatic

Every agent in the stack must encode these as automatic behavior (not options):

1. **Final outputs only.** Marcelo sees finished, verified products. No raw sub-agent output. No intermediate state.
2. **Perplexity-first for unknowns.** External, factual, technical, vendor, library, API, DB, framework, scientific unknowns → Perplexity via Brave / Computer Use. Never Marcelo.
3. **Real verification before DONE.** Step-5 PASS verdict + P5 self-verify checklist (`localhost + Tailscale + DB + PM2 + touch surfaces`) must be attached to the kanban card before status flips to `done`.
4. **Knowledge capture is mandatory.** Reusable insights go to `~/.hermes/knowledge/LEARNED_<DOMAIN>.md` (or a dedicated skill) on the same session they're discovered. Skills for procedures; memory for facts; not chat-only.
5. **Single-verdict reports.** PASS / PASS-WITH-FIX / CHANGE-RECOMMENDED / BLOCKED-ON-MARCELO. No A/B/C choice prompts unless policy explicitly forces one.
6. **Report order is canonical:** what I did → what is now true → evidence → Marcelo-only decisions.
7. **Escalation only for true business/source-of-truth decisions.** Vendor/billing, security, real product-direction, infra-port/HTTPS changes, bot-orchestration changes. Everything else: agent stack.
8. **Loop is enforced by kanban dispatcher.** Every non-trivial change runs on a parent card with `qa_required: yes`, `verify_against`, `accept_when`. Drift symptoms (`ask Marcelo to interpret`, `ask Marcelo what this means`) trigger `drift-fix` cards.

### 4.4 Sub-agent lane discipline (lock-in)

Sub-agents **must** stay in their assigned lane and report back via BossMan. They must NOT:

- Skip Step-5 verification because "it's small"
- Push findings directly to Marcelo (use the kanban card)
- Recreate or replace any layer of the loop (research, plan, build, verify, capture, deliver)
- Treat LBC35/OpenClaw as a worker (it's a delegator/router)
- Send Telegram messages outside the BossMan routing layer

If a sub-agent discovers a gap in the loop (missing skill, missing tool, missing playbook entry), it opens a `drift-fix: <gap>` kanban card. BossMan addresses the gap. The work continues.

### 4.5 Drift signals (extend the weekly drift-scan pattern set)

The weekly drift-scan cron extends its pattern set to include the new Layer-2 violations:

- `t_*` card `summary`/`comments` contains "ask Marcelo to interpret", "ask Marcelo what this means", "ask Big Dawg to relay", "ask Perplexity first" (as an open question rather than an action already taken)
- Sub-agent `output` text contains "need to ask Marcelo", "Marcelo should know", "what does this log mean" (when the answer is in Perplexity + tools)
- Kanban card moves to `done` without a Step-5 verifier verdict file attached
- A `drift-fix: <gap>` card is needed when Perplexity is unreachable, the agent doesn't know which Space/thread to read, or the blueprint is missing a runbook entry

`drift-fix` cards are auto-created by the drift-scan; the weekly cron logs to `~/.hermes/logs/drift-scan.log`.

---

## 5. V3 carve-outs (UNCHANGED)

These remain the ONLY legitimate reasons to interrupt Marcelo mid-execution:

- **Security change** — auth flow, data retention, encryption, customer-visible terms, permissions, token issuance, audit logging
- **Major infra change** — new PM2 process, new port, new external service, new cron, new LaunchAgent, public-internet exposure, hostname or Tailscale change
- **Bot / orchestration change** — new sub-agent role, dispatcher behavior change, escalation matrix change
- **Vendor / billing decision** — paid plan upgrade, new SaaS, contract change
- **Product-direction decision** — pricing, target market, scope pivot, customer-facing positioning
- **Final product review** — when the system is fully built, QA'd, and ready to ship
- **Final incident postmortem sign-off** — at Marcelo's discretion, ONLY after the agent has already written the postmortem

Everything else is agent-owned.

---

## 6. Loop-enforcement verification

A monthly loop-enforcement review (the "closed-loop audit") runs to confirm:

- BossMan owns every status surface that touches Marcelo
- Sub-agent lanes don't leak into each other
- The 7-stage loop runs end-to-end on every non-trivial kanban card (sample 10 random cards per month)
- Knowledge capture rate: % of new insights that landed in `~/.hermes/knowledge/` vs chat
- Drift-fix cards: time-to-resolution stays under 1 session

Review output lands in `~/.hermes/logs/loop-enforcement-review-YYYY-MM.md` and is mirrored to `50_Phase-Reports/` in Obsidian.

**Build-metrics integration (Permanent 2026-07-22, Card B):** The closed-loop health data above is also surfaced as a per-month "Loop Health" section in `~/.hermes/knowledge/BUILDMETRICSYYYY-MM.md`, derived by parsing the `routing_ledger` block in kanban card bodies. Four additive keys (`loop_complete`, `missing_stages`, `perplexity_first`, `knowledge_capture`) are documented in the historical PHASEREPORT (archived 2026-08-31 at `~/.hermes/profiles/ops/cron/output/t_rule9_archive_untracked_knowledge_20260831/`) and parsed by `~/.hermes/scripts/build-metrics-monthly.sh`. Existing cards without these keys remain valid (parsers report "unknown", not failure).

---

## 7. Companion docs

- `~/.hermes/knowledge/ROLES_AND_CHAIN_OF_COMMAND.md` — who does what
- `~/.hermes/knowledge/LEARNED_V3_MODEL_STACK.md` — which model for which task
- `~/.hermes/knowledge/LEARNED_V3_TOKEN_ECONOMICS.md` — reuse, don't re-pay
- `~/.hermes/knowledge/LEARNED_7_RULE_CONTRACT.md` — the 7-rule contract that this doc extends
- `~/.hermes/knowledge/LEARNED_SUB_AGENT_MASTER_BLUEPRINT.md` — per-lane discipline + handoff contracts
- `~/.hermes/knowledge/PHASEREPORT.md` — archived 2026-08-31 to `~/.hermes/profiles/ops/cron/output/t_rule9_archive_untracked_knowledge_20260831/`; preserved byte-equal; NOT ACTIVE CANON
- `~/.hermes/knowledge/LEARNED_7_LAYER_ARCHITECTURE.md` — seven-layer stack (Perplexity → M3 → DeepSeek/Llama/OpenAI → Llama → DeepSeek QA → Claude docs → Perplexity Computer)
- `~/.hermes/skills/troubleshooting-backup-and-revert/SKILL.md` — Rule #8 executable form (snap → fix → verify → auto-revert)
- `~/.hermes/knowledge/AUTOMATION_INVENTORY.md` — registered helper scripts + cron justifications

---

## §X. Pre-troubleshoot mandatory backup — Rule #8 cross-link (Permanent 2026-08-06)

Every non-trivial mutation in this routing-rule's scope (config.yaml, cron/jobs.json, PM2 manifests, infra manifests, important scripts, governance canon) MUST be backed by a current git snapshot before the mutation. The full rule lives in `LEARNED_7_RULE_CONTRACT.md` Rule #8 and the executable form is the `troubleshooting-backup-and-revert` skill. Marcelo is never asked to retype configs or rerun commands — the git history is the source of truth.

Drift signal: a sub-agent applies a non-trivial routing-rule fix without first running `git-snapshot-before-fix.sh` → `t_drift_snap_rule_violation_<date>` card.

---

## §Y. ServiceChannel integration routing (Permanent 2026-11-24, card `t_bfde1dee`)

> **Before planning or implementing anything involving ServiceChannel, retrieve `~/.hermes/knowledge/integrations/servicechannel/README.md` and the relevant playbooks. Verify the current official operation schema and account permissions before making implementation decisions or executing writes.**

- **Retrieval tags:** `ServiceChannel`, `maintenance`, `work orders`, `facilities management`, `CMMS`, `providers`, `assets`, `proposals`, `invoices`, `webhooks`, `OAuth`.
- **Canon pointer:** `~/.hermes/knowledge/LEARNED_SERVICECHANNEL.md`. **Package:** `~/.hermes/knowledge/integrations/servicechannel/` (spec snapshot + 56 page snapshots + 14 documents + operation index).
- **Discovery:** `LEARNED_INDEX.md` → ServiceChannel row → pointer → `README.md` routing table → skill `servicechannel-integration`.
- **Scope guard (Permanent):** research-only until an authorized card exists. No app registration, no account creation, no authenticated call, no vendor-side mutation (work order, note, attachment, webhook, check-in/out, proposal approval, invoice) without Marcelo's explicit approval. Money actions (invoice submit, proposal approve, NTE/spending-limit change) are V3 carve-outs and additionally require a local pre-flight validation gate.
- **Staleness:** the package is a dated snapshot (spec SHA-256 `d490d659…fec98`, sources retrieved 2026-11-24). Before any build: re-fetch the spec + guides, diff against the stored checksum, recheck auth/permissions/endpoints/limits/webhooks, then test in an authorized sandbox. Until that revalidation is recorded in `sources-and-change-log.md`, the package is **stale** and must not be cited as current.
- **Known traps (read before quoting an endpoint):** invoice collection reads are `GET /odata/invoices` only (no `GET /invoices`, no invoice attachment endpoint); work-order attachments are **multipart/form-data**, not base64; the spec's priority lookup is `GET /priorities` (the guide's `GET /workorders/priorities` is absent from the spec — conflict C-18); the spec carries **three** conflicting work-order status vocabularies (C-20); error codes are overloaded — branch on the internal code + message family, never the HTTP status alone (C-21); a spec `required` array is **not** a runtime rule — check-in/out `required=['Latitude','Longitude']` is conditional on work type, XML permission and `ActionStatus=Cancel` (C-3); `UserId` (request) and `MechanicId` (response) are **distinct** identifiers for one connected check-in/out pair; notes paging is **SPEC-only**; the duplicate/recall filters differ between the guide and the spec (C-22). Full register: `open-questions.md` (**C-1 … C-23**).
- **Verification state:** four read-only lanes (auth **COMPLETE**; webhooks / work orders / financial **PARTIAL**) plus **two** fresh-context retrieval probes (**PASSED**, `deleg_9918d0a5` and `deleg_4a4896f3`) plus a late work-order canonical amendment (card `t_ad9b23bc` → gates **WO9–WO15**, open questions **Q-WO-17…Q-WO-26**, conflict **C-23**). The lanes corrected real errors in our own drafts; see `sources-and-change-log.md` §7 (change log: §5).

---

*This is the routing rule. Every BossMan decision and every sub-agent handoff checks against it.*