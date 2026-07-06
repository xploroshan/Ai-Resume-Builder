# Sprint 01 — The Wedge (web only)

Goal: ship the smallest thing a stranger will pay for. Paste resume + JD → tailored, ATS-scored resume → pay to export. Nothing else.

**Before you write code, do Step 0 (validation) from the plan:** get ~10 strangers to pay you $5–10 for a hand-done tailored resume (you run it through Claude/GPT manually). If that fails, fix the offer before building. This backlog assumes Step 0 gave you a green light.

---

## How to drive Claude Code through this

- Do **one task at a time, in order.** Paste the task text as your prompt. Don't say "build the whole sprint."
- For any task touching **money, auth, or the data model**, ask Claude Code to use **plan mode** and show the plan before editing. Read it.
- After each task: read the diff, run the tests, commit. Then move on.
- On the money/auth tasks, slow down and actually read the code. That's where confident-but-wrong output hurts.
- Keep `CLAUDE.md` open; if Claude Code drifts out of scope (starts building mobile, interview prep, etc.), point it back.

Example kickoff prompt for Task 1:
> "Read CLAUDE.md and AI_Resume_Builder_TRD.md §9–§11. We're doing Sprint 01, Task 1 only. Use plan mode and show me the plan before making changes."

---

## Tasks (in order)

### T0 — Scaffold + deploy skeleton
Scaffold a Next.js + TypeScript app, connect a managed Postgres (Supabase or Neon), deploy a "hello world" to Vercel. `.env` git-ignored.
**Done when:** a live URL renders and connects to the DB. First commit pushed.

### T1 — Auth (managed provider)
Add email + Google sign-in via Clerk or Supabase Auth. Protected vs public routes. **Do not hand-roll auth.**
**Done when:** a user can sign up, log in, log out; protected pages reject anonymous users.

### T2 — Data model (minimal)
Tables: `user`, `profile`, `resume`, `credit_wallet`, `credit_transaction`, `usage_counter`. Migrations versioned. Every user-owned row has `user_id`.
**Guardrail:** `credit_transaction` has a **unique `idempotency_key`**; `credit_wallet.balance` never negative.
**Done when:** migrations run clean; a seeded user has a wallet with a starting free allotment.

### T3 — Resume + JD input
Paste or upload (PDF/DOCX) a resume; paste a JD. Parse the file **locally** into structured profile fields for user confirmation (don't send the raw file to the LLM).
**Done when:** uploaded resume populates editable fields; JD is captured as text.

### T4 — AI tailoring (behind a thin gateway)
An `ai-gateway` module wraps one LLM provider. Endpoint: profile + JD → tailored resume, **streamed** (SSE). JD inserted as delimited **data**, never instructions. Output grounded in profile — flag any invented entity. Meter tokens + cost per call.
**Guardrail:** TRD AI-GUARD-01 (injection) and AI-GUARD-03 (no fabrication).
**Done when:** tailoring streams to the UI, incorporates JD keywords, and invents nothing.

### T5 — ATS score
Deterministic checks (keyword coverage vs JD, section completeness, formatting, quantification) computed server-side + a short LLM critique. Show a score + specific fixes. Frame as guidance, **never a guarantee**.
**Done when:** a resume gets a reproducible score and 3+ specific, actionable suggestions.

### T6 — Free cap enforcement (server-side)
One `canPerform(user, action)` check gates T4/T5/export. Defaults: 3 generations, 1 ATS score, 1 cover letter, 1 export — then a paywall. Check + counter increment happen in **one transaction with row locking**.
**Guardrail:** concurrency cannot exceed the cap.
**Done when:** the 4th generation is blocked with an upsell; a load/concurrency test can't bypass the cap.

### T7 — Payments (Stripe test mode)
Stripe hosted checkout for a credit pack and/or the Job Search Pass. Webhook grants credits/Pass **exactly once** (idempotent on the Stripe event id). Balance/entitlement shown in the UI, server-authoritative.
**Guardrail:** duplicate webhook = no-op.
**Done when:** a test-mode purchase grants credits once; replaying the webhook grants nothing extra.

### T8 — Metered actions + refund-on-failure
Gated AI actions reserve→commit a credit (or increment a Pass counter). On failure/timeout, auto-refund / don't increment.
**Done when:** a forced generation failure leaves the balance unchanged and charges nothing.

### T9 — Export (server-side PDF)
Render the tailored resume to an **ATS-parseable** PDF (real text, logical order, no critical text baked into images). Store in object storage; re-downloadable.
**Done when:** export produces a clean PDF whose text extracts correctly.

### T10 — Invariant tests (must pass before real payments)
Write and pass: (a) failed generation refunds / doesn't charge; (b) concurrent spends can't drive the wallet negative; (c) concurrent actions can't exceed a cap; (d) a prompt-injection payload in a JD changes nothing.
**Done when:** all four are green in CI. (TRD TEST-10 to TEST-13.)

### T11 — Analytics + go live checklist
Instrument core events: `signup`, `resume_generated`, `ats_scored`, `cap_hit`, `paywall_viewed`, `pass_purchased`, `credit_spent`, `generation_failed_refunded`. Switch Stripe to live only after T10 passes and a quick security pass on the money/auth code (consider one paid review before taking real cards).
**Done when:** events fire into your analytics; live-payment checklist complete.

---

## After the wedge
Get ~100 real users, watch free→paid conversion and per-action margin, and only then follow the TRD roadmap into Phase 1 hardening → Phase 2 (mobile) → Phase 3 (skill-gap/mock) → Phase 4 (job matches/B2B). Don't pull later phases forward.
