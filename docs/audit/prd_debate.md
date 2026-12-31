# Kufreke PRD — Four-Voice Audit Debate

**Product:** Kufreke (Responsive Web Schedule & Roster Reminder App) · **Date:** December 16, 2026 · **Product Owner:** Equere Edidiong Alfred

---

## Part 1: Initial Reviews by Each Personality

### Ade (The Product Manager)
"On paper, Kufreke solves a real, painful problem for busy people who live off group-chat rosters and timetables, and it keeps v0.1 focused on a responsive web app without getting dragged into mobile app stores or billing too early. However, some numbers and success rules look more like wishful targets than proven product metrics. Look at this line in **1.3**:

> `Median completion time ≤ 90 seconds (with AI extraction ≤ 30 seconds for a 10-page file on a 4 Mbps connection) [ASSUMPTION A1]`

If we haven't tested a 10-page schedule on a real 4 Mbps connection yet, promising 30 seconds for AI reading and 90 seconds end-to-end is a guess dressed up as a goal. Also, **Q1** leaves the launch user cap and monthly AI budget open—which is fine as a question, but it makes **G5** (`100% enforcement of 5 uploads/month, 5 MB, and 10-page limits`) feel incomplete if we don't know our total monthly cost ceiling."

### John Brendan (The Skeptical Engineer)
"As the person who has to build this without it breaking, I see places where the PRD asks for something that sounds neat in English but is messy or vague in code. Look at **3.2 (`F6`)**:

> `For a legible test roster with 10 known rows for the target name, all 10 appear on the review screen (or the screen reports how many rows could not be parsed); missing fields remain empty ("Not found"), never guessed.`

How does the app know there were *10 known rows* if a table has merged cells, weird spacing, or a blurry photo? Saying 'reports how many rows could not be parsed' sounds easy until you try to count a half-broken row on a photo! Also look at **4.2**:

> `Native text/table parser for structured files (DOC, DOCX, XLS, XLSX, text-based PDF) paired with a multimodal Vision/OCR AI service for images (JPG, PNG) and scanned PDFs [ASSUMPTION A12].`

Seven file types—including older `.doc` and `.xls` files—plus scanned PDFs and photos means seven different ways files can fail or have weird formatting. We need crisp rules for what happens when a `.doc` or `.xls` file has 10 sheets or complex formatting."

### Uchenna (Hospital Doctor & Real-World User)
"Let me talk as someone on a busy hospital ward or someone checking a roster on a phone with weak network. First, I like that users must confirm before anything hits Google Calendar. Still, look at **3.1 (Excluded from MVP)**:

> `Automated re-upload diff detection, undo/batch-rollback, or "Updated Schedule" replace prompts (deferred to v0.2).`

In real life—especially in a hospital or school—a roster comes out on Monday, and by Wednesday someone changes call duties or reschedules a clinic! If there is no undo or update flow in v0.1, a doctor who syncs 14 shifts and then gets a revised roster has to clean up mistakes by hand or risk double-booking. Also look at **3.1 (Excluded from MVP)**:

> `Email or push notifications of any kind (including monthly reset emails—v0.1 is 100% email-free; users check the app dashboard and native Google Calendar reminders).`

If a user closes the tab or forgets to open the app on the 1st of the month, they won't know their 5 uploads reset until they happen to visit the site. And on **5 uploads/month**, what if a doctor types `'Dr. Adeyemi'` on one roster, `'T. Adeyemi'` on another, and gets a bad photo on a third? Five uploads can disappear fast."

### Shukura (The AI Trust Reviewer)
"My job is making sure the AI doesn't quietly invent facts or confuse two people with similar names. Look at **3.4 (Rule 1)**:

> `The AI matches only the exact target name entered by the user on S4 (tolerating minor OCR character noise such as 0/O or punctuation differences like J. Doe vs. J Doe).`

Saying 'tolerating minor OCR character noise' is risky if it gets too loose! If the user types `'T. Adeyemi'` and the AI matches `'D. Adeyemi'` or `'T. Adebayo'` because of a blurry letter, that's a wrong person on someone's calendar. And look at **3.4 (Rule 5)**:

> `Dates omitting a year default to the user's current year; times omitting a time zone default to the user's local time (WAT / UTC+1 for Nigerian users).`

If a roster has no year—say a December roster reviewed in late December that runs into January—silently picking the current year without flagging it could put an event in the wrong year."

---

## Part 2: Back-and-Forth Debate & Clashes

### Clash 1: Re-Uploading Updated Schedules & Calendar Mistakes (Uchenna vs. John Brendan vs. Ade)
* **Uchenna:** "John, if a roster changes mid-month and v0.1 has no undo or update feature, why would I trust Kufreke with my real calendar?"
* **John Brendan:** "Because building smart 'diff and replace' across old and new files—especially when raw files are deleted after sync—is a big engineering trap for v0.1. If we guess which old Google Calendar event belongs to a changed row, we could delete a personal appointment the user made themselves! That's why **3.1** puts diff detection in v0.2."
* **Uchenna:** "I get that you don't want to delete personal events. Fair point—deleting someone's personal event by mistake would be a nightmare. But at least warn the user clearly on **S4** that re-uploading a revised schedule won't automatically update or remove earlier events, and make sure deleting a bad row on **S6** is effortless before sync."
* **Ade:** "Agreed. John is right not to overcomplicate v0.1 with risky diff-and-delete logic, and Uchenna is right that users shouldn't be surprised. Let's make sure **F3** and **S4** explicitly state that v0.1 does not auto-update or undo past syncs, while keeping **S6** easy to edit or remove items before sync."
* **Agreed Fix:** Keep automated diff/replace/undo out of v0.1 to avoid accidental calendar edits, and strengthen **F3** and **S4** so the warning explicitly states that re-uploading an updated schedule will not auto-update or remove previously synced events in v0.1.

### Clash 2: Name Matching Accuracy vs. False Positives on Common Names (Shukura vs. Uchenna vs. John Brendan)
* **Shukura:** "Uchenna, you worry about losing uploads when a name looks slightly different, while I worry about the AI matching the *wrong* person. In **3.4 (Rule 1)**, allowing fuzzy character matches can pull in someone else's shift."
* **Uchenna:** "In our hospital, the same name can appear for two different people—like `'Dr. Adeyemi'` in Surgery and `'Dr. Adeyemi'` in Paediatrics—or my name might be written `'Tunde'` on a casual list. If the AI is too strict, I get `'Name not found'` and waste an upload. If it's too loose, I get someone else's call duty!"
* **John Brendan:** "From a build standpoint, fuzzy matching without a clear rule creates unpredictable bugs. If a name matches multiple rows or slightly different spellings, the system shouldn't silently pick one and hide the others."
* **Shukura:** "Then let's tighten **3.4 (Rule 1)** and **Rule 6**: match the user's entered name and close spelling/OCR variations only when they clearly align with the entered name, flag any non-exact or multi-person matches with `'Check this'` and surrounding row/group context, and never let a non-exact match slip in silently."
* **Agreed Fix:** Keep target-name anchored matching in **3.4 (Rules 1 & 6)**, require `'Check this'` + row/group context whenever there are multiple matches or non-exact spelling/OCR variations, and keep **E1** (name not found in a legible file consumes 1 upload) while **E2** handles multi-match disambiguation.

### Clash 3: Missing Years, Missing Times & Calendar Reminders (Shukura vs. Uchenna vs. John Brendan)
* **Shukura:** "Look at **3.4 (Rule 5)** again: `'Dates omitting a year default to the user's current year'`. If a date has no year, guessing the year silently can put an event in the past or wrong year."
* **Uchenna:** "And what if a shift says `'Night Duty'` with no start time or end time? A doctor needs to know if that's an all-day block or a specific shift time, and whether reminders fire on time."
* **John Brendan:** "In **3.2 (`F9`)**, it already says items without a specific time become all-day events with reminders at `09:00` on the chosen reminder day (`[ASSUMPTION A8]`), and users can edit fields on `S6`. What's missing is flagging a missing year with `'Check this'` so the user notices the defaulted year."
* **Shukura:** "Yes! Flagging an inferred year with `'Check this'` in **3.4 (Rule 5)** gives the user a clear heads-up without blocking them. And for reminders, since v0.1 has no app push or email alerts, **F8** and **3.1** should clearly explain that reminders live inside Google Calendar and status updates show on screen."
* **Agreed Fix:** Update **3.4 (Rule 5)** so a missing year defaults to the user's current year *and* is flagged `"Check this"` for user review, and keep **F8 / F9** clear about all-day `09:00` reminder behavior and Google Calendar reminders.

### Clash 4: 5-Upload Limit, Unexplained Pauses & Mobile Data Reality (Uchenna vs. Ade vs. John Brendan)
* **Uchenna:** "Ade, five uploads a month is tight if a user has bad mobile data or gets a blurry photo. And if the app suddenly pauses because of a system cap or budget limit, a user seeing a dead button will think the app is broken."
* **Ade:** "We already refund the upload count on unreadable files or AI errors (`A13` and `E5`), and we reset at `00:00 WAT` on the 1st (`F4`). Where we fall short is **S8 (Limit Reached)** and **4.1 (Cost)**: if uploads are paused for any reason—whether personal quota or a temporary system/budget limit—the user needs a plain-language explanation, not an unexplained pause."
* **John Brendan:** "Agreed. If there's a quota block or temporary service pause, the UI must show a clear message and state when to try again or when the monthly quota resets. Also, keeping the initial page light (`≤ 500 KB`) and supporting `360px` screens helps people on slow mobile data."
* **Agreed Fix:** Update **S8** and the **Cost** row in **4.1** so any quota limit or temporary pause shows a clear, plain-language explanation and reset/retry guidance.

---

## Part 3: Required Ending Sections

### 1. Framework Scorecard
* **Layer One (What Is This App?):** **Strong** — Clear problem statement, aligned goals (`G1`–`G5`), and consistent post-sync deletion rule, though some numeric targets rely on assumptions (`A1`–`A3`) pending beta validation.
* **Layer Two (Who Is It For?):** **Strong** — Grounded Nigerian personas across students, shift workers, and volunteers, with a clear split between emotional journey and step-by-step flow.
* **Layer Three (What Are We Building?):** **Strong** — Clear MVP vs. out-of-scope boundaries, 7 supported file formats, single-list review, flexible multi-reminders, and concrete `Done When` checks.
* **Layer Four (How Should It Work?):** **Strong** — Concrete pass/fail quality rules, confirmed stack (`Next.js`, `TypeScript`, `Prisma`, `PostgreSQL`, `Gemini`), and explicit email-free scope; workspace context files remain a placeholder until named by the owner.
* **Layer Five (When And What If?):** **Strong** — Practical risk table, focused open questions (`Q1`–`Q4`), consolidated assumptions (`A1`–`A13`), 7 edge cases (`E1`–`E7`), and phased milestones.

### 2. Reliability Check (Pass or Fail)
* **Rule 1 — Five-Layer Framework Order:** **Pass** — Layers One through Five appear in exact order (`1.1` through `5.5`).
* **Rule 2 — Falsifiable "Done When" & Quality Rules:** **Pass** — Every MVP feature (`F1`–`F11`) and quality rule in Section `4.1` has a measurable or observable pass/fail condition (`F12` is marked `Later`).
* **Rule 3 — Goals Have Numbers & Success Metrics:** **Pass** — `G1`–`G3` state numeric targets and proof metrics; `G4` and `G5` state `0`-event and `0`-retained-data / `100%` limit-enforcement rules.
* **Rule 4 — Strict Assumption Labeling:** **Pass** — Assumptions `A1`–`A13` are tagged inline across the PRD and gathered in Section `5.3`.
* **Rule 5 — Personas, Journey & Flow Properly Labeled:** **Pass** — Includes 3 personas (`2.2`), an emotion-focused User Journey (`2.3`), and a step-only User Flow (`2.3`).
* **Rule 6 — Minimum 3 Edge Cases & Open Questions:** **Pass** — Includes 7 edge cases (`E1`–`E7`), 4 open questions (`Q1`–`Q4`), and 3 milestones (`5.5`).
* **Rule 7 — Zero Code, DB Schemas, or External URLs:** **Pass** — No code blocks, SQL/Prisma schemas, or external URLs appear in the PRD.

### 3. Ranked Top Fixes
1. **Make the no-auto-update / no-undo behavior on re-uploads unmistakable (`F3`, `3.1`, `S4`):** Warn users clearly before upload that v0.1 does not automatically update or remove previously synced Google Calendar events when a revised schedule is uploaded.
2. **Flag missing years with `"Check this"` during date parsing (`3.4 Rule 5`):** Ensure dates without a year not only default to the current year and parse day-first for ambiguous numeric dates, but also get flagged `"Check this"` so users verify the inferred year.
3. **Explain any quota or temporary pause clearly (`S8`, `4.1 Cost`, `R2`):** Ensure users never hit an unexplained block or pause without seeing why it happened and when their quota resets (`00:00 WAT` on the 1st) or when they can retry.
4. **Clarify multi-match and spelling/OCR variation checks (`3.4 Rules 1 & 6`):** Keep matching anchored to the entered target name while surfacing row/group context and `"Check this"` flags when multiple matches or OCR variations appear.
5. **Resolve pre-launch business/compliance items (`Q1`, `Q3`, `Q4` and `4.3`):** Finalize launch user cap/AI spend ceiling, Google OAuth/Nigerian data protection copy, account deletion timing, and workspace context file links before public launch.

### 4. Final Verdict
* **Verdict:** **Ready to build** (for controlled v0.1 MVP engineering/testing, with pre-public-launch items tracked in `Q1`–`Q4`).
* **Conditions to reach full public launch readiness:**
  1. Decide the launch user cap and monthly AI budget ceiling (`Q1`).
  2. Complete Google OAuth verification and add approved privacy/data-protection text on `S2` (`Q3`).
  3. Confirm whether self-serve account deletion (`F12`) is required before public release (`Q4`) and link named workspace context files in `4.3`.