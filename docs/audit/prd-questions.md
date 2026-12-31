# Kufreke — Questions Asked & Exact Answers

Complete record of clarification and decision questions asked during Kufreke PRD planning and refinement, paired with your exact responses.

- **Product Owner:** Equere Edidiong Alfred
- **Date:** December 16, 2026

---

## 1. Agentic Build & PRD Alignment Questions

### Q1.1 — Workspace Context Files (Layer 4)
* **Question Asked:** Which repo/workspace files should the PRD reference so the coding agent doesn't look for missing files (e.g., `./kufreke_product_overview.md`, `agent.md`, `.agents/skills/`, `docs/audit/`, or a specific subset)?
* **Your Exact Answer:** `1. I would resolve that myself while nameing the files ont worry`

### Q1.2 — Supported File Formats (Layer 3)
* **Question Asked:** Should v0.1 support **all 7 formats** (`JPG`, `PNG`, `PDF`, `DOC`, `DOCX`, `XLS`, `XLSX`) as in Gemini's PRD, or restrict v0.1 to `JPG`, `PNG`, `PDF`, and `XLSX` as in Claude's PRD?
* **Your Exact Answer:** `2. use gemini here`

### Q1.3 — Exact File Deletion Moment & Abandoned Uploads (Layer 1, 3 & 5)
* **Question Asked:** Should the raw file and extracted items be deleted **immediately after AI extraction finishes** (requiring the user to finish reviewing in that active session), or **upon clicking "Add to Google Calendar"** with a **24-hour auto-purge** if the user abandons the tab mid-review?
* **Your Exact Answer:** `3. Yes delete after ai straction and userrs has confirmed the names that would be matched`

### Q1.4 — Launch Cap & Cost Ceiling (Layer 1 & 4)
* **Question Asked:** Do you want a hard launch cap of **50 beta users** (250 uploads/month max) with a fixed monthly AI spend ceiling (if so, what dollar amount?), or an open web launch governed strictly by the **5 uploads/month per user** cap?
* **Your Exact Answer:** `4. I have not decided this yet`

### Q1.5 — Re-uploading an Updated Schedule (Layer 3)
* **Question Asked:** Should v0.1 include Claude's **"Updated Schedule" prompt (`F12` / `S8`)**—asking whether to *replace earlier Kufreke events, add only new ones, or cancel* when a revised roster is uploaded (note: this requires granting Kufreke permission to read/delete events it previously created)—or defer update detection to v0.4?
* **Your Exact Answer:** `5. defer to next version`

### Q1.6 — Reminder Timing Controls & All-Day Event Defaults (Layer 3)
* **Question Asked:** Do you want fixed dropdown options (`1 hour, 3 hours, 1 day, 2 days, 1 week` before, defaulting to `1 day before`, firing at `09:00` for timeless all-day events) or flexible multi-reminder inputs per upload?
* **Your Exact Answer:** `6. flexible multi reminderr inpouts`

### Q1.7 — Date Ambiguity & AI Confidence Thresholds (Layer 3)
* **Question Asked:** Should the PRD enforce Claude's exact agent rules: **day-first date parsing** (`03/04/2026` = 3 April 2026), an **80% AI confidence cutoff** that flags low-confidence rows with `"Check this"`, and a **failed-scan quota refund** (not counting blurry/unreadable files against the 5 monthly uploads)?
* **Your Exact Answer:** `7. yes`

### Q1.8 — Monthly Reset Email (Layer 3)
* **Question Asked:** Do you want Kufreke to send an automated email on the 1st of every month reminding users that their 5 uploads have reset, or keep v0.1 100% email-free (on-screen notifications only)?
* **Your Exact Answer:** `8. keep email free`

---

## 2. Contradiction Audit Resolution Questions

### Q2.1 — File Deletion Timing Alignment
* **Question Asked:** Whether to adopt the resolution for the mismatch where some sections said deletion happens upon confirmation while User Flow step 10 stated it happens once the user confirms matches and sync finishes (leaving a gap if sync fails or is still running).
* **Your Exact Answer:** `1. use this: User Flow step 10 state it happens once the user confirms matches and sync finishes—leaving a gap if a user confirms on the review screen (S6) but Google Calendar sync fails or is still running.`

### Q2.2 — Quota Refund vs. Name-Not-Found Rule
* **Question Asked:** Whether to apply Assumption `A13` (quota refund on failed/unreadable scans) vs. Edge Case `E1` when the file was read fine and the name simply wasn't found.
* **Your Exact Answer:** `2. Use A13 if the file was read fine apply Case E1`

### Q2.3 — Duplicate Schedule Warning Banner
* **Question Asked:** Whether to include a warning banner about uploading the same schedule twice (resolving Open Question `Q2`).
* **Your Exact Answer:** `3. Includ a warning banner about uploading the same schedule`