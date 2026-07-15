# Technical Documentation — Template & Worked Example

**Author:** Enrique "Ric" Lacambra III · Full-Stack / Backend Engineer
**Purpose:** A reusable documentation template I keep *in the repository, next to the code*, and update in the same pull request as the change it describes. Each section below has **Guide questions** (the prompts I answer when documenting any system) followed by a short **Example** drawn from a document-processing / quotation-automation pipeline (`bill.ujoin.co`) and the Storia.ph application.

> **Redaction note:** Every hostname, credential, endpoint, table, and identifier below is **illustrative and redacted**. Nothing here exposes a real secret, customer record, or private endpoint. Placeholders are shown as `<LIKE_THIS>`. This is the *shape* of my real documentation, not a live copy of it.

---

## 0. System Overview & Purpose

**What it covers:** what the system is, who uses it, and the one job it must never get wrong.

**Guide questions**
- What business problem does this system solve, in one or two sentences?
- Who are the users/consumers (internal ops, external customers, other services, scheduled jobs)?
- What is the *critical path* — the single flow that must not fail silently?
- What is explicitly **out of scope** for this system?
- Where does it run, and what is its uptime/latency expectation?

**Example**
> `bill.ujoin.co` is an internal operations application that turns incoming documents (PDFs, spreadsheets, takeoff/export sheets) into reviewed, structured **draft quotations**. Primary users are the internal operations team. The critical path is *ingested document → extracted line items → matched & priced → draft quotation created → routed to human review*. Anything that cannot be matched confidently must land in a **review queue**, never be auto-approved. It is an operational app (authenticated), not a public marketing site.

---

## 1. Local Development & Environment Setup

**What it covers:** how a new engineer goes from `git clone` to a running system in under ~30 minutes.

**Guide questions**
- What are the exact prerequisites and versions (Node, package manager, Python, Docker, database, n8n)?
- What is the **step-by-step** bootstrap sequence (install → env → DB → migrate → seed → run)?
- How is each service started (backend, frontend, parser service, workers), and on which ports?
- How do I run the automated workflows locally without touching production data/systems?
- How do I run tests, linting, and type-checks before opening a PR?

**Example (redacted)**
```bash
# Prerequisites: Node 18+, pnpm, Python 3.11+, PostgreSQL 14+, Docker
git clone <REPO_URL> && cd <REPO>
cp .env.example .env            # then fill values (see Section 2)
pnpm install
pnpm db:migrate                 # apply migrations
pnpm db:seed                    # seed reference data (products, price lists)
pnpm dev:backend                # Express + GraphQL API  -> http://localhost:4000
pnpm dev:frontend               # React (Vite) UI        -> http://localhost:5173
python -m services.parser       # FastAPI PDF parser     -> http://localhost:8000
# Local n8n (sandbox): docker compose up n8n              -> http://localhost:5678
pnpm typecheck && pnpm lint && pnpm test   # required before every PR
```

---

## 2. Environment Variables & External Credentials

**What it covers:** every value the system needs to run, where it comes from, and who owns it. **Never** commit real secrets — document the *name and purpose*, keep values in a secrets manager.

**Guide questions**
- What is every required variable, its purpose, and an example/redacted format?
- Which are secrets vs. safe config, and where are the real values stored (1Password/Vault/Cloud secret manager)?
- Which external accounts/credentials does it depend on, who owns them, and how are they rotated?
- What is the blast radius if a given credential leaks, and what's the rotation procedure?

**Example (redacted)**

| Variable | Purpose | Secret? | Example (redacted) |
|---|---|---|---|
| `DATABASE_URL` | PostgreSQL connection | ✅ | `postgresql://<user>:<pass>@<host>:5432/<db>` |
| `JWT_SECRET` | Signs auth tokens | ✅ | `<32+ char random>` |
| `SOURCE_PORTAL_USER` / `_PASS` | Login for the legacy source system (Playwright) | ✅ | `<service account>` |
| `STORAGE_BUCKET` | Cloud bucket for exported/processed files | ➖ | `ujoin-ops-<env>` |
| `N8N_WEBHOOK_SECRET` | Validates inbound n8n webhook calls | ✅ | `<random>` |
| `LLM_API_KEY` | Model provider key (extraction/assist) | ✅ | `<provider key>` |
| `ALERT_WEBHOOK_URL` | Ops notifications (Slack/email) | ➖ | `<url>` |

> **Rotation:** credentials live in `<secrets manager>`, are referenced by name at deploy time, and are rotated on a schedule and immediately on suspected exposure. The repo ships only `.env.example` with **names, not values**.

---

## 3. Architecture & End-to-End Data Flow

**What it covers:** the components, how data moves between them, and where the "human in the loop" sits.

**Guide questions**
- What are the components (UI, API, DB, parser, n8n, Playwright worker, storage, model provider)?
- What triggers the flow (upload, schedule, webhook), and what is the ordered path a record takes?
- Where are the trust boundaries and the review/approval gates?
- What is synchronous vs. asynchronous/queued? Where can back-pressure build up?

**Example**
```mermaid
flowchart LR
    A[Source system / uploads<br/>PDF · XLSX · takeoff export] --> B[Playwright worker<br/>login · export · download]
    B --> C[Controlled temp storage<br/>validate name/format/size]
    C --> D[n8n orchestration]
    D --> E[Extraction<br/>parser service + AI]
    E --> F[Validation<br/>schema + business rules]
    F -->|confident match| G[Product match + pricing<br/>margin & quote rules]
    F -->|low confidence| R[(Human review queue)]
    G --> H[Backend API<br/>create/update DRAFT quotation]
    H --> I[(PostgreSQL)]
    H --> J[Notify ops + status log]
    R --> H
```

---

## 4. API Endpoints & Expected Payloads

**What it covers:** the contract other code and humans depend on.

**Guide questions**
- For each endpoint: method, path, purpose, auth requirement, request shape, response shape, error codes?
- What is idempotent vs. side-effecting? Which endpoints are safe to retry?
- What are the pagination, filtering, and rate-limit rules?
- Where is the machine-readable contract (OpenAPI / GraphQL schema) kept, and is it generated or hand-written?

**Example (redacted)**

| Method | Path | Purpose | Auth | Notes |
|---|---|---|---|---|
| `POST` | `/webhooks/n8n/document` | Receive a processed document event | Webhook secret | Idempotent on `documentId` |
| `POST` | `/quotations/draft` | Create/update a draft quotation | Bearer (JWT) | Upsert by `sourceRef` |
| `GET` | `/quotations/:id` | Fetch a quotation + line items | Bearer | — |
| `GET` | `/review-queue?status=pending` | List records needing review | Bearer | Paginated |
| `POST` | `/review-queue/:id/resolve` | Approve/reject a queued record | Bearer | Writes audit trail |

```jsonc
// POST /quotations/draft  (redacted example)
{
  "sourceRef": "<external-id>",
  "customer": { "id": "<uuid>" },
  "lineItems": [
    { "rawDescription": "…", "productCode": "<code|null>",
      "qty": 12, "unitPrice": 0.00, "matchConfidence": 0.94 }
  ],
  "status": "draft"
}
```

---

## 5. Database Schema, Migrations & Relationships

**What it covers:** the tables, the important relationships, and how schema changes ship safely.

**Guide questions**
- What are the core tables and their key columns (types, nullability, defaults)?
- What are the important relationships and foreign keys? What is the source of truth for pricing?
- How are migrations authored, reviewed, and applied? Are they reversible? How is data backfilled?
- What are the indexes that matter for performance, and why?

**Example (redacted — structure, not data)**

| Table | Key columns | Relationships |
|---|---|---|
| `documents` | `id`, `source_ref`, `type`, `status`, `received_at` | 1‑to‑many → `line_items` |
| `line_items` | `id`, `document_id`, `raw_description`, `product_id?`, `qty`, `match_confidence` | many‑to‑1 → `documents`, `products` |
| `products` | `id`, `code`, `name`, `active` | referenced by `line_items`, `price_list_items` |
| `price_lists` / `price_list_items` | `id`, `product_id`, `unit_price`, `effective_from` | source of truth for pricing |
| `quotations` / `quotation_items` | `id`, `source_ref`, `status`, `total`, margin fields | derived from matched `line_items` |
| `review_queue` | `id`, `document_id`, `reason`, `status`, `resolved_by` | records that failed confident matching |
| `workflow_runs` | `id`, `trigger`, `started_at`, `finished_at`, `status`, `error` | operational status log (Section 10) |

> **Migrations:** every change is a reviewed, reversible migration; destructive changes are two-step (add → backfill → switch → drop). Migrations run in deploy, before the new app version serves traffic.

---

## 6. n8n Workflow — Triggers, Steps, Retry & Error Paths

**What it covers:** how the orchestration behaves, especially when things go wrong.

**Guide questions**
- What triggers each workflow (webhook, schedule, manual), and how are **duplicate triggers** prevented (idempotency key)?
- What is the ordered list of nodes/steps and what does each one do?
- What is the retry/backoff policy, and which steps are safe to retry?
- What are the **error paths** — where do failed/low-confidence records go, and how is that visible?
- How is each run's status recorded so you can confirm it completed?

**Example**
> **Trigger:** webhook per new file (deduplicated by an **idempotency key** derived from `source_ref` + content hash) so a repeated trigger is a no-op.
> **Steps:** receive → normalize → extract (parser + AI) → validate (schema + business rules) → match line items to `products` → apply pricing & margin rules → upsert **draft** quotation → notify.
> **Retry/backoff:** transient steps (network, model, export) retry with exponential backoff and a capped attempt count; non-idempotent steps are guarded so a retry can't double-write.
> **Error paths:** validation failures and low-confidence matches branch to the **human-review queue** instead of failing the whole run; hard errors go to a dedicated error path that logs context and alerts ops.
> **Status:** every run writes a `workflow_runs` row (`started/finished/status/error`) used by the daily operational check (Section 10).

---

## 7. Playwright Automation — Login, Session, Download & Recovery

**What it covers:** the browser-facing extraction, and how it survives expired sessions and UI changes.

**Guide questions**
- What does the automation do, step by step (login → navigate → filter → export → download)?
- How is the authenticated session persisted and reused (`storageState`) to avoid logging in every run?
- How does it **detect an expired session** and re-authenticate, then continue?
- How are downloads validated (expected filename, format, size) before they're trusted?
- What is captured on failure (screenshots, structured logs), and what selectors/pages are fragile?

**Example**
> The worker restores a saved authenticated state (`storageState`), navigates the required pages, applies filters, triggers the export, and downloads the file to a **controlled temp directory**. If it lands on the login page (session expired), it detects the redirect, performs a fresh login, **replaces the stored session**, and resumes. Each download is checked for expected **filename, format, and size** before being passed downstream or uploaded to storage. On failure it captures a screenshot + structured log and applies recovery rules for expired sessions, incomplete downloads, changed selectors, and unexpected page states. Playwright owns the browser step; n8n owns everything downstream.

---

## 8. AI Integration — Models, Prompts, Validation & Fallbacks

**What it covers:** where models are used and how their output is made trustworthy.

**Guide questions**
- Which model(s) are used, for which tasks (extraction, classification, assistance)?
- What is the prompt/version, and how are prompts versioned and evaluated?
- How is output **validated** (explicit schema, server-side checks, business rules) before it's used?
- What is the fallback when the model is wrong, empty, slow, or unavailable?
- What are the cost/rate limits and how is spend monitored?

**Example**
> Models (Claude / OpenAI / Gemini) are used for structured extraction and contextual assistance. Because responses can be incomplete or inconsistent, every response is validated against an **explicit schema** and server-side business rules; anything failing validation is **not trusted** — it drops to the review queue or a deterministic fallback. Prompts are versioned in-repo so changes are reviewable, and provider spend is monitored with alerts.

---

## 9. Deployment & Rollback

**What it covers:** how a change reaches production and how to undo it fast.

**Guide questions**
- What is the deploy pipeline (branch → CI → build → migrate → release), and what gates it (tests, review)?
- How are database migrations sequenced relative to app release (backward-compatible?)?
- What is the **rollback** procedure, and how far back is safe given schema changes?
- What smoke checks confirm a deploy is healthy?

**Example (redacted)**
> Merge to `main` → CI (typecheck, lint, tests) → build → run migrations → release. Migrations are backward-compatible so the previous app version keeps working during rollout. **Rollback:** redeploy the previous release tag; because destructive schema changes are two-step, a rollback never lands on a schema the old code can't read. Post-deploy smoke checks hit the health endpoint and confirm a test document flows end-to-end in the sandbox.

---

## 10. Operational Checks & Runbook (did the scheduled work actually run?)

**What it covers:** the daily "is everything healthy?" checks and what to do when it isn't. This is the section that most docs skip and ops needs most.

**Guide questions**
- How do I confirm each scheduled workflow **completed successfully** today (not just "no error emailed")?
- What are the expected counts/volumes, and what threshold is "suspicious"?
- What's in the review queue, and is it being worked down?
- Who is on point, and what is the escalation path?

**Example — daily operational checklist**
- [ ] `workflow_runs` shows a **completed** run for each scheduled job in the expected window.
- [ ] Documents ingested today ≈ expected volume (flag if 0 or a large deviation).
- [ ] Review queue depth is within normal range and trending down, not up.
- [ ] No repeated errors on the same step in the error path.
- [ ] Source-system export succeeded (Playwright) and downloads passed validation.
- [ ] Model spend within budget; no rate-limit alerts.

---

## 11. Known Failure Cases & Troubleshooting

**What it covers:** the failure modes we've actually seen, how to detect them, and the fix.

**Guide questions**
- What has actually broken before, what caused it, how was it detected, and how is it mitigated?
- What is the safe first response for each (retry, requeue, re-auth, escalate)?

**Example (redacted)**

| Symptom | Likely cause | Detection | Mitigation |
|---|---|---|---|
| Same file processed twice | Duplicate workflow trigger | Two `workflow_runs` for one `source_ref` | Idempotency key; safe to ignore the dup |
| Extraction produces junk fields | Inconsistent spreadsheet format / incomplete document | Validation failure | Route to review queue; add format rule |
| Line items unmatched | Missing/renamed product codes | Low `match_confidence` | Review queue; update product/price mapping |
| Export step fails to log in | Expired credentials / changed login page | Playwright redirect to login | Re-auth + replace stored session; rotate creds if needed |
| Partial run, half-written data | Failure mid long-running process | `workflow_runs.status = error` | Non-idempotent steps guarded; requeue from last safe step |

---

## 12. Security & Access

**Guide questions**
- Who/what can call each endpoint and read each dataset (roles, scopes)?
- How are secrets stored and rotated (Section 2), and are any embedded in code/config? *(They must not be.)*
- What is logged, and is sensitive data redacted from logs?
- How is access to the source/legacy system and cloud storage controlled and audited?

---

## 13. Documentation Maintenance Policy

**Guide questions**
- What change *requires* a doc update in the same PR? (new feature, API-contract change, DB change, new env var, deploy change, new failure case.)
- Where does each kind of doc live (README, `/docs`, PR description, architecture note)?
- How is drift caught (doc review in PR, periodic audit)?

**My rule of thumb**
> If a change would make any section above wrong, the fix ships **in the same pull request** as the change — never "later." Docs live next to the code so updating them is part of the diff, not a separate chore that rots.

---

### Live references
- **Application example (responsive UI, auth workflows, AI-assisted features, structured data):** https://storia.ph
- **Operational app (authorized areas may require an account):** https://bill.ujoin.co
- **Code / repository structure:** https://github.com/enricksIII

*All configuration, credentials, endpoints, and schemas above are redacted illustrations of my real documentation practice.*
