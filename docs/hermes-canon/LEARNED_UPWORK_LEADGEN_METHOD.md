# LEARNED — Upwork Lead-Generation Lane: Scan Method, Live Market Facts, and Ranker Defects

**Written:** 2026-12-01 · **Card:** `t_38c3c680` · **Owner:** bossman
**Scope:** read-only research on the agent-owned Brave CDP profile. No login, no Connects, no apply.

---

## 1. Live market facts (2026-12-01) — these will go stale, re-verify before reuse

- **215 unique postings** harvested across 30+ queries (95 primary + 120 supplemental).
- Every posting date was read from the page's own JSON-LD `datePosted` — never the visible
  "Posted N days ago" label, which is a bucket, not a date.
- **89 were fresh (≤7 days) and open**; 88 still ≤7 days at final recheck.
- **Budget is the binding constraint.** Of 89 fresh+open postings, only **7** cleared a $85/hr
  hourly floor or a $1,500 fixed floor. Most of those 7 were attorneys, CPAs, and engineers —
  outside the consulting offer. The majority of the pool posted hourly bands **below $50/hr**.
- **The three viable targets all had `UNSTATED` budgets.** Recorded `UNSTATED`, never guessed.
  Practical consequence: an UNSTATED budget is an opening (no anchor to beat), while a $25/hr
  anchor is a wall.
- **The property-management vertical is effectively absent from fresh postings.** Targeted sweeps
  across property management, HOA/condo, tenant screening, lease abstraction, and real-estate
  operations returned only stale, under-priced, or out-of-offer postings. **The workable niche is
  structural, not vertical:** small-team operating foundations — handoff systems, SOPs, checklists,
  ownership maps, operating models, human-in-the-loop AI workflow design.
- Competition on a fresh posting is routinely **50 proposals**. On some, `interviewing` and
  `invitesSent` were already non-zero (one posting had 1 interviewing + 3 invites at 3.6 days old),
  which is a better liveness signal than proposal count alone.

## 2. Ranker defect — descriptions were silently empty

**Symptom:** every sampled posting had `desc == ""` while `search_desc` held up to 900 characters
of real brief text. Capability fit scored **0** on a posting that visibly said "workflows."

**Root cause chain (both had to be fixed):**

1. **Dedicated description selectors do not exist on the posting page.** `[data-test="JobDescription"]`
   and similar return nothing. The full brief lives in `document.body.innerText` between the
   "Posted N days ago" line and `About the client` / `Activity on this job` / `Explore similar jobs`.
2. **`" ".join(x)` on a string silently mangles it.** `search_desc` was a *string*, not a list of
   strings, so `" ".join(search_desc)` inserted a space between every character. The result was
   non-empty and looked plausible, so the keyword match simply never hit. **Fix: a `_join()`
   helper that handles `str` vs `list` explicitly.** This is the same class of bug as the earlier
   `data-test` exact-vs-substring selector bug — a silent, plausible-looking failure.

**Fix order:** locate the brief in `body.innerText` by section boundaries → store as `brief` →
make the ranker's text assembly type-safe → re-score. After the fix, capability fit produced
meaningful variation and the ranking changed materially.

**Rule:** a keyword ranker that returns a suspiciously uniform or zero fit signal is a **bug
report**, not a market finding. Always sanity-check one known-matching posting end to end.

## 3. Budget extraction — parse structure, not page text

Scraping all `$` amounts from the page produced nonsense (`$10-$950` on a $30-$40/hr posting) because
the page contains client total-spend, company revenue, and other figures.

**Correct method:** walk **backward** from the `Hourly` or `Fixed-price` label and consume only the
contiguous money/dash run immediately preceding it. Verified against
`~022127813799827986039` → `$85 - $125`, hourly, alongside `Member since Apr 15, 2021`,
`$29K total spent`, `28 hires, 4 active`, `Proposals: 20 to 50`.

**Corollary:** keyword-fit ranking over-rewards legal, engineering, and marketing roles whose briefs
merely contain "workflow." The final table must be **manually aligned against the bounded offer**,
not taken from the raw score.

## 4. Selector rule — Upwork `data-test` values are not exact tokens

`data-test="JobTile"` does **not** match. Values carry extra class tokens: `JobTile UpCLink`,
`job-tile-title-link UpCLink`. Use **substring** selectors (`data-test*="JobTile"`). Same fix
applies to `JobInfo`, `job-pubilshed-date`, `JobDescription`.

## 5. Profile visibility gate — verified 2026-12-01

See `LEARNED_UPWORK_PROFILE_VISIBILITY.md`. Summary: Marcelo's public profile
`~01ed56d48e006aa3b7` returns the "only available to Upwork customers" gate to anonymous visitors.
A **control** freelancer profile rendered publicly in the same browser session, so the gate is
profile-specific, not platform-wide. The gate page carries
`robots: noindex,nodir,noydir,noarchive`, no `og:*` tags, no JSON-LD, and a 677-character body.

**Rule for future scans:** verify a control profile in the same session before concluding that
Upwork changed anonymous access platform-wide. One gated profile is a privacy state; two is a
platform change. The distinction matters for the owner fix.

## 6. Dashboard API constraints (confirmed 2026-12-01)

- `POST /api/opportunities` requires `title`; **does not accept `kanban_card_id` or `url`.**
- `PATCH /api/opportunities/:id` **accepts `kanban_card_id` but has no `url` field** — the column
  exists in the schema and is not writable through the API.
- Practical workaround used: carry the posting URL inside `notes` as `Posting URL: <url>`.
  **Do not modify `server.js`** to add a field — that is an explicit card constraint.
- Verify with a **GET read-back** on every write. The `PATCH` response body returns `null` for
  `kanban_card_id` and `url` even on success, so the response is not evidence — only the read-back is.

## 7. Process hygiene that mattered

- **A stale duplicate writer was killed with SIGTERM (exit 143) mid-run.** It could have
  overwritten a good output file with a partial one. Two lessons: (a) after restarting a
  corrected verifier, **kill the earlier run explicitly** rather than letting it race; (b) check
  `ps -p <pid>` before trusting an output file, and reconcile counts —
  `55 + 34 = 89` matched the brief file exactly, which proved no clobbering occurred.
- Run background jobs through the tracked background-process interface, not `nohup`/`disown`.
- `bash` on this host is **3.2.57 — no `declare -A`**. Use indexed arrays + Python for TSV work.
- Recurring harmless noise: `/Users/bigdawg/.zshrc:source:1: no such file or directory:
  /Users/bigdawg/.openclaw/completions/openclaw.zsh` — a leftover from the retired OpenClaw
  layer. Cosmetic only; **not yet repaired**.

## 8. What stayed blocked (unchanged)

- No credential path — `browser_vault` is empty; only anonymous Upwork cookies exist in the
  agent-owned Brave profile. Never type, request, or guess a password/2FA.
- Authenticated-only state remains `NOT VISIFIED`: Connects balance and per-proposal cost, editable
  rate, applications, active proposals, contracts, invoices, earnings, Job Success Score, client
  reviews, total client spend. **Absence is never recorded as zero.**
- `himalaya` is unusable (no config at `~/Library/Application Support/himalaya/config.toml`; the
  session cannot answer an interactive boolean prompt on a non-TTY). No email notification was sent.
