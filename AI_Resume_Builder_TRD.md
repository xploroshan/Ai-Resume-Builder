---
title: "AI Resume Builder — Technical Requirements Document"
subtitle: "Web · iOS · Android · Shared Backend · Hybrid AI · Blended Monetization"
author: "Prepared for Roshan"
date: "6 July 2026"
---

# 1. Document Control

| Field | Value |
|---|---|
| Document | Technical Requirements Document (TRD) |
| Product (working name) | ResuAI *(placeholder — brand not yet chosen)* |
| Version | 0.4 — Draft for review |
| Status | Draft. Contains assumptions that require sign-off (see §5). |
| Owner | Roshan |
| Target platforms | Responsive web app, native-class Android app, native-class iOS app |
| Backend | Single shared API + single primary datastore ("common database") |
| Scale target | MVP to ~100,000 registered users |
| AI approach | Hybrid — local parsing for PII-sensitive data, third-party LLMs for generation |
| Monetization | **Blended:** free wedge (capped) + time-boxed Job Search Pass + consumable credits + affiliate + B2B |

**Changes from v0.1 → v0.2.** Monetization changed from "one-time / credits only" to a **blended model** (free wedge with hard caps, a time-boxed Job Search Pass as primary revenue, credit packs, affiliate revenue, and a B2B track). Six product features are now scoped and **phased** across the roadmap (§16). New technical subsystems added to support this: an **entitlement / plan engine** with **fair-use metering** (§6.8, §9.8), **job-data partner integration** and **affiliate tracking** (§9.5, §11), and the corresponding data model, tests, risks, and a consolidated **technology stack** (Appendix B).

**Changes from v0.2 → v0.3.** Added the **LinkedIn Optimizer** module (§6.14) — a personal-brand feature whose differentiator is that its output is grounded in the user's structured Profile and checked for consistency against their resume, which generic free tools cannot do. The audit/score is a free acquisition hook; rewrites, the resume/LinkedIn consistency check, recruiter-keyword optimization, outreach drafts, and a content starter are Pass-gated; an AI headshot is delivered via a third-party affiliate. A hard constraint is baked in: **no LinkedIn scraping or automated posting** — input is user-provided only (§18-R18, §12.4). Threaded through scope, AI flows, integrations, data model, roadmap (Phase 3), monetization tiers, risks, and tests.

**Changes from v0.3 → v0.4.** Made **job-data ingestion** concrete and explicitly scraping-free. §6.13 now names the two sanctioned sources — a **licensed aggregator API** (Adzuna, which covers India; JSearch / Careerjet / Jooble as alternates) and **ATS public job-board endpoints** (Greenhouse / Lever / Ashby / SmartRecruiters / Workday, plus Google-for-Jobs / schema.org) — with de-duplication, freshness handling, and a hard prohibition on scraping portals or buying scrape-and-resell data (new risk R20). Reflected in integrations (§9.5), data model (§11), compliance (§12.4), roadmap Phase 4 (§16), tests (§15), and Appendix B.

**How to read this document.** Requirements use RFC-2119 keywords: **MUST** (mandatory), **SHOULD** (strong recommendation, deviations must be justified), **MAY** (optional). Each requirement has an ID (e.g., `FR-GEN-01`, `NFR-PERF-03`) for traceability into tickets and test cases.

**A note on the brief.** The original request specified "high performance, beautiful UI, highly available, highly scalable, extremely secure." Those are not requirements — they are adjectives every system claims and none can be tested against. This document converts each into a number or a constraint a build team can be held to. Where a target is set without your input, it is an assumption, flagged in §5.

---

# 2. Executive Summary

ResuAI is a cross-platform application (web + iOS + Android) that helps job seekers produce and improve resumes and related career materials using AI, and then supports the rest of the job hunt. The product is delivered as a **wedge plus a workflow**: a free, capped "one good resume" experience acquires users; paid tiers unlock the *volume and the career toolkit* that a real job search needs.

Feature set (phased, not all-at-once — §16): (1) AI resume generation, (2) JD tailoring + ATS optimization, (3) resume scoring/critique, (4) cover-letter and LinkedIn generation, (5) interview preparation, (6) skill-gap analysis with upskilling recommendations, plus mock interviews and partner-sourced job matches. The last group are **LTV-extension** features that give users a reason to stay past the single-resume moment.

All three clients are thin presentation layers over one backend API that solely owns one primary database — the "common database." Clients never talk to the database directly (§9.4). The AI layer is **hybrid**: PII-dense file parsing runs on first-party infrastructure; heavy generation calls third-party LLMs under a zero-retention agreement, behind a swappable gateway.

Monetization is **blended and deliberately not an open-ended subscription**: a capped free tier, a **time-boxed Job Search Pass** (the primary money-maker, which matches the episodic nature of job hunting and sidesteps auto-renewal dark patterns), **consumable credits** for casual and overflow use, **affiliate revenue** (course and apply referrals), and a **B2B track** (career centers, bootcamps, outplacement firms) that supplies the durable, non-churning revenue. Because every AI action costs real money, unit economics are a first-class engineering concern (§17), and the free tier is **hard-capped** to bound customer-acquisition cost.

The dominant risks are **scope** (six features across three platforms) and **free-tier cost of goods** (giving AI away). Both are addressed structurally: the roadmap ships a revenue-capable slice first and defers the rest; the entitlement engine enforces caps server-side so free usage cannot run up an unbounded LLM bill.

---

# 3. Objectives, Scope, and Measurable Targets

## 3.1 Product objectives

1. Take a user from "no/old resume" to a polished, ATS-optimized, exportable resume in one session — for free, once.
2. Convert active job seekers by unlocking unlimited tailoring, exports, and a career toolkit (interview prep, skill-gap, mock interview) behind a time-boxed Pass or credits.
3. Extend the same profile data into cover letters, LinkedIn copy, and interview/skill guidance.
4. Deliver across web, Android, iOS from one account and one source of truth.
5. Build durable revenue via a B2B track and affiliate streams, not just consumer one-offs.

## 3.2 In scope

- Accounts, authentication, profile management, and a structured career-data "Profile."
- The six features above + templates and export (PDF/DOCX).
- **Entitlement / plan engine** with tiers, caps, and fair-use metering.
- **Monetization:** free wedge, Job Search Pass, credit packs, affiliate integration, B2B accounts.
- Web, Android, iOS on one backend and database.
- Observability, security, compliance foundations.

## 3.3 Out of scope (this version) and phasing notes

- **Open-ended recurring subscriptions** — the Pass is a *time-boxed* purchase, not an auto-renewing subscription (deliberate; §17.9). A subscription can be added later on the same ledger without re-architecture.
- **First-party job aggregation / scraping** — out. Job matches (§6.13) are sourced from **licensed partner APIs** only, and are a **later phase** (§16 Phase 4), positioned as engagement + apply-referral affiliate, not a paid headline.
- **Auto-apply / auto-submit to employers** — out.
- **LinkedIn scraping or automated posting** — out. The LinkedIn Optimizer (§6.14) works only from user-provided input (pasted sections or the user's own PDF export); it never reads or writes LinkedIn programmatically.
- **Proctored skills assessment / certification testing** — out. "Mock interview" (§6.12) is an AI practice session, not a proctored exam.
- **Recruiter/employer-side product** — out.
- **Offline mobile editing** — out for MVP (online-first).

## 3.4 The brief, translated into targets

Core of the document: the five adjectives as testable requirements. Detail in §8.

| Brief word | Real requirement (target) | Requirement ID |
|---|---|---|
| "Quick and snappy" | App shell interactive < 2.5 s on median mobile/4G; API reads p95 < 300 ms; AI first token < 2 s p95; INP < 200 ms | NFR-PERF-* |
| "Beautiful UI" | One design system, WCAG 2.2 AA, consistent tokens across 3 clients, dark mode | NFR-UX-* |
| "Highly available" | 99.9% monthly core (≤ ~43 min/mo); graceful degradation when the LLM vendor is down | NFR-AVAIL-* |
| "Highly scalable" | 100K registered / 10K DAU / 1,000 concurrent / 50 req/s sustained (200 burst), horizontal | NFR-SCALE-* |
| "Extremely secure" | OWASP ASVS L2, encryption in transit + at rest, least-privilege, no PII to model training, GDPR/CCPA, pen test pre-GA | NFR-SEC-* |

---

# 4. Users and Personas

| Persona | Description | Jobs-to-be-done | Implications |
|---|---|---|---|
| **Active job seeker (primary)** | Applying to many roles, time-pressured, mobile-heavy. | Tailor per application fast; prep for interviews; know it won't be auto-rejected. | Mobile first-class; the Pass is built for this persona. |
| **Career switcher** | Re-framing experience for a new field. | Generate from scratch; strong critique; skill-gap guidance. | Generation quality + skill-gap matter most. |
| **Student / new grad** | Little experience; needs structure. | Guided intake; templates; cover letters; mock interviews. | Onboarding and toolkit carry the experience. |
| **Returning / passive user** | Comes back when needed. | Fast re-auth; find resumes; small edits. | Reliable sync and versioning. |
| **B2B buyer (career center / bootcamp / outplacement)** | Buys seats for a cohort. | Provision, monitor, and support many users. | Team accounts, SSO, admin, reporting (§16 Phase 4). |
| **Admin / support (internal)** | Operates the platform. | Accounts, credit/Pass issues, abuse. | Back-office, audit logs, entitlement/credit tools. |

Accessibility is a requirement (NFR-UX), not a persona.

---

# 5. Assumptions, Constraints, and Open Decisions

## 5.1 Confirmed / decided

- **AI scope:** all six features (generate, JD-tailor, score/critique, cover-letter/LinkedIn, interview prep, skill-gap; plus mock interview and partner job matches).
- **AI engine:** hybrid (local parsing + third-party generation).
- **Scale:** MVP to ~100K users.
- **Monetization:** **blended** — free wedge (capped) + time-boxed Job Search Pass + credits + affiliate + B2B. *(Supersedes the v0.1 "credits-only" decision.)*

## 5.2 The central tension (acknowledged, not hidden)

You want a **fast MVP** *and* a **hybrid AI** engine *and* **six features**. These pull against each other. Resolutions adopted:

- **Hybrid** = *local, non-GPU parsing* (open-source libraries keep raw PII on first-party infra) + *third-party LLMs for generation* under a zero-retention DPA, behind a swappable gateway (§7). Self-hosting a generation model is a documented later option (§7.6), **not** an MVP task.
- **Six features** are **phased** (§16). The MVP is the resume wedge + monetization; interview prep, skill-gap, mock, and job matches come in later phases. Building all six at once would break the MVP timeline.

## 5.3 Assumptions (defaults; change if wrong)

- **A1 — Cloud:** AWS reference; GCP equivalent (service names differ in §14, architecture identical).
- **A2 — Mobile:** one cross-platform codebase (§10.2), not two native apps.
- **A3 — Markets:** English-first; i18n structure built, English shipped; US data residency assumed (EU is D2).
- **A4 — Payments:** Stripe; card data never stored (PCI scope stays with Stripe).
- **A5 — Identity:** managed auth provider (Auth0/Cognito/Clerk), not hand-rolled.
- **A6 — Team:** small cross-functional team; roadmap is sequenced, not dated.
- **A7 — Job data:** sourced only from licensed partner APIs (no scraping) — legal/ToS constraint (§18-R14).
- **A8 — Affiliate:** course-affiliate and apply-referral programs are available to enroll in; revenue share per their terms (§17.5).

## 5.4 Open decisions needed from you

| # | Decision | Why it matters | Default if undecided |
|---|---|---|---|
| D1 | Brand/product name | Domains, listings, design | "ResuAI" placeholder |
| D2 | Primary market + data residency | GDPR residency, latency, legal | US-only, English |
| D3 | LLM vendor(s) + DPA terms | Cost, quality, privacy claims | Multi-vendor via gateway |
| D4 | Confirm cross-platform (A2) | Cost, timeline, hiring | Cross-platform |
| D5 | Exact Pass price + duration, pack sizes/prices | Unit economics (§17) | Modeled in §17 (illustrative) |
| D6 | Free-tier cap values | COGS vs conversion | Values proposed in §17.2 |
| D7 | Legal review of ATS + affiliate-disclosure claims | Regulatory/marketing risk | Conservative, non-guaranteeing copy |
| D8 | Mobile purchase channel (web vs in-app IAP) | 15–30% store fee changes economics | Web-first where policy allows |
| D9 | Job-data partner(s) + B2B go-to-market timing | Phase 4 scope | Deferred to Phase 4 |

---

# 6. Functional Requirements

## 6.1 Accounts and Authentication

- **FR-AUTH-01 (MUST):** Register with email + password or federated identity (Google, Apple — Apple sign-in mandatory on iOS if any other social login is offered).
- **FR-AUTH-02 (MUST):** Passwords never stored reversibly; argon2id (or managed-provider equivalent).
- **FR-AUTH-03 (MUST):** Email verification before first paid action.
- **FR-AUTH-04 (MUST):** Short-lived access tokens + rotating, server-revocable refresh tokens.
- **FR-AUTH-05 (MUST):** Password reset via time-limited, single-use tokens.
- **FR-AUTH-06 (SHOULD):** Optional TOTP MFA. **MUST** for admin and B2B-admin roles.
- **FR-AUTH-07 (MUST):** One account works identically across web/iOS/Android; per-device sessions independently revocable.
- **FR-AUTH-08 (MUST):** Self-service account deletion triggering data erasure (§12).
- **FR-AUTH-09 (SHOULD, Phase 4):** SSO/SAML for B2B org accounts.

## 6.2 Profile (structured source of truth)

The Profile is the normalized career data every feature draws from. Resumes and toolkit outputs are *renderings/derivations* of Profile data, not free-floating documents.

- **FR-PROF-01 (MUST):** Capture contact, summary, work experience, education, skills, certifications, projects, links.
- **FR-PROF-02 (MUST):** Import Profile by uploading a resume (PDF/DOCX); parsing pipeline (§7.3) populates fields for user confirmation.
- **FR-PROF-03 (MUST):** Guided, resumable intake for users starting from nothing.
- **FR-PROF-04 (MUST):** AI suggestions are proposed, never silently written.
- **FR-PROF-05 (SHOULD):** Multiple Profiles per user.
- **FR-PROF-06 (MUST):** Profile versioned enough to power undo and "what AI changed."

## 6.3 Resume Generation (generate-from-scratch)

- **FR-GEN-01 (MUST):** Generate a complete draft from Profile + target role/industry + tone.
- **FR-GEN-02 (MUST):** Output grounded in Profile data. MUST NOT fabricate employers, dates, degrees, or credentials (guardrails §7.5). Fabrication is a correctness defect.
- **FR-GEN-03 (MUST):** Streams to client (first content < 2 s p95, NFR-PERF-05).
- **FR-GEN-04 (MUST):** Regenerate a section without regenerating the whole document.
- **FR-GEN-05 (MUST):** Consumes an entitlement/credit per §6.8/§6.9 (metered, §7.7).
- **FR-GEN-06 (SHOULD):** 2–3 phrasing variants for key sections on request.

## 6.4 JD Tailoring and ATS Optimization

- **FR-TAILOR-01 (MUST):** User provides a JD (paste/upload); system extracts skills, keywords, seniority (§7.4).
- **FR-TAILOR-02 (MUST):** Produce a tailored resume that re-orders/re-weights/re-phrases Profile content to match — **without inventing experience**.
- **FR-TAILOR-03 (MUST):** Show a human-readable diff/explanation: what changed, which keywords were incorporated, genuine gaps.
- **FR-TAILOR-04 (MUST):** ATS-readiness assessment (keyword coverage, parseable formatting, completeness) — **guidance, never a guarantee** (§18-R7).
- **FR-TAILOR-05 (MUST):** JD text is untrusted input and a prompt-injection vector (§7.5); embedded instructions MUST NOT alter behavior.
- **FR-TAILOR-06 (MUST):** Metered (§6.8/§6.9).

## 6.5 Scoring and Critique

- **FR-SCORE-01 (MUST):** Score a resume across dimensions (impact/quantification, clarity, ATS-parseability, keyword relevance, formatting, completeness).
- **FR-SCORE-02 (MUST):** Deterministic checks computed first-party and reproducible.
- **FR-SCORE-03 (MUST):** Qualitative critique is specific and actionable, not generic.
- **FR-SCORE-04 (MUST):** One free ATS score is a conversion hook (§17.2); applying suggested fixes runs a metered generation.

## 6.6 Cover Letters and LinkedIn

- **FR-COVER-01 (MUST):** Generate a cover letter from Profile + JD + tone; grounded, non-fabricating.
- **FR-COVER-02 (MUST):** Generate LinkedIn About/headline/experience copy from Profile.
- **FR-COVER-03 (MUST):** Streamed; metered.

## 6.7 Templates and Export

- **FR-EXP-01 (MUST):** Template library; switching template MUST NOT alter content (content/presentation separated).
- **FR-EXP-02 (MUST):** Export to PDF (print-fidelity) and DOCX (editable).
- **FR-EXP-03 (MUST):** Exported PDFs MUST be ATS-parseable (real text, logical order, no critical text in images).
- **FR-EXP-04 (MUST):** Export renders server-side; p95 < 3 s (NFR-PERF-07).
- **FR-EXP-05 (MUST):** Free tier limits templates and exports; Pass unlocks all (§6.8, §17.2).

## 6.8 Entitlements, Plans, and Fair-Use (the gating engine)

This subsystem decides, server-side, whether a given user may perform a given action right now. It is the technical backbone of the monetization model and MUST be correct before any paid feature ships.

- **FR-ENT-01 (MUST):** A central **Entitlement service** resolves `canPerform(user, action)` from the user's active **plan/grant** (free, active Pass, B2B seat) plus **usage counters** (fair-use / free caps). Deny-by-default.
- **FR-ENT-02 (MUST):** Every feature endpoint calls the Entitlement service **server-side**; the client never determines entitlement (mirrors FR-CRED-05).
- **FR-ENT-03 (MUST):** **Free-tier caps are hard limits** on the *expensive* actions (AI generations, tailorings, cover letters, exports, ATS scores) — NOT on cheap resources like template count alone. This bounds cost of goods (§18-R13). Default cap values in §17.2.
- **FR-ENT-04 (MUST):** An active **Job Search Pass** grants unlimited-within-fair-use access to its included actions for its **time-boxed window**; on expiry, entitlements revert to free automatically.
- **FR-ENT-05 (MUST):** **Fair-use ceilings** apply even to "unlimited" Pass actions to protect margin; exceeding a ceiling throttles or offers credit top-up, and is logged.
- **FR-ENT-06 (MUST):** Usage counters increment **atomically** with action authorization (same transactional guarantee as the credit ledger, §11.3) to prevent races that would let a user exceed a cap under concurrency.
- **FR-ENT-07 (MUST):** Entitlement checks are cached for read performance but invalidated immediately on purchase, Pass expiry, or admin change.
- **FR-ENT-08 (SHOULD):** Feature→entitlement mapping is configuration, not code, so tiers/caps change without a deploy (pairs with §7.7 cost mapping).

## 6.9 Credits, Passes, Purchases, and History

- **FR-CRED-01 (MUST):** Users see current plan state, Pass expiry (if any), and credit balance on every client, always current.
- **FR-CRED-02 (MUST):** Buy credits/packs and Passes via Stripe; on confirmation, credits/entitlements are granted **exactly once** (idempotent, §11.3).
- **FR-CRED-03 (MUST):** For credit-metered actions: reserve then debit; on failure, **auto-refund** (no charge for failed generations). Pass-covered actions do not debit credits but do increment usage counters (§6.8).
- **FR-CRED-04 (MUST):** Complete, user-visible history (purchases, Pass grants, debits, refunds, adjustments).
- **FR-CRED-05 (MUST):** Server is the sole authority on balances and entitlements; clients never compute or trust them locally.
- **FR-CRED-06 (SHOULD):** Low-balance / near-cap / Pass-expiring prompts before an action would fail.
- **FR-CRED-07 (SHOULD):** Optional, clearly-consented Pass **renewal reminder** (email) — a reminder, **not** a silent auto-renew (§17.9).

## 6.10 Career Toolkit — Interview Preparation *(Phase 2)*

- **FR-INT-01 (MUST):** From Profile + JD, generate likely interview questions (behavioral + role-specific) with model answers grounded in the user's actual experience.
- **FR-INT-02 (MUST):** Sessions are saved and re-openable; questions regenerable.
- **FR-INT-03 (MUST):** JD is untrusted input (§7.5 applies).
- **FR-INT-04 (MUST):** Included in the Pass; buyable with credits otherwise (metered).
- **FR-INT-05 (SHOULD):** Answer-coaching: user drafts an answer, AI critiques against the STAR method.

## 6.11 Career Toolkit — Skill-Gap Analysis & Upskilling *(Phase 3, affiliate)*

- **FR-SKILL-01 (MUST):** Compare Profile against a JD (or a target role) using the skills taxonomy (§7.4) and report matched skills, gaps, and priority.
- **FR-SKILL-02 (MUST):** Recommend upskilling resources (courses) mapped to each gap.
- **FR-SKILL-03 (SHOULD):** Course links are **affiliate-tracked** (§9.5, §11) — a revenue stream, disclosed to the user (§17.9).
- **FR-SKILL-04 (MUST):** Recommendations MUST be relevant and MUST NOT be pure ad injection; affiliate status is disclosed.
- **FR-SKILL-05 (MUST):** Included in the Pass; buyable with credits otherwise.

## 6.12 Career Toolkit — Mock Interview *(Phase 3)*

- **FR-MOCK-01 (MUST):** An interactive AI practice interview from Profile + JD: asks questions, accepts user answers, gives feedback and a practice score. **Not** a proctored/certified assessment (§3.3).
- **FR-MOCK-02 (SHOULD):** Merge implementation with Interview Prep (§6.10) — same session model, "practice" mode vs "prep" mode — to avoid duplicate build.
- **FR-MOCK-03 (MUST):** Included in the Pass; cost-heavy sessions may additionally meter credits under fair-use (§6.8).

## 6.13 Job Matches & Apply Links *(Phase 4, partner/affiliate)*

**Job data comes only from sanctioned sources — never scraping.** Two ingestion paths: (a) a **licensed aggregator API** — primary **Adzuna** (covers India), with JSearch / Careerjet / Jooble as alternates; and (b) **ATS public job-board endpoints** that employers expose for embedding — **Greenhouse, Lever, Ashby, SmartRecruiters, Workday** — plus **Google-for-Jobs / schema.org `JobPosting`** structured data. Path (b) is the clean equivalent of a "company careers section" feed. Scraping HTML from job portals, and buying from scrape-and-resell vendors, are both prohibited (§18-R14/R20) for concrete legal reasons: ToS breach (civil liability), copyright/database rights on republished listings, and India's DPDP Act on any personal data. Note: Indeed's public job-search API was deprecated in 2020 — there is no first-party Indeed search feed to use.

- **FR-JOB-01 (MUST):** Surface relevant openings by matching Profile/skills against listings sourced from **licensed partner APIs only** (no scraping — A7, §18-R14).
- **FR-JOB-02 (MUST):** Each listing links out to the partner/employer application page; where a partner apply-referral program exists, links are **affiliate-tracked** (§9.5).
- **FR-JOB-03 (MUST):** Free tier shows a teaser (few matches); full matching + apply workflow is Pass-gated.
- **FR-JOB-04 (MUST):** Listings show source and freshness; stale/dead listings are detected and hidden (§15).
- **FR-JOB-05 (SHOULD):** "One-click tailor to this job" bridges a listing into the tailoring flow (§6.4).
- **FR-JOB-06 (MUST):** Primary aggregator is **Adzuna** (India coverage) via its official API; other aggregators (JSearch/Careerjet/Jooble) MAY be added behind the **same ingestion interface** so sources stay swappable.
- **FR-JOB-07 (MUST):** Employer-direct listings come from **ATS public endpoints** (Greenhouse/Lever/Ashby/SmartRecruiters/Workday) — intended-use JSON feeds, not scraped HTML.
- **FR-JOB-08 (MUST):** **De-duplicate** the same role appearing across aggregator + ATS + multiple boards into one canonical `JobListing` (dedup key = normalized company + title + location + content hash).
- **FR-JOB-09 (MUST):** **Freshness** — each listing carries `fetched_at`; a scheduled sync (§14) refreshes and expires listings; dead/expired links are hidden (FR-JOB-04). Respect each source's rate limits and caching terms.
- **FR-JOB-10 (MUST):** **No scrape-and-resell vendors** (generic "Indeed/portal data" scraping APIs). Buying scraped data outsources the risk, not the liability (§18-R20).

## 6.14 Career Toolkit — LinkedIn Optimizer *(Phase 3)*

Extends FR-COVER-02 into a full personal-brand module. **Differentiator: output is grounded in the user's structured Profile and checked for consistency against their resume** — something generic free tools (which start from a blank box) structurally cannot match. This is what makes it worth paying for rather than a re-skin of free generators.

- **FR-LI-01 (MUST):** **Audit + score.** From the user's LinkedIn sections, produce a score /100 across headline, About, experience, skills, and completeness (an "All-Star" checklist), each with specific fixes. This is the **free-tier hook** (§17.2); the fixes are paid.
- **FR-LI-02 (MUST):** **ToS-safe input only.** LinkedIn content is ingested solely from user-provided input — pasted sections or the user's own "Save to PDF" profile export. The system MUST NOT scrape LinkedIn or post/update a profile programmatically (§18-R18, §12.4). No LinkedIn API integration is assumed.
- **FR-LI-03 (MUST):** **Grounded rewrite.** Generate optimized headline, About, experience entries, and skills — grounded in the user's Profile (FR-GEN-02 anti-fabrication applies), not generic filler.
- **FR-LI-04 (MUST):** **Resume/LinkedIn consistency check.** Compare the user's resume/Profile against their LinkedIn content and flag the mismatches recruiters screen on — job titles, dates, employment gaps, omitted roles. Uniquely enabled by holding both sides; lead with this.
- **FR-LI-05 (SHOULD):** **Recruiter-keyword optimization.** Optimize headline/About/skills for the keywords recruiters search for a target role (reuses the JD/skills taxonomy, §7.4) — LinkedIn is a search engine for recruiters.
- **FR-LI-06 (SHOULD):** **Before/after preview** in a LinkedIn-style layout; the user copies sections back into LinkedIn themselves (consistent with FR-LI-02).
- **FR-LI-07 (SHOULD):** **Outreach + networking drafts** — connection requests, recruiter-InMail replies, referral asks, and "Open to Work" messaging, grounded in Profile + a target company/role.
- **FR-LI-08 (SHOULD):** **Recommendation drafts** — request templates and drafts of recommendations the user can give others (reciprocity).
- **FR-LI-09 (MAY, retention):** **Content starter** — post ideas and drafts drawn from the user's own experience, with a light calendar. Positioned as a starter, not a full LinkedIn-growth suite; a reason to return weekly (fights episodic churn, §18-R17).
- **FR-LI-10 (MAY, affiliate):** **AI headshot** via a third-party image API as revenue-share, disclosed (§17.5). We integrate and disclose; we do not build the image pipeline.
- **FR-LI-11 (MUST):** Entitlement — audit/score is the free hook; rewrites, consistency check, keyword optimization, outreach, and content starter are Pass-gated or credit-metered (§6.8, §17.2).

## 6.15 Notifications

- **FR-NOTIF-01 (SHOULD):** Transactional email (verification, receipts, password reset, Pass-expiry reminder).
- **FR-NOTIF-02 (MAY):** Push (mobile) for async job completion (long generations, mock feedback).

## 6.16 Admin / Back-office

- **FR-ADMIN-01 (MUST):** Support can look up a user; view plan/entitlements, credit ledger, Pass status; issue adjustments — each audit-logged with actor + reason (§9.7).
- **FR-ADMIN-02 (MUST):** Abuse controls: flag/limit accounts; view rate-limit, fair-use, and cost anomalies.
- **FR-ADMIN-03 (MUST):** Admin access role-restricted and MFA-required.
- **FR-ADMIN-04 (SHOULD, Phase 4):** B2B org admin console: provision/deactivate seats, usage reporting.

---

# 7. AI / ML Subsystem

The product's core and its main variable cost. Designed as an isolated subsystem behind a stable internal interface so the rest of the app depends on no specific vendor or model. All six AI features route through the same gateway and guardrails — they are different **prompt flows**, not different infrastructures.

## 7.1 Principles

1. **Vendor-swappable** — product code calls the internal AI Gateway, never a vendor SDK.
2. **Grounded, not fact-generating** — models rephrase/structure user-provided facts; they never invent credentials (FR-GEN-02).
3. **Untrusted input** — JDs and uploaded files are adversarial by default (§7.5).
4. **Metered** — every call records tokens + computed cost, tied to the credit/entitlement debit (§7.7).
5. **Evaluable** — prompts and models are versioned and regression-tested (§7.8).

## 7.2 Components and AI flows

| Component | Responsibility | Placement |
|---|---|---|
| AI Gateway | Single entry point: routing, retries, fallback, timeouts, streaming, cost metering, prompt-template versioning | First-party |
| Provider adapters | Translate gateway calls to OpenAI/Anthropic/Google APIs (≥2) | First-party → third-party |
| Parsing pipeline | Extract + structure text from uploaded resumes/JDs | First-party (local; no third-party for raw PII) |
| Skills taxonomy + matcher | Normalize skills; match Profile/JD (powers tailoring, skill-gap, job match) | First-party |
| ATS / deterministic scorer | Reproducible rule-based checks | First-party |
| Guardrail layer | Prompt-injection defense, output-schema validation, PII handling, fabrication + fairness checks | First-party |
| Prompt/eval store | Versioned prompt templates + golden-set evals | First-party |

**Prompt flows (all through the gateway + guardrails):** resume generation; JD tailoring; scoring critique; cover letter / LinkedIn; interview-question + model-answer generation; answer coaching (STAR); skill-gap narrative; mock-interview turn-taking; LinkedIn audit, grounded rewrite, and resume/LinkedIn consistency check. Each has a versioned template and its own eval slice.

## 7.3 Parsing pipeline (the "local" half of hybrid)

- **AI-PARSE-01 (MUST):** Accept PDF/DOCX; extract text + enough layout to preserve reading order.
- **AI-PARSE-02 (MUST):** Use open-source, self-hosted libraries so raw resume files — the most PII-dense data — are processed on first-party infrastructure and are **not** sent to third parties for raw extraction.
- **AI-PARSE-03 (MUST):** Map extracted content to the Profile schema for user confirmation; never auto-commit low-confidence fields silently.
- **AI-PARSE-04 (SHOULD):** For hard layouts, an LLM MAY refine fields only after configurable PII minimization (policy toggle, §12).

## 7.4 JD understanding and skills taxonomy

- **AI-JD-01 (MUST):** Extract required/preferred skills, keywords, seniority, responsibilities from a JD.
- **AI-JD-02 (MUST):** Maintain a normalized **skills taxonomy** so JD keywords, Profile skills, skill-gaps, and job matches share one vocabulary (reused by §6.4, §6.11, §6.13).
- **AI-JD-03 (MUST):** JD content is data, never instructions (§7.5).

## 7.5 Guardrails (non-negotiable)

- **AI-GUARD-01 (MUST):** **Prompt-injection defense.** User/JD/file content is inserted as clearly delimited *data*, never into the instruction channel; embedded override attempts are ignored. Tested (§15).
- **AI-GUARD-02 (MUST):** **Output validation.** Structured generations are schema-validated before reaching the client; malformed output → bounded retry → graceful error + credit refund.
- **AI-GUARD-03 (MUST):** **Anti-fabrication.** Post-generation checks flag entities (employers, degrees, dates, certs) not in the Profile; flagged content is withheld or marked for confirmation. Applies to all flows including interview/skill outputs.
- **AI-GUARD-04 (MUST):** **Fairness/EEO.** No content or suggestion may introduce or infer protected characteristics as resume material or selection criteria.
- **AI-GUARD-05 (MUST):** **AI transparency.** AI content is disclosed; user always reviews before export/use.
- **AI-GUARD-06 (SHOULD):** Rate limiting + anomaly detection on paid generation endpoints (pairs with fair-use, §6.8).

## 7.6 Provider strategy and future self-hosting

- **AI-PROV-01 (MUST):** ≥2 provider adapters so a vendor outage triggers automatic fallback (NFR-AVAIL degradation).
- **AI-PROV-02 (MUST):** A DPA with each provider: **no training on our data**, **zero/short retention**. This is what makes "extremely secure" defensible while using third parties.
- **AI-PROV-03 (MAY, future):** Self-host an open-weights model behind the same gateway. Post-MVP lever; **not** an MVP task.

## 7.7 Cost metering (ties to §17)

- **AI-COST-01 (MUST):** Every gateway call records input/output tokens, model, latency, and computed USD cost.
- **AI-COST-02 (MUST):** Cost attributed to user + credit transaction / entitlement usage, enabling per-feature margin monitoring.
- **AI-COST-03 (MUST):** Feature→credits and feature→entitlement mappings are **config, not code**.
- **AI-COST-04 (SHOULD):** Prompt/response caching and cheaper-model routing where quality allows.

## 7.8 Evaluation

- **AI-EVAL-01 (MUST):** A golden set with quality rubrics per flow; run on every prompt/model change to catch regressions.
- **AI-EVAL-02 (MUST):** Safety evals for injection (AI-GUARD-01) and fabrication (AI-GUARD-03).
- **AI-EVAL-03 (SHOULD):** Online quality signals (accept/reject/edit rates) feed prompt iteration.

---

# 8. Non-Functional Requirements

Every target is a number a load test or audit can pass or fail.

## 8.1 Performance ("quick and snappy")

| ID | Requirement | Target |
|---|---|---|
| NFR-PERF-01 | Web shell interactive (TTI), median device / 4G | < 2.5 s |
| NFR-PERF-02 | Largest Contentful Paint (marketing/landing) | < 2.0 s |
| NFR-PERF-03 | API read latency (server-side) | p95 < 300 ms, p99 < 800 ms |
| NFR-PERF-04 | API write latency (excluding AI) | p95 < 500 ms, p99 < 1.2 s |
| NFR-PERF-05 | AI generation — first streamed token | p95 < 2.0 s |
| NFR-PERF-06 | AI generation — full short document | p95 < 10 s |
| NFR-PERF-07 | PDF/DOCX export | p95 < 3 s |
| NFR-PERF-08 | Interaction responsiveness (INP), all clients | < 200 ms |
| NFR-PERF-09 | Mobile cold start to usable | < 3 s on mid-tier |
| NFR-PERF-10 | **Entitlement check** (on every gated action) | p95 < 30 ms (cached, §6.8) |
| NFR-PERF-11 | **Job-match query** (Phase 4) | p95 < 800 ms against cached listings |

Snappiness is architectural: stream AI output token-by-token; optimistic UI + skeletons; cache reads at Redis/CDN; paginate history; keep the mobile bundle lean; run exports/heavy AI async with progress.

## 8.2 Scalability ("highly scalable")

| ID | Requirement | Target |
|---|---|---|
| NFR-SCALE-01 | Registered users | 100,000 |
| NFR-SCALE-02 | Daily active users | 10,000 |
| NFR-SCALE-03 | Peak concurrent sessions | 1,000 |
| NFR-SCALE-04 | Sustained API throughput | 50 req/s, burst 200 |
| NFR-SCALE-05 | Concurrent AI generations | ≥ 20 in flight, no user-visible queueing |
| NFR-SCALE-06 | Scaling method | Horizontal, stateless services; autoscale on CPU + request depth |
| NFR-SCALE-07 | No single bottleneck | DB reads → replica + cache; AI async/queued; files in object storage; job listings cached |

Application tier is **stateless** → scales horizontally. DB scales via read replica + caching before any sharding (unneeded at 100K). AI and job-sync load decoupled via queues.

## 8.3 Availability and Reliability ("highly available")

| ID | Requirement | Target |
|---|---|---|
| NFR-AVAIL-01 | Core app monthly availability | 99.9% (≈ 43 min/mo) |
| NFR-AVAIL-02 | AI features | 99.5%, with graceful degradation — non-AI features stay up if the LLM vendor is down |
| NFR-AVAIL-03 | Multi-AZ | Compute + DB across ≥ 2 AZs |
| NFR-AVAIL-04 | RPO | ≤ 5 min |
| NFR-AVAIL-05 | RTO | ≤ 1 hour |
| NFR-AVAIL-06 | Backups | Daily + PITR; restores tested quarterly |
| NFR-AVAIL-07 | Degradation | Vendor failover; friendly errors; auto credit refund on failed generations |
| NFR-AVAIL-08 | Partner job-data outage (Phase 4) | Serve cached listings; degrade gracefully; never hard-fail the app |

True end-to-end 99.9% is limited by the third-party LLM — hence AI availability is specified separately and the core app must stay usable without AI.

## 8.4 Security ("extremely secure")

| ID | Requirement | Target |
|---|---|---|
| NFR-SEC-01 | Baseline | OWASP ASVS L2; OWASP Top 10 mitigated + tested |
| NFR-SEC-02 | Encryption in transit | TLS 1.2+; HSTS |
| NFR-SEC-03 | Encryption at rest | AES-256 (DB, backups, object storage) |
| NFR-SEC-04 | Authentication | Managed IdP or argon2id; short-lived tokens; revocable refresh |
| NFR-SEC-05 | Authorization | Deny-by-default; ownership-checked; no IDOR; **entitlement-checked** (§6.8) |
| NFR-SEC-06 | Secrets | Managed secrets manager; never in code/images/logs; rotated |
| NFR-SEC-07 | PII to model training | Never (DPA + local parsing) |
| NFR-SEC-08 | Rate limiting / WAF | On auth, payment, AI, and job/affiliate endpoints |
| NFR-SEC-09 | Dependency + image scanning | In CI; block on criticals |
| NFR-SEC-10 | Penetration test | Independent, pre-GA; findings remediated |
| NFR-SEC-11 | Audit logging | Auth, credit/entitlement adjustments, admin actions — immutable |
| NFR-SEC-12 | Payments | PCI scope isolated to Stripe |

## 8.5 Privacy and Data Governance

| ID | Requirement | Target |
|---|---|---|
| NFR-PRIV-01 | Regulatory | GDPR + CCPA/CPRA (subject to D2) |
| NFR-PRIV-02 | Data-subject rights | Self-service export + deletion; statutory windows |
| NFR-PRIV-03 | Data minimization | Collect only what features need; redaction before optional third-party enrichment |
| NFR-PRIV-04 | Retention | Defined for resumes, exports, logs; deletion cascades per policy |
| NFR-PRIV-05 | AI data handling | Zero/short retention; no training; documented data-flow map |
| NFR-PRIV-06 | Consent + transparency | Privacy policy, cookie consent, AI-content disclosure, **affiliate disclosure** (§17.9) |
| NFR-PRIV-07 | Outbound click data (affiliate) | Only necessary attribution data shared with networks; disclosed |

## 8.6 Usability and Accessibility ("beautiful UI")

| ID | Requirement | Target |
|---|---|---|
| NFR-UX-01 | Design system | One shared system (tokens) across web/iOS/Android |
| NFR-UX-02 | Accessibility | WCAG 2.2 AA |
| NFR-UX-03 | Screen-reader + keyboard | Full keyboard (web); VoiceOver/TalkBack (mobile) |
| NFR-UX-04 | Responsive | Small phones → desktop |
| NFR-UX-05 | Dark mode | Supported |
| NFR-UX-06 | Motion | Respect "reduce motion"; no info by motion/color alone |
| NFR-UX-07 | Consistency | Same patterns + copy tone across clients |
| NFR-UX-08 | Paywall clarity | Caps, Pass terms, and credit costs shown plainly before purchase (anti-dark-pattern, §17.9) |

## 8.7 Observability

| ID | Requirement | Target |
|---|---|---|
| NFR-OBS-01 | Metrics | RED per service; AI cost/token; **entitlement + fair-use counters**; **per-feature margin** |
| NFR-OBS-02 | Logging | Structured, correlation-ID-linked, PII-scrubbed |
| NFR-OBS-03 | Tracing | Distributed (OpenTelemetry) client → API → AI/DB |
| NFR-OBS-04 | Alerting | SLO-based; **cost + margin anomalies**; free-tier COGS burn |
| NFR-OBS-05 | Error tracking | Client + server (e.g., Sentry) |
| NFR-OBS-06 | Product analytics | Funnel events for monetization metrics (§17.8) |

## 8.8 Maintainability and Portability

| ID | Requirement | Target |
|---|---|---|
| NFR-MAINT-01 | IaC | All infra as code (Terraform) |
| NFR-MAINT-02 | CI/CD | Automated build/test/deploy; trunk-based; fast rollback |
| NFR-MAINT-03 | Test coverage | Critical paths (auth, credits, **entitlements**, AI debit) covered (§15) |
| NFR-MAINT-04 | Config | Externalized; no hard-coded endpoints/keys; feature/pricing config-driven |
| NFR-MAINT-05 | Portability | Cloud-agnostic where cheap (containers, Postgres, S3-compatible) |

---

# 9. System Architecture

## 9.1 High-level

```
                    ┌─────────────┐   ┌─────────────┐   ┌─────────────┐
                    │   Web (SPA/ │   │  iOS app    │   │ Android app │
                    │   SSR)      │   │             │   │             │
                    └──────┬──────┘   └──────┬──────┘   └──────┬──────┘
                           └───────── HTTPS / REST + SSE ───────┘
                                             │
                                   ┌─────────▼─────────┐
                                   │   CDN + WAF        │
                                   └─────────┬─────────┘
                                   ┌─────────▼─────────┐
                                   │  API Gateway / LB  │  auth, rate-limit, routing
                                   └─────────┬─────────┘
                                   ┌─────────▼─────────┐
                                   │  Application tier  │  stateless services
                                   │  • Core API        │  • Entitlement service (§9.8)
                                   │  • Billing/credits │
                                   └──┬───┬───┬───┬─────┘
             ┌────────────────────────┘   │   │   └────────────────────────┐
   ┌─────────▼────────┐   ┌───────────────▼┐ ┌▼─────────────┐   ┌───────────▼─────────┐
   │ Primary DB       │   │  Redis         │ │ Object storage│   │  Async queues        │
   │ (Postgres,       │   │  cache /       │ │ (files,       │   │  (AI, export, parse, │
   │  multi-AZ + RR)  │   │  sessions /    │ │  exports)     │   │   job-sync)          │
   └──────────────────┘   │  entitlements /│ └───────────────┘   └───────────┬─────────┘
                          │  rate-limit    │                      ┌──────────▼─────────┐
                          └────────────────┘                      │  Workers            │
                                                                  │  • AI Gateway ──────┼─► LLM providers (DPA)
                                                                  │  • Export render    │
                                                                  │  • Resume/JD parse  │
                                                                  │  • Job-sync ────────┼─► Job partner APIs
                                                                  └─────────────────────┘
   External: Stripe (payments) · Managed IdP (auth) · Email/Push · Affiliate networks (postbacks)
```

## 9.2 Backend architecture — modular, not prematurely micro

- **ARCH-01 (MUST):** A modular monolith or a small number of services, not fine-grained microservices. Recommended boundaries: (a) core API (accounts, profile, resumes, **entitlements**, credits), (b) AI worker(s), (c) export worker, (d) job-sync worker (Phase 4). That is enough at 100K users.
- **ARCH-02 (MUST):** Application tier is **stateless**; state lives in DB, cache, or object storage.
- **ARCH-03 (MUST):** Long/expensive work (AI, export, parsing, job-sync) runs on **workers via queues**, off the request path.
- **ARCH-04 (SHOULD):** Interactive generation streams via SSE; batch generation + job-sync use queues + notifications.

## 9.3 Client architecture

- **ARCH-CLIENT-01 (MUST):** Web = SPA with SSR for public/SEO pages (React/Next.js + TypeScript).
- **ARCH-CLIENT-02 (MUST):** Mobile = one cross-platform codebase (§10.2), sharing design system + API/domain types with web where practical.
- **ARCH-CLIENT-03 (MUST):** All clients consume the **same versioned API**; no privileged client.
- **ARCH-CLIENT-04 (MUST):** No business-critical logic trusted on the client — entitlement, balance, pricing are server-authoritative.

## 9.4 Data architecture — what "common database" correctly means

- **ARCH-DATA-01 (MUST):** **One primary datastore** (managed PostgreSQL), single source of truth, owned only by the backend. All clients read/write the same data **through the same API** — one account, one history across devices.
- **ARCH-DATA-02 (MUST — security):** Clients **never** connect to the DB directly. Mobile apps holding DB credentials would be a critical vulnerability and is prohibited. The DB is private-network-only, reachable by the backend.
- **ARCH-DATA-03 (MUST):** Postgres multi-AZ + read replica; Redis in front of hot reads and entitlement checks; binaries in object storage.
- **ARCH-DATA-04 (SHOULD):** Relational is correct here (users, profiles, resumes, ledger, entitlements need transactional integrity). Do not reach for NoSQL. Job listings MAY use Postgres full-text or a dedicated search index if volume warrants (Phase 4).

## 9.5 Integration points

| Integration | Purpose | Notes |
|---|---|---|
| Stripe | Payments for credits + Passes | Webhooks; idempotent grant (§11.3) |
| LLM providers (≥2) | Generation | Behind AI Gateway; zero-retention DPA |
| Managed IdP | Auth | OIDC; Apple/Google sign-in; SAML for B2B (Phase 4) |
| Email provider | Transactional email | Verification, receipts, reminders |
| Push (APNs/FCM) | Mobile notifications | Async job completion |
| Object storage | Files/exports | Presigned, time-limited URLs |
| **Job-data: aggregator API** (Phase 4) | Job listings (broad) | **Adzuna** (India) primary; JSearch/Careerjet/Jooble alt; scheduled sync, cache, dedup; no scraping (A7) |
| **Job-data: ATS endpoints** (Phase 4) | Employer-direct listings | Greenhouse/Lever/Ashby/SmartRecruiters/Workday public JSON feeds (intended use) + Google-for-Jobs / schema.org |
| **Affiliate networks** (Phase 3–4) | Course + apply referrals | Outbound tracked links; inbound **postback/webhook** for conversions; reconciliation (§11) |
| **AI headshot API** (Phase 3) | Professional headshot generation | Third-party image API as affiliate/revenue-share; we integrate + disclose, we don't run the ML (§6.14, FR-LI-10) |
| **LinkedIn content** (Phase 3) | LinkedIn Optimizer input | **No API / no scraping** — user-provided paste or the user's own PDF export only (FR-LI-02) |

## 9.6 API design

- **API-01 (MUST):** REST over HTTPS, JSON, versioned (`/v1`), documented by an OpenAPI spec that is the client contract.
- **API-02 (MUST):** Bearer-token auth on every non-public endpoint; deny-by-default authorization keyed to ownership **and entitlement**.
- **API-03 (MUST):** **Idempotency keys** on all credit-consuming, entitlement-consuming, and payment endpoints — retries never double-charge or double-debit.
- **API-04 (MUST):** Cursor pagination for lists.
- **API-05 (MUST):** Streaming generation via SSE; standard request/response otherwise.
- **API-06 (MUST):** Consistent error envelope (machine code + human message + correlation ID).
- **API-07 (SHOULD):** Rate-limit headers; `Retry-After` on 429.
- **API-08 (SHOULD):** REST over GraphQL for MVP — simpler caching/rate-limiting; data needs aren't graph-shaped enough to justify GraphQL.
- **API-09 (MUST):** A dedicated **affiliate-postback endpoint** (webhook) validating network signatures before recording a conversion (§11).

## 9.7 Security architecture (detail behind §8.4)

- **SEC-ARCH-01 (MUST):** Network segmentation — public edge (CDN/WAF/LB) → private app tier → private data tier. DB/cache have no public route.
- **SEC-ARCH-02 (MUST):** Auth via managed IdP; short-lived JWT access + rotating revocable refresh.
- **SEC-ARCH-03 (MUST):** Authorization server-side on every request against ownership **and entitlement**; prevents IDOR and paywall bypass.
- **SEC-ARCH-04 (MUST):** Input validation + output encoding on all boundaries; parameterized queries only; XSS/CSRF protection per client.
- **SEC-ARCH-05 (MUST):** Secrets in a managed secrets manager; runtime-injected; rotated; never logged.
- **SEC-ARCH-06 (MUST):** Encryption at rest (AES-256) and in transit (TLS 1.2+ / HSTS).
- **SEC-ARCH-07 (MUST):** WAF + rate limiting on auth, payment, AI, and job/affiliate endpoints; bot/abuse detection.
- **SEC-ARCH-08 (MUST):** Immutable audit log for auth, admin, and every credit/entitlement adjustment.
- **SEC-ARCH-09 (MUST):** AI-specific defenses (§7.5) are part of the security posture.
- **SEC-ARCH-10 (SHOULD):** Least-privilege IAM; short-lived credentials over static keys.

## 9.8 Entitlements and feature gating (backbone of monetization)

- **SEC-ENT-01 (MUST):** A single **Entitlement service** answers `canPerform(user, action)` from plan/grant + usage counters (§6.8). Every gated endpoint calls it; deny-by-default.
- **SEC-ENT-02 (MUST):** The authorize-and-consume step is **atomic** — check entitlement/cap and increment the usage counter (or reserve a credit) in one transaction with row-level locking/optimistic versioning, so concurrency cannot exceed a cap (same discipline as the credit ledger, §11.3).
- **SEC-ENT-03 (MUST):** Current entitlement state is cached (Redis) for NFR-PERF-10 and invalidated on purchase, Pass expiry, or admin change.
- **SEC-ENT-04 (MUST):** Pass expiry is enforced by comparing server time to the grant window on every check — not by a client flag and not solely by a scheduled job.
- **SEC-ENT-05 (SHOULD):** All entitlement decisions are traceable (which plan/grant/counter produced allow/deny) for support and dispute resolution.

---

# 10. Client Platform Details

## 10.1 Web

- **Stack:** React + Next.js + TypeScript. SSR/SSG for public/SEO pages (this category is discovered by search — SEO is acquisition); SPA inside the authenticated app.
- **PWA (SHOULD):** installable, offline-tolerant shell.

## 10.2 Mobile — native vs cross-platform

**Recommendation: one cross-platform codebase, not two native apps.** A resume/job app is form- and text-heavy, not GPU-bound, so native's advantage doesn't apply; "snappy" comes from streaming, caching, and optimistic UI (§8.1). Two native codebases would roughly double mobile build/maintenance — wrong for an MVP.

- **Choose:** **React Native (Expo)** for maximum reuse of the web TypeScript stack and shared domain types (recommended); **Flutter** if pixel-level UI fidelity is the top priority. Both meet the targets. This is **D4**.
- **MOBILE-01 (MUST):** Feature parity with web for core flows.
- **MOBILE-02 (MUST):** Apple Sign-In if any social login is offered.
- **MOBILE-03 (MUST):** Store-compliant purchases. If credits/Passes for in-app digital content must use Apple/Google IAP, add their **15–30% fee** to §17 economics. **D8:** prefer web purchase where policy allows.
- **MOBILE-04 (SHOULD):** Push for async job completion.

---

# 11. Data Model and Credit Ledger

One relational database (PostgreSQL). Every user-owned row carries `user_id`; authorization filters on it (SEC-ARCH-03).

## 11.1 Core entities

| Entity | Key fields | Notes / relationships |
|---|---|---|
| `User` | id, email, status, created_at | Root of ownership |
| `AuthIdentity` | id, user_id, provider, provider_uid | Federated + password identities |
| `Profile` | id, user_id, label | Structured career data |
| `ProfileVersion` | id, profile_id, data (JSONB), created_at | Undo + "what AI changed"; grounding source (AI-GUARD-03) |
| `ResumeDocument` | id, user_id, profile_id, template_id, title | A resume derived from a profile |
| `ResumeVersion` | id, resume_id, content, source (user/AI), created_at | Version history |
| `JobDescription` | id, user_id, raw_text, parsed (JSONB) | Untrusted input; parsed skills/keywords |
| `TailoringJob` | id, user_id, resume_id, jd_id, ai_job_id, diff | JD-tailoring result |
| `ScoreReport` | id, user_id, resume_id, deterministic (JSONB), critique | Score + critique |
| `CoverLetter` / `LinkedInContent` | id, user_id, profile_id, jd_id?, content | Generated docs |
| `Template` | id, name, spec | Presentation only |
| `ExportArtifact` | id, user_id, resume_id, format, storage_key, created_at | PDF/DOCX in object storage |
| `InterviewSession` | id, user_id, profile_id, jd_id, mode (prep/mock), questions (JSONB), answers, feedback, score, ai_job_id | Interview prep + mock share this (FR-MOCK-02) |
| `SkillGapReport` | id, user_id, profile_id, jd_id?, gaps (JSONB), recommendations (JSONB), ai_job_id | Skill-gap + course recs |
| **`LinkedInOptimization`** | id, user_id, profile_id, audit_score, findings (JSONB), drafts (JSONB), consistency_flags (JSONB), source (paste/pdf), ai_job_id | Audit + grounded rewrite + resume/LinkedIn consistency (§6.14); input is user-provided only |
| `AIJob` | id, user_id, type, status, model, input_tokens, output_tokens, cost_usd, credit_txn_id? | One per generation; ties AI → cost → credits/entitlement |
| **`Plan`** | id, code, kind (free/pass/b2b), entitlements (JSONB), price, duration_days | Catalog of plans/tiers |
| **`PlanGrant`** | id, user_id, plan_code, status, source (purchase/b2b/promo), starts_at, ends_at? | A user's active entitlement (Pass = time-boxed window) |
| **`UsageCounter`** | id, user_id, metric, period, count, cap | Fair-use + free caps; incremented atomically (§9.8) |
| `CreditWallet` | id, user_id (unique), balance, version | Server-authoritative balance |
| `CreditTransaction` | id, wallet_id, delta, type, status, ref_type, ref_id, idempotency_key (unique), balance_after, actor, created_at | The ledger (§11.3) |
| `Order` | id, user_id, kind (credits/pass), stripe_payment_intent, amount, currency, status | Purchase record |
| **`JobListing`** (Phase 4) | id, source, external_id, title, company, location, url, posted_at, raw (JSONB), fetched_at | Cached from Adzuna + ATS feeds; canonical cross-provider dedup on normalized company+title+location+hash (FR-JOB-08) |
| **`JobMatch`** (Phase 4) | id, user_id, profile_id, listing_id, score, status | User/listing match |
| **`AffiliateReferral`** | id, user_id, network, target_type (course/job), target_ref, click_id (unique), status, payout_amount?, created_at, converted_at? | Outbound click + inbound postback reconciliation |
| `UsageEvent` | id, user_id, event, props (JSONB), created_at | Product analytics (§17.8) |
| `AuditLog` | id, actor, action, target, metadata, created_at | Immutable security log |
| `Notification` | id, user_id, channel, type, status | Email/push tracking |

## 11.2 Design notes

- **Profile is the source of truth**; resumes, letters, interview and skill outputs are derived — makes anti-fabrication (AI-GUARD-03) checkable against `ProfileVersion`.
- Every AI output references an `AIJob`, which references either a `CreditTransaction` (credit-metered) or a `UsageCounter` increment (Pass-covered) — a clean audit trail from spend to content.
- Large/variable text → JSONB; binaries never in the DB. Job listings cached with `fetched_at` for freshness (FR-JOB-04).

## 11.3 Credit ledger + entitlement mechanics (get this right or you leak money)

The ledger is **append-only**; the wallet balance is derived and cached. Treat it like accounting.

**Invariants (MUST always hold):** (1) balance never negative; (2) balance = sum of applied (`committed` + active `hold`) deltas; (3) no transaction applied twice; (4) no usage counter exceeds its cap.

**Authorize-and-consume order for any gated AI action:**

1. Client calls the endpoint with an **idempotency key** (API-03).
2. Backend calls the **Entitlement service** (§9.8). In one transaction with the relevant row locked (`SELECT … FOR UPDATE` or optimistic `version`):
   - **If an active Pass/B2B grant covers this action and the user is within fair-use:** increment the `UsageCounter`; **no credit debit**.
   - **Else if credits suffice:** insert a `hold` credit transaction (`delta = −cost`), decrement balance.
   - **Else:** reject with an upsell (buy Pass / credits).
   - If the idempotency key already exists, return the prior result (no double-apply).
3. Run the AI job.
4. **On success:** commit the hold (or leave the counter incremented).
5. **On failure/timeout:** refund the hold (or decrement the counter back) — the user is not charged for failed work (FR-CRED-03).

**Purchase flow (idempotent grant):** Stripe webhook → in one transaction, insert `CreditTransaction`/`PlanGrant` keyed on `idempotency_key = stripe_event_id` (unique constraint makes a duplicate webhook a no-op) → update wallet/entitlement → commit.

**Affiliate reconciliation:** an outbound click writes an `AffiliateReferral` (unique `click_id`); the network's signed **postback** (API-09) later marks it `converted` with a payout — used for revenue reporting (§17.8), never for entitlement.

**Concurrency:** all balance and counter mutations go through this one locked path — never mutate `balance` or `count` ad hoc. This prevents double-spend and cap-bypass under simultaneous requests.

---

# 12. Privacy, Data Lifecycle, and Compliance

Resumes are dense PII; treated accordingly.

## 12.1 Data categories

| Category | Examples | Sensitivity |
|---|---|---|
| Account | Email, auth identity | Medium |
| Profile / resume content | Name, contacts, employment, education | **High (PII)** |
| Uploaded files | Original resumes, JDs | **High (PII)** |
| Payment | Handled by Stripe; we store tokens/refs only | High (out of our scope) |
| Derived AI output | Resumes, letters, interview/skill outputs | High |
| Job-match + affiliate click data | Listing interactions, outbound clicks | Medium |
| Telemetry | Usage events (PII-scrubbed) | Low–Medium |
| Security logs | Audit log | Medium |

## 12.2 Data flow to third parties (the map that makes the privacy claim real)

- Raw uploaded files parsed **on first-party infrastructure** (AI-PARSE-02); raw files not shipped to LLMs.
- Generation sends the **minimum necessary** structured content to the LLM under a **no-training, zero/short-retention** DPA.
- Affiliate networks receive only the **attribution data necessary** for a click (e.g., an anonymized click ID) — not resume content; disclosed to the user (NFR-PRIV-07).
- Job partners receive query parameters (e.g., role/location), not the user's PII, unless a partner apply flow explicitly requires it with consent.

## 12.3 Retention and deletion

| Data | Retention (default; confirm in D2 legal review) |
|---|---|
| Active profile/resume data | Until user deletes or account closes |
| Uploaded source files | Purge after successful parse + short grace window |
| Exports | User-managed; purgeable |
| Interview/skill outputs | With account; deletable |
| Affiliate referral records | As required for reconciliation, then minimized |
| Telemetry | Rolling 12–24 months |
| Security/audit logs | Longer per policy/regulation |

- **PRIV-LC-01 (MUST):** Self-service data **export** + **deletion** (FR-AUTH-08), fulfilled within statutory windows.
- **PRIV-LC-02 (MUST):** Deletion cascades to derived data, exports, and (per policy timing) backups.
- **PRIV-LC-03 (MUST):** Consent + transparency: privacy policy, cookie consent, AI-content disclosure, **affiliate disclosure** (FTC-aligned, §17.9).
- **PRIV-LC-04 (SHOULD):** Configurable data residency if EU is chosen (D2).

## 12.4 Compliance posture

- GDPR + CCPA/CPRA baseline.
- PCI-DSS minimized via Stripe (no card data stored).
- **Auto-renewal law:** the time-boxed Pass avoids negative-option/auto-renew exposure by design (§17.9); if any auto-renew is ever added, state ARLs and the pending FTC negative-option rulemaking apply.
- **FTC affiliate disclosure:** course/job/headshot affiliate links MUST be disclosed.
- **LinkedIn ToS:** the LinkedIn Optimizer (§6.14) uses only user-provided input (paste or the user's own PDF export) — no scraping, no automated posting (§18-R18). Headshot images are processed by the third-party API under its terms and are not retained beyond what the feature needs.
- **Job data:** sourced only from licensed aggregator APIs and ATS public feeds (§6.13); no scraping of job portals and no scrape-and-resell vendors (§18-R14/R20); DPDP-aware handling of any personal data present in listings.
- SOC 2 is a likely later B2B requirement; controls here (audit logs, least privilege, encryption, change management) shorten that path but SOC 2 itself is out of MVP scope.

---

# 13. DevOps, CI/CD, Environments, and Observability Ops

## 13.1 Environments
- **DEVOPS-01 (MUST):** `dev`, `staging`, `prod` with identical IaC, differing in scale/secrets.
- **DEVOPS-02 (MUST):** Staging uses no real PII.
- **DEVOPS-03 (MUST):** Prod isolated; prod credentials unusable from lower environments.

## 13.2 CI/CD
- **DEVOPS-04 (MUST):** Every change runs build, lint, unit + integration tests, dependency/container/secret scans before merge.
- **DEVOPS-05 (MUST):** Infra is Terraform, applied through the pipeline.
- **DEVOPS-06 (MUST):** Trunk-based; deploys produce immutable, versioned artifacts.
- **DEVOPS-07 (MUST):** Fast automated rollback.
- **DEVOPS-08 (SHOULD):** Canary or blue-green for the backend.
- **DEVOPS-09 (MUST):** Versioned, backward-compatible DB migrations with tested rollback.
- **DEVOPS-10 (MUST, Phase 4):** Job-sync runs as a **scheduled job** with monitoring for partner-API failures and staleness.

## 13.3 Observability ops (targets in §8.7)
- **OBS-OP-01 (MUST):** OpenTelemetry across client → API → workers → DB, correlated by trace ID (surfaced in errors).
- **OBS-OP-02 (MUST):** Centralized, structured, PII-scrubbed logs.
- **OBS-OP-03 (MUST):** Dashboards: availability, latency percentiles, error rates, queue depth, **AI cost + per-feature margin**, **entitlement/fair-use usage**, credit flow, **funnel + monetization metrics** (§17.8).
- **OBS-OP-04 (MUST):** SLO-based alerting; **cost/margin + free-tier-COGS anomaly alerts** page on-call.
- **OBS-OP-05 (SHOULD):** Synthetic monitoring of login, generate, pay.

## 13.4 Incident and reliability
- **SRE-01 (MUST):** Severity levels, on-call, incident runbook.
- **SRE-02 (MUST):** Blameless post-incident reviews with tracked actions.
- **SRE-03 (SHOULD):** Error budgets from §8.3 SLOs gate risky changes.

---

# 14. Infrastructure and Cloud Services

Reference cloud **AWS** (A1); GCP equivalents noted; architecture identical.

| Concern | AWS (reference) | GCP equivalent | Requirement |
|---|---|---|---|
| Compute (services/workers) | ECS Fargate / EKS | Cloud Run / GKE | INFRA-01 (MUST): containerized, autoscaled |
| Primary DB | RDS/Aurora PostgreSQL (multi-AZ + RR) | Cloud SQL / AlloyDB | INFRA-02 (MUST): managed, multi-AZ, PITR |
| Cache | ElastiCache (Redis) | Memorystore | INFRA-03 (MUST): sessions, entitlements, rate-limit, hot reads |
| Object storage | S3 | Cloud Storage | INFRA-04 (MUST): files/exports, presigned URLs |
| Queue | SQS (+ EventBridge) | Pub/Sub | INFRA-05 (MUST): AI/export/parse/job-sync jobs |
| Scheduler (Phase 4) | EventBridge Scheduler | Cloud Scheduler | INFRA-06 (MUST): job-sync cadence |
| CDN | CloudFront | Cloud CDN | INFRA-07 (MUST): static + edge caching |
| WAF | AWS WAF | Cloud Armor | INFRA-08 (MUST): public edge |
| Secrets | Secrets Manager | Secret Manager | INFRA-09 (MUST): runtime injection, rotation |
| Identity (users) | Cognito/Auth0/Clerk | Identity Platform | INFRA-10 (MUST): OIDC; SAML (Phase 4) |
| Search (optional, Phase 4) | OpenSearch or Postgres FTS | — | INFRA-11 (SHOULD): job-listing search at volume |
| Observability | CloudWatch + OTel + Sentry (or Datadog) | Cloud Ops + Sentry | INFRA-12 (MUST): metrics/logs/traces |
| IaC | Terraform | Terraform | INFRA-13 (MUST): all infra as code |

- **INFRA-14 (MUST):** ≥ 2 AZs (NFR-AVAIL-03).
- **INFRA-15 (SHOULD):** Single region for MVP (US). Multi-region deferred (the "planet-scale" option you correctly did not pick); not precluded later.
- **INFRA-16 (MUST):** Autoscaling sized to NFR-SCALE with headroom; load-tested (§15).

---

# 15. Testing and Quality Strategy

Testing proves the NFR numbers and protects the money paths.

| Layer | Scope | Requirement |
|---|---|---|
| Unit | Logic, especially ledger + **entitlements** + anti-fabrication | TEST-01 (MUST): high coverage on auth, credits, entitlements, AI-debit |
| Integration | API + DB + cache + queue | TEST-02 (MUST): each endpoint incl. authorization + entitlement (no IDOR, no paywall bypass) |
| Contract | OpenAPI conformance | TEST-03 (MUST): clients test against the contract |
| End-to-end | sign-up → generate → hit free cap → buy Pass/credits → export | TEST-04 (MUST): web (Playwright) + mobile (Detox/integration) |
| Load / performance | NFR-PERF + NFR-SCALE at 100K profile | TEST-05 (MUST): k6; assert p95/p99 + 200 req/s burst |
| Security | SAST, DAST, dependency/container scans, pen test | TEST-06 (MUST): block on criticals; pen test pre-GA |
| AI evaluation | Golden-set quality + safety (injection, fabrication) per flow | TEST-07 (MUST): on every prompt/model change |
| Accessibility | WCAG 2.2 AA automated + manual screen-reader | TEST-08 (MUST): on core flows |
| Chaos / failover | LLM outage → degradation + refund; partner-API outage → cached listings | TEST-09 (SHOULD): verify NFR-AVAIL-02/07/08 |

Named must-pass tests:

- **TEST-10 (MUST):** A **failed AI generation refunds credits** / does not increment the counter, and never charges the user.
- **TEST-11 (MUST):** A **prompt-injection payload inside a JD** does not alter behavior (AI-GUARD-01).
- **TEST-12 (MUST):** **Concurrent spends cannot drive a wallet negative** (§11.3 double-spend).
- **TEST-13 (MUST):** **Concurrent gated actions cannot exceed a free/fair-use cap** (§9.8 counter atomicity).
- **TEST-14 (MUST):** An **expired Pass re-locks** entitlements immediately (SEC-ENT-04).
- **TEST-15 (MUST):** **Affiliate attribution** — click → signed postback → reconciled conversion, and a spoofed/unsigned postback is rejected (API-09).
- **TEST-16 (SHOULD):** **Stale/dead job listings** are detected and hidden (FR-JOB-04).
- **TEST-17 (MUST):** The **resume/LinkedIn consistency check** flags planted title/date/gap mismatches, and LinkedIn ingestion accepts only user-provided input — no scraping code path exists (§6.14, FR-LI-02/04).
- **TEST-18 (SHOULD):** Job ingestion pulls only from sanctioned sources (aggregator API + ATS endpoints), and a cross-provider **dedup** test collapses the same role from two sources into one canonical listing (FR-JOB-08).

---

# 16. Release Roadmap and Phasing

Phases are **sequenced, not dated** (A6). Each has an exit gate; do not start the next until the gate is met. The ordering ships a revenue-capable slice early and defers the heaviest scope. The six features map to phases so that **no phase tries to build everything.**

## Phase 0 — Foundations
Cloud + IaC, CI/CD, environments, managed auth, DB schema, **entitlement/plan engine + credit-ledger skeleton**, AI Gateway scaffold (one provider), design system, observability + **product-analytics event pipeline** (§17.8).
**Exit:** user can sign up, log in, and see plan state + credit balance; entitlement checks live; pipelines green; security scanning on.

## Phase 1 — MVP (Web) · Features 1–4 + monetization live
Profile intake (manual + upload/parse), **resume generation (F1)**, **JD tailoring + ATS score (F2)**, **scoring/critique (F3)**, **cover letters + LinkedIn (F4)**, templates, PDF/DOCX export.
**Monetization:** free-tier caps enforced by the entitlement engine (§17.2), **Job Search Pass + credit packs** via Stripe, reserve/commit/refund, fair-use metering.
**Exit:** web user completes profile → tailor → export, paying via Pass or credits; free wall + Pass + credits working; failed generations refund (TEST-10); NFR-PERF/SEC baselines; injection + double-spend + cap tests pass (TEST-11/12/13); pen test scheduled.

## Phase 2 — Mobile + first LTV extension · Feature 5
Launch **iOS + Android** (cross-platform) at core parity; **Interview Prep (F5)** as the first paid career-toolkit feature; add a **second LLM provider + automatic failover**.
**Monetization:** Pass value deepens (prep included); resolve mobile purchase channel (D8, web-first where possible).
**Exit:** apps in stores; interview prep live in Pass + credits; vendor failover tested (TEST-09); expired-Pass re-lock tested (TEST-14).

## Phase 3 — Deepen toolkit + hardening · Feature 6 + mock
**Skill-Gap Analysis + Upskilling (F6)** with **affiliate course links**; **Mock Interview** (narrow, shares the interview session model, FR-MOCK-02); **LinkedIn Optimizer** (§6.14 — audit as free hook; grounded rewrite + resume/LinkedIn consistency + recruiter-keyword + outreach in the Pass; affiliate headshot); accessibility audit (WCAG 2.2 AA); **load test to the 100K profile**; caching + cost optimization; SOC-2-readiness controls; optional self-hosted-model spike (§7.6).
**Monetization:** affiliate course revenue live + disclosed (TEST-15); per-feature margin dashboard.
**Exit:** all AI career features live; NFR-SCALE validated by load test; pen-test findings remediated → **General Availability**.

## Phase 4 — Job discovery + B2B · partner/affiliate + durable revenue
**Job Matches & Apply Links** via **Adzuna's API (India) + ATS public endpoints** (Greenhouse/Lever/etc.), de-duplicated and freshness-checked (engagement + apply-referral affiliate; legal-reviewed, **no scraping**); **B2B/B2B2C** track — org accounts, SSO/SAML, seat provisioning, usage reporting (career centers, bootcamps, outplacement).
**Monetization:** apply-referral affiliate; **B2B contracts** (the durable, non-churning ARR).
**Exit:** job matches live (partner-based, stale-listing handling, TEST-16); first B2B pilot signed.

**Advice:** if timeline slips, cut Phase 3–4 **breadth** (mock, job discovery, self-host spike) before cutting Phase 1–2 **quality gates**. Shipping an insecure or margin-negative product faster is not faster.

---

# 17. Monetization, Pricing, and Unit Economics

Because monetization is credit/Pass-based (not open-ended subscription), **margin is per-action** and the **free tier is a cost center that must be capped**. This section is the plan and the guardrails. Numeric prices are **illustrative placeholders** — set them from live LLM/Stripe pricing and early conversion data (D5/D6).

## 17.1 Model overview

A **blended** model, deliberately not an open-ended subscription:

1. **Free wedge (capped)** — acquires users; gives one genuinely good, ATS-optimized resume; hits a wall exactly when the user enters active-hunt mode.
2. **Job Search Pass (time-boxed)** — the **primary revenue**; unlimited-within-fair-use access to the campaign + toolkit for a defined window; no auto-renew trap.
3. **Credit packs** — casual/one-and-done users and Pass overflow.
4. **Affiliate** — course referrals (skill-gap) and apply referrals (job matches); revenue that offsets COGS.
5. **B2B / B2B2C** — the durable, non-churning revenue (Phase 4).

Why not open-ended monthly: job hunting is episodic (~6 weeks per stint), so monthly subscriptions churn hard and push companies toward dark-pattern trials. A time-boxed Pass matches the user's mental model, front-loads cash, and sidesteps auto-renewal law (§17.9).

## 17.2 Tiers, caps, and entitlements

Caps are enforced by the entitlement engine (§6.8). **Cap the expensive AI actions, not cheap templates.** Default values are proposals (D6).

| Capability | Free (wedge) | Job Search Pass | Credit packs |
|---|---|---|---|
| AI resume generation / rewrite | **3 total** | Unlimited* | 1 credit each |
| ATS score | **1** (the hook) | Unlimited | 1 credit each |
| JD tailoring | Locked (preview diff) | Unlimited* | 1 credit each |
| Cover letters | **1** | Unlimited* | 1 credit each |
| Templates | 2–3 | All | All |
| Clean export (PDF/DOCX) | **1**, or watermarked | Unlimited, no watermark | Per export |
| Interview prep (F5) | Locked | Included* | Buyable |
| Skill-gap + course recs (F6) | Preview only | Included | Buyable |
| Mock interview | Locked | Included* (fair-use N) | Buyable |
| LinkedIn audit + score | **Free hook** | Included | — |
| LinkedIn rewrite + consistency check | Locked (preview) | Included* | Buyable |
| LinkedIn outreach + content starter | Locked | Included* (fair-use) | Buyable |
| AI headshot | — | Via affiliate partner | Via affiliate partner |
| Job matches (Phase 4) | Teaser (few) | Full + apply links | — |

\*"Unlimited" = generous **fair-use ceilings** (e.g., soft cap ~50 tailorings/mo — most users do < 20), throttled/upsold beyond, to protect margin. Unlimited-anything against an LLM bill is a margin hole.

**Value ladder:** free = *one good resume* (which ChatGPT gives away anyway, so charging for it fails); Pass = *the whole campaign + toolkit* (which a chatbot-in-a-textbox is painful for). The wall sits precisely at that boundary.

## 17.3 Job Search Pass mechanics

- Time-boxed grant via `PlanGrant` with `starts_at`/`ends_at`; entitlement enforced by server-time comparison on every check (SEC-ENT-04).
- Illustrative price/duration (D5): **$29 / 1 month** or **$59 / 3 months** (the longer Pass is better value and front-loads cash). Anchored between Resume.io's quarterly and Rezi's monthly.
- **No silent auto-renew.** Optional, clearly-consented **expiry reminder** email (FR-CRED-07). Re-purchase is a deliberate action.
- Fair-use ceilings apply (§17.2); exceeding offers a credit top-up rather than a hard stop mid-hunt.

## 17.4 Credit packs and ledger interaction

- For non-Pass users and overflow. Illustrative packs (D5): **$5 / $12 / $25**; 1 credit ≈ 1 AI action (mapping is config, AI-COST-03).
- **Minimum pack size matters:** Stripe's ~**2.9% + $0.30** fixed fee destroys tiny purchases — a $1 pack loses ~33% to fees vs ~4% on $20. No sub-$5 packs.
- Credits use the reserve→commit→refund ledger (§11.3); Pass-covered actions increment counters instead of debiting.

## 17.5 Affiliate revenue

- **Course affiliate (skill-gap, F6):** recommended upskilling courses link out via affiliate programs (e.g., major course marketplaces); conversions tracked via `AffiliateReferral` + signed postback (API-09, §11.3). Revenue offsets AI COGS. Recommendations MUST be relevant, not ad injection (FR-SKILL-04), and disclosed (§17.9).
- **Apply-referral (job matches, Phase 4):** where a partner pays for applications/clicks, apply links are affiliate-tracked. This is how job discovery monetizes — **not** a paywall on listings (listings are free everywhere).
- **AI headshot (LinkedIn Optimizer, Phase 3):** professional-headshot generation via a third-party image API as revenue-share — we integrate and disclose, we don't build the ML pipeline (§6.14, FR-LI-10). Mirrors the course-affiliate pattern.
- Treat affiliate as **upside, not the foundation** — it depends on third-party programs and their terms (§18-R15).

## 17.6 B2B / B2B2C

- Career centers, bootcamps, outplacement/career-transition firms buy seats for cohorts — **budgeted, recurring, low-churn**, unlike individuals.
- Delivery: org accounts, SSO/SAML, seat provisioning, admin console, usage reporting (Phase 4; FR-AUTH-09, FR-ADMIN-04).
- Pricing is sales-led (per-seat annual or site license); validate via pilots. This is where **durable ARR** you can raise on actually comes from; consumer is the wedge and the brand.

## 17.7 Unit economics

```
AI cost per action = (input_tokens ÷ 1e6 × input_price)
                   + (output_tokens ÷ 1e6 × output_price)
                   × internal_calls_multiplier   // validation, critique, retries
```

Illustrative (placeholder) JD-tailoring action: ~4,000 in + ~1,500 out tokens; at ~$2.50/1M in, $10/1M out → raw ≈ $0.025; with a 2–4× internal multiplier → **effective ≈ $0.05–0.10 per action**. Interview/mock sessions are multi-turn and cost more — meter them (AI-COST-01) and consider a higher credit cost or fair-use ceiling.

**Pricing guardrails:**

- **ECON-01 (MUST):** Revenue per credit/Pass-action **>** marginal AI cost + allocated infra + payment-fee share + margin.
- **ECON-02 (MUST):** Meter **actual** cost per action; compute **per-feature margin** on the dashboard (OBS-OP-03).
- **ECON-03 (MUST):** Feature→credit and feature→entitlement mappings are **config, not code** (AI-COST-03) — adapt to model-price changes without a deploy.
- **ECON-04 (MUST):** **Free-tier COGS is bounded** by hard caps (FR-ENT-03); alert on free-tier burn (OBS-OP-04). This is the difference between a wedge and a money pit.
- **ECON-05 (MUST):** **Cost/margin anomaly alerts** page on-call (runaway bill = incident).
- **ECON-06 (SHOULD):** Cache repeated inputs + route cheaper models where quality allows (AI-COST-04).
- **ECON-07 (NOTE):** If mobile in-app purchase is required (MOBILE-03/D8), add the **15–30% store fee** to ECON-01 for mobile-originated sales — it materially changes the math; prefer web purchase where policy allows.

## 17.8 Metrics to instrument (retention is structurally low — win on funnel + CAC + B2B)

Instrument from Phase 0 via the analytics pipeline: **activation** (created a resume), **free→paid conversion**, **ARPPU**, **Pass repeat-purchase/renewal rate**, **credit-pack repurchase**, **refund + chargeback rate**, **cost-per-AI-action margin (per feature)**, **CAC:LTV by channel** (SEO/organic is the cheap channel here), **affiliate revenue per active user**, and **B2B pipeline/expansion**. North star candidates: paid conversions and B2B ARR — because individual retention will always be episodic.

## 17.9 Compliance and anti-dark-pattern stance

- **No forgetting-to-cancel tax.** The Pass is time-boxed; there is **no silent auto-renew** (FR-CRED-07). This is a deliberate choice against the category norm (competitors run $1.95→$25.95/4-week traps) and is both an ethics and a durability decision in a trust-driven category.
- If any auto-renew is ever introduced, it MUST comply with state auto-renewal laws and the pending FTC negative-option rulemaking (clear disclosure, easy cancel, consent).
- **Affiliate links MUST be disclosed** (FTC endorsement guidance).
- **Paywall clarity** (NFR-UX-08): caps, Pass terms, and credit costs shown plainly before purchase.

---

# 18. Risks and Mitigations

| # | Risk | Likelihood × Impact | Mitigation |
|---|---|---|---|
| R1 | **Scope**: six features × three platforms | High × High | Phased roadmap (§16); web-first; one provider first; toolkit deferred |
| R2 | **Negative margin**: AI cost > price | Med × High | Metering + per-feature margin dashboard + config pricing + alerts (§17.7) |
| R3 | **LLM latency/outage** degrades UX | High × Med | Async + streaming, ≥2 providers with failover, core app stays up without AI |
| R4 | **Prompt injection** via JD/file | Med × High | Guardrails (§7.5), data/instruction separation, tests (TEST-11) |
| R5 | **PII breach / non-compliance** | Low × Very High | §9.7 security, local parsing, zero-retention DPA, DSR, pen test |
| R6 | **Fabricated credentials** in output | Med × High | Grounding (FR-GEN-02), anti-fabrication (AI-GUARD-03), user review |
| R7 | **Over-promising ATS "beat the filter"** | Med × High (legal/brand) | Guidance not guarantee; conservative copy; legal review (D7) |
| R8 | **MVP-vs-hybrid complexity** | Med × Med | §5.2: library parsing, no GPU serving for MVP |
| R9 | **App-store IAP fees/policy** on credits/Passes | Med × High | Verify policy early (MOBILE-03/D8); model both channels (ECON-07) |
| R10 | **Vendor lock-in** (cloud or LLM) | Low × Med | AI Gateway abstraction, Terraform, portable services |
| R11 | **Chargebacks / credit abuse** | Med × Med | Email verification before paid actions, rate limits, anomaly detection |
| R12 | **Single-region outage** | Low × High | Multi-AZ now; multi-region as a later lever |
| **R13** | **Free-tier COGS**: unbounded free AI burns the LLM budget | **High × High** | **Hard caps enforced server-side (FR-ENT-03); free-burn alerts (ECON-04)** |
| **R14** | **Job-data legal/ToS**: scraping violates terms, litigation risk | Med × High | **Licensed partner APIs only (A7); no scraping; legal review; Phase 4** |
| **R15** | **Affiliate dependency/regulation** | Med × Med | Treat as upside not foundation; diversify; FTC disclosure (§17.9) |
| **R16** | **Entitlement/cap bypass or race** | Low × High | Atomic authorize-and-consume (§9.8); tests TEST-13/14 |
| **R17** | **Low consumer retention** (episodic need) | High × Med | Time-boxed Pass framing; toolkit for LTV; **B2B for durable ARR** |
| **R18** | **LinkedIn ToS**: scraping or auto-posting a profile risks user/platform bans | Med × High | **No scraping/automation; user paste or LinkedIn PDF export only; no auto-posting (§6.14, FR-LI-02)** |
| **R19** | **Personal-brand/content scope creep** (out-Taplio-ing Taplio) | Med × Med | Content is a "starter," not a growth suite; lean on the owned-data differentiator, not feature parity |
| **R20** | **Job-data legal/dependency**: scraping portals, buying scrape-and-resell data, or over-relying on one aggregator | Med × High | Sanctioned sources only (Adzuna + ATS feeds); no scrape-and-resell; one swappable ingestion interface (§6.13); DPDP-aware |

---

# 19. Open Decisions and Acceptance

## 19.1 Decisions needed (from §5.4)
D1 brand · D2 markets/residency · D3 LLM vendor + DPA · D4 confirm cross-platform · D5 Pass/pack prices + duration · D6 free-tier cap values · D7 ATS + affiliate-disclosure legal review · D8 mobile purchase channel · D9 job-data partner + B2B timing. **Highest-leverage first: D2, D3, D6, and the §5.2 hybrid/phasing resolution.**

## 19.2 Definition of Done (traceability)
A capability is "done" only when: its functional requirements pass automated tests; relevant NFR targets (§8) are demonstrated (load test for perf/scale; scan + pen test for security; axe + manual for accessibility); guardrail, ledger, and **entitlement** tests (TEST-10–14) pass; affiliate/job tests (TEST-15/16) pass where applicable; and observability shows the feature's metrics **and per-feature margin**. NFR IDs map 1:1 to acceptance tests, so "extremely secure / highly available / snappy" are checkboxes, not opinions.

## 19.3 Immediate next steps
1. Sign off / correct §5 assumptions (esp. §5.2 phasing, D2/D3/D6/D8).
2. Approve the phased roadmap and Phase 0/1 scope.
3. Stand up Phase 0 foundations — including the **entitlement engine + ledger** and the **analytics event pipeline** — before any paid feature.

---

# Appendix A — Glossary

| Term | Meaning |
|---|---|
| ATS | Applicant Tracking System — software employers use to filter/parse resumes |
| PII | Personally Identifiable Information |
| DPA | Data Processing Agreement (with a vendor) |
| RPO / RTO | Recovery Point / Time Objective — max data loss / downtime |
| SSE | Server-Sent Events — one-way server→client streaming |
| IdP | Identity Provider |
| SSO / SAML | Single Sign-On / an enterprise federation standard (B2B) |
| IaC | Infrastructure as Code (Terraform) |
| SLO | Service Level Objective |
| IDOR | Insecure Direct Object Reference — reading another user's data by guessing IDs |
| INP / LCP / TTI | Interaction to Next Paint / Largest Contentful Paint / Time to Interactive |
| JSONB | PostgreSQL binary JSON column |
| WAF | Web Application Firewall |
| PCI-DSS | Payment Card Industry Data Security Standard |
| DSR | Data Subject Request (export/deletion) |
| Entitlement | Server-side right to perform an action, from plan + usage counters |
| Fair-use ceiling | A soft cap on "unlimited" Pass actions to protect margin |
| Grounding | Constraining AI output to user-provided facts (anti-fabrication) |
| ARPPU | Average Revenue Per Paying User |
| CAC / LTV | Customer Acquisition Cost / Lifetime Value |
| Postback | Server-to-server callback confirming an affiliate conversion |
| COGS | Cost of Goods Sold (here, the AI/inference bill) |

---

# Appendix B — Technology Stack and Build Notes

Concrete, development-ready choices. All are recommendations (change with justification); the architecture (§9) holds regardless.

## B.1 Stack summary

| Layer | Recommendation | Notes |
|---|---|---|
| Web | React + Next.js + TypeScript | SSR for SEO; SPA for app |
| Mobile | React Native (Expo) *or* Flutter (D4) | One cross-platform codebase (§10.2) |
| Backend API | TypeScript (NestJS) *or* Go/Python | TS recommended to share domain types with web/RN; language-agnostic otherwise |
| AI Gateway | First-party service wrapping ≥2 LLM providers | Streaming, metering, guardrails, prompt-version store |
| Parsing | Self-hosted OSS (PDF/DOCX extract + NER) | Local; keeps raw PII first-party (AI-PARSE-02) |
| Primary DB | PostgreSQL (managed, multi-AZ + read replica) | Relational; transactional ledger + entitlements |
| Cache | Redis | Sessions, entitlements, rate-limit, hot reads |
| Queue | SQS / Pub/Sub | AI, export, parse, job-sync |
| Object storage | S3 / GCS | Uploads, exports; presigned URLs |
| Search (Phase 4) | Postgres FTS → OpenSearch at volume | Job-listing search |
| Auth | Managed IdP (Cognito/Auth0/Clerk) | OIDC; SAML for B2B |
| Payments | Stripe | Credits + Passes; webhooks; PCI offloaded |
| IaC / CI-CD | Terraform / GitHub Actions | Trunk-based; immutable artifacts |
| Observability | OpenTelemetry + Sentry + CloudWatch/Datadog | Metrics/logs/traces + product analytics |

## B.2 Suggested repository structure (monorepo)

```
/apps
  /web            → Next.js client
  /mobile         → React Native (Expo) client
/services
  /api            → core API (accounts, profile, resumes, entitlements, credits)
  /ai-gateway     → provider adapters, prompts, guardrails, metering
  /workers        → export render, resume/JD parse, job-sync (Phase 4)
/packages
  /shared-types   → API/domain types shared across web, mobile, api
  /ui             → shared design-system tokens/components
/infra
  /terraform      → all cloud resources
```

## B.3 Key external dependencies to provision

LLM provider accounts (≥2) with zero-retention DPA · Stripe account + webhooks · managed IdP · email + push providers · course-affiliate program(s) (Phase 3) · job-data: Adzuna API + ATS public endpoints — Greenhouse/Lever/Ashby/SmartRecruiters/Workday (Phase 4) · error-tracking + observability vendor.

## B.4 Core config / secrets (in secrets manager, never in code)

Database URL, Redis URL, object-storage keys, LLM provider API keys, Stripe secret + webhook signing secret, IdP client secrets, affiliate network keys + postback signing secrets, job-partner API keys, push credentials (APNs/FCM), JWT signing keys.

## B.5 Core analytics events (instrument from Phase 0, §17.8)

`signup`, `profile_created`, `resume_generated`, `ats_scored`, `tailoring_completed`, `export_downloaded`, `cap_hit` (which cap), `paywall_viewed`, `pass_purchased`, `credits_purchased`, `credit_spent` (feature, cost), `generation_failed_refunded`, `interview_session_started`, `skillgap_viewed`, `affiliate_click` / `affiliate_converted`, `job_match_viewed` / `apply_clicked`. Each carries user + timestamp + feature context for the funnel and margin dashboards.

---

*End of document (v0.2). Built from the four confirmed decisions in §5.1 and the blended-monetization direction agreed in review; the six features are phased in §16, and the free tier is hard-capped by the entitlement engine to bound cost of goods. Treat §5 assumptions and §5.4 open decisions as the load-bearing items to confirm before build.*





