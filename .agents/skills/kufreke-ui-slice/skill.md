---
name: kufreke-ui-slice
description: Use When building or updating screens and components under app/ and components/ for S1-S9 (keywords: ui, screen, layout, responsive, accessibility, review list, check this, s4, s6, s8).
---

## Purpose
Deliver `PRD 3.3` screens and `PRD 4.1`/`A12` ergonomics with clear failure states, custom primitives, and gated `TBD` copy.

## Steps
1. Build one `S1`–`S9` slice at a time with loading, empty, flagged, in-flight locked, and error states.
2. Render `"Check this"` badges, `F3` non-destructive re-upload notices, and distinct `E1` vs. `E5` messages.
3. Handle stale/expired 24-hour review sessions gracefully without triggering duplicate submissions.
4. Check `360px`/`1440px` overflow, keyboard flow, contrast, and reuse existing custom design-system components.
5. Keep `F13`/`Q5` payment controls and `Q1` cap banners gated until approved.

## Done Checklist
- [ ] Submit actions lock during in-flight requests.
- [ ] Zero horizontal overflow at `360px` and `1440px`.
- [ ] No third-party UI kits or unapproved `Q1`–`Q5`/`F13` UI.

## Example
Input: `S6` review slice on `360px` viewport -> Output: scrollable rows, `"Check this"` badge, locked sync button while posting.