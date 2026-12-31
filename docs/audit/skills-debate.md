# Kufreke Skills Audit — Structured Adversarial Debate & Context Record

## Document Context & Input Scope
* **Primary Governance & Specs:** `AGENTS.md` and `kufreke_prd_v3.0.md` (note: setup decision matrix `Q18` references `docs/kufreke_prd_v2.0.md`; see *Context Reconciliation* below).
* **Audited Skills (5):**
  1. `quota-and-purge-guard` (`kufreke-quota-and-purge-guard-SKILL.md`)
  2. `google-calendar-sync` (`kufreke_google_calendar_sync_skill.md`)
  3. `schedule-extract-and-parse` (`kufreke_schedule_extract_and_parse_skill.md`)
  4. `kufreke-ui-slice` (`kufreke_ui_slice_skill.md`)
  5. `verify-and-audit-slice` *(manual audit skill — full exported text not present in attachments)*
* **Audit Note:** Any unpasted line from the exported skill files or handwritten fix log is explicitly marked `NOT IN PROVIDED TEXT`.

---

## Round 1: Independent Audits

### 1. Ade — Product Manager & Scope Owner
* **On `quota-and-purge-guard`:**
  * *Challenges:* `"Surface counter/reset/pause states on S3, S7, and S8 without implementing PRD F13/Q5 billing."`
  * *Critique:* Saying "without implementing" is fine on paper, yet pairing `S8` with upgrade-path talk invites engineers to scaffold pricing UI or paywall hooks before `Q5` is closed.
* **On `google-calendar-sync`:**
  * *Challenges:* `"Preserve failed items for PRD E7 retry without re-writing already-synced rows."`
  * *Critique:* Good MVP discipline, but the skill doesn't say to block `v3.1` re-upload diffing or schedule-replacement prompts.
* **On `schedule-extract-and-parse`:**
  * *Critique:* No direct scope violation in the drafted steps, though `"Add unit tests under tests/ covering variants, missing fields, and unreadable inputs"` must not expand into automated multi-file batching (`v3.2`).
* **On `kufreke-ui-slice`:**
  * *Challenges:* `"All S4/S6/S8/S9 notices required by PRD 3.3 are rendered."`
  * *Critique:* `S8` mixes free-tier limits with a paid-upgrade placeholder; without a gate, copy creeps toward unapproved monetization.
* **On `verify-and-audit-slice`:**
  * *Challenges:* `"Unresolved Q1–Q5 items remain explicitly gated."`
  * *Critique:* `NOT IN PROVIDED TEXT` for exact line numbers in the exported file, and the wording doesn't distinguish `F12` (deferred post-MVP) from `Q1`/`Q3`/`Q4` (pre-launch gates).

### 2. John Brendan — Skeptical / Distributed Systems Engineer
* **On `quota-and-purge-guard`:**
  * *Challenges:* `"Compute quota consumption vs. refund outcomes in lib/core/ per PRD F4, A13, E1, and E5."`
  * *Critique:* Pure functions in `lib/core/` cannot prevent double-spend under concurrent uploads; atomic DB reservation/locking and idempotency keys must be specified outside pure helpers.
* **On `google-calendar-sync`:**
  * *Challenges:* `"Submit per-item writes to Google Calendar and aggregate succeeded vs. failed rows for S7 (PRD F10)."`
  * *Critique:* A mid-batch network drop leaves partial writes with no deterministic client/server retry key, risking duplicate calendar events on retry.
* **On `schedule-extract-and-parse`:**
  * *Challenges:* `"Reject invalid files and enforce PRD F3 / E5–E6 bounds before invoking lib/ai/."`
  * *Critique:* Missing explicit guard against spoofed MIME headers, zip bombs/decompression bombs in DOCX/XLSX/PDF, and malformed/untrusted LLM JSON.
* **On `kufreke-ui-slice`:**
  * *Challenges:* `"Wire inline editing, 'Check this' indicators, and disclosure notices from PRD 3.3 and 4.1."`
  * *Critique:* No mention of disabling double-submit on *Add to Google Calendar* or handling stale review state after a 24-hour expiry.
* **On `verify-and-audit-slice`:**
  * *Challenges:* `"Confirm negative/boundary tests exist for quota blocks, name mismatches, and purge guarantees."`
  * *Critique:* Lacks a check for concurrent-request race tests and `lib/core/` $\ge 80\%$ coverage verification.

### 3. Uchenna — Hospital Doctor / Shift-Worker User Advocate
* **On `quota-and-purge-guard`:**
  * *Challenges:* `"Input: OCR times out on upload 2 -> Output: counter remains unchanged and S8/S9 shows a retry notice."`
  * *Critique:* On a hospital ward with weak signal, bouncing between `S8` and `S9` without telling the user whether their file was refunded or lost is stressful.
* **On `google-calendar-sync`:**
  * *Challenges:* `"Partial failures return itemized counts and retryable entries."`
  * *Critique:* A doctor needs to see which specific shift dates failed (e.g., `14 Apr Call`) so they can check their roster before leaving rounds.
* **On `schedule-extract-and-parse`:**
  * *Challenges:* `"Input: Dr. Adeyemi on a 2-page PDF with Dr. A. Adeyemi -> Output: 1 flagged review item with row context and empty location if absent."`
  * *Critique:* Good row-context idea, but if two doctors share initials and the badge is vague, people either over-delete real shifts or blindly tap confirm.
* **On `kufreke-ui-slice`:**
  * *Challenges:* `"Mobile and desktop viewports have no horizontal overflow."`
  * *Critique:* Wide roster tables and multi-reminder chips easily break `360px` Android screens if only checked as an afterthought.
* **On `verify-and-audit-slice`:**
  * *Challenges:* `"Map changed files to their PRD feature, screen, and edge-case IDs."`
  * *Critique:* Missing an explicit check for the non-destructive re-upload notice (`PRD F3` / `3.1`) so staff aren't surprised when re-uploading a revised roster.

### 4. Shukura — AI Trust & QA Reviewer
* **On `schedule-extract-and-parse`:**
  * *Challenges:* `"Map adapter responses into review items with PRD 3.4 / E4 review flags and empty missing fields."`
  * *Critique:* Doesn't enforce schema rejection when the model invents a date/time or leaks another person's name into notes.
* **On `quota-and-purge-guard`:**
  * *Challenges:* `"Verify zero retained artifacts in tests/ after simulated sync and expiry."`
  * *Critique:* Doesn't cover partial-extraction failures where raw bytes or OCR transcripts sit in temp storage or logs.
* **On `google-calendar-sync`:**
  * *Challenges:* `"Guard calendar writes behind explicit S6 approval records (PRD G4)."`
  * *Critique:* Client-side approval flags can be bypassed if the sync endpoint doesn't re-verify approved item IDs server-side.
* **On `kufreke-ui-slice`:**
  * *Challenges:* `"Keep copy/identifiers aligned with kufreke_prd_v3.0.md."`
  * *Critique:* Doesn't enforce honest failure copy when OCR is illegible (`E5`) vs. name not found (`E1`).
* **On `verify-and-audit-slice`:**
  * *Challenges:* `"Privacy/purge and human-in-the-loop invariants have zero regressions."`
  * *Critique:* No adversarial test requirement for third-party name scrubbing in error logs or screenshots.

### 5. Ada — Context / Antigravity Architect
* **On all 5 skills:**
  * *Challenges:* `"Load When: ..."` and `"skip when: ..."` plus the separate `Skill Triggers` block.
  * *Critique:* Antigravity uses YAML frontmatter (`name` + `description`) and manual slash invocation; putting pseudo-routing lines in the body wastes tokens and duplicates `AGENTS.md`.
* **On `schedule-extract-and-parse` & `quota-and-purge-guard`:**
  * *Challenges:* Overlapping `app/` and `lib/core/` ownership.
  * *Critique:* Both skills claim adjacent upload/error paths without a strict tie-breaker.
* **On `google-calendar-sync` & `quota-and-purge-guard`:**
  * *Challenges:* `S7` appearing in both descriptions.
  * *Critique:* Overlapping screen keywords cause ambiguous auto-loading.
* **On `verify-and-audit-slice`:**
  * *Challenges:* `"description: Use When manually auditing ... (manual, ...)"`
  * *Critique:* Manual skills should be explicitly marked `(manual)` and avoid overlapping auto-trigger keywords where possible.
* **On `kufreke-ui-slice`:**
  * *Challenges:* `"No third-party UI kit imports were added (AGENTS.md Layer 2)."`
  * *Critique:* Repeats an `AGENTS.md` boundary rule instead of pointing to it.

### 6. Jacob — Privacy & OAuth Counsel
* **On `quota-and-purge-guard`:**
  * *Challenges:* `"Failed-sync retry keeps state only within the PRD A9 window."`
  * *Critique:* Doesn't require scrubbing PII/names from retry payloads or enforcing hard expiry even if a user never returns to retry.
* **On `google-calendar-sync`:**
  * *Challenges:* `"Zero Calendar calls occur without user-confirmed item IDs."`
  * *Critique:* Missing explicit check that OAuth tokens/scopes remain minimal and never get logged or persisted in client-visible errors.
* **On `schedule-extract-and-parse`:**
  * *Challenges:* `"Unmatched third-party names are excluded from payloads (PRD 3.4)."`
  * *Critique:* Pre-filter/OCR intermediate buffers must also purge third-party names before persistence or telemetry.
* **On `kufreke-ui-slice`:**
  * *Challenges:* `"Plain-language privacy and duplicate-schedule notices appear on S2 / S4."`
  * *Critique:* `NOT IN PROVIDED TEXT` for exact `S2` consent copy verification, and skills must not invent NDPA legal claims before `Q3` is signed off.
* **On `verify-and-audit-slice`:**
  * *Challenges:* `"Unresolved Q1–Q5 items remain explicitly gated."`
  * *Critique:* `Q3` (OAuth verification & Nigerian data-protection notice) must block public exposure until resolved, even if the handwritten fix log favors a controlled cohort.

---

## Round 2: Cross-Examination & Compromises

1. **Ade vs. Jacob — Launch Policy Gating**
   * **Ade's Position:** The handwritten fix log favors deferring policy sign-offs for a controlled cohort so MVP progress isn't blocked.
   * **Jacob's Counter:** Deferring `Q3` doesn't exempt Google OAuth consent or raw-file retention from basic data-minimization rules.
   * **Resolution / Compromise:** No unapproved legal boilerplate in UI copy, paired with hard purge and minimal OAuth scope gates even during closed beta.

2. **John Brendan vs. Ada — Routing, Triggers & Failure Modes**
   * **John Brendan's Position:** Each skill must explicitly name concurrency, idempotency, and retry failure modes so agents don't ship racy code.
   * **Ada's Counter:** Stuffing full distributed-systems specs into `SKILL.md` bloats context and duplicates `AGENTS.md`.
   * **Resolution / Compromise:** Use short, non-duplicative failure-mode bullets inside `SKILL.md` that point to `lib/core/` contracts and `AGENTS.md` guardrails.

3. **Shukura vs. Uchenna — False Positives vs. Missed Shifts**
   * **Shukura's Position:** Enforce strict filtering and `"Check this"` flags so wrong people's shifts never sync.
   * **Uchenna's Counter:** Over-filtering hides real shifts on messy hospital rosters where abbreviations or shared initials occur.
   * **Resolution / Compromise:** Surface ambiguous rows with row/group context + `"Check this"`, never silently drop plausible name variants, and enforce zero auto-sync without human confirmation.

---

## Audit Summary Table

| Issue | Problems | Target File(s) | Required Fix | Risk Severity |
| :--- | :--- | :--- | :--- | :--- |
| **Non-atomic quota & race conditions** | Pure `lib/core/` helpers alone cannot prevent double-spend under concurrent uploads or rollover races. | `skills/quota-and-purge-guard/SKILL.md` | Require idempotent counter transitions/locks and `WAT` boundary tests without editing `AGENTS.md` schema rules. | **Critical** |
| **Non-idempotent Calendar batch writes** | Mid-batch network drops can duplicate events on retry or lose track of partial failures. | `skills/google-calendar-sync/SKILL.md` | Enforce per-item/batch idempotency keys, server-side `S6` approval checks, and itemized retry lists. | **Critical** |
| **Spoofed uploads & untrusted OCR output** | Pre-parse checks miss magic-byte/zip-bomb risks; malformed model output can leak third-party names. | `skills/schedule-extract-and-parse/SKILL.md` | Add strict schema/magic-byte validation and zero-retention scrubbing before `lib/ai/` returns. | **High** |
| **Policy & retention gaps on retry/purge** | 24-hour retry retention lacks PII minimization and unapproved `Q3`/`Q5` claims risk drift. | `quota-and-purge-guard`, `google-calendar-sync`, `verify-and-audit-slice` | Keep `Q1–Q5`/`F13` gated; require minimal scopes, redaction in error logs, and hard TTL purge. | **High** |
| **Routing overlap & rule duplication** | `Load When`/`skip when` lines, overlapping `S7` keywords, and repeated `AGENTS.md` bans waste context. | All 5 `SKILL.md` files & `AGENTS.md` | Standardize YAML (`name` + `description`), remove duplicate body triggers, and mark manual skill clearly. | **Medium** |
| **Mobile/edge-case UX blind spots** | Missing checks for double-submit guards, `360px` roster overflow, and `E1` vs. `E5` copy clarity. | `skills/kufreke-ui-slice/SKILL.md` | Add explicit checks for disabled-during-sync actions, `360px` tables, and distinct error states. | **Medium** |

---

## Post-Debate Context & Repository Reconciliation Notes

1. **Active vs. Deprecated Skill Files:**
   * **Keep:** `kufreke-quota-and-purge-guard-SKILL.md` (incorporates atomic reservation/refund, idempotency keys, `WAT` rollover, 24h TTL purge, PII scrubbing, and `PRD F13`/`Q5`/`Q1` gates).
   * **Archive/Delete:** `kufreke_quota_and_purge_guard_skill.md` (incomplete early draft truncated mid-sentence after step 3 and containing legacy `Load When:` / `skip when:` lines).
2. **Remaining Hygiene Items Before Repo Initialization:**
   * **Standardize YAML Frontmatter:** Strip `Load When:` / `skip when:` lines from `kufreke_schedule_extract_and_parse_skill.md` so all skills rely strictly on YAML `name` and `description` per Ada's ruling.
   * **Verify `verify-and-audit-slice`:** Confirm the manual audit skill file is present in the repo with `(manual)` in its YAML description and explicit disambiguation between `F12` (post-MVP) and `Q1`/`Q3`/`Q4` (pre-launch gates).
   * **ID Numbering Disambiguation:** In `AGENTS.md`, explicitly distinguish **PRD Open Questions (`PRD Q1–Q5`)** (e.g., `PRD Q1` global user cap, `PRD Q3` OAuth/NDPA notice, `PRD Q5` billing/pricing) from **Repository Setup Decision Matrix IDs (`Setup Q1–Q29`)** (where global cap = `Setup Q26`, AI monthly budget ceiling = `Setup Q27`, payments = `Setup Q28`).
   * **PRD Filename Alignment:** Reconcile `kufreke_prd_v3.0.md` (referenced in the debate) with `docs/kufreke_prd_v2.0.md` (recorded in `Setup Q18`) so `AGENTS.md` points to a single canonical path.
   * **File Naming Convention:** Normalize skill paths to a single convention (e.g., `skills/<skill-name>/SKILL.md` vs. flat underscored filenames) before running `git init`.