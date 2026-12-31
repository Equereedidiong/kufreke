---
name: kufreke-verify-and-audit-slice
description: Use When manually auditing a completed slice against PRD acceptance criteria, privacy invariants, and non-happy-path edge cases across app/, lib/, prisma/, and tests/ (manual, keywords: audit, verify, g1-g5, e1-e7).
---

## Purpose
Audit a finished slice for `PRD G1`–`G5`, `F1`–`F11`, and `E1`–`E7` evidence without repeating `AGENTS.md` commands or tables.

## Steps
1. Trace modified files to `PRD` IDs, including `F3` non-destructive re-upload and 24-hour TTL purge rules.
2. Verify negative tests for race conditions, idempotent retries, partial Calendar writes, and spoofed uploads.
3. Confirm zero third-party PII leakage in logs/payloads and minimal OAuth scope adherence.
4. Check that `AGENTS.md` Layer 4 prohibitions (`F13`/`Q5`, `Q1`, UI kits, secrets) were not bypassed.
5. Report pass/fail gaps, coverage status, and explicitly gated `Q1`–`Q5` items.

## Done Checklist
- [ ] Every touched `PRD` ID has code or test evidence.
- [ ] Concurrency, idempotency, and TTL purge checks pass.
- [ ] `Q1`–`Q5` and `F13` remain gated.

## Example
Input: `/kufreke-verify-and-audit-slice S6` -> Output: pass/fail matrix for `G4`, `F7`–`F8`, `E2`/`E7`, and missing retry tests.