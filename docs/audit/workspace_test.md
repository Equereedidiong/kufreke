1. What Is This Project?

Kufreke is a responsive, web-first application (for busy Nigerian students, workers, and professionals) that takes an uploaded schedule, roster, or timetable (JPG, PNG, PDF, DOC, DOCX, XLS, or XLSX, up to 5 MB / 10 pages or sheets), searches for the exact name the user enters using AI OCR (gemini-2.5-flash), shows all matches in a single review list (with "Check this" flags for uncertain rows), lets the user configure multiple reminders, and syncs confirmed events to Google Calendar — then deletes the uploaded file and extracted items (with a 24h TTL only for failed retries or abandoned reviews).

Right now it's spec-only (11 Markdown files: PRD v3.0, audit docs, AGENTS.md, and 5 skills). There is zero application code yet.

2. Can I Build This Completely Right Now?

No — not fully working end-to-end. I can scaffold the project, build the pure core logic (lib/core/), unit tests, Prisma schema, API routes, and S1–S9 UI using mocks, but the following are missing to finish and run it end-to-end:

Local Environment (checked just now)
node (v26.13.0) and git (2.56.0) are installed ✅
pnpm is missing ❌ (required by AGENTS.md)
docker is missing ❌ (needed for local PostgreSQL via docker-compose.yml, unless you provide a native or hosted Postgres URL instead)
No git repository yet (git init is an Ask First action in AGENTS.md)
External Credentials & Cloud Setup
Gemini API key (@google/genai) for live OCR/extraction
Google Cloud OAuth 2.0 client (GOOGLE_CLIENT_ID, GOOGLE_CLIENT_SECRET, redirect URI) with Google Calendar API enabled and OAuth consent screen configured
DATABASE_URL pointing to a running PostgreSQL instance
Session/encryption secret(s) and a hosting/deployment target (also determines how temporary encrypted storage and the 24h TTL purge cron job run)
Unspecified Design & Technical Choices
Custom design system tokens: AGENTS.md forbids third-party UI kits and requires approval before defining new UI token conventions — there are no colors, typography, spacing, or mockups yet.
Unpinned packages & approaches (adding production dependencies is Ask First):
Auth/session approach (e.g., Auth.js/NextAuth vs. custom Google OAuth2 + Prisma sessions)
Document parsing libraries for DOC, DOCX, XLS, XLSX, text PDF, image auto-orientation, magic-byte validation, and page/sheet counting (legacy binary .doc / .xls in particular)
Temporary file storage for the active extraction / 24h retry window (encrypted local disk vs. object storage)
Background scheduler/cron mechanism for the 24-hour TTL purge (F11 / A9)
Real Test Fixtures
No anonymized sample schedules (PDF, DOC/DOCX, merged-cell XLS/XLSX, notice-board JPG/PNG, encrypted PDF, etc.) to validate real OCR accuracy (G2) and edge cases E1–E5.
Intentionally Gated PRD Items (Q1–Q5)

Even once built, the MVP intentionally skips these until you decide them:

Q1: Global launch cap & monthly AI dollar budget ceiling
Q2: Beta tuning of speed/accuracy/retention targets (A1–A3)
Q3: Final privacy policy / Nigerian Data Protection (NDPA) copy for S2 and OAuth verification
Q4 / F12: Self-serve account deletion (deferred)
Q5 / F13: Paid upgrade model, pricing, currency, and payment gateway (deferred)
AGENTS.md Build Rules That Pause Work

AGENTS.md requires building one S1–S9 slice at a time and asking approval before: git init, adding production dependencies, editing prisma/schema.prisma, creating migrations (you apply them), and adding UI token conventions.

What We Can Do Next

If you want to start right away, share:

Whether to install pnpm (or enable via Corepack) and use Docker vs. a hosted Postgres URL.
Approval for git init, a minimal production dependency list, starter custom UI tokens, and an initial prisma/schema.prisma draft.
Whether to start with the lib/core/ pure-logic slice (validation, date/name parsing, quota/TTL rules + Vitest tests) while you set up Google OAuth / Gemini keys in parallel.

#MY TWO LINES:

1. Did the Agent understand your App correctly?

Ans: Yes it did understand what my application is going to be about, although I have some few User experience I am just rethinking now but I think we can always double check on that later. 

2. Can It Build This Completely Right Now?

Ans: No not yet, and this is because of the following issues:

a. Local environment still needs to be completed
b. External credentials and cloud setup also needs to be completed
c. There are still unspecified design and technical choices that have not been made
d. Other TBD open questions I have not locked in on yet. 