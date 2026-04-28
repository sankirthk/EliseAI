# EliseAI GTM Engineering Assignment

A lead enrichment and scoring workflow built for sales teams who already work from Google Sheets. The system takes a minimal lead row — name, email, company, city, state, property address — and returns an enriched, scored, and draft-ready record without requiring the rep to open another tool.

The working tool and source code are both included in the same repository. The app can be run from the repo using the setup instructions, and the codebase contains the dashboard, backend enrichment pipeline, Google Sheets integration, Apps Script files, scoring logic, and Gmail draft creation flow.

**Video submission:** [https://drive.google.com/file/d/1ftBVk_aj8CiKDEYo73eE3BJSfjU6kqhf/view?usp=drive_link](https://drive.google.com/file/d/1ftBVk_aj8CiKDEYo73eE3BJSfjU6kqhf/view?usp=drive_link)

---

## Problem Statement

Inbound leads arrive with minimal information. Sales reps spend time manually researching each lead, deciding which ones to prioritize, and writing first-touch emails from scratch. This process is slow, inconsistent, and scales poorly.

The workflow built here addresses three specific gaps:

- **Prioritization**: not all leads deserve the same attention, but reps treat them that way because they have no structured signal
- **Research overhead**: reps manually look up the same types of context for every lead
- **Drafting time**: first-touch emails take effort even when the structure is predictable

The goal is to handle the first pass of research, scoring, and drafting so reps spend their time on review, judgment, and conversation — not on information gathering.

---

## Proposed Solution

The workflow runs alongside the rep's existing Google Sheets process. A rep adds a lead to the sheet. The system detects it, enriches it using multiple public APIs, scores it across fit, pain, and trigger dimensions, drafts a cold outreach email, and writes the results back to the sheet. The rep reviews in the sheet sidebar or the web dashboard, edits the draft if needed, and approves it into Gmail.

No new tool to learn. No mandatory UI change. The sheet is still the source of truth.

---

## Technical Implementation

### Stack

| Layer | Technology |
|---|---|
| API + Web UI | Next.js (App Router) |
| Runtime / package manager | Bun |
| Database | Docker Postgres (`postgres:alpine`, port 5433) |
| ORM + migrations | Drizzle ORM + drizzle-kit |
| Auth | Better Auth — Google SSO for Web UI, API key plugin for Apps Script |
| Background worker | Bun worker thread (`src/main.ts` → `worker.ts`) |
| Enrichment APIs | People Data Labs, US Census API, NewsAPI |
| LLM | OpenAI (`gpt-5.4` for scoring/analysis, `gpt-5.1` for email drafting) |
| Automation | Google Apps Script (trigger + sidebar + writeback) |
| Formatting / linting | Biome |

### Architecture

```
Google Sheet
    └── Apps Script (trigger on new row / manual sync)
            └── POST /api/v1/leads/process
                    └── Postgres job queue
                            └── Background worker
                                    ├── PDL person + company enrichment
                                    ├── Census API (ZIP demographics)
                                    ├── NewsAPI (trigger signals)
                                    ├── OpenAI web search (additional context)
                                    └── LLM analyst → scorer → email writer
                                            └── Postgres (leads, scores, drafts)

Apps Script sidebar / Web UI
    └── GET /api/v1/leads/{leadId}  (poll for result)
            └── write score + status back to sheet
            └── rep approves draft → PATCH /api/leads/{leadId}/draft → Gmail draft
```

The API endpoint returns immediately with a job ID. The worker processes async. The Apps Script sidebar polls until the job reaches a terminal state, then writes the result back to the sheet.

### Key Design Decisions

**Async processing over synchronous**: Google Apps Script has strict execution time limits. Enrichment + LLM calls regularly take 10–30 seconds per lead. Returning a job ID immediately and polling avoids timeouts on batch runs.

**Separate analyst and writer LLM steps**: The analyst receives full enrichment context (including Census and news data) and produces a structured score with rationale. The writer receives a narrow, email-safe subset — no raw firmographic data, no Census percentages, no score numbers. This prevents outreach from sounding scraped.

**Signal typing**: Every enrichment signal is tagged with `strength` (direct / inferred / background), `source`, `confidence`, `useForScoring`, and `useForEmail`. Census and news signals are marked `background, useForEmail: false`. Direct signals from PDL (company size, industry) and user input (property address, contact name) are available to the email writer if they pass the `useForEmail` filter.

**Partial enrichment tolerance**: If one API fails or returns sparse data, the worker continues with whatever context is available. It marks the enrichment as partial and flags confidence accordingly. The lead still gets scored and drafted.

**Fingerprint deduplication**: Leads are fingerprinted from stable input fields before insert. Resubmitting the same lead row does not create a duplicate job.

**Enrichment caching**: Within a worker session, Census and news responses are cached by key (ZIP code / company name) with a 30-minute TTL and a 500-entry cap. This avoids redundant API calls when processing a batch of leads in the same market.

---

## Public APIs Used

### People Data Labs (PDL)

Used for both person and company enrichment.

Person enrichment verifies the contact's role and seniority. A property manager, operations leader, leasing director, or owner is a more relevant contact than a random person at the same company. PDL can also return company context through the person record when the company endpoint returns sparse results.

Company enrichment provides industry classification, employee count, company type, website, headquarters location, and summary. This context feeds the fit score and is used in the dashboard for lead detail. It is intentionally excluded from the email writer because raw firmographic data makes outreach sound scraped.

**Why PDL**: It provides the best combination of person and company enrichment in a single provider. The person endpoint specifically supports property management industry lookups, which is directly relevant to EliseAI's target market.

### US Census API

Used for ZIP-level demographic context: renter percentage, multi-unit housing percentage, vacancy rate, and median household income.

EliseAI sells into residential property management. The local housing market matters. A ZIP with high renter percentage and high multi-unit housing share is more likely to represent a market where leasing and resident communication workflows are operationally relevant.

Census data is not company-level data — it is directional and should be treated as market context, not as proof that a specific company has a specific problem. That distinction is enforced in the scoring rubric and the prompt.

**Why Census**: It is free, highly reliable, and directly relevant to a product that sells into multifamily residential property management. No equivalent contextual signal is available from a simple firmographic lookup.

Census API key is optional. The system works without one at lower rate limits.

### NewsAPI

Used to search for public trigger signals: acquisition, expansion, portfolio growth, tenant complaints, lawsuits, violations, hiring, or other operational events. If a company is expanding or has visible operational stress, that makes outreach more timely.

NewsAPI ended up being restrictive in practice. Property management companies — especially smaller or regional operators — often do not show up in news articles even if they are active. Relevant context may exist in company websites, property listings, court records, or local press, none of which NewsAPI covers well.

**Why still included**: Even partial coverage produces real trigger signals for larger or more public companies. A zero result is also information — it means the trigger score starts low, which is appropriate.

### OpenAI Web Search

Because NewsAPI has coverage gaps, an LLM web search step was added as an additional enrichment source. The system already uses an LLM to analyze aggregated data and draft the email, so web search is a natural extension. It can find broader public context — company pages, property pages, press mentions, complaints, lawsuits, portfolio information — that NewsAPI would miss.

The web search results are treated as an enrichment signal, not as trusted structured data. They are tagged with source `openai_web_search`, strength `inferred`, and `useForEmail: false` by default. The analyst LLM receives this context and decides how much weight to give it.

---

## Enrichment, Scoring, and Output Workflow

### Stage 1: Enrichment

The worker starts from the sheet row and calls each enrichment provider in sequence:

1. PDL person enrichment (contact lookup by name + company)
2. PDL company enrichment (company lookup by name)
3. Census API (ZIP code from the property address)
4. NewsAPI (company name search)
5. OpenAI web search (company name + property context)

Each result is stored as a raw response and a normalized payload. Provider-level status is tracked: success, partial, failed, or unavailable. If a provider fails, the worker logs the failure and continues with the remaining sources.

All enrichment outputs are normalized into a single lead context object before being passed to scoring. This object includes:

- Lead identity fields (name, email, company, property address)
- PDL person signals (title, seniority, company size, industry)
- PDL company signals (type, employee count, website, location)
- Census signals (renter %, multi-unit %, vacancy rate, median income)
- News + web search signals (articles, topics, trigger keywords found)
- Enrichment coverage flags (which sources returned data, which failed)

### Stage 2: Scoring

The analyst LLM receives the normalized lead context plus a scoring rubric. It does not score from an empty prompt — the rubric defines the categories, the allowed evidence types, the weighting, and the inference boundaries.

**Fit Score (40% weight)**

Fit answers: does this lead look like it belongs in EliseAI's target market?

Fit is based primarily on renter percentage and multi-unit housing percentage from Census. A ZIP with high renter percentage (above 35–40%) and high multi-unit housing share (above 40–50%) is more likely to represent a residential rental market where leasing and resident communication workflows are operationally relevant.

PDL company signals (industry classification, company type, size) also contribute to fit when available.

**Pain Score (35% weight)**

Pain answers: does the market or company context suggest operational pressure worth addressing?

Vacancy rate above approximately 8% is treated as a sign of potential leasing pressure or tenant churn. Median income is used as soft market context — not as a direct measure of anything specific, but as a background signal for market conditions. PDL company signals around size and growth stage also inform pain.

**Trigger Score (25% weight)**

Trigger answers: is there a timely reason to reach out now?

This comes from NewsAPI and web search signals: acquisition, expansion, portfolio growth, tenant complaints, violations, hiring, or other relevant operational events. A trigger score of zero does not mean the lead is bad — it means no public signal was found that makes outreach especially urgent at this moment.

**Assumptions behind the rubric:**

- High renter percentage is a proxy for a rental-heavy market, not direct evidence that the company manages rentals
- High multi-unit percentage is a proxy for apartment density
- Vacancy above 8% is treated as potential operating pressure — not a guarantee
- Census data is ZIP-level, which is directional and may not match the company's actual portfolio
- Smaller or private property companies may have no news coverage at all — a zero trigger score should not be penalized if the fit and pain scores are strong

The analyst returns component scores (fit, pain, trigger), a total score, a confidence indicator, a rationale summary, and a list of supporting facts with their sources.

**Score thresholds:**
- **Hot** (70+): strong fit, prioritize outreach
- **Warm** (40–69): reasonable fit, worth reaching out
- **Cold** (below 40): weak signal, lower priority

### Stage 3: Outreach Draft

After scoring, the email writer receives a narrow, email-safe context object — not the full enrichment dump. Specifically:

- Company name and contact name
- Property address, city, state
- Total score and recommended action
- One personalization signal, if one exists that is direct, non-Census, and medium-or-higher confidence

The email writer is instructed to:

- Introduce the rep and EliseAI briefly
- Explain what EliseAI helps residential property teams do (leasing follow-up, resident questions, tour scheduling, maintenance routing)
- Reference at most one personalization signal if it sounds natural
- Not mention Census data, vacancy rates, renter percentages, or scoring logic
- Not claim the company has a problem
- Keep the email under 130 words with a subject under 8 words
- End with a specific ask (15-minute call)

The email is also validated before being stored. If it contains banned language (buzzwords, statistics, overconfident claims) or violates length constraints, a warning is logged. The draft is still stored, but the violation is visible in the lead detail view.

---

## How This Helps a Sales Rep

**Prioritization**: A rep should not spend the same amount of time on every row in a sheet. The score gives them a fast way to sort the list and focus on leads that appear to have stronger fit, stronger market pain, or a better timing signal. Hot leads move up. Cold leads stay visible but are deprioritized.

**Research reduction**: Instead of manually researching every company, checking property context, looking for public signals, and deciding whether the lead is worth pursuing, the rep gets a researched starting point. The enrichment panel in the lead detail view shows exactly what was found and from which source.

**Drafting baseline**: A first-touch email from scratch takes effort even when the structure is predictable. The tool handles the first draft. The rep reviews it, edits where needed, and approves it into Gmail. Edit rate is tracked — if reps are heavily editing every draft, that is a signal that the email writer needs calibration.

**Transparency**: Every score includes a rationale. Every enrichment fact shows its source. Reps can challenge the score if something looks wrong, and the audit trail makes that conversation possible.

---

## Project Plan and Rollout

### Phase 0: Internal QA

Before any rep touches it, run 50–100 complete leads through the full pipeline using the expected sheet schema. Verify end-to-end: enrichment, scoring, email generation, sheet writeback, dashboard sync.

Test operational behavior explicitly:
- Daily trigger fires and processes pending rows
- Manual sync works for selected rows
- Duplicate job prevention works on resubmit
- Batch of 100 rows processes without failure
- Partial enrichment (one API down) degrades gracefully — does not crash the worker

Test API failure modes: NewsAPI rate limit, PDL quota exhaustion, Census timeout, LLM refusal. Each should log the failure, back off, and continue rather than killing the job.

### Phase 1: Sales Ops Validation

Work with one RevOps or Sales Ops owner and one sales manager. They review a controlled lead list (20–30 leads across different market types) and check whether:

- Scores are directionally correct — weak-fit companies receive low fit scores
- High-vacancy, renter-heavy markets receive higher pain scores than low-vacancy suburban ones
- Email drafts are usable with minor edits
- The dashboard view gives managers enough visibility

Adjust rubric weights and thresholds based on their feedback before any rep sees it.

### Phase 2: SDR Shadow Mode (1 week)

One or two reps continue their normal manual research while the tool runs in parallel. They compare the tool's enrichment, scores, and drafts against their own judgment.

Pass criteria before moving to a live pilot:
- Scores match rep or manager judgment at roughly 70% or higher
- Most drafts need only minor edits
- No consistent failure mode (a type of lead the tool systematically gets wrong)

This is the most important trust-building step. Reps who see the tool's outputs during shadow mode and find them useful will adopt it. Reps who are handed a mandatory tool without this step will route around it.

### Phase 3: Small Rep Pilot (3–5 SDRs or AEs)

Reps use the tool in their actual workflow with human review at every step. No automatic sending. The rep reviews the draft, approves it into Gmail or edits it in the dashboard.

Collect structured feedback weekly:
- Is the score useful for prioritizing your list?
- Did you use the draft as-is, edit it, or ignore it?
- Did the enrichment surface anything you did not already know?
- How much time did it save, if any?

Track edit rate, draft approval rate, and time from lead submission to rep action.

### Phase 4: Full Team Rollout

Expand to one full sales team after the pilot produces stable results. At this point:

- Standardize the sheet template and column mapping
- Train the team on the sidebar and dashboard
- Enable the daily trigger as the default automation mode
- Give managers a dashboard view with score distributions and processing metrics
- Set expectations: the tool produces a starting point, not a final decision

### Phase 5: Broader Expansion

Expand team by team or segment by segment. Do not jump directly into CRM automation. First confirm that the Google Sheets workflow is trusted, the scoring rubric is stable, the email quality is acceptable, and the cost profile is understood.

### Stakeholders

| Stakeholder | Role in rollout |
|---|---|
| Sales Leadership | Approve rollout decision, set rep expectations |
| Sales Managers | Review score quality, provide calibration feedback |
| SDRs and AEs | Primary users, provide edit-rate and adoption data |
| RevOps / Sales Ops | Own workflow integration and sheet process |
| Engineering | Reliability, triggers, job processing, API integrations |
| Product Marketing | Refine email messaging guidelines |
| Legal / Security | Review data usage, API terms of service, access controls |
| Finance / Ops | Monitor API and LLM costs before scaling |

### Metrics to Track Early

| Metric | Why it matters |
|---|---|
| Enrichment success rate | Are APIs returning usable data? |
| Sheet writeback failure rate | Is the sync loop working reliably? |
| Draft approval rate | Are reps accepting or ignoring drafts? |
| Draft edit rate | Are drafts usable or needing heavy revision? |
| Score agreement with manager judgment | Is the rubric calibrated correctly? |
| Processing time per lead | Is the system fast enough for the rep's workflow? |
| Cost per lead | Is the API + LLM cost sustainable at this volume? |
| Weekly active users | Is adoption stable or declining? |

### Cost Considerations

The MVP uses free or low-cost API tiers, but that is not a production setup.

- **NewsAPI**: the free tier hits rate limits quickly at team scale
- **PDL**: credit-based; person and company lookups each consume credits
- **OpenAI web search**: billed per use; costs scale directly with lead volume
- **Enrichment caching**: leads with the same ZIP or company name reuse cached results within a 30-minute window, which reduces redundant API calls on batch runs

Before scaling beyond a small pilot, track token usage, cost per lead, and cost per rep per week. Set budget guardrails per job before it becomes a line-item surprise.

---

## Technical Highlights

These are the engineering decisions that go beyond the baseline requirements.

### Async Job Processing with Immediate 202 Response

The submission endpoint (`POST /api/v1/leads/process`) returns a `202 Accepted` with a job ID immediately. It does not wait for enrichment, scoring, or LLM calls to complete. This matters because Google Apps Script has strict execution time limits, and a single lead can take 10–30 seconds to process when all three enrichment APIs plus an LLM call are involved.

The Apps Script sidebar polls `GET /api/v1/leads/process/{jobId}/status` until the job reaches a terminal state, then writes the result back to the sheet. The Web UI dashboard does the same via the leads and jobs endpoints.

### Postgres-Backed Job Queue with `SELECT FOR UPDATE SKIP LOCKED`

The job queue is implemented directly in Postgres using a `processing_job_items` table. Job pickup uses `SELECT ... FOR UPDATE SKIP LOCKED` inside a transaction:

```ts
.for("update", { skipLocked: true, of: processingJobItems })
```

This means multiple worker instances could run in parallel without claiming the same job item. SKIP LOCKED skips rows already locked by another transaction instead of blocking, making pickup safe and fast without needing a separate queue service like Redis or SQS.

### Batch Processing with Bulk PDL Prefetch

The worker picks up a configurable batch of job items per poll cycle (`BATCH_SIZE = 3`). When a batch contains more than one lead, the worker pre-fetches PDL enrichment for all leads in the batch in a single bulk API call before processing them individually:

```ts
const pdlByLeadId = await prefetchPdlForTasks(tasks);
```

This avoids N sequential PDL HTTP calls for a batch of N leads. Single-lead jobs skip the bulk call and use the standard per-lead endpoint.

### Lead Fingerprinting and Deduplication

Every lead is fingerprinted before insert using a SHA-256 hash of three stable fields:

```
fingerprint = SHA256(email | company | propertyAddress).toLowerCase().trim()
```

The `leads` table has a unique constraint on `fingerprint`. Inserts use `onConflictDoNothing`, so resubmitting the same lead row from the sheet does not create duplicates. Duplicate count is tracked separately in the job totals so the Apps Script polling response reflects how many leads were actually new versus skipped.

Fingerprint deduplication also runs client-side in Apps Script before sending the batch — leads that appear twice in the same sheet selection are filtered out before the API call is made.

### Zombie Job Reaper

When a worker crashes or is killed mid-processing, job items stay in `status = 'processing'` indefinitely. A reaper runs on worker startup and then on a 5-minute interval:

```ts
export const REAPER_INTERVAL_MS = 5 * 60 * 1000;
```

It finds all job items that have been in `processing` state for longer than 10 minutes and resets them back to `pending`:

```ts
const staleBefore = new Date(now.getTime() - zombieTimeoutMs); // 10 min default
// UPDATE processing_job_items SET status='pending', started_at=NULL
// WHERE status='processing' AND started_at <= staleBefore
```

This means a crashed worker does not leave leads stuck in a processing state forever. They re-enter the queue on the next reaper sweep and get picked up by the next available worker.

### Versioned Scoring Rubric Stored in Postgres

The scoring rubric is not hardcoded in the LLM prompt. It is stored as a versioned JSON document in the `rubric_versions` table and loaded at runtime. The worker seeds the default rubric on startup if it does not already exist (`ensureDefaultRubricSeeded`).

The rubric defines, explicitly, for each scoring dimension:

- Which signals to use and their data type
- Point rules with exact threshold conditions and labels
- Maximum points per dimension
- Confidence rules based on data availability
- Weighting formula and score thresholds (hot ≥ 70, warm ≥ 45, cold < 45)

Example from the trigger dimension:

```json
{
  "signal": "has_expansion_signal",
  "rules": [
    { "condition": "has_expansion_signal === true", "points": 40, "label": "strong -- scaling, needs ops tooling now" },
    { "condition": "has_expansion_signal === false", "points": 0, "label": "neutral" }
  ]
}
```

The LLM analyst receives this full rubric in the prompt and is instructed to apply it exactly. This means scoring logic is auditable, changeable without touching code, and versioned. Different rubrics can be active for different contexts in future.

### Typed Signal System

Every enrichment output is not just a value — it is a typed signal with metadata:

```ts
type LeadSignal = {
  label: string;
  value: string;
  source: "user_input" | "census" | "news" | "pdl" | "openai_web_search" | ...;
  strength: "direct" | "inferred" | "background";
  confidence: "high" | "medium" | "low";
  useForScoring: boolean;
  useForEmail: boolean;
};
```

Census and news signals are tagged `strength: "background"` and `useForEmail: false`. PDL person data (job title, seniority) is tagged `strength: "direct"`. The analyst receives signals grouped by strength. The email writer receives only signals where `useForEmail: true` and `confidence !== "low"`.

This ensures the LLM email writer never receives raw Census percentages, vacancy rates, or score numbers — only email-safe, human-readable context.

### Two-Model LLM Architecture

Scoring and email drafting use different models (`gpt-5.4` for analysis, `gpt-5.1` for writing) and are structured as two separate LLM calls with different input contexts:

- **Analyst**: receives full enrichment context + rubric + grouped signals. Returns structured JSON: component scores, total score, rationale, confidence, sales insights, recommended action.
- **Writer**: receives a narrow, email-safe context object only. No raw API data, no Census numbers, no score values. Returns subject + body.

The two-step design means the analyst can reason over all available evidence without those details leaking into the email.

### Email Post-Generation Validation

After the writer generates a draft, it is validated before being stored. A banned word list, length constraints, and pattern checks run against the output:

- Banned phrases: "seamless", "revolutionize", "game-changer", "leverage", "synergy", "hope this finds you well", "my name is", and others
- Subject line: maximum 8 words, no "AI" in the subject
- Body: maximum 130 words
- Statistics: no percentages or numeric stats in the body

If the draft fails validation, it is still stored but the violations are logged as a warning and visible in the lead detail view. This makes it possible to monitor draft quality without blocking the pipeline.

### Exponential Backoff Retries

Each job item tracks attempt count and a `nextRunAt` timestamp. When a transient failure occurs (API timeout, network error), the item is scheduled for retry with backoff:

```ts
export const MAX_ATTEMPTS = 5;
```

Non-transient failures (schema validation errors, missing required fields) are marked as permanently failed and not retried. The distinction is enforced in the processor: Zod parse failures do not schedule a retry. Provider timeouts do.

### Enrichment In-Process Cache

Within a worker session, Census and news API responses are cached by key (ZIP code for Census, company name for news) with a 30-minute TTL and a 500-entry cap:

```ts
export const ENRICHMENT_CACHE_TTL_MS = 30 * 60 * 1000;
const MAX_ENRICHMENT_CACHE_ENTRIES = 500;
```

When a batch contains multiple leads in the same city or from the same company, only the first lookup hits the API. Subsequent leads reuse the cached result. This reduces both latency and API costs on batch runs.

---

## Setup and Running Locally

### Prerequisites

- [Bun](https://bun.sh/) 1.3+
- [Docker](https://docs.docker.com/get-docker/) (for Postgres)
- [ngrok](https://ngrok.com/) — required for Apps Script ↔ backend communication (see step 6)
- A Google Cloud project with OAuth credentials (for Google SSO)
- API keys for PDL, NewsAPI, and OpenAI

### 1. Clone and install

```bash
git clone <repo>
cd eliseai-assignment
bun install
```

### 2. Configure environment

Copy the example and fill in your values:

```bash
cp .env.example .env
```

Required variables:

```env
# App
NEXT_PUBLIC_APP_URL=http://localhost:3000
BETTER_AUTH_URL=http://localhost:3000
BETTER_AUTH_TRUSTED_ORIGINS=http://localhost:3000
BETTER_AUTH_SECRET=<random secret, at least 32 chars>

# Google OAuth (for Web UI login)
GOOGLE_CLIENT_ID=<your Google OAuth client ID>
GOOGLE_CLIENT_SECRET=<your Google OAuth client secret>

# Database (Docker Postgres)
DATABASE_URL=postgres://postgres:<password>@localhost:5433/elise_gtm_platform

# Apps Script auth
APPS_SCRIPT_SERVICE_KEY=<api key used by Apps Script to authenticate>

# Enrichment APIs
PDL_API_KEY=<People Data Labs API key>
CENSUS_API_KEY=<US Census API key, optional>
NEWS_API_KEY=<NewsAPI key>

# OpenAI (LLM + web search)
OPENAI_API_KEY=<your OpenAI API key>

# Worker
WORKER_SKIP_NEWS=false
```

### 3. Start Postgres

```bash
docker compose up -d
```

Docker Compose starts a `postgres:alpine` container on port 5433 with a persistent named volume. On first start, it runs `database/schema/init.sql` automatically via the `docker-entrypoint-initdb.d/` mechanism — the schema is created without any additional migration step.

The scoring rubric is seeded automatically when the worker starts for the first time (`ensureDefaultRubricSeeded`). No manual seed step is required.

### 4. Start the web application

```bash
bun run dev
```

The Next.js app runs at `http://localhost:3000`.

### 5. Start the background worker

In a second terminal:

```bash
bun run worker
```

The worker polls the Postgres job queue and processes leads as they are submitted. It also runs the zombie reaper on startup and every 5 minutes.

### 6. Expose the backend via ngrok

Apps Script runs on Google's servers. When a rep adds a row to Google Sheets, the Apps Script trigger fires and makes an HTTPS request to your backend. `localhost:3000` is not reachable from Google's infrastructure, so a reverse proxy is required.

```bash
ngrok http 3000
```

Copy the `https://` forwarding URL that ngrok provides (e.g. `https://abc123.ngrok-free.app`).

Update your `.env` to add the ngrok URL to trusted origins:

```env
NEXT_PUBLIC_APP_URL=https://abc123.ngrok-free.app
BETTER_AUTH_URL=https://abc123.ngrok-free.app
BETTER_AUTH_TRUSTED_ORIGINS=https://abc123.ngrok-free.app
```

Then restart the Next.js dev server so Better Auth picks up the new trusted origin.

> **Note:** The auth.ts file includes a hardcoded `ngrok-free.app` entry in `trustedOrigins` as a fallback. Replace it with your own ngrok URL for a clean setup.

### 7. Connect Google Sheets

1. Open your Google Sheet
2. In the web dashboard (`/app/sources`), connect a new sheet source and copy the generated API key
3. In Apps Script, go to **Project Settings → Script Properties** and set:
   - `API_KEY`: the key from the dashboard
   - `API_URL`: your ngrok URL (e.g. `https://abc123.ngrok-free.app`)
4. In your sheet, open **Extensions → Apps Script** and paste the contents of `apps-script/Code.gs`
5. Add the sidebar template from `apps-script/Sidebar.html`

Alternatively, download both files directly from the dashboard at `/app/sources` and import them via the Apps Script editor.

### Sample Sheet

A sample Google Sheet template is included in the repository as `EliseAI GTM Assessment Sheet.xlsx`. It contains the expected column structure (name, email, company, city, state, property address, and the system-owned output columns). Import it into Google Sheets to get started without building the column layout from scratch.

### Running Tests

```bash
bun test
```

### Type Checking

```bash
bun run typecheck
```

### Linting

```bash
bun run lint
bun run lint:fix
```

---

## Repository Structure

```
apps-script/          Google Apps Script files (Code.gs, Sidebar.html)
database/             SQL init script and schema
docs/                 Requirements, Architecture, OpenAPI spec, todo
drizzle/              Drizzle migration files
src/
  app/                Next.js App Router pages and API routes
    api/              Backend API routes
    app/              Web UI pages (dashboard, leads, settings, sources)
    login/            Auth login page
  db/                 Drizzle schema, queries, seeds
  lib/
    auth/             Better Auth configuration
    config/           Env, database, logger
    prompts/          LLM prompt templates
    services/         PDL, Census, NewsAPI, analysis (scoring + drafting)
    types/            Shared TypeScript types
    zod/              Zod schemas for request and LLM output validation
  worker/             Background worker and lead processor
worker.ts             Worker thread entry point
src/main.ts           Worker spawner (runs alongside Next.js)
docker-compose.yml    Postgres service definition
drizzle.config.ts     Drizzle ORM configuration
```
