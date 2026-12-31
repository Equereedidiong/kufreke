---
name: kufreke-schedule-extract-and-parse
description: Use When implementing file validation, target-name matching, or schedule OCR extraction across app/api/upload, lib/ai/, and lib/core/ (keywords: upload, ocr, roster, timetable, name match, date parse, check this).
---

## Purpose
Enforce safe pre-parse validation, deterministic name/date disambiguation, and schema-checked extraction for `PRD F3`, `F5`–`F6`, `3.4`, and `E1`–`E6`.

## Steps
1. Validate MIME, magic bytes, archive/page limits, and reject spoofed or corrupt files before `lib/ai/`.
2. Match the target name in `lib/core/` with surrounding row/group context and strip unmatched third-party PII.
3. Validate AI JSON output strictly; flag low-confidence, ambiguous, or inferred-year rows for `S6` review.
4. Guard against network/AI timeouts, duplicate retries, and malformed model output without leaking partial rows.
5. Keep `Q1`–`Q5` and `F13` unimplemented; add `tests/` coverage for `E1`–`E6` and corrupt inputs.

## Done Checklist
- [ ] Unmatched third-party names are absent from review payloads and logs.
- [ ] Missing fields stay empty rather than guessed.
- [ ] Tests cover spoofed uploads, timeouts, and `E1`–`E6`.

## Example
Input: `Dr. Adeyemi` on a 2-page PDF with `Dr. A. Adeyemi` -> Output: 1 `"Check this"` row with row context and empty `location`.