# Product Requirements Document (PRD): Kufreke

**Version:** 3.0 (Audited MVP — Freemium Update) · **Date:** December 18, 2026 · **Owner:** Equere Edidiong Alfred

## Layer One: What Is This App?

### 1.1 Header Metadata

* **Product Name:** Kufreke
* **Short Description:** A responsive web application for busy Nigerian workers, students, and professionals that uses AI Optical Character Recognition (OCR) and document parsing to extract a user's specified name, assignments, and dates from uploaded schedules, rosters, and timetables, lets the user verify all matches in a single list, and syncs custom multi-reminder events directly to their Google Calendar.

### 1.2 The Problem It Solves

Busy Nigerian workers, university students, and professionals frequently rely on shared schedules, duty rosters, academic timetables, and organizational programs distributed via WhatsApp groups, printed notice boards, or email attachments. Currently, individuals must:

1. Wait for dense, multi-person rosters or timetables to be released.
2. Manually scan through rows, columns, or photographed notice-board sheets to locate every instance of their own name (which may appear dozens of times across a single busy month or across multiple overlapping documents).
3. Manually transcribe each date, time, and assignment into their personal phone calendar and configure reminders one by one.

This manual process is tedious, error-prone, and mentally exhausting. Workers miss shifts or duties because they did not realize they were scheduled, and students discover assignment deadlines or exam slots too late instead of receiving timely upfront reminders.

**Kufreke's Solution:** Users upload schedule files (`JPG`, `PNG`, `PDF`, `DOC`, `DOCX`, `XLS`, or `XLSX`) up to **5 MB** and **10 pages** (or **10 sheets**) on a **free testing tier of 5 uploads per month** (with a paid upgrade path to be finalized), enter the exact name they appear under in that document, review and confirm all AI-extracted matches in a single list, configure custom multiple reminder lead times per upload, and sync confirmed commitments directly to their Google Calendar. Once the user confirms matches and Google Calendar sync finishes, the uploaded file and extracted items are deleted completely.

### 1.3 Goals with Numbers & Success Metrics

| Goal ID | Goal Description | Target Number | Success Metric (Proof of Achievement) |
| :--- | :--- | :--- | :--- |
| **G1** | **Fast Upload-to-Calendar Sync:** Remove manual calendar transcription on typical Nigerian mobile web connections. | Median completion time $\le 90\text{ seconds}$ (AI extraction $\le 30\text{ seconds}$ for a 10-page file on a 4 Mbps connection) `[ASSUMPTION A1]` | Elapsed time from file upload start to Google Calendar sync completion message, recorded per upload and reported as a median. |
| **G2** | **High AI Extraction Accuracy:** Accurately detect the user's specified name and associated task/date pairs across digital documents and photos. | $\ge 90\%$ of extracted items approved unedited for PDF/Word/Excel files; $\ge 75\%$ approved unedited for photos `[ASSUMPTION A2]` | Count of items approved without manual edits divided by total items shown on the review screen, reported separately for photos vs. digital files. |
| **G3** | **Early Adopter Activation & Retention:** Convert registered web visitors into active users who sync schedules across recurring monthly cycles. | $\ge 60\%$ of newly registered users complete their first calendar sync within 24 hours; $\ge 35\%$ Month-2 retention `[ASSUMPTION A3]` | Activation conversion rate from registration + Calendar OAuth consent to first completed sync, and Month-2 repeat upload rate. |
| **G4** | **Strict Human-in-the-Loop Gate:** Zero events reach Google Calendar without explicit user confirmation. | $0$ events added without user approval | Count of events written to Google Calendar without an explicit confirmation action on the review screen; must equal $0$. |
| **G5** | **Strict Data Purge & Cost Guardrails:** Zero uploaded files or extracted items remain post-sync completion, and upload limits are strictly enforced. | $0$ uploaded files and $0$ extracted items retained post-sync completion; $100\%$ enforcement of 5 uploads/month free tier, 5 MB, and 10-page/sheet limits | Automated post-sync check verifying zero remaining raw files or extracted rows, plus zero quota/size/page bypasses. |

## Layer Two: Who Is It For?

### 2.1 Target Users

Busy Nigerian students, workers, and professionals who appear by name on English-language schedules, timetables, programs, or rosters, and who use Google Calendar to track their commitments via mobile or desktop web browsers.

### 2.2 User Personas

All persona profiles, devices, data budgets, and scenarios below are illustrative examples created to guide UX decisions, not primary field research (`[ASSUMPTION A4]`).

#### Persona 1: Chidinma Okafor — Final-Year University Student

* **Role & Context:** 22-year-old final-year Microbiology student at a federal university in Lagos, serving as a course representative and active member of her campus fellowship media team.
* **Primary Device:** Mid-range Android smartphone (Tecno Camon series) running Google Chrome mobile browser; occasional shared laptop.
* **Data Budget & Network Reality:** Operates on a tight prepaid mobile data budget (\~2 GB/month) with fluctuating 4G/3G reception inside lecture halls and hostels; avoids native app downloads to save storage and data.
* **Core Frustrations:** Receives PDF timetables, Word seminar lists, and angled photos of notice-board lab rosters in WhatsApp groups late at night and risks missing deadlines or presentation slots.

#### Persona 2: Dr. Tunde Adeyemi — Hospital House Officer (Shift Professional)

* **Role & Context:** 27-year-old medical house officer rotating through clinical departments at a teaching hospital in Ibadan, managing ward call duties, clinic days, and emergency shift rosters.
* **Primary Device:** Android smartphone (Samsung Galaxy A-series) via Chrome mobile browser during ward rounds, plus a Windows office/home laptop.
* **Data Budget & Network Reality:** Moderate monthly mobile data bundle (\~5 GB – 10 GB/month) with weak indoor cellular signals inside hospital wards.
* **Core Frustrations:** Monthly departmental call rosters arrive as complex Excel spreadsheets or PDF tables where his name (`"Dr. Adeyemi"` or `"T. Adeyemi"`) appears 12 to 18 times a month; manual entry takes 20+ minutes and missed shifts carry severe penalties.

#### Persona 3: Zainab Musa — Operations & Church/Community Volunteer Coordinator

* **Role & Context:** 31-year-old operations associate in Abuja who coordinates weekly church/community volunteer rosters (ushering, logistics, event run-of-show programs).
* **Primary Device:** Windows laptop at work and mid-range smartphone mobile browser while on-site.
* **Data Budget & Network Reality:** Reliable office Wi-Fi on weekdays and prepaid mobile data on weekends.
* **Core Frustrations:** Receives overlapping weekly schedules in Word, Excel, PDF, and photographed printed notices under variants like `"Zainab M."` or `"Z. Musa"` and risks forgetting assigned slots away from the notice board.

### 2.3 User Journey vs. User Flow

#### User Journey (Emotions and Frustrations)

**Persona: Dr. Tunde Adeyemi, Monthly Call Roster**

| Stage | What Happens | Feeling | Frustration or Relief |
| :--- | :--- | :--- | :--- |
| **1. Roster arrives** | Next month's roster is shared in his department WhatsApp group as an Excel file and a notice-board photo. | Anxious & overwhelmed | Dreads squinting through tiny cells to find every date he is on duty before Monday morning. |
| **2. Opens Kufreke** | Opens the Kufreke web link in his mobile browser, signs in with Google, and sees `"5 free uploads left"`. | Relieved & hopeful | Relieved he does not have to download a native app; briefly cautious about granting Calendar permissions. |
| **3. Uploads & enters name** | Sees a duplicate-schedule warning banner, selects the roster file (under 5 MB, 10 pages/sheets), and types `"Dr. Adeyemi"` as written on the sheet. | Focused | Wants to be sure the AI looks for the exact title/name format used on this specific sheet. |
| **4. Reviews single match list** | Sees 14 extracted call shifts in a single list; spots 1 row marked `"Check this"` that belongs to `"Dr. A. Adeyemi"` and removes it. | Cautious, then confident | Briefly annoyed by the false match, then reassured that nothing touches his calendar until he confirms. |
| **5. Configures reminders & syncs** | Adds two custom reminders (`1 day before` and `2 hours before`) and taps **Add to Google Calendar**. | Reassured | Wants confirmation that all local times (`WAT`) and reminders transferred cleanly. |
| **6. Sees completion** | Sees `"13 events added to Google Calendar"` and knows his file and extracted rows have been deleted once sync finished. | Satisfied & at peace | Opens Google Calendar once to verify, then relaxes for the month ahead. |

#### User Flow (Steps Only)

1. Open the Kufreke web application.
2. Select **Register / Sign In**, enter primary registration name, authenticate with Google, and grant Google Calendar access.
3. Land on the Dashboard and view remaining monthly free-tier uploads (`5 of 5 left`).
4. Select **Upload Schedule**, review the duplicate-schedule warning banner, choose a file (`JPG`, `PNG`, `PDF`, `DOC`, `DOCX`, `XLS`, or `XLSX` up to 5 MB and 10 pages/sheets), and enter the exact target name as written on that document.
5. Kufreke validates file type, file size ($\le 5\text{ MB}$), and page/sheet count ($\le 10\text{ pages}$/sheets).
6. Kufreke runs AI OCR/document extraction, matches the entered target name (and disambiguates multi-person or OCR-variant matches), and defaults omitted years/time zones to the user's current year (flagged `"Check this"`) and local time (`WAT / UTC+1`).
7. Review all extracted matches in a single list: confirm valid rows, edit any unclear fields, or remove false matches.
8. Configure one or more custom reminder lead times for the batch (defaulting to `1 day before` if unchanged).
9. Select **Add to Google Calendar**.
10. Kufreke writes confirmed events with custom reminders to the user's primary Google Calendar; once the user confirms matches and Google Calendar sync finishes, Kufreke deletes the uploaded file and extracted items, decrements the monthly upload counter (if not already consumed on a legible scan), and displays the on-screen completion summary (retaining items up to 24 hours only if sync fails and needs retry or if abandoned mid-review).

## Layer Three: What Are We Building?

### 3.1 Scope

#### Included in MVP (v3.0)

* Responsive web application (mobile and desktop web browsers).
* User registration with primary name plus Google Sign-In and Google Calendar OAuth consent.
* Multi-format upload supporting `JPG`, `PNG`, `PDF`, `DOC`, `DOCX`, `XLS`, and `XLSX` up to **5 MB** and **10 pages** (or **10 sheets** for Excel), with an upfront duplicate-schedule warning banner on the upload screen.
* **Free Testing Tier & Monthly Upload Limit:** **5 free uploads per month per user** with a visible dashboard counter resetting at `00:00` on the 1st of each month in West Africa Time (`WAT / UTC+1`).
* **Paid Upgrade Path (Placeholder / Open for Brainstorming):** Users who exceed the 5-upload free testing tier will be required to upgrade via a paid tier. Exact pricing model, price/currency, payment gateway, and upgrade entitlements are currently **TBD / Open** (see Open Question `Q5` and Feature `F13`).
* Mandatory per-upload target name input before scanning begins.
* AI OCR and structured extraction of dates, times, assignment types, schedule names, locations, and notes, with day-first date parsing, missing-year `"Check this"` flags, and an 80% confidence `"Check this"` flag.
* Single-list human-in-the-loop review and approval screen before any event is written to Google Calendar.
* Flexible per-upload multi-reminder configuration (users can add one or more custom reminder lead times per upload).
* One-click sync to Google Calendar with on-screen completion confirmation (100% email-free).
* Deletion of the uploaded file and extracted items once the user confirms matches and Google Calendar sync finishes (with a 24-hour retry/auto-purge window if sync fails or is abandoned unconfirmed).

#### Excluded from MVP (v3.0)

* Native iOS or Android mobile applications.
* Calendars other than Google Calendar (Apple Calendar, Outlook, Yahoo).
* Automated background ingestion from WhatsApp, Gmail, or Google Drive without manual upload.
* Automated re-upload diff detection, undo/batch-rollback, or "Updated Schedule" replace prompts (deferred to post-MVP; re-uploading a revised schedule in v3.0 does not auto-update or remove previously synced events).
* Email or push notifications of any kind (including monthly reset emails—v3.0 is 100% email-free; users check the app dashboard and native Google Calendar reminders).
* Handwritten schedules, multi-language OCR outside English, or team admin portals.

### 3.2 MVP Features (and Deferred / Open Items)

Priority: **Must Have**, **Later**, **TBD / Open**.

| ID | Feature | Plain Description | Priority | Done When (Falsifiable Acceptance Condition) |
| :--- | :--- | :--- | :--- | :--- |
| **F1** | **Registration & Google Sign-In** | Users register with their primary name and authenticate via their Google account. No password storage is used. | **Must Have** | A new user enters their primary name, completes Google Sign-In, and reaches the Dashboard; accessing any protected screen while signed out redirects to the Sign-In screen (`S1`). |
| **F2** | **Google Calendar OAuth Permission** | Requests permission to create events on the user's primary Google Calendar with a clear pre-consent explainer. | **Must Have** | After granting consent, Kufreke verifies write access to the primary calendar; if consent is denied, the Dashboard displays `"Calendar access needed"` and disables the upload button. |
| **F3** | **Multi-Format Upload & Validation** | Accepts one file per upload (`[ASSUMPTION A5]`) in `JPG`, `PNG`, `PDF`, `DOC`, `DOCX`, `XLS`, or `XLSX` up to **5 MB** and **10 pages** (or **10 sheets** for Excel), with a warning banner against uploading duplicate schedules and a note that re-uploads do not auto-modify past calendar events in v3.0. | **Must Have** | A `4.9 MB`, 10-page `PDF` or `.docx`/`.xlsx` file is accepted with the duplicate-schedule warning visible; a `5.1 MB` file, an 11-page `PDF`, an 11-sheet `.xlsx`, and an unsupported `.txt` file are each rejected upfront with an error message naming the exact rule broken. |
| **F4** | **Free Tier Counter (5/Month)** | Tracks each user's 5 free monthly uploads on the Dashboard and resets at `00:00` on the 1st of each month in West Africa Time (`WAT / UTC+1`) `[ASSUMPTION A6]`. | **Must Have** | A new user sees `"5 uploads left"`; after 3 valid scans (including legible scans where the typed name is not found, per `E1`) sees `"2 uploads left"`; at `0` left, the upload button is disabled with `"You have used all 5 free uploads this month"` and displays the upgrade path placeholder (`S8`); at `00:00 WAT` on the 1st of the next month, the counter resets to `"5 uploads left"`. Failed/unreadable file scans or transient AI errors refund the count (`[ASSUMPTION A13]`). |
| **F5** | **Per-Upload Target Name Input** | Requires the user to type the exact name/alias they are referred to in that specific document before scanning starts. | **Must Have** | The **Scan Schedule** button remains disabled until a non-empty target name is entered; the AI searches for the entered name in that upload and flags ambiguous or multi-person matches for user confirmation. |
| **F6** | **AI OCR & Structured Extraction** | Reads text, tables, spreadsheets, and images to locate the target name and extract date, start/end time, assignment type, schedule title, location, and notes. | **Must Have** | For a legible test roster with 10 known rows for the target name, all 10 appear on the review screen (or the screen reports how many rows could not be parsed); missing fields remain empty (`"Not found"`), never guessed. |
| **F7** | **Single-List Review & Approval** | Displays all extracted matches together in a single list where the user can edit any field, remove false matches, or approve items before calendar sync. | **Must Have** | With `0` approval actions taken, `0` events are added to Google Calendar; items below 80% AI confidence, with ambiguous/day-first dates, with inferred years, or with multi-person/OCR name variations display a `"Check this"` badge; only user-approved items proceed to sync. |
| **F8** | **Flexible Multi-Reminder Configuration** | Allows users to configure one or more custom reminder lead times per upload batch (e.g., `1 day before` AND `2 hours before`), defaulting to `1 day before` if untouched `[ASSUMPTION A7]`. | **Must Have** | Default state pre-selects `1 day before`; user can add/remove multiple custom lead times (in minutes, hours, or days before event start), and every created Google Calendar event carries all configured reminder offsets. |
| **F9** | **One-Click Sync to Google Calendar** | Writes each approved item to the user's primary Google Calendar in their local time (`WAT / UTC+1` default). Items with a date but no specific time become all-day events with reminders firing at `09:00` on the target reminder day `[ASSUMPTION A8]`. | **Must Have** | Approved items with date, time, and details appear in Google Calendar with exact title, description, local time, and custom reminders; items without a time create all-day events with `09:00` reminder alerts. |
| **F10** | **On-Screen Completion Summary** | Displays exact sync counts on screen immediately after calendar writing finishes, with zero emails or push notifications sent. | **Must Have** | After syncing 12 items, the completion screen shows `"12 events added to Google Calendar"`; if 2 fail, it shows `"10 events added, 2 failed"` and lists the 2 failed items. |
| **F11** | **Post-Confirmation & Post-Sync Purge** | Permanently deletes the uploaded raw file and all extracted items once the user confirms matches and Google Calendar sync finishes (preserving items briefly for retry if sync fails, and auto-purging after 24 hours if abandoned mid-review `[ASSUMPTION A9]`). | **Must Have** | Once confirmation and sync finish, neither the user nor an admin check can retrieve the uploaded file or extracted rows; if sync fails, user can retry within 24 hours before purge; an unconfirmed upload session expires and purges completely at 24 hours. |
| **F12** | **Account & Data Deletion** | Allows the user to permanently delete their Kufreke account and profile data from settings. | **Later** | Deferred post-MVP (see Open Question `Q4`). |
| **F13** | **Payments & Paid Upgrade Tier (TBD)** | Allows users who have tested the 5-upload monthly free tier to pay to upgrade (likely unlocking more monthly uploads). Pricing model, currency, price, and payment gateway are open for brainstorming (`Q5`). | **TBD / Open** | Finalized once Open Question `Q5` is decided. Must retain the same quota-refund and consumption rules (`A13` / `E1`) as the free tier. |

### 3.3 Screens (Screen-by-Screen Breakdown)

| \# | Screen | What the User Does |
| :--- | :--- | :--- |
| **S1** | **Landing & Sign-In** | Reads a concise one-line description of Kufreke, enters their primary registration name, and selects **Sign in with Google**. |
| **S2** | **Permission Explainer** | Reads a plain-language explanation of why Calendar write access is needed and that uploaded files are deleted after confirmation and sync completion before Google's OAuth screen appears. |
| **S3** | **Dashboard** | Sees their remaining monthly free-tier upload quota (`X of 5 uploads left`), Calendar connection status, and selects **Upload Schedule**. |
| **S4** | **Upload & Target Name** | Sees the duplicate-schedule warning banner (and note that re-uploads do not auto-modify earlier events in v3.0), selects one file (`JPG`, `PNG`, `PDF`, `DOC`, `DOCX`, `XLS`, `XLSX` $\le 5\text{ MB}$ and $\le 10\text{ pages}$/sheets), sees clear validation errors if rules are broken, types the exact name they appear under in that document, and taps **Scan Schedule**. |
| **S5** | **Reading in Progress** | Views a lightweight progress indicator while AI OCR extracts matches; can cancel the scan. |
| **S6** | **Single-List Review & Reminders** | Reviews all extracted matches in one consolidated list, checks items flagged `"Check this"`, edits fields or removes false matches, configures one or more custom reminder lead times, and taps **Add to Google Calendar**. |
| **S7** | **Completion Summary** | Sees how many events were added (and lists any that failed), sees confirmation that the uploaded file and extracted items have been deleted once sync finished, and returns to the Dashboard. |
| **S8** | **Limit Reached / Quota, Upgrade & Service Notice** | Sees a clear explanation if all 5 free monthly uploads are used (with the exact reset date/time `00:00 WAT` on the 1st and a placeholder prompt for paid upgrades, `F13`) or if uploads are temporarily paused due to a system/budget cap (with clear retry/reset guidance). |
| **S9** | **Error State** | Sees a clear explanation if a file is unreadable, corrupted, or fails during sync, along with the next action (retry within 24 hours or upload a different file). |

### 3.4 AI Behavior Rules

1. **Target-Name Anchored Matching:** Matches the target name on `S4` (including OCR noise like `0`/`O` or punctuation/initial variants like `J. Doe` vs. `J Doe`), flagging non-exact/ambiguous variants with `"Check this"` and never matching unrequested names.
2. **Strict Human-in-the-Loop Gate:** Never writes an event to Google Calendar before explicit confirmation on `S6`.
3. **Never Guess Missing Values:** Leaves unreadable time, location, assignment type, or note fields empty (`"Not found"`).
4. **Confidence Threshold & `"Check This"` Flag:** Flags items below **80%** confidence (`[ASSUMPTION A10]`) with `"Check this"` on `S6`.
5. **Day-First Date Parsing & Current Year / Local Time Defaults:** Parses ambiguous numeric dates (`03/04/2026`) **day-first** (`3 April 2026`) and flags `"Check this"` (`[ASSUMPTION A11]`); missing years default to the current year and are flagged `"Check this"`; missing time zones default to `WAT / UTC+1`.
6. **Disambiguate Multiple Name Matches:** Displays surrounding row/group context for multiple matches and flags `"Check this"` so users keep only valid rows.
7. **Zero Third-Party Name Retention:** Displays, logs, or stores only rows matched to the target name.
8. **Fail Honestly on Unreadable Files:** Reports the exact failure reason without guessed items.
9. **Single-Purpose Processing & Post-Sync Purge:** Deletes files and extracted items after confirmation and sync finish (up to 24h retention only for failed-sync retry or unfinished review).

## Layer Four: How Should It Work?

### 4.1 Quality & Non-Functional Rules

| Area | Rule | Pass / Fail Test |
| :--- | :--- | :--- |
| **Speed** | Review screen (`S6`) appears within **30s** for a 10-page file on 4 Mbps; initial bundle $\le 500\text{ KB}$ `[ASSUMPTION A12]`. | Timed across 5 test files (up to 10 pages / 5 MB) on throttled 4 Mbps network; all complete in $\le 30\text{s}$. |
| **Speed** | Upload progress feedback appears within **1s** of file selection. | Measured from click to visible progress indicator; must be $\le 1\text{s}$. |
| **Security** | Google Sign-In only; zero user password collection or storage. | Zero password input fields exist in the app. |
| **Security** | Minimum Google Calendar OAuth scope required to create events. | Consent screen confirms no broad read access to unrelated private calendar history. |
| **Security** | Encrypted HTTPS/TLS in transit and encryption at rest during active extraction. | Plain-HTTP requests redirect automatically to HTTPS. |
| **Privacy** | Uploaded files and extracted items are deleted post-sync (`F11`); zero third-party names retained (AI Rule 7). | Post-sync check confirms `0` retained files, `0` retained items, and `0` third-party names in logs/UI. |
| **Privacy** | Plain-language privacy and duplicate-schedule notices appear on `S2` / `S4`. | Screens state single-purpose extraction, post-sync deletion, and no auto-modification of prior events in v3.0. |
| **Cost** | Per-user free-tier limits (`5 uploads/month`, `5 MB`, `10 pages/sheets`) enforced before OCR runs, with clear explanations on quota limits or pauses. | Tests confirm 6th free upload, `5.1 MB`, and 11-page/sheet files are blocked before AI calls with reset/retry info. |
| **Accessibility** | Full keyboard navigation, contrast $\ge 4.5:1$, touch targets $\ge 44\times 44\text{ px}$ `[ASSUMPTION A12]`. | Keyboard walkthrough completes flow; contrast checker reports $\ge 4.5:1$. |
| **Responsiveness** | Clean rendering at `360px` and `1440px` with zero horizontal scrolling `[ASSUMPTION A12]`. | Visual inspection at `360px` and `1440px` confirms zero horizontal overflow on `S1`–`S9`. |

### 4.2 Technology Choices & Launch Platform

* **Launch Platform:** Responsive Web Application (Web-First) for MVP v3.0.
* **Core Stack:** Next.js, TypeScript, Prisma, PostgreSQL, and Gemini OCR/parsing `[ASSUMPTION A12]`.
* **Sign-In & Calendar:** Google OAuth 2.0 (Google Sign-In + official Google Calendar API).
* **Payments / Billing (TBD):** Open pending `Q5`.
* **Document & AI OCR Pipeline:** Native text/table parsing for structured files (`DOC`, `DOCX`, `XLS`, `XLSX`, text `PDF`) plus Gemini Vision/OCR for images (`JPG`, `PNG`) and scanned `PDF`s `[ASSUMPTION A12]`.
* **Notifications:** On-screen UI and native Google Calendar reminders only (zero email/push in v3.0).

### 4.3 Context & Agent Instructions

* **Agent Build Instructions:** `AGENTS.md` (owns HOW TO BEHAVE WHILE BUILDING; points here for WHAT and WHY).
* **Optional Context Files:** `docs/idea.md`, `docs/audit/prd-questions.md`, `docs/audit/fix_log.md`, and `docs/audit/conflict_audit.md` when present.

## Layer Five: When And What If?

### 5.1 Risks & Blockers

| \# | Risk or Blocker | Impact | Mitigation |
| :--- | :--- | :--- | :--- |
| **R1** | **Low-Quality Notice-Board Photos** | Lower OCR accuracy and more `"Check this"` flags. | Show photo tips on `S4`, auto-orient images, allow inline editing on `S6`. |
| **R2** | **Unbounded AI API Spend or Unexplained Pauses** | Unexpected API bills or confusing pauses. | Enforce per-user caps, pre-filter by target name, define monthly AI budget ceiling (`Q1`), explain limits/pauses on `S8`. |
| **R3** | **Google OAuth Public Verification Delay** | Delayed unrestricted public calendar access. | Submit OAuth consent screen early with minimal event-creation scopes (`Q3`). |
| **R4** | **Third-Party Names in Shared Rosters** | Data-protection obligations. | Enforce AI Rule 7 and post-confirmation / post-sync deletion (`F11`). |
| **R5** | **Unsupported Complex Document Layouts** | Partial or failed parsing. | Support primary layouts at launch, unmerge spreadsheet headers programmatically where supported, guide on `S4`. |

### 5.2 Open Questions (Unresolved Decisions)

| \# | Open Question | Needed By |
| :--- | :--- | :--- |
| **Q1** | **Global Launch Cap & Monthly AI Budget Ceiling:** Open public launch vs. capped beta cohort, and hard monthly dollar ceiling on AI OCR API spend. | Before public launch |
| **Q2** | **Final Validation of Numeric Targets (`A1`–`A3`):** Adjust accuracy (`90%`/`75%`), speed (`90s`/`30s`), and retention targets after beta. | Before launch |
| **Q3** | **Google OAuth Verification & Nigerian Data Protection Notice:** Exact privacy policy text required on `S2`. | Before launch |
| **Q4** | **Account Deletion Timing:** Keep self-serve deletion (`F12`) post-MVP or pull into v3.0. | Before launch |
| **Q5** | **Paid Upgrade & Payments Strategy:** Pricing model, currency/price, payment gateway, and upgrade entitlements after the 5-upload free tier. | Before enabling paid upgrades |

### 5.3 Consolidated Assumptions Log

| \# | Assumption | Layer |
| :--- | :--- | :--- |
| **A1** | Median completion $\le 90\text{s}$; review screen $\le 30\text{s}$ for 10-page file on 4 Mbps. | One & Four |
| **A2** | Unedited approval $\ge 90\%$ digital, $\ge 75\%$ photos. | One |
| **A3** | Activation $\ge 60\%$ in 24h; Month-2 retention $\ge 35\%$. | One |
| **A4** | Personas, devices, data budgets, and scenarios are illustrative UX guides. | Two |
| **A5** | One schedule file per upload session. | Three |
| **A6** | Free-tier quota resets `00:00` WAT on the 1st of each month. | Three |
| **A7** | Default reminder on `S6` is `1 day before`. | Three |
| **A8** | Dateless items become all-day events with `09:00` reminders. | Three |
| **A9** | Failed sync or unfinished review retains items up to 24h, then purges. | Three |
| **A10** | Confidence `< 80%` triggers `"Check this"` on `S6`. | Three |
| **A11** | Ambiguous numeric dates parse day-first and flag `"Check this"`; missing year defaults to current year and flags `"Check this"`. | Three |
| **A12** | $\le 500\text{ KB}$ bundle, $\ge 4.5:1$ contrast, $\ge 44\times 44\text{ px}$ targets, `360px`–`1440px` layout, Next.js/TS/Prisma/Postgres/Gemini stack. | Four |
| **A13** | Unreadable/transient-error scans refund quota (free & future paid); legible name-not-found scans consume 1 upload (`E1`). | Five |

### 5.4 Edge Cases

| \# | Edge Case Situation | What the User Sees | Expected System Behavior |
| :--- | :--- | :--- | :--- |
| **E1** | **Typed Name Not Found in Legible File** | `"We could not find '[Entered Name]' in this file. Check the spelling or enter the exact initials/name printed on the schedule."` | Consumes 1 upload (`F4`, `A13`); returns 0 items, purges file, allows retry/cancel. |
| **E2** | **Name Collision or OCR Variation** | Single list with row/group context and `"Check this"`. | Flags ambiguous matches on `S6`; syncs only user-approved items. |
| **E3** | **High-Frequency Merged-Cell Spreadsheets** | Scrollable list with **"Confirm All"** and per-row toggles. | Unmerges header spans programmatically to map dates/columns. |
| **E4** | **Ambiguous Date (`03/04`) or Missing Year** | Day-first date (`3 April`) and inferred year tagged `"Check this"`. | Flags for user review before sync. |
| **E5** | **Blurry Photo, Rotated Image, or Encrypted PDF** | Auto-rotates; if illegible/encrypted, shows `"We could not read this file"` + refund note. | Returns 0 items, deletes file, refunds upload (`A13`). |
| **E6** | **Exceeds 5 MB, 10 Pages/Sheets, Quota, or Pause** | Clear message naming rule/pause reason + upgrade placeholder (`F13`) or reset/retry info. | Blocks before Gemini API calls and without decrementing quota. |
| **E7** | **Mid-Review Close, Sync Failure, or Expired Session** | Within 24h: re-auth & resume `S6`/retry; after 24h: `"Upload expired"` (`A9`). | Zero unapproved events; retains up to 24h only on failure/unfinished review, then purges. |

### 5.5 Optional Milestones

* **Milestone v3.1 — Updated Schedule Diff Detection & Saved Name Aliases:** Replace/add options for revised rosters and saved recurring name aliases.
* **Milestone v3.2 — Batch Multi-File Uploads & WhatsApp Bot Forwarding:** Up to 3 related files per session and WhatsApp forwarding to a verification link.
* **Milestone v4.0 — Progressive Web App (PWA) & Multi-Calendar Support:** Offline viewing, wrapper options, and Outlook/Apple Calendar support.