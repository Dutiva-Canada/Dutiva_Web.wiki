## Purpose
Dutiva (`dutiva.ca`) — AI-powered Canadian HR compliance SaaS for SMBs. Covers document generation, law monitoring, compliance scoring, support ticketing, and an AI advisor across Ontario, Québec, and Federal jurisdictions.

## Key Technologies
TypeScript, React 19, Vite, Supabase (Postgres, Edge Functions, Auth, RLS), Deno, DeepSeek LLM, Stripe, Resend, Cloudflare Turnstile, Playwright, Vitest, GitHub Actions, DigitalOcean (ClamAV scanner), Vercel

## Top-Level Structure
- `src/features/app/` — workspace modules (advisor, documents, employees, cases, compliance, flows, analytics, auth, shell)
- `src/features/marketing/` — landing page, beta signup, public sections
- `src/i18n/` — bilingual EN/FR message dictionaries and context
- `supabase/functions/` — Deno edge functions (advisor-chat, webhooks, cron workers)
- `supabase/migrations/` — 74+ SQL migrations (schema, RLS, triggers, cron)
- `supabase/schema.sql` — full DB dump (124 tables, 218 RLS policies)
- `scripts/` — CI checks (migration drift, RLS regression, canonical facts)
- `docs/` — TODO index, architecture docs, runbooks, audits
- `src/data/` — demo fixture data
- `.github/workflows/ci.yml` — three-job CI pipeline

## Key Concepts
- **Workspace mode** — `demo` (fixtures) vs `production` (Supabase-backed), per-user toggle
- **ModeGate / gated()** — route wrapper; shows empty state for ungated views in production
- **Advisor** — AI chat using DeepSeek + RAG corpus (`advisor_guidance_chunks`)
- **Safety backstop** — deterministic client-side gate; crisis intercept, figure cross-check
- **Four Ring Framework** — product architecture organizing features into four rings
- **Compliance score** — formula v3: tasks, documents, findings, obligations; critical ceiling at 69
- **Law monitor** — nightly cron sweeping 19 pages across 14 jurisdictions
- **Canonical facts** — `CANONICAL_FACTS.md` with CI drift guard enforcing doc↔code parity
- **Beta cohort** — first 15 signups; enforced in DB, edge function, and constant
- **Doclib** — document library with template engine and embedded e-signature
- **Guided flows** — interactive decision trees / scored assessments for HR processes
- **`is_admin()`** — `@dutiva.ca` email domain check gating all admin RPCs
- **Bi** — bilingual string type `{ en, fr }` used throughout i18n
- **Configured-or-inert** — features ship dormant, activate only when secrets are set
- **Outbox pattern** — `support_notifications` table drained by `support-notify` worker