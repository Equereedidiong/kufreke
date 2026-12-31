# Kufreke v3.0 Conflict Audit Report

**Scope:** Harmonisation conflict audit between the PRD (`docs/kufreke_prd_v3_0.md`, replacing `v2.0` / `v0.2`) and agent instructions (`AGENTS.md`).

**Governing Rule:** The PRD owns **WHAT and WHY**; `AGENTS.md` owns **HOW TO BEHAVE WHILE BUILDING**.

## 1. Ownership Table

| Topic | Owner | PRD Location (`docs/kufreke_prd_v3_0.md`) | `AGENTS.md` Location | Repetition / Misallocation Notes | 
| ----- | ----- | ----- | ----- | ----- | 
| Product summary, problem & target users | `PRD` | Layer 1 (`1.1`–`1.2`), Layer 2 (`2.1`) | Layer 1 | Keep `AGENTS.md` to a concise pointer; avoid restating supported file lists. | 
| Goals, metrics, personas, journey & flow | `PRD` | Layer 1 (`1.3`), Layer 2 (`2.2`–`2.3`) | None | Cleanly owned by PRD; consolidate `[ASSUMPTION A4]` at the section level. | 
| Scope, inclusions, exclusions & `TBD` upgrade path | `PRD` | Layer 3 (`3.1`) | Layer 4 (Boundaries) | `AGENTS.md` should reference `F13`/`Q5` as build-skip guardrails rather than re-arguing product scope. | 
| Features (`F1`–`F13`) & screens (`S1`–`S9`) | `PRD` | Layer 3 (`3.2`–`3.3`) | Layer 2, Layer 5 | `AGENTS.md` references IDs only; PRD `3.2` clearly separates `Later` (`F12`) and `TBD / Open` (`F13`). | 
| AI OCR rules, confidence & date/year defaults | `PRD` | Layer 3 (`3.4`) | Layer 3 | Duplicated in earlier drafts; keep pure-function testability pointers in `AGENTS.md`. | 
| Upload caps, free tier (`5/mo`, `WAT`) & quota refunds | `PRD` | Layer 1, Layer 3 (`F3`–`F4`), Layer 4 (`4.1`), Layer 5 (`A5`–`A6`, `A13`, `E1`, `E5`–`E6`) | Layer 3, Layer 4 | Owned by PRD; `AGENTS.md` enforces pre-OCR gating mechanically. | 
| Data purge, 24h retry/abandon & third-party names | `PRD` | Layer 1, Layer 3 (`F11`, Rules 7 & 9), Layer 4 (`4.1`), Layer 5 (`R4`, `A9`, `E7`) | Layer 3 | Owned by PRD; `AGENTS.md` avoids copying retention prose. | 
| Quality & NFRs (speed, bundle, auth, a11y, responsive) | `PRD` | Layer 4 (`4.1`) | None (except `>= 80%` core unit coverage) | Cleanly owned by PRD. | 
| Tech stack, versions & AI pipeline | `Shared Pointer Only` | Layer 4 (`4.2`, `A12`) | Layer 2 | PRD declares stack; `AGENTS.md` pins exact versions (`Node 26`, `Next 16`, `Prisma 7.x`, `gemini-2.5-flash`). | 
| Context files & single-source-of-truth paths | `Shared Pointer Only` | Layer 4 (`4.3`) | Layer 1 | Standardized to `docs/kufreke_prd_v3_0.md` with explicit fallback for optional workspace docs. | 
| Code conventions, adapter isolation & strict types | `AGENTS.md` | None (excludes code/schemas) | Layer 2, Layer 3 | Cleanly owned by `AGENTS.md`. | 
| Secrets, `.env` hygiene & upload safety mechanics | `AGENTS.md` | Layer 4 (`4.1`), Layer 5 (`E5`–`E6`) | Layer 3, Layer 4 | `AGENTS.md` owns env/secret hygiene and isolated non-executing parsing mechanics. | 
| Build, test, migration & git boundaries | `AGENTS.md` | None | Layer 2, Layer 4 | Owned by `AGENTS.md`; verification command consolidated to a single source. | 
| Risks, open questions (`Q1`–`Q5`), assumptions & edge cases | `PRD` | Layer 5 (`5.1`–`5.5`) | Referenced by ID | Decision-matrix `Q1`–`Q29` shorthand removed from `AGENTS.md` to prevent ID collisions. | 
| Execution loop, DoD verification & self-update | `AGENTS.md` | None | Layer 5 | Cleanly owned by `AGENTS.md`. | 

## 2. Findings Audit (Conflicts, Duplications, Gaps, and Bloat)

### Conflicts

1. **ID Collision Between Decision Codes (`Q1`–`Q29`) and PRD Open Questions (`Q1`–`Q5`):** Prior drafts mixed shorthand decision codes (`Q1`, `Q3`, `Q26`, `Q27`) with PRD Open Questions (`Q1` global launch cap / AI budget ceiling, `Q3` OAuth/privacy notice, `Q5` payments).

2. **Version & Filename Drift (`v2.0` / `v0.2` vs. `v3.0`):** `AGENTS.md` previously pointed to `docs/kufreke_prd_v2.0.md` while the attached PRD carried `v0.2` / `2.0` metadata and post-MVP milestones were labeled `v0.2`–`v1.0`.

3. **Budget Ceiling Framing (`R2`/`Q1` vs. Skip Guardrail):** PRD `R2`/`Q1` tracks an unresolved monthly AI budget ceiling, while `AGENTS.md` must explicitly forbid implementing unapproved dollar-cap logic until `Q1` is decided.

4. **Reliability Table Line-Count Drift:** Earlier `AGENTS.md` reliability notes estimated `~120 lines` instead of reflecting the actual concise length (`~99 lines`).

### Duplications

1. **Product Upload Caps, Free Tier & Purge Prose in `AGENTS.md`:** Earlier drafts repeated `5 uploads/month`, `5 MB`, `10 pages/sheets`, `WAT` reset, and 24-hour purge details across Layers 1, 3, and 4.

2. **Duplicate Verification Command Sequence:** The full `pnpm` gate chain appeared verbatim in both Layer 4 (`Always`) and Layer 5 (`Verify`).

3. **Repeated PRD Metadata & Assumption Tags:** Header metadata and `[ASSUMPTION A4]` appeared multiple times across the PRD.

### Gaps

1. **Missing Fallback for Optional Context Files:** Referenced workspace files (`kufreke_product_overview.md`, debate/decision logs) lacked an explicit "read if present; note if missing" rule.

2. **Custom Design System Guardrails:** `My Own Design System` needed explicit approval boundaries before introducing new UI token conventions or third-party kits.

3. **PRD-to-`AGENTS.md` Cross-Link:** PRD Section `4.3` previously deferred naming `AGENTS.md` as the build-behavior authority.

4. **Non-MVP Items Inside MVP Table:** `F12` (`Later`) and `F13` (`TBD / Open`) sat inside the MVP feature table without clear heading context.

### Bloat

1. **Consolidated Assumptions Restatements:** Section `5.3` restated thresholds already defined in `1.3`, `3.2`, `3.4`, and `4.1`.

2. **Inline Citation Noise in `AGENTS.md`:** Parenthetical `Q`-code tags and nested sub-bullets reduced scannability without adding testable behavior.

## 3. Risk-Ranked Remediation Plan

1. **Critical — Eliminate `Q1`–`Q29` vs. PRD `Q1`–`Q5` Collisions:** Use explicit PRD IDs (`PRD F13`, `Q1`, `Q5`, `A13`, `E1`) in `AGENTS.md`.

2. **High — Standardize on v3.0 & Align Context Paths:** Update all references to `docs/kufreke_prd_v3_0.md`, link `AGENTS.md` in PRD `4.3`, and add optional-file fallback behavior.

3. **High — Enforce Strict Ownership Boundaries:** Replace duplicated product rules in `AGENTS.md` with section/ID pointers.

4. **Medium — Clarify `TBD` Build Guardrails:** Explicitly skip unapproved payment/billing code (`F13`/`Q5`), global user caps (`Q1`), and dollar budget caps (`Q1`).

5. **Medium — Lock Custom Design System Boundaries:** Require approval before adding new UI token conventions or dependencies.

6. **Low — Trim Bloat & Align Milestones:** Deduplicate metadata/commands, clarify `3.2` table context, and align post-MVP milestones to `v3.1`, `v3.2`, and `v4.0`.

## 4. Short Change Log

* **`docs/kufreke_prd_v3_0.md`:** Promoted header and scope to **Version 3.0**, deduplicated metadata and `[ASSUMPTION A4]` tags, clarified `3.2` table framing, linked `AGENTS.md` in `4.3`, and updated milestones to `v3.1` / `v3.2` / `v4.0`.

* **`AGENTS.md`:** Updated all single-source-of-truth pointers to `docs/kufreke_prd_v3_0.md`, removed colliding `Q1`–`Q29` shorthand codes, added optional-doc fallback rules, stripped duplicated product rules into pointers, and consolidated verification gates (~99 lines).

* **`conflict_audit.md`:** Preserved the full conflict audit report—ownership table, findings audit, risk-ranked remediation plan, and change log—in a standalone exportable `.md` file.