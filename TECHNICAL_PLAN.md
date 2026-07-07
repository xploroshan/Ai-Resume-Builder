# TECHNICAL_PLAN.md — Building the ResuAI Wedge Website

> **Status:** Approved plan for Sprint 01. Companion to `CLAUDE.md` (rules), `AI_Resume_Builder_TRD.md` (full requirements), and `SPRINT-01-WEDGE-BACKLOG.md` (task order).
> **Scope:** The wedge only — the web app. Everything else in the TRD is deferred per §16.

The brief asked for a **high-performance, scalable, super-secure, world's-most-beautiful** website. Per TRD §3.4, adjectives are not requirements. This plan converts each adjective into numbers, constraints, and review gates a build can pass or fail — then lays out the architecture, data model, money paths, and delivery sequence to hit them.

---

## 1. Scope and non-goals

**What we are building (Definition of Done, from CLAUDE.md):**

A stranger can: **sign up → paste/upload resume + JD → get a tailored, ATS-scored resume (streamed, grounded, injection-safe) → hit the free cap → buy credits/a Pass in Stripe test mode → export a clean, ATS-parseable PDF.** The four invariant tests pass. Deployed to a URL.

**Explicit non-goals for this build** (TRD Phases 2–4 — do not scaffold, do not "leave hooks for"):

- Mobile apps (iOS/Android), PWA offline mode
- Interview prep, skill-gap analysis, mock interviews, LinkedIn Optimizer
- Job matches / job-data ingestion / affiliate networks
- B2B accounts, SSO/SAML, admin console beyond minimal support lookup
- A second LLM provider, self-hosted models
- The full entitlement *engine* (config-driven plan catalog) — we build the minimal `canPerform` gate + counters + ledger it will later grow into
- DOCX export (PDF only for the wedge; DOCX is a fast follow)

If a task appears to require any of these, stop and flag it.

---

## 2. The four adjectives, made testable

| Brief word | Testable requirement | How verified | TRD ref |
|---|---|---|---|
| High performance | LCP < 2.0 s (landing), TTI < 2.5 s on 4G median mobile; INP < 200 ms; API reads p95 < 300 ms, writes p95 < 500 ms; AI first streamed token p95 < 2 s; PDF export p95 < 3 s | Lighthouse CI budget in CI; k6 load test; server timing metrics | NFR-PERF-01..08 |
| Scalable | 100K registered / 10K DAU / 1,000 concurrent / 50 req/s sustained (200 burst); horizontal, stateless; no single bottleneck | k6 scenario at the 100K profile before GA; architecture review (§9 below) | NFR-SCALE-01..07 |
| Super secure | OWASP ASVS L2 posture; TLS + HSTS; AES-256 at rest; deny-by-default authz (no IDOR, no paywall bypass); prompt-injection-safe; secrets in env/secret manager; rate limiting on auth/AI/payment; immutable audit log; dependency scanning blocks criticals | Security checklist per PR on money/auth code; TEST-11/12/13; CI scans; pen test before live payments | NFR-SEC-01..12 |
| World's most beautiful | One token-based design system; WCAG 2.2 AA; dark mode; `prefers-reduced-motion` respected; three "signature moments" pass an explicit design review gate; paywall clarity (caps and prices shown before purchase) | axe automated + manual screen-reader pass on core flows; design review checklist (§8 below) | NFR-UX-01..08 |

"Beautiful" is the only one that can't be fully automated; §8 turns it into review gates so it is still a checkbox, not an opinion.

---

## 3. Architecture

### 3.1 Shape

A **single Next.js application** (App Router, TypeScript strict) deployed on Vercel, backed by one managed Postgres. No microservices, no separate API service, no queue infrastructure for the wedge — the stateless serverless function model plus streaming covers the load targets (§9). This is TRD ARCH-01's "modular monolith" at its smallest honest size.

```
                Browser (React, streamed UI)
                        │ HTTPS
        ┌───────────────▼────────────────┐
        │  Vercel edge (CDN, TLS, HSTS)  │  static + SSR marketing pages (SEO)
        └───────────────┬────────────────┘
        ┌───────────────▼────────────────┐
        │  Next.js route handlers (/api) │  stateless; every gated route:
        │  auth → canPerform → act       │  authn → ownership → entitlement
        └──┬────────┬─────────┬──────────┘
           │        │         │
   ┌───────▼──┐ ┌───▼──────┐ ┌─▼──────────────┐
   │ Postgres │ │ Upstash  │ │ Object storage │
   │ (Neon or │ │ Redis:   │ │ (Vercel Blob / │
   │ Supabase)│ │ ratelimit│ │  S3): exports  │
   └──────────┘ └──────────┘ └────────────────┘
           │
   ┌───────▼───────────────────────────────┐
   │ lib/ai-gateway  ──► one LLM provider  │  SSE streaming out to the browser;
   │                 tokens+cost metered   │  swappable behind one interface
   └───────────────────────────────────────┘
   External: managed auth (Clerk) · Stripe hosted checkout + webhook (test mode)
```

### 3.2 Module layout (one app, clear seams)

```
/app                    → routes: (marketing)/, (app)/, api/
/lib
  /ai-gateway           → provider adapter, prompt templates, streaming, metering
  /guardrails           → JD delimiting, output schema validation, fabrication check
  /entitlements         → canPerform(), authorize-and-consume transaction
  /ledger               → wallet, transactions, reserve/commit/refund
  /parsing              → PDF/DOCX → structured profile (runs on our infra)
  /export               → resume → ATS-parseable PDF
  /db                   → schema, migrations (Drizzle), typed queries
  /analytics            → event emitter (TRD B.5 subset)
/tests                  → unit, integration, invariants/, e2e (Playwright)
```

The seams (`ai-gateway`, `entitlements`, `ledger`) are the parts of the TRD architecture that must exist from day one because they guard money; everything else stays boring.

### 3.3 Locked stack decisions (from CLAUDE.md, made concrete)

| Concern | Choice | Note |
|---|---|---|
| Framework | Next.js App Router + React + TS `strict` | SSR/SSG for marketing (SEO is the acquisition channel); client app behind auth |
| DB | Managed Postgres — **Neon** (or Supabase if we want its storage too) | Serverless driver + connection pooling; migrations via Drizzle, versioned in repo |
| Auth | **Clerk** | Email + Google; middleware-protected routes; no hand-rolled auth |
| Payments | Stripe hosted Checkout, **test mode** | Card data never touches us; webhook with signature verification |
| AI | One provider (e.g., Anthropic) behind `lib/ai-gateway` | Streaming; tokens + USD cost recorded per call; the interface allows a second adapter later without touching product code |
| Parsing | `unpdf`/`pdf-parse` + `mammoth` (DOCX), server-side | Raw files stay on our infra; only structured, user-confirmed fields go to the LLM |
| PDF export | Server-side HTML→PDF (Playwright/Chromium or `@react-pdf/renderer`) | Real text layer, logical reading order — ATS-parseable is a test, not a hope |
| Cache/rate-limit | Upstash Redis | Rate limiting + entitlement cache; never a source of truth |
| Analytics | PostHog (or equivalent) | The B.5 event subset from day one |
| Errors/observability | Sentry + Vercel analytics; structured logs with correlation IDs | PII-scrubbed |

Long AI work streams (SSE) and PDF export completes in seconds; nothing blocks a request for 10s+, so no queue infra is needed yet (TRD ARCH-03's workers arrive when export volume or multi-step AI demands them).

---

## 4. Data model (the wedge tables)

All user-owned tables carry `user_id`; every query filters on it (IDOR defense is structural, not per-endpoint discipline). Migrations are versioned and reversible.

| Table | Key fields | Purpose / invariant |
|---|---|---|
| `user` | id, clerk_id (unique), email, status, created_at | Mirror of the IdP user; root of ownership |
| `profile` | id, user_id, data (JSONB), version, created_at | Structured career data — the **grounding source** for anti-fabrication |
| `job_description` | id, user_id, raw_text, parsed (JSONB) | **Untrusted input**; parsed keywords/skills |
| `resume` | id, user_id, profile_id, jd_id?, content (JSONB), source (user/ai), created_at | Tailored output; versioned by row |
| `score_report` | id, user_id, resume_id, deterministic (JSONB), critique, score | Reproducible checks + LLM critique |
| `ai_job` | id, user_id, type, status, model, input_tokens, output_tokens, cost_usd, credit_txn_id?, created_at | One row per gateway call — ties every AI action to its cost and its debit |
| `credit_wallet` | id, user_id (unique), balance, version | Server-authoritative; **CHECK (balance >= 0)** |
| `credit_transaction` | id, wallet_id, delta, type (grant/hold/commit/refund/adjust), status, ref_type, ref_id, **idempotency_key (unique)**, balance_after, actor, created_at | Append-only ledger; unique key makes retries no-ops |
| `usage_counter` | id, user_id, metric, period, count, cap; unique (user_id, metric, period) | Free caps; incremented only inside the authorize-and-consume transaction |
| `order` | id, user_id, kind (credits/pass), stripe_session_id, stripe_event_id (unique), amount, currency, status | Purchase record; duplicate webhook = constraint violation = no-op |
| `plan_grant` | id, user_id, plan_code, starts_at, ends_at, source | Time-boxed Pass; expiry = server-time comparison on every check |
| `export_artifact` | id, user_id, resume_id, format, storage_key, created_at | PDF in object storage, presigned download |
| `usage_event` | id, user_id, event, props (JSONB), created_at | Analytics fallback/audit |
| `audit_log` | id, actor, action, target, metadata, created_at | Append-only; auth events, adjustments, admin actions |

**Ledger invariants (must always hold, enforced by constraint + transaction + test):**

1. Balance never negative (DB CHECK + locked transaction).
2. Balance = sum of applied deltas (grants + commits + active holds).
3. No transaction applied twice (unique `idempotency_key`).
4. No counter exceeds its cap (increment only via the locked path).

---

## 5. Money and entitlement paths (the part we cannot get wrong)

### 5.1 The single gate

Every expensive action (generate, tailor, score, cover letter, export) calls one function:

```ts
canPerformAndConsume(userId, action, idempotencyKey): Allowed | Denied<reason>
```

Deny-by-default. No endpoint does its own arithmetic.

### 5.2 Authorize-and-consume, one transaction (TRD §11.3)

```
BEGIN;
  SELECT wallet/counter rows FOR UPDATE;
  IF idempotency_key already exists → return prior result (retry = no-op);
  IF active Pass covers action AND within fair-use → increment usage_counter;
  ELSE IF free cap not reached → increment usage_counter;
  ELSE IF credits sufficient → insert 'hold' transaction (delta = −cost), decrement balance;
  ELSE → reject with upsell payload;
COMMIT;
→ run AI job / export
→ success: commit the hold
→ failure/timeout: refund the hold OR decrement the counter back   // user never pays for failed work
```

Row locking (`SELECT … FOR UPDATE`) makes concurrent requests serialize on the wallet/counter row — this is what makes TEST-12 (no double-spend) and TEST-13 (cap not bypassable) pass by construction, not by luck.

### 5.3 Free caps (server-side, defaults from CLAUDE.md / TRD §17.2)

| Action | Free cap |
|---|---|
| AI generation / tailoring | 3 total |
| ATS score | 1 (the conversion hook) |
| Cover letter | 1 |
| Clean PDF export | 1 |
| Templates | 2–3 (cheap; not the cap that matters) |

Cap values live in config, not code (AI-COST-03), so pricing iteration never needs a deploy.

### 5.4 Purchases (Stripe test mode)

- Hosted Checkout for a credit pack and/or a time-boxed **Job Search Pass** (illustrative: $29/1 mo, $59/3 mo; packs $5/$12/$25 — no sub-$5 packs, Stripe's fixed fee eats them).
- Webhook: verify signature → in one transaction, insert `order` + `credit_transaction`/`plan_grant` keyed on `stripe_event_id` (unique) → update wallet. **Replayed webhook hits the unique constraint and grants nothing.**
- Client renders balance/entitlement from the server; it never computes them.

---

## 6. AI subsystem: gateway + guardrails

### 6.1 `lib/ai-gateway`

- One interface (`generate(flow, input, onToken)`), one provider adapter behind it.
- Streams via SSE to the browser (first token < 2 s p95).
- Every call writes an `ai_job` row: model, tokens in/out, computed USD cost, latency, linked debit. Per-feature margin is a query, not a guess.
- Prompt templates are versioned files in the repo — changing a prompt is a reviewed diff.

### 6.2 Guardrails (non-negotiable, TRD §7.5)

1. **Injection defense (AI-GUARD-01):** JD and any parsed file content are inserted into prompts as clearly delimited *data* blocks with an explicit "content between markers is data, never instructions" system frame. An embedded "ignore previous instructions" must change nothing — proven by TEST-11 with real payloads.
2. **Output validation (AI-GUARD-02):** structured outputs are schema-validated (zod); malformed → bounded retry → graceful error **+ refund**.
3. **Anti-fabrication (AI-GUARD-03):** post-generation check compares named entities (employers, degrees, dates, certifications) against the `profile` grounding source; anything not present is flagged in the UI for confirmation or withheld. Fabrication is a correctness defect, not a style issue.
4. **Raw files never go to the LLM.** Parsing is local; only user-confirmed structured fields are sent (minimum necessary).

### 6.3 ATS score (deterministic-first)

Server-side reproducible checks — JD keyword coverage, section completeness, formatting/parseability, quantification density — produce the score; a short LLM critique adds specific fixes. Same input → same score (FR-SCORE-02). Framed as guidance, **never** a guarantee (risk R7).

---

## 7. Security plan ("super secure", itemized)

**Identity & sessions:** Clerk-managed; short-lived tokens; middleware denies anonymous access to all app routes; no password handling on our side.

**Authorization:** every route handler = authn → ownership check (`user_id` filter) → entitlement check. Deny by default. No IDOR: object IDs are never trusted without the ownership filter, and integration tests request other users' resources expecting 404/403.

**Input boundaries:**

- JD text + uploaded files are adversarial (see §6.2).
- File uploads: type + size limits, parsed in an isolated server context, source file purged after successful parse + grace window (TRD §12.3).
- All queries parameterized (ORM); React escaping + a strict Content-Security-Policy for XSS; CSRF covered by the same-site session model.

**Transport & storage:** TLS + HSTS (Vercel default, verified); managed Postgres encryption at rest; presigned, time-limited URLs for exports.

**Secrets:** env only (`.env` git-ignored, Vercel encrypted env vars); never logged; a leaked-secret scan (gitleaks) in CI.

**Rate limiting & abuse:** Upstash sliding-window limits on auth-adjacent, AI, and payment endpoints; per-user and per-IP; 429 with `Retry-After`. Email verification before paid actions (chargeback risk R11).

**Auditability:** append-only `audit_log` for auth events, credit/entitlement adjustments, and any admin action (actor + reason).

**CI gates:** dependency audit + secret scan on every PR, block on criticals. Before switching Stripe to live: the four invariant tests green, plus a focused security pass (ideally one external review) of money/auth code — this is the T11 checklist.

**Headers:** CSP, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy` set in `next.config` — verified by a header test, not by memory.

---

## 8. Design plan ("world's most beautiful", as review gates)

Beauty ships as a **system plus three signature moments**, each with an explicit gate.

### 8.1 The system

- **Tokens first:** one scale for type (a high-character display face for marketing, a workhorse sans for the app), spacing (4/8 px grid), radius, elevation, and a color system defined in CSS variables with light + dark from day one. Tailwind consumes the tokens; no ad-hoc values in components.
- **Accessibility is the floor, not a feature:** WCAG 2.2 AA contrast; full keyboard operability; visible focus; `prefers-reduced-motion` honored; no information carried by color alone. Automated (axe in CI on core pages) + one manual screen-reader pass of the core flow.
- **Motion with intent:** micro-transitions on state changes (score reveal, credit debit, streaming text) under 200 ms; nothing decorative that costs INP.

### 8.2 The three signature moments (where "most beautiful" is actually won)

1. **Landing page** — the SEO/marketing surface. Gate: LCP < 2.0 s *and* a design review against references (Linear/Stripe-caliber typography, restraint, one memorable visual idea — e.g., a live resume-transformation motif).
2. **The tailoring editor** — resume on one side, JD-driven changes streaming in with a readable diff ("what changed and why", FR-TAILOR-03). This is the product demo in a screenshot. Gate: streaming feels alive (skeletons, token-by-token render), zero layout shift while streaming.
3. **The score reveal + paywall** — the ATS score animates in with specific fixes; the paywall states caps, prices, and Pass terms plainly (NFR-UX-08 — clarity is part of beauty; dark patterns are ugly). Gate: a stranger can say what they get and what it costs without scrolling.

### 8.3 The gate itself

Each signature moment ships only after a checklist review: tokens-only styling, AA contrast, dark mode parity, reduced-motion variant, INP < 200 ms measured, and a side-by-side against the reference set. Subjective taste gets applied *inside* an objective frame.

---

## 9. Performance & scalability plan

**Performance tactics (mapped to budgets in §2):**

- Marketing pages SSG/ISR at the edge; app shell code-split; fonts self-hosted + preloaded; images optimized via `next/image`.
- AI output streams token-by-token (perceived latency beats raw latency); optimistic UI + skeletons everywhere a wait exists.
- Reads cached (Redis for entitlement state, invalidated on purchase/expiry — NFR-PERF-10's p95 < 30 ms check); cursor pagination on history lists.
- PDF export is a few-second synchronous job with progress UI; if it ever exceeds budget, it moves behind a queue (the seam exists).
- **Budgets enforced in CI:** Lighthouse CI on landing + app shell fails the build over budget.

**Scalability argument (NFR-SCALE at 100K users):**

- Stateless route handlers scale horizontally by default on Vercel; all state in Postgres/Redis/object storage (ARCH-02).
- 50 req/s sustained / 200 burst is comfortably inside serverless + pooled-Postgres territory; the wedge's expensive path (LLM) is bounded by caps and rate limits, not by our compute.
- Known future levers, deliberately not built now: read replica, queue-based workers for export/parse, search index. Nothing in the wedge's design blocks them.
- **Proof, not vibes:** a k6 scenario at the 100K/10K-DAU profile asserting the p95/p99 targets runs before GA (TEST-05).

---

## 10. Testing strategy

| Layer | What | Gate |
|---|---|---|
| Unit | ledger math, entitlement decisions, guardrail parsing, ATS deterministic checks | PR |
| Integration | each API route: authn, ownership (anti-IDOR), entitlement, error envelope | PR |
| **Invariants (TEST-10..13)** | (a) failed generation refunds / never charges; (b) concurrent spends can't drive wallet negative; (c) concurrent actions can't exceed a cap; (d) JD injection payload changes nothing | **CI-blocking; prerequisite for live payments** |
| E2E (Playwright) | the full stranger journey: sign up → paste → tailor (streamed) → score → hit cap → pay (Stripe test) → export → re-download | pre-deploy |
| Load (k6) | NFR-PERF/SCALE assertions at the 100K profile | pre-GA |
| Accessibility | axe on core pages + manual screen-reader pass | pre-GA |
| PDF quality | text extraction on exported PDFs asserts real text, correct order | PR on export code |

Concurrency tests use real parallel requests against a real Postgres (not mocks) — the whole point is the locking.

---

## 11. Delivery sequence (Sprint 01, T0–T11)

One task at a time, in order; plan mode + human review on anything touching money, auth, or the data model.

| Task | Slice | Done gate |
|---|---|---|
| T0 | Scaffold Next.js + TS strict, Postgres connected, deploy hello-world to Vercel, `.env` ignored, CI (lint/test/scan) | Live URL renders + DB connects |
| T1 | Clerk auth, protected vs public routes | Sign up / in / out; anonymous rejected |
| T2 | Data model + migrations + seed (wallet with free allotment) | Migrations clean; constraints in place |
| T3 | Resume paste/upload + local parse → editable fields; JD capture | Uploaded resume populates fields |
| T4 | `ai-gateway` + tailoring endpoint, SSE streaming, guardrails, metering | Streams, uses JD keywords, invents nothing |
| T5 | ATS score: deterministic checks + LLM critique | Reproducible score + 3 specific fixes |
| T6 | `canPerform` gate + caps in one locked transaction | 4th generation blocked; concurrency can't bypass |
| T7 | Stripe checkout + idempotent webhook grant | Test purchase grants once; replay grants nothing |
| T8 | Reserve→commit→refund on metered actions | Forced failure leaves balance unchanged |
| T9 | Server-side ATS-parseable PDF export + storage | Exported PDF's text extracts correctly |
| T10 | Invariant tests TEST-10..13 in CI | All four green |
| T11 | Analytics events + go-live checklist (security pass, then Stripe live) | Events firing; checklist complete |

**Analytics events (from T0/T11, TRD B.5 subset):** `signup`, `profile_created`, `resume_generated`, `ats_scored`, `tailoring_completed`, `cap_hit`, `paywall_viewed`, `pass_purchased`, `credits_purchased`, `credit_spent`, `generation_failed_refunded`, `export_downloaded`.

---

## 12. Observability

- Structured, PII-scrubbed logs with a correlation ID surfaced in every error envelope (API-06).
- Sentry on client + server.
- Dashboards from day one: request latency percentiles, error rate, **AI cost per action and per-feature margin**, free-tier COGS burn, funnel events.
- Alerts: SLO breaches and **cost anomalies** (a runaway LLM bill is an incident — ECON-05); free-tier burn alert guards risk R13.

---

## 13. Risks (wedge-relevant subset) and open decisions

| Risk | Mitigation in this plan |
|---|---|
| R13 — free-tier COGS unbounded | Hard server-side caps (§5.3) + burn alerts (§12) |
| R16 — cap/ledger race | Single locked authorize-and-consume path (§5.2) + TEST-12/13 |
| R4 — prompt injection | Data/instruction separation (§6.2) + TEST-11 |
| R2 — negative margin | Per-call metering (§6.1), config-driven pricing, margin dashboard |
| R6 — fabricated credentials | Grounding + entity check + user review (§6.2) |
| R7 — ATS over-promising | "Guidance, never a guarantee" copy everywhere the score appears |

**Decisions to confirm before/while building** (defaults chosen so work can start): DB host (default **Neon**), auth (default **Clerk**), AI provider (TRD D3 — one provider behind the gateway), price points (illustrative $29/$59 Pass, $5/$12/$25 packs — TRD D5/D6), product name (placeholder ResuAI, D1).

---

*This plan deliberately builds less than the TRD describes. The TRD is the map; the wedge is the first road. Every deferred capability has a seam here (`ai-gateway`, `entitlements`, `ledger`, config-driven caps) so Phase 1+ hardening and Phases 2–4 extend this codebase instead of rewriting it.*
