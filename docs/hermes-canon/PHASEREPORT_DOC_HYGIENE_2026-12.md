# PHASEREPORT_DOC_HYGIENE_2026-12.md — December 2026 Doc Hygiene Review

## 2026-12-01 — Monthly Doc Hygiene: NEEDS-WORK (D1: 0, D2: 1, D3: 5)

*Header units (Nov-comparable, locked this cycle): `D1` = case-dup pairs found · `D2` = mirror
md5 mismatches · `D3` = D3-scoped P2 findings. Nov used the same P2-count convention for `D3`
(Nov: `D3: 6`). Derivation of `D3: 5` → §5 items 1, 2, 3, 4, 7. See §8.*

**Review Date:** 2026-12-01 · **Goal Card:** t_f42ecbe1 · **Review Card:** t_2407c1f3
**Reviewer:** ops · **Spec:** `~/.hermes/knowledge/GOAL-LOOP-DOC-HYGIENE.md`
**Verdict:** **NEEDS-WORK** (P0=0, P1=2, P2=8 — no escalation to Telegram; P0=0 → local-only delivery per Step-4 decision point)

---

## 1. Summary

- **Overall hygiene grade: NEEDS-WORK.** Canon integrity is clean — 0 P0. Kernel docs are
  byte-identical across canon + both mirrors, case-dup is 0, broken cross-refs are 0.
  Two P1 items carry forward: the known `publish_holds` operator-review pair (unchanged
  since Nov) and one **new** P1 — the byte-equal archived `PHASEREPORT.md` evidence file
  is **absent from its canonical path** and the path is inside a cron-output directory
  subject to pruning.
- **INTAKE grade: PASS** (P0=0, P1=1, P2=8) — confirmed by independent re-measurement.
- All D1/D2/D3 scope was executed directly by this review card (Step 3) against live
  state; every number below is backed by tool output, not by INTAKE assumption.
- **New this cycle:** the missing byte-equal archive is a **regression from Nov** —
  Nov's D3 addendum treated that file as intact evidence.

---

## 2. Case-dup status (D1)

- **Pairs found: 0 · after inode verify: 0 · deleted: 0 · remaining: 0**
- **0 case-dup pairs, 0 bytes wasted, 0 deleted** — no work manufactured.
- Detector: `~/.hermes/skills/autonomous-change-pipeline/scripts/detect-case-dup-pairs.sh ~/.hermes/knowledge/`
- Evidence: `~/.hermes/knowledge/PHASE3_PIPELINE/_tmp/casedup_2026-12.txt` (135 bytes)

```
=== CASE-DUP DETECTION REPORT ===
Directory: /Users/bigdawg/.hermes/knowledge/
Pairs found: 0
Wasted bytes (byte-identical): 0 (0 KB)
```

- No pair required the `stat -f%i` upper/lower inode protocol (nothing was flagged),
  so no deletion was considered and none was performed. No P0.

---

## 3. Mirror status (D2)

- **Pairs checked: 102 · matches: 101 · mismatches: 1 · missing src: 0 · missing dst: 0**
  (101 managed pairs all match; the 1 mismatch is the `publish_holds` pair below, which is
  skipped by design. **102 = 100 pre-existing pairs + 2 added by this cycle** for this report's
  own Step-4 mirroring. The +2 are not drift and must not be reported as drift next cycle.)
- **K stale mirrors: 1 · J in P0 (kernel-doc drift): 0 · L auto-synced: 0 · M escalated: 1**

| Pair | Canon md5 | Mirror md5 | Lines | Disposition |
|---|---|---|---|---|
| `knowledge/LEARNED_CRYPTO_INTELLIGENCE.md` → `Repos/BossMan/docs/crypto-trading-intelligence/LEARNED_CRYPTO_INTELLIGENCE.md` | `0dc4ed67169331099f58f0dde14e9303` | `2b1e48ed9f1fba1cddd1862dc54f66e5` | 194 vs 473 | **publish_holds — operator review required. NOT synced.** |

- The single mismatch is a declared `publish_holds` destination in `~/.hermes/config/canon_mirrors.json`.
  Per `canon_mirror_sync.py`, it is a real mirror pair whose canon delta is a large structural
  rewrite (>500 lines) that would add live-account / live-path detail to the **public** BossMan
  repo. Left untouched — release requires operator review, not a code change. Carried from Nov P1-1.
- **0 mirrors were auto-synced.** No canonical pair drifted, so no `cp` was needed and none was made.
- **Kernel-doc md5 — verified across canon + Obsidian + GitHub (all MATCH):**

| Kernel doc | Canon md5 | GitHub | Obsidian |
|---|---|---|---|
| `SOUL.md` | `49a95c16eda3d2c310446a17784c6749` | MATCH | MATCH (both `SOUL.md` and `V3 – SOUL.md`) |
| `AGENTS.md` | `026bfc1cf44ff4a6cdeac8cc68a171f2` | MATCH | MATCH |
| `knowledge/ROUTING-RULES.md` | `cbf942e2636c8fef84efafde6df412a8` | MATCH | MATCH (`V3 – Routing Rules.md`) |
| `knowledge/PHASEREPORT.md` | `3253e60b112be32bd62374dbc6ae944e` | MATCH | MATCH (`V3 – PHASEREPORT.md`) |

- **Mirror topology:** `~/Repos/BossMan` · `origin https://github.com/BIGDAWG35/BossMan.git`
  (PUBLIC) · branch `main` · `git log -1` = `d45ccd57ccb3d18f27cf1a7903979e929f4a613f`
  "spaces v4 build 2026-11-28". No repo was created; no topology change was made.
- **`~/Projects/BossMan` was never probed** — stale path (empty `cache/` stub, no git repo).
  Probing it regenerates a false "GitHub mirror missing" P1 every cycle.

---

## 4. PHASEREPORT + cross-ref status (D3)

### 4a. Cross-ref scan — **0 broken**

- 801 canon `.md` files walked; fenced blocks and inline code spans stripped before link extraction.
- **2 real relative `.md` links** found, **0 broken** — both resolve:
  `GOAL-LOOP-SECURITY_PM2.md` (1), `GOAL-LOOP-DOC-HYGIENE.md` (1).
- The other link-shaped strings in canon are documentation examples inside code fences and
  are correctly excluded.

### 4b. Scope & STOPs coverage — **6 / 305** (substring), **4–5 / 305** (strict heading)

| Tree | `SKILL.md` | Substring | Strict `^#{1,6}` heading | Strict, ≤3-space indent tolerated |
|---|---|---|---|---|
| `~/.hermes/skills/` | 305 | **6** | 4 | 5 |
| `~/.hermes/profiles/**/skills/` | 816 (real) / 819 (incl. 3 vendored `node_modules`) | 0 | 0 | 0 |
| **Combined** | **1121** (real) / 1124 (raw) | **6** | 4 | 5 |

- The 6 (substring): `goal-loop`, `autonomous-change-pipeline`, `devops/incident-response`,
  `devops/pm2-health-check`, `devops/migration-playbook`, `devops/kanban-orchestrator`.
- **Strict-heading count is definition-sensitive — both numbers reported.**
  `autonomous-change-pipeline/SKILL.md` carries its heading as `" ## Scope & STOPs …"`
  (one leading space), so a column-0 `^#{1,6}` anchor scores **4** while an indent-tolerant
  anchor scores **5**. `goal-loop/SKILL.md` uses the phrase in body prose only and scores under
  neither definition. INTAKE recorded 5 (indent-tolerant); both are correct for their definition.
- **Not a P0.** `> 5` skills missing Scope & STOPs is a hardening gap, not a routine miss.
  Bulk remediation is a protected skill-writing lane — Nov card `t_f06a99ab` (builder) is still
  **blocked** after 2× agent timeout, follow-on `t_7f11e35d` still **todo**. Ops does not write
  skill bodies. No write performed by this card.

### 4c. PHASEREPORT state — **P1: byte-equal archive MISSING**

- `~/.hermes/knowledge/PHASEREPORT.md` is a **33-line archive pointer** (not the 31 quoted in
  the card body — the +2 is the 2026-11-03 path annotation added by Nov card `t_483f4239`).
  It was **not** appended to or edited by this card.
- **P1-2 (NEW): the byte-equal evidence file is absent.**
  `~/.hermes/profiles/ops/cron/output/t_rule9_archive_untracked_knowledge_20260831/PHASEREPORT.md.original_byte-equal`
  does not exist — the **entire** `t_rule9_archive_untracked_knowledge_20260831/` directory is
  gone from `~/.hermes/profiles/ops/cron/output/` (which now holds only 3 unrelated dirs).
  **Root cause:** that path lives under a **cron output directory**, and cron output retention
  (`auto_prune` / `retention_days`) deletes whole run directories. A permanent evidence artifact
  was parked in a disposable location.
  **Content is NOT lost and is byte-verifiable:** the 2026-10-01 audit backup at
  `~/backups/hermes-md-audit-20261001/expanded/HERMES_HOME/profiles/ops/cron/output/t_rule9_archive_untracked_knowledge_20260831/PHASEREPORT.md_archived_20260831.md`
  contains the provenance header + original content; stripping the **822-byte** header yields
  exactly **224,043 bytes** whose SHA-256 is
  `bf8497d3702562dc6ee35ff8c6eda718b57128dc3ca32bbbc33dac338e79b989` — **the documented
  byte-equal hash, matched exactly.** Escalated as a child card (restore + relocate out of the
  pruned tree + repoint the spec).

### 4d. TODO / FIXME / STUB / PLACEHOLDER — **41 markers / 16 canon files** (definition stated)

**Definition used for this cycle:** case-sensitive, word-boundary, canon `.md`, measured
**before this cycle's dated report was written** — equivalently, excluding this report file
itself (`intake_2026-12.md` *was* present and is included).

| Marker | Occurrences | Files |
|---|---|---|
| TODO | 16 | 12 |
| FIXME | 10 | 7 |
| STUB | 10 | 8 |
| PLACEHOLDER | 5 | 3 |
| **Total (unique occurrences)** | **41** | **16** (files across all markers) |

- This figure **reproduces exactly**: re-running the same scan today, excluding this report
  file, yields **41 occurrences across 16 files**. Including this report yields 50 / 17 — the
  delta is this report's own 9 marker mentions.
- INTAKE recorded 64 / 17. The spread is **method-defined, not drift**: case-insensitive
  word-boundary over the same tree yields **199 / 74** (matches prose like "stubs", "placeholder"
  in guidance text); the whole tree including this cycle's artifacts yields 217 / 75. There is
  no single locked definition in the spec — recorded as P2 (measurement-definition drift), not as
  a regression.
- **Caveat for next cycle:** this definition is *not* cycle-stable. Each cycle's `intake_YYYY-MM.md`
  lands in `PHASE3_PIPELINE/_tmp/` and contributes ~8 marker occurrences of its own, so the raw
  count ratchets upward as INTAKE files accumulate. A stable definition should exclude the whole
  `_tmp/` scratch tree (that yields **29 / 14**) — D5 owns locking one.
- No marker was found to imply a **live stub**; all resolve to template placeholders, legacy port
  references, or loop-prompt prose.

### 4e. Stale-path residue — **22 canon `.md` / 33 skill `.md`**

- Canon `.md` citing `Projects/BossMan`: **22** (INTAKE said 22 — match). Excluding this
  cycle's own dated artifacts (the Dec report and `intake_2026-12.md`, both of which name the
  path in their own warning banners) the count is 22; including them it is 24.
- **Live-spec residue (2):** `PHASE2_PIPELINE/P2_DESIGN.md` (lines 47–48),
  `PHASE2_PIPELINE/P1_AUDIT.md`. Live spec `GOAL-LOOP-DOC-HYGIENE.md` is **clean (0 hits)**.
- Remaining canon hits are **annotated historical evidence** (Nov card `t_483f4239`, done) —
  correct per that card's rule (live spec → substitute, dated evidence → annotate).
- `~/.hermes/skills/` `.md` files citing it: **33** (INTAKE said 37 — raw any-extension
  count is 40; the 3-file spread is extension-filter method). Open card `t_7f11e35d` (todo, builder).
- **No edits made by this card** — canon/skill bodies are protected writes → child card to builder.

---

## 5. P0 / P1 / P2 breakdown

| Pri | Count | Items | Escalation |
|---|---|---|---|
| **P0** | **0** | Kernel-doc md5 drift = 0 (SOUL/AGENTS/ROUTING-RULES/PHASEREPORT all MATCH across canon + both mirrors) · canon conflict = none · real case-dup = 0 · broken cross-refs = 0 | None required. No Telegram delivery (P0=0 → local-only per Step-4 decision point). |
| **P1** | **2** | **P1-1** `LEARNED_CRYPTO_INTELLIGENCE.md` → `Repos/BossMan/docs/crypto-trading-intelligence/…` on `publish_holds` (carried from Nov P1-1, unchanged; operator-review hold, NOT synced). **P1-2 (NEW)** byte-equal archived `PHASEREPORT.md.original_byte-equal` **missing** from its canonical path (dir pruned as a cron-output dir); content recoverable + SHA-verified byte-identical → child card filed. | P1-1 → operator decision (release or retire the publish hold). P1-2 → child card to builder (restore, relocate out of the pruned tree, repoint spec + card bodies). Both added to `PHASE3_PIPELINE/p1_backlog.md`. |
| **P2** | **8** | (1) Scope & STOPs gap 6/305 + 0/816 (Nov `t_f06a99ab` blocked, `t_7f11e35d` todo). (2) Stale-path residue, live spec: `P2_DESIGN.md`, `P1_AUDIT.md`. (3) Stale-path residue in skills: 33 `.md` (`t_7f11e35d` todo). (4) Measurement-definition drift — TODO markers 64/17 (INTAKE) vs 41/16 (cs+wb, excl. this report) vs 199/74 (ci+wb); Scope & STOPs strict 4 vs 5; profiles 816 vs 819; stale canon 22 vs 24 — spec needs one locked definition per metric. (5) Untracked repo dirs `~/Repos/BossMan/docs/cycles/` + `docs/verdicts/`. (6) Stray remote `laett-rewrite` → `~/.hermes/cache/scratch/laett_sanitize_20261016_001845/BossMan-work` on a scratch path (stale). (7) Spec kernel-list drift — `GOAL-LOOP-DOC-HYGIENE.md` line 94 still names `~/Repos/BossMan/PHASEREPORT.md` as the "live append-only phase log" and line 96 names the now-missing archive path; both need repointing. (8) Unpaired 2nd canon tree — `~/Repos/BossMan/hermes/knowledge/` holds 51 `.md` (48 git-tracked) that `canon_mirrors.json` does not manage: 0 pairs have a src or dst under that path. | Tracked, no P0 escalation. (1)–(3) already have open builder cards. (4)–(8) → child card to builder. |

### Carried from INTAKE — now independently re-verified

INTAKE listed a "unpaired 2nd canon tree" P2 (R-5). **Re-verified this cycle:** `~/Repos/BossMan/hermes/knowledge/`
holds **51** `.md` (48 of them git-tracked), and `canon_mirrors.json` manages **0** pairs with a
src or dst under that path — the tree is genuinely unpaired and unmanaged by `canon_mirror_sync.py`.
Confirmed as P2 item (8) in the table above. The remaining INTAKE R-1…R-8 items were each
re-derived from live state; no INTAKE item was carried on trust.

---

## 6. Decisions needed (operator approval required)

1. **`publish_holds` release — `LEARNED_CRYPTO_INTELLIGENCE.md`.** The canon copy (194 lines)
   and the published GitHub copy (473 lines) have diverged by a >500-line structural rewrite
   that also carries live-account / live-path detail. The destination is in the **public**
   BossMan repo. Syncing unattended would publish that detail to a public repo — a STOP
   condition. **Options:** (a) release the hold and sync after sanitising the live-account
   detail out of canon first, (b) keep the hold and treat the canon file as never-published,
   (c) retire the crypto mirror pair. *No action taken this cycle.* (Carried from Nov P1-1;
   still open across 2 cycles.)
2. **Byte-equal archive destination.** The evidence file was parked under a cron-output
   directory, and cron retention deleted it. Restore it to a durable, non-pruned location
   (e.g. `~/.hermes/knowledge/archive/`) and repoint the spec, the goal-card body, and the
   D-card bodies at the new path — or accept the archive-pointer-only arrangement and
   downgrade the byte-equal guarantee. *No path change made this cycle.*

---

## 7. Next month focus (2027-01)

1. **Re-verify the byte-equal archive actually exists at the path the spec names** — treat
   "path present" as a first-class check, not a footnote. A missing file is invisible to a
   md5-pair check: it never drifts, it just vanishes.
2. **Lock one measurement definition per metric** in the spec (marker scan case-sensitivity,
   Scope & STOPs heading tolerance, extension filters). Three of the four metric deltas this
   cycle were definitional, not real drift, and each costs a review cycle to adjudicate.
3. **Keep the publish hold visible on the monthly board** until the operator decides — it has
   now carried two cycles (Nov P1-1 → Dec P1-1). It should not silently roll forward a third.
4. **Re-audit the P2 backlog that has no owner card**: spec kernel-list drift (lines 94/96),
   the stray `laett-rewrite` scratch remote, and the untracked `docs/cycles/` + `docs/verdicts/`
   repo dirs.
5. **Unblock the Scope & STOPs lane** — `t_f06a99ab` is blocked after 2× agent timeout and
   `t_7f11e35d` is still todo; 1115 of 1121 real SKILL.md files carry no Scope & STOPs
   section and the per-skill approach has already failed twice. A bulk/template approach is
   needed.
6. **Keep `~/Projects/BossMan` unprobed** — the false "GitHub mirror missing" P1 has fired
   twice (Nov F-1) and the correct path is `~/Repos/BossMan`.

---

## 8. Execution notes (audit trail)

- **Step 3 was executed by this card** (not by the D1/D2/D3 child cards) so that the Step-4
  verdict rests on measurements taken in the same run as the report. Every figure above is
  backed by live tool output.
- **No protected write was performed by this card.** The only canon write is this dated
  monthly report, which Step 4 of the spec places explicitly in the loop's autonomous scope.
- **No kernel doc was modified.** `~/.hermes/knowledge/PHASEREPORT.md` was **not** appended to.
- **No GitHub repo was created; no mirror topology was changed.** Adding two *pairs* for this
  report (canon → Obsidian, canon → GitHub) is required by spec Step 4 ("Mirror
  `PHASEREPORT_DOC_HYGIENE_YYYY-MM.md` to Obsidian + GitHub") and is not a topology change —
  the same 2 mirror locations and the same one-way direction are preserved. Precedent: the Nov
  `_D3` addendum has the same 2 pairs.
- **Correction pass (2026-12-01, second run of this card).** The first run of this card hit the
  90-iteration budget after producing this report but before closing it. Every load-bearing
  claim was re-derived from live state in a second pass; the findings below were corrected:
  - **Header `D3: 0` → `D3: 5`.** The first run wrote `D3: 0`, which does not match Nov's
    convention (Nov's `D3: 6` = D3-scoped P2 findings) nor this report's own §5 table, which
    lists 5 D3-scoped P2 items (1, 2, 3, 4, 7). The units are now stated inline so the number is
    unambiguous next cycle.
  - **`P2: 7` → `P2: 8`.** The first run listed 7 P2 items but its §5 table and header disagreed
    (INTAKE said 8). Item (8) — the unpaired 2nd canon tree — was carried as "unverified"; it has
    now been re-derived from live state and confirmed (51 `.md`, 0 managed pairs), so it is a
    confirmed P2, not an unverified carry-forward.
  - **Marker counts restated.** The `41 / 16` figure reproduces exactly only under a stated
    definition (case-sensitive, word-boundary, canon `.md`, excluding this report file). The
    per-marker breakdown was wrong in the first run and is now corrected to the verified values;
    the case-insensitive figure is corrected 198 → 199.
  - **Stale-path canon count 23 → 22.** The +1 was this cycle's own dated artifacts, not canon
    residue. 22 matches INTAKE.
  - **Mirror pair count clarified.** The first run's "100 pairs / 99 matches" was measured
    *before* this report was registered as a mirror pair. The config now holds 102 pairs
    (101 matching); the +2 are this report's own pairs and must not be read as drift next cycle.
    §3 now reports the post-registration figure (102 / 101 / 1).
- **Step-5 independent verification: PASS (12 / 12 claims, 0 failures).** A delegated
  verifier with an independent context and read-only authority re-derived every load-bearing
  claim in this report from live state — kernel-doc md5 · case-dup · mirror drift ·
  relative cross-refs · Scope & STOPs coverage · marker counts · stale-path residue ·
  byte-equal archive recovery SHA · unpaired tree · 3-way mirror sync · repo state · header
  consistency. It wrote nothing and changed nothing. Verdict file:
  `~/.hermes/audit_snapshots/t_2407c1f3/step5_t_2407c1f3_verifier_output_20261201.md`.
  Pre-correction snapshot of the report:
  `~/.hermes/audit_snapshots/t_2407c1f3/PHASEREPORT_DOC_HYGIENE_2026-12.pre_correction_20261201_102707.md`
  (SHA-256 `c077a65db154342ea8170165a78da46fc12ee5c2c50440da7e0b6fce9a775e74`, recoverable from
  BossMan commit `915dc8e`).
- **Independent re-verification performed this pass** (all confirmed against live state):
  kernel-doc md5 for SOUL / AGENTS / ROUTING-RULES / PHASEREPORT (all match across canon + both
  mirrors) · case-dup detector (0 pairs) · mirror drift (1 mismatch, the `publish_holds` pair) ·
  relative `.md` cross-refs (2 links, 0 broken, checked with inline + reference-style + angle
  patterns) · `Scope & STOPs` coverage (6/305 substring, 4 strict col-0, 5 indent-tolerant,
  0/816 profiles) · `Projects/BossMan` residue (22 canon / 33 skills) · the byte-equal archive
  SHA-256 recovery (`raw[822:]` → 224,043 bytes → `bf8497d3…b989`, exact match) · repo state
  (HEAD `915dc8e`, 0 ahead / 1 behind origin, 5 untracked paths) · stray `laett-rewrite` remote
  still pointing into a scratch path.
- **The pre-created D1/D2/D3 child cards (`t_9c5614d2`, `t_1dc9725b`, `t_5e746b75`) remain
  open and are released by this card's completion.** They are independent verification of
  this report — not its source. Board dependency semantics require a child to be promoted
  only after its parent is `done` (`claim_task` → `_parents_satisfied`), so the report could
  not have waited on them inside this run. This ordering matches Nov, where the goal card
  `t_f42ecbe1` completed with the monthly report and the D-card `t_be0e96d9` was promoted
  afterwards and produced a `_D3` addendum.

## 9. Evidence

- INTAKE: `~/.hermes/knowledge/PHASE3_PIPELINE/_tmp/intake_2026-12.md`
- D1 detector output: `~/.hermes/knowledge/PHASE3_PIPELINE/_tmp/casedup_2026-12.txt`
- Mirror checker: `python3 ~/.hermes/scripts/canon_mirror_sync.py --check`
- Mirror config: `~/.hermes/config/canon_mirrors.json` (**102** pairs after this cycle added 2
  for this report; 1 `publish_holds`)
- Prior cycle: `~/.hermes/knowledge/PHASEREPORT_DOC_HYGIENE_2026-11_D3.md`
- Nov cards: `t_483f4239` (done) · `t_f06a99ab` (blocked) · `t_7f11e35d` (todo)
