---
name: kufreke-quota-and-purge-guard
description: Use When implementing monthly upload counters, refund/consumption rules, or 24-hour/post-sync purge across prisma/, lib/core/, and app/ (keywords: quota, counter, refund, purge, ttl, idempotency, wat, s3, s8).
---

## Purpose
Keep monthly counter accounting, refund/consumption decisions, and post-sync/24-hour TTL deletion race-safe for `PRD G5`, `F4`, `F11`, `A6`, `A9`, and `A13`.

## Steps
1. Pair `lib/core/` quota rules with atomic reservation/refund checks and idempotency keys for concurrent requests.
2. Handle `WAT` month-rollover boundaries and network drops mid-purge as idempotent re-runs without orphan rows.
3. Trigger immediate purge after confirmed sync; enforce 24-hour TTL cleanup and PII scrubbing on failed/abandoned runs.
4. Surface `S3`/`S8` quota, refund, and pause notices without implementing `PRD F13`/`Q5` billing or `Q1` global caps.
5. Add concurrency and TTL-expiry tests in `tests/` covering double-submit and `E1`/`E5`/`E7`.

## Done Checklist
- [ ] Concurrent uploads cannot double-spend the last slot or double-refund.
- [ ] Interrupted purges converge to zero retained files, rows, and sensitive logs.
- [ ] Zero billing or global-cap code exists.

## Example
Input: Two simultaneous retries after OCR timeout -> Output: 1 no-op/refund, counter intact, retry notice shown.