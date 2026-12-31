# Kufreke AGENTS.md Decision Questions


## 1. SETUP: PACKAGE MANAGER & FRAMEWORKS

| ID | Question | Option A | Option B | Option C | Selected Choice | Notes/ Reason |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Q1 | Package manager | pnpm | npm | bun | pnpm | pnpm is faster, uses significantly less disk space, and enforces stricter dependency management than npm |
| Q2 | Next.js version | Next.js 15 | Next.js 14 | Latest stable create-next-app release | NEXTjs 16 | Next js 16 is super fast and better than 15. |
| Q2 | Node.js version | Node.js 22 LTS | Node.js 20 LTS | Latest LTS installed locally | Node js 26 LTS | Latest release an includes security updates till April 2029 |
| Q3 | Next.js router | App Router | Pages Router | Decide during project setup | App router | App router would give us access to Nextjs features. |
| Q4 | TypeScript strict mode | "strict": true | Default Next.js TypeScript config | "strict": true plus noUncheckedIndexedAccess | "strict": true plus noUncheckedIndexedAccess | Strict true plus provides maximum safety level helping us prevent cannot read properties of undefined errors. So it does a pre-check for undefined properties so the app doesnt not crash |
| Q5 | Prisma version | Prisma 6.x | Prisma 5.x | Confirm once repo is initialized | Use Prisma 7.x | It reduces Bundle size by 90%, replaces the rust query engine with typescripts and then speeds up typescripts type checking. |
| Q6 | Where PostgreSQL runs for local work | Local Docker container (docker-compose.yml) | Hosted dev database (e.g., Neon / Supabase) | Local PostgreSQL installed directly on Windows | Local Docker container (docker-compose.yml) | I can run it offline, reset when I want and in seconds, without cluttering windows background services. |
| Q7 | Gemini SDK package | @google/genai (official Google Gen AI SDK) | @google/generative-ai | Keep SDK/client wrapper behind an internal adapter module | @google/genai (official Google Gen AI SDK) | This is so that Next.js Server Actions and routes would never have to import @google/genai directly, making retries, logging, mocking in tests, or switching providers effortless later. |
| Q8 | Gemini default model selection | gemini-2.5-flash | gemini-2.5-pro | Configure via GEMINI_MODEL environment variable | gemini-2.5-flash | This would deliver low latency, and uses much less low token |
| Q9 | Styling approach | Tailwind CSS | CSS Modules | Plain CSS / other | My Own Design System | I want to it custom to what I build |
| Q10 | UI component library | shadcn/ui | Custom components without a UI kit | Another component library | My Own Design System | Custom components from my Design system |

## 2. QUALITY TOOLS:

| ID | Question | Option A | Option B | Option C | Selected Choice | Notes/ Reason |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Q11 | Unit test runner | Vitest | Jest | Node built-in test runner | Vitest | Vitest is built on Vite and understands Typescripts with minimal setup |
| Q12 | End-to-end (E2E) test runner | Playwright | Cypress | Defer E2E setup until core MVP screens are built | Defer E2E setup until core MVP screens are built, then Intsall Playwright | This helps us focus on major user journeys like Onboarding, sign ups and core AI workflows. When these ones stop changing at MVP stage we then add E2E for high value paths. |
| Q13 | Linter | ESLint | Biome | None / decide later | ESLint | ESLint is best for framework specific Rules, like Next.Js. Downsides is that you would need to install Prettier |
| Q14 | Code formatter | Prettier | Biome (handles lint + format) | Rely on editor/linter defaults | Prettier | Prettier works well even for non code files like Markdowns or HTML templates that Biome might ignore. |
| Q15 | Minimum test coverage target | >= 80% on core business/parsing/quota logic | >= 60% overall | Require tests for every PRD Done When rule rather than a fixed % | >= 80% on core business/parsing/quota logic | This would protect criticl backend logic and Data Transforms |

## 3. COMMANDS AND REPOSITORY

| ID | Question | Option A | Option B | Option C | Selected Choice | Notes/ Reason |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Q16 | Database migration command workflow | Prisma migrate dev locally, prisma migrate deploy in production | Prisma db push during early local iteration | Agent must ask before running any migration command | Agent can create migration files but do not apply them | I want to be in control of migrations to mitigate errors in my database |
| Q17 | Git repository status | Single repo (kufreke) ready to initialize/use | No repo yet (ask before git init) | Monorepo structure | No repo yet (ask before git init) | N/A |

## 4. WORKFLOW AND CONTEXT ENGINEERING

| ID | Question | Option A | Option B | Option C | Selected Choice | Notes/ Reason |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Q18 | PRD file location in repo | docs/kufreke_prd_v2.0.md | ./kufreke_prd_v2.0.md (repo root) | docs/prd/kufreke_prd_v2.0.md | docs/kufreke_prd_v2.0.md | Same as the file naming system we would employ during file creation |
| Q19 | Additional context files in Layer 1 context map | docs/kufreke_prd_debate_audit.md and docs/kufreke_questions_and_answers.md | PRD only (AGENTS.md + PRD) | PRD + docs/architecture.md (when created) | docs/kufreke_prd_debate.md and docs/kufreke_questions.md | Same as the file naming system we would employ during file creation |
| Q20 | Antigravity rules / skills location | .agents/rules/ and .agents/skills/ | .antigravity/ | Keep rules inside AGENTS.md only for now | AGENTS.md at the repo roots only with no Gemini.MD  or ANTIGRAVITY.MD that could override | Same as the file naming system we would employ during file creation |
| Q21 | Git branching strategy | Feature branch per task | Direct commits on main during solo MVP | Agent prepares edits only; I handle git commands | Commit to feature branches never push, I do the Push and Pull requests | I want to be in control of my apps version change so the agents is not pushing test features or code |
| Q22 | CI pipeline | GitHub Actions (lint, typecheck, test, build) | Run checks locally only for now | Set up CI later before public launch | GitHub Actions (lint, typecheck, test, build) | Github actions are better because they are immediate and we avoid accumulating build errors before we eventually make push to main branch |
| Q23 | Plan approval before coding | Always get my plan approval before writing code | Auto-proceed on small edits; ask approval for DB, auth, or new packages | Ask approval before each feature/screen build | Wait for your approval when a plan touches an ASK FIRST item. Otherwise go ahead. (recommended) | We would be defining a "ASK FIRST" Item later during activation modes |
| Q24 | Size of "one small piece" per build step | 1 PRD feature (F1–F11) or <= 3–5 files | 1 screen (S1–S9) or vertical slice | Smallest single testable unit/module at a time | 1 screen (S1–S9) or vertical slice | This ensures that every screen is actuslly working end to end without intergration surprises later. It ensure that I can test the screens because they are connected to the backend instead of buidling the nbackend first and then later building the others |
| Q25 | Self-update rule for AGENTS.md | Propose updates in report; get my approval before editing AGENTS.md | Auto-update only commands/paths when verified; ask for rule changes | Never modify AGENTS.md automatically | Propose updates in report; get my approval before editing AGENTS.md | Gives you total visibility and control over every single line changed in AGENTS.md |
| Q26 | Global launch user cap (open item) | Leave capped/open as TBD—block public sign-up cap logic until decided | Default to a configurable environment variable (MAX_BETA_USERS) | No global user cap; enforce only the 5 uploads/month per-user limit | Leave capped/open as TBD—block public sign-up cap logic until decided | This allows us to figure this out later as TBD |

## 5. OPEN PRD ITEMS AFFECTING THE BUILD

| ID | Question | Option A | Option B | Option C | Selected Choice | Notes/ Reason |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Q27 | Monthly AI budget ceiling (open item) | Leave dollar ceiling as TBD—enforce only per-user 5 uploads/month, 5 MB, and 10 pages/sheets for now | Add a configurable monthly spend guard (AI_MONTHLY_BUDGET_USD) | Defer spend-cap enforcement until beta testing | Leave dollar ceiling as TBD—enforce only per-user 5 uploads/month, 5 MB, and 10 pages/sheets for now | This allows us to figure this out later as TBD |
| Q28 | Payments / upgrade path (F13 / Q5) | Hard stop: no billing/payment code or SDKs until Q5 is decided | Add only a placeholder plan field (free default) on the user record; no billing logic | Stub out payment gateway integration now | Payments. is still undecided (monthly only, or a weekly plan too?). Should the agent skip payment work until you decide? | This allows us to figure this out later as TBD |
| Q29 | Upload safety / malware scanning | Strict file-type/magic-byte check + 5 MB / 10-page/sheet limits + isolated parsing (no script execution) | Add dedicated malware/AV scanning step before parsing | Defer extra malware scanning to a later phase | Strict file-type/magic-byte check + 5 MB / 10-page/sheet limits + isolated parsing (no script execution) | Takes less time and inspectsthe file format before even touching it for scan, Hosting a seperate malware service is an overkill for MVP for me |
