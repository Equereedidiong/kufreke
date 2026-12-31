---
name: kufreke-google-calendar-sync
description: Use When implementing Google sign-in, Calendar consent, reminder offsets, or event batch writes across app/, lib/core/, and S1/S2/S6/S7/S9 (keywords: oauth, calendar, reminders, sync, idempotency, partial failure).
---

## Purpose
Execute `PRD G4`, `F1`–`F2`, `F8`–`F10`, `A7`–`A8`, and `E7` with server-verified approval, idempotent retries, and zero email/push side effects.

## Steps
1. Verify explicit `S6` approval server-side and enforce minimal OAuth scopes with zero token or PII logging.
2. Compute multi-reminder offsets and dateless all-day defaults in `lib/core/` with per-item idempotency keys.
3. Guard against double-taps and network drops mid-batch so retries never duplicate already-created events.
4. Return itemized succeeded/failed rows for `S7`/`S9` and keep failed items retryable within the `PRD A9` 24-hour TTL.
5. Keep `v3.1` re-upload diffing and `Q1`–`Q5`/`F13` scope out of implementation.

## Done Checklist
- [ ] Zero Calendar writes occur without confirmed item IDs.
- [ ] Mid-batch retries produce zero duplicate events.
- [ ] No email, push, or sync-diff logic is added.

## Example
Input: 4 confirmed shifts, drop after 2 writes, retry -> Output: 4 total events, 0 duplicates.