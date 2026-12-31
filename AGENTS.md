# AGENTS.md — Kufreke

## Layer 1: Project Summary & Context Map

**Project:** **Kufreke** — responsive web app syncing named schedule items from uploaded files to Google Calendar.
**Ownership:** `docs/kufreke_prd_v3_0.md` owns WHAT and WHY; this file owns HOW TO BEHAVE WHILE BUILDING. Reference PRD sections/IDs (`3.1`–`3.4`, `4.1`, `5.2`–`5.4`) instead of copying product specs.

### Context Map
- `docs/kufreke_prd_v3_0.md` — Master PRD (`F1`–`F13`, `S1`–`S9`, `3.4`, `4.1`, `Q1`–`Q5`, `A1`–`A13`, `E1`–`E7`).
- Optional docs (`docs/idea.md`, `docs/audit/prd-questions.md`, `docs/audit/fix_log.md`, `docs/audit/conflict_audit.md`): read if present; if absent, note in report and continue without guessing.
- `AGENTS.md` — Root instructions only; never create `GEMINI.md` or `ANTIGRAVITY.md` override files.

---

## Layer 2: Tech Stack, Commands & Folder Structure

### Tech Stack & Versions
- **Runtime & Package Manager:** Node.js `26` LTS, `pnpm`.
- **Framework & Router:** Next.js `16` (App Router).
- **Language:** TypeScript with `"strict": true` and `"noUncheckedIndexedAccess": true`.
- **ORM & Database:** Prisma `7.x` + PostgreSQL via `docker-compose.yml`.
- **AI Adapter:** `@google/genai` (default `gemini-2.5-flash`) wrapped behind `lib/ai/`.
- **UI & Quality:** Custom project-owned design system (no third-party UI kits); Vitest (`>= 80%` core coverage), ESLint, Prettier; Playwright E2E deferred until `S1`–`S9` exist; GitHub Actions CI runs `lint`, `typecheck`, `test`, `build`.

### Commands
- Setup/Run: `pnpm install` | `docker compose up -d` | `pnpm dev` | `pnpm build`
- Gates: `pnpm tsc --noEmit` | `pnpm lint && pnpm format:check` | `pnpm test --coverage`
- Migrations (create only; never apply): `pnpm prisma migrate dev --create-only`

### Folder Structure
- `app/` — Next.js 16 App Router pages (`S1`–`S9`) and route handlers
- `components/` — Custom design system UI components (no third-party UI kits)
- `lib/ai/` — Sole `@google/genai` adapter module
- `lib/core/` — Pure testable business logic (`>= 80%` coverage)
- `prisma/` — `schema.prisma` and SQL migration files
- `tests/` — Vitest unit tests (and deferred Playwright `e2e/`)
- `docker-compose.yml` — Local PostgreSQL service

---

## Layer 3: Coding Conventions & Security

### Coding Conventions
- **Adapter Isolation:** Only `lib/ai/` may import `@google/genai`; routes and Server Actions must call `lib/ai/`.
- **Strict Types:** No `any` casts or unguarded `!` non-null assertions.
- **Core Purity:** Keep deterministic rules (`PRD F3`–`F11`, `3.4`, `A5`–`A13`, `E1`–`E7`) in `lib/core/` as pure functions.
- **Lint/Format:** Zero errors from `pnpm lint` and `pnpm format:check` before finishing any step.

### Security & Secrets
- **Secrets Hygiene:** Read secrets from `process.env` only; never commit `.env*`, tokens, or credentials.
- **Upload Safety:** Validate MIME + magic bytes and enforce isolated, non-executing parsing before `lib/ai/` (limits & AV deferral per `PRD F3`, `4.1`, `E5`–`E6`; no separate AV service in MVP).

---

## Layer 4: Boundaries

### Always
- Run `pnpm tsc --noEmit && pnpm lint && pnpm format:check && pnpm test --coverage && pnpm build` (`>= 80%` on `lib/core/`) before marking any step complete.

### Ask First
- Running `git init`, deleting files, editing `prisma/schema.prisma`, or destructive commands.
- Applying/running DB migrations (agent may create `--create-only` SQL; user applies).
- Adding production dependencies, introducing new UI token conventions, or editing `AGENTS.md`.
- Any plan touching an **Ask First** trigger.

### Never
- Never run `git push` or open PRs (feature-branch commits only; user pushes/opens PRs).
- Never commit secrets or `.env*` files.
- Never build outside `docs/kufreke_prd_v3_0.md` — skip unapproved billing/payment code (`PRD F13`/`Q5` `TBD`), global user caps (`PRD Q1` `TBD`), unapproved dollar AI budget caps (`PRD Q1` `TBD`), third-party UI kits, and pre-MVP Playwright setup.

---

## Layer 5: Agent Workflow & Reporting

### Execution Loop
1. **Read Context:** Read `AGENTS.md` and relevant `docs/kufreke_prd_v3_0.md` sections first.
2. **Plan:** State target `S1`–`S9` slice, files, PRD IDs, and **Ask First** triggers; pause for approval if triggered.
3. **Build One Small Piece:** Implement **1 screen (`S1`–`S9`) or vertical slice** end-to-end.
4. **Verify (DoD Loop):** Run the verification command from Layer 4; fix and re-run until all checks pass.
5. **Report:** Include (a) slice & PRD IDs, (b) files changed, (c) gate results & `lib/core/` coverage %, (d) blocked `TBD`/`Ask First` items, (e) next slice.
6. **Self-Update:** Never edit `AGENTS.md` directly; propose edits in the report for approval.

---

## Reliability Check

| # | Check | Status | Notes |
| :- | :--- | :--- | :--- |
| 1 | Under 150 lines | **Pass** | ~99 lines, zero bloat. |
| 2 | 5 layers in strict order | **Pass** | Layers 1 → 2 → 3 → 4 → 5 sequential. |
| 3 | Points to PRD, not copied | **Pass** | Uses PRD section/ID pointers (`3.1`–`3.4`, `4.1`, `5.2`–`5.4`). |
| 4 | Specific & testable rules | **Pass** | Exact CLI commands, `>= 80%` gate, and DoD loop. |
| 5 | Zero unapproved assumptions | **Pass** | Matches confirmed stack; `TBD`s explicitly skipped. |
| 6 | Zero secrets or external URLs | **Pass** | No credentials, tokens, or external links. |


## Skill Triggers
- `kufreke-schedule-extract-and-parse` (auto): `app/api/upload/`, `lib/ai/`, `lib/core/` parsing/matching (`PRD F3`, `F5`–`F6`, `3.4`, `E1`–`E6`).
- `kufreke-quota-and-purge-guard` (auto): counters, refunds, 24h TTL/post-sync purge, `S3`/`S8` (`PRD F4`, `F11`, `A6`, `A9`, `A13`).
- `kufreke-google-calendar-sync` (auto): OAuth/consent, reminders, idempotent Calendar writes, `S1`–`S2`/`S6`–`S7`/`S9` (`PRD F1`–`F2`, `F8`–`F10`).
- `kufreke-ui-slice` (auto): `app/` and `components/` screens/states (`PRD 3.3`, `4.1`, `A12`).
- `kufreke-verify-and-audit-slice` (manual): invoke `/kufreke-verify-and-audit-slice` after a slice is built (`PRD G1`–`G5`, `E1`–`E7`).