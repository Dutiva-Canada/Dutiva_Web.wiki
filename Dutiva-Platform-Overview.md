{
  "repo_notes": [
    {
      "content": ""
    }
  ],
  "pages": [
    {
      "title": "Dutiva Platform Overview",
      "purpose": "High-level introduction to Dutiva — a bilingual Canadian HR compliance SaaS product. Covers the product mission, tech stack (React 19 + Vite + Supabase + Vercel), two-surface architecture (marketing + workspace), the Four Ring Framework, and operational state (beta, 15-seat cohort). Links to child pages for architecture and getting started.",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Getting Started & Environment Setup",
      "purpose": "Developer onboarding: cloning, npm scripts, environment variables (.env.example), Supabase project setup, Vercel deployment config, the 'configured or inert' design pattern where features activate only when secrets are set. Covers package.json scripts, vite.config.ts, vercel.json, and the graceful degradation pattern (supabaseClient returns null when unconfigured).",
      "parent": "Dutiva Platform Overview",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Conventions & Canonical Facts",
      "purpose": "The CONVENTIONS.md engineering standards: surface scopes, CSS custom properties, i18n patterns, routing conventions, phased rollout strategy. The CANONICAL_FACTS.md governance model — how CI drift guards enforce agreement between documentation and code. The canonicalFacts.test.ts and check-canonical-facts.mjs bidirectional checks.",
      "parent": "Dutiva Platform Overview",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Core Application Architecture",
      "purpose": "Overview of the React application shell, provider hierarchy, routing system, and workspace mode system. Links to child pages for detailed coverage of authentication, workspace mode, app shell, and the provider stack.",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Routing & Code Splitting",
      "purpose": "The two-surface route architecture: public marketing routes (bilingual, prerendered) vs app workspace routes (client-rendered, noindex). The route table in appViews.tsx, lazy loading strategy, React.lazy() patterns, gated() wrapper and ModeGate for demo vs production views, nested layouts (PlanningLayout, SettingsLayout, DocumentsLayout), and legacy path redirects.",
      "parent": "Core Application Architecture",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Authentication System",
      "purpose": "The passwordless magic-link auth flow built on Supabase OTP. AuthProvider, useAuth() hook, AuthStatus lifecycle (loading → signed-out → sent-link → signed-in), AuthConfirm click-gate for scanner-proof token exchange, 6-digit code fallback path, workspace membership authorization via current_user_is_workspace_member() RPC, RequireAdminSession gate, beta cohort admission logic.",
      "parent": "Core Application Architecture",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Workspace Mode & Provider Stack",
      "purpose": "The demo vs production workspace mode system. WorkspaceModeProvider resolution lifecycle, mode toggle persistence, organization provisioning via create_organization() RPC, productionApi.ts per-module data boundary pattern, ProductionEmptyState fallback, AppProviders composition (AuthProvider, WorkspaceModeProvider, DoclibProvider, SearchProvider, RailProvider, ToastsProvider, PlanProvider). The phased rollout strategy for ungating modules.",
      "parent": "Core Application Architecture",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "App Shell & Navigation",
      "purpose": "The AppShell layout, Sidebar system (expanded/compact/drawer modes), SidebarSearch (⌘K), SidebarCreateMenu, SidebarNavItem, collapsible SidebarSections with localStorage persistence, SidebarFooter with admin detection, Topbar, MobileNav, WorkspaceContextBanner, and navConfig (NAV_GROUPS, isNavActive). Production nav badges via useProductionNavBadges.",
      "parent": "Core Application Architecture",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "AI Advisor System",
      "purpose": "Overview of the AI Advisor — a chat-based HR compliance assistant with scripted demo mode and real AI mode. Links to child pages covering the chat interface, safety system, response contract, and grounding corpus.",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Advisor Chat Interface & Demo Flows",
      "purpose": "AdvisorView (route /app/advisor), ChatPane, ComplianceWorkspace sidebar, ThreadList, AdvisorHome. The two execution modes: scripted demo (light flows, scenarios, advisorScenarios) and real AI (chatApi.ts → advisor-chat edge function). AdvisorRail slide-over panel for case/employee detail views. Quick forms, tone cards, suggestion chips, province prompt, streaming text rendering.",
      "parent": "AI Advisor System",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Advisor Safety & Guardrails",
      "purpose": "The deterministic safety layer that runs before any model call. Crisis intercept (detectCrisisSignal with 9-8-8 Helpline resource), applySafetyBackstop (monotonic tightening), statutory figure detection (mentionsStatutoryFigure), jurisdiction gate (legal basis withheld when unknown), notice-figure cross-check (statutoryCrossCheck), safety telemetry (advisor-safety-event edge function). AI usage metering: claimAiUsage/finalizeAiUsage, burst/daily/token/platform ceilings, AdvisorUsageLimitError.",
      "parent": "AI Advisor System",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Advisor Edge Function & Response Contract",
      "purpose": "The advisor-chat Supabase edge function pipeline: JWT auth → parse request → resolve model route → load/create conversation → retrieve guidance chunks (match_advisor_guidance RPC) → claim usage → call upstream LLM (DeepSeek) → finalize usage → save conversation → build advisorResponse payload. The AdvisorResponse contract (Zod schema), response modes (hr/escalation/supportive), workspace state kinds, jurisdiction detection, notice schedule injection, ChatMarkdown rendering, ChatChart fenced blocks.",
      "parent": "AI Advisor System",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Document Management System",
      "purpose": "Overview of the HR Document Library (doclib), Document Studio, template engine, and e-signature workflow. Links to child pages for templates, generation, and signing.",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Template Catalogue & Engine",
      "purpose": "The template authoring system: 50+ bilingual templates organized by the Four Ring Framework (Ring 1 core HR through Ring 4 compensation). Template data model (DocumentTemplate, DocMeta, TemplateSection), the engine.ts resolution pipeline (resolveBlocks, computedTokens, answerLabels), jurisdiction-conditional clauses, wizard-driven generation flow (GenerateScreen), TemplateDetailScreen, TemplatesView (HR Library), and custom templates.",
      "parent": "Document Management System",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Document Studio, Signing & Export Protection",
      "purpose": "DoclibProvider and DoclibContext for state management. DocumentDetailScreen (status chips, role-gated actions, five tabs). E-signature workflow: SignatureModal → sendForSignature → envelope creation → SigningScreen → SignaturePad (draw/type) → applySignature. Export protection subsystem: authorizeExport orchestrator, fingerprint.ts (zero-width invisible tags, content SHA-256), watermark.ts (visible identity line), localAudit.ts (device-local velocity guard), server-side claim_export_slot, artifact builders (textPdf.ts raw PDF writer, wordDoc.ts Word HTML). DocStudio overlay.",
      "parent": "Document Management System",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Law Monitoring & Compliance",
      "purpose": "Overview of the law-change monitoring, compliance scoring, and guidance systems. Links to child pages for the law monitor, compliance analytics, and guided workflows.",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Law Change Monitor",
      "purpose": "The monitor-law-changes edge function: nightly cron sweeping 19 legislation pages across 14 Canadian jurisdictions. Four source strategies: HTML hash, Ontario e-Laws API, Québec CKAN datasets, Justice Canada XML. law_page_hashes state table, law_updates event log, event types (first_seen, change, redirect, broken). Content sanity checks, SSRF-guarded URL resolution, change summarization via HuggingFace. Cron lock pattern (acquire_cron_lock/release_cron_lock). Monitoring coverage model: supported jurisdictions (ON, QC, FED), GuidanceSourcesPanel, staleness detection (updatesAreStale). Law change notification digests (send-law-updates).",
      "parent": "Law Monitoring & Compliance",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Compliance Scoring & Analytics Dashboard",
      "purpose": "The compliance score formula (v3): four components (tasks, documents, findings, obligations), provenanced task scoping, severity-weighted findings, critical ceiling (69). aggregation.ts pure functions library. AnalyticsProductionView dashboard cards (score hero, attention queue, case aging, expiry buckets, headcount, turnover, leave). record-score-snapshots edge function (daily + month-close cron). Demo vs production data paths. Score drift test between client and server copies.",
      "parent": "Law Monitoring & Compliance",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Guided Workflows & Reference Guides",
      "purpose": "The FlowRunner engine: flowModel.ts (Flow, FlowStep union of choice/task/outcome/result, FlowBand), flowEngine.ts pure functions (startRun, advance, back, scoreRun, bandFor). Three flow shapes: checklists, decision trees, scored assessments. Flow data files under data/ (mentalHealthResponse, psychologicalSafety, dutyToAccommodate, leaveOfAbsence). Reference guides system under reference/data/ (parentalLeave, eapReferral, functionalLimitations). WorkflowsView catalogue. Document Studio handoff via TID references.",
      "parent": "Law Monitoring & Compliance",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Support System",
      "purpose": "Overview of the customer support subsystem: ticket lifecycle, operator tools, attachment scanning, call scheduling, Help Centre, and analytics. Links to child pages for architecture details.",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Support Architecture & Ticket Lifecycle",
      "purpose": "SUPPORT_ARCHITECTURE.md design: outbox pattern for notifications, configured-or-inert activation, ticket status lifecycle (new → triaged → in_progress → waiting → resolved → closed). Support channels (support, privacy, security, accessibility, billing, sales). Priority model (suggestPriority, Ontario business calendar, response targets). Ticket creation: authenticated (create-support-ticket) and public (create-public-support-ticket with CAPTCHA/honeypot). SupportAdminView operator dashboard, SupportTicketDetail, agent actions (support-agent-action), call scheduling flow (support-call-scheduler, support-confirm-call).",
      "parent": "Support System",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Attachment Scanner, Help Centre & Notifications",
      "purpose": "The ClamAV-based attachment scanner microservice (services/attachment-scanner/): server.js zero-dependency Node HTTP server, INSTREAM protocol, Dockerfile with baked signatures, DigitalOcean Toronto deployment for PIPEDA residency, harness.cjs test suite, scan_status lifecycle (pending → clean | flagged | skipped). The support-notify outbox worker with Resend email delivery. Help Centre self-service layer (helpCenterData, helpSearch, HelpArticlePage), first-line AI assist (support-firstline edge function, HUMAN_ONLY_CATEGORIES). Service status board. Resend webhook delivery tracking (resend-webhook, Svix signature verification).",
      "parent": "Support System",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Marketing Surface",
      "purpose": "Overview of the public-facing marketing website: landing page, pricing, beta signup, SEO, legal/trust pages, and content marketing. Links to child pages for details.",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Landing Page, Pricing & Beta Signup",
      "purpose": "The LandingPage sections: Hero with AdvisorDemo, HowItWorks, Product (template catalogue chips), Modules, Coverage (jurisdictions), Pricing tiers (Free/Starter/Growth/Pro in CAD), Guides, BetaSignup form. Plans configuration (plans.ts, planComparison.ts, PAID_PLANS_DISABLED_DURING_BETA). Beta signup flow: BetaSignup component → betaSignupApi → create-beta-signup edge function (CASL consent, honeypot, CAPTCHA, cohort capacity check). PricingPage with checkout (currently disabled). FAQ page.",
      "parent": "Marketing Surface",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "SEO, Prerendering & Content Marketing",
      "purpose": "The SEO system: routes.ts route registry (14 static routes + legal docs + help articles + editorial articles), Seo.tsx head component, head.ts (buildHead, applyHead, serializeHead), JSON-LD structured data (Organization, WebSite, WebApplication, WebPage, BreadcrumbList, FAQPage). Prerendering pipeline (scripts/prerender.mjs): static HTML generation, sitemap.xml, robots.txt (with AI crawler policy), llms.txt. SEO validation (scripts/validate-seo.mjs). Content marketing: blog and guide articles (articleModel, blogArticles, guideArticles), ArticlePage. Entry graph budget enforcement (check-entry-graph.mjs) preventing workspace code from leaking into marketing critical path.",
      "parent": "Marketing Surface",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Legal & Trust Pages",
      "purpose": "The Legal Hub system: 26 bilingual policy documents covering privacy (PIPEDA-conscious), cookies, AI technology disclosure, terms of service, subscription agreement, refund policy, data processing agreement, subprocessors, cross-border transfer, human-review escalation, AI risk disclosure, support policy, incident response, accessibility, disclaimer. PolicyPage renderer with policyContent.ts content lookup. LegalHubPage index. SECURITY.md vulnerability reporting policy and public/.well-known/security.txt (RFC 9116).",
      "parent": "Marketing Surface",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Internationalization (i18n)",
      "purpose": "Overview of the bilingual (English/French Canadian) i18n system, linking to child pages for the type system and message organization.",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Core i18n Types & Providers",
      "purpose": "The Bi type ({ en, fr }) and bi() factory, Lang type ('en' | 'fr'), LText (string | Bi), pick/pickL/keyOfL helpers, defineMessages identity function. useI18n() hook returning { lang, setLang, t, L, x }. Two providers: LangProvider (app surface, preference-scoped, dutiva-lang localStorage key) and ForcedLangProvider (marketing surface, URL-scoped, /fr/... prefix). buildLangContextValue factory with graceful degradation on missing keys. HTML lang tags (en-CA, fr-CA).",
      "parent": "Internationalization (i18n)",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Message Catalogue Organization & Scope Enforcement",
      "purpose": "The three-surface message split: workspace (29 modules), marketing (10 modules), shared (4 dual-surface modules). Message module pattern with defineMessages and feature-prefixed keys (shell_*, home_*, advisor_*, landing_*). Scope enforcement: compile-time type disjointness tests (scopes.test.ts), runtime CI guard (scripts/check-message-scopes.mjs). Bundle optimization — marketing pages only download marketing+shared messages. The 47+ message module files inventory.",
      "parent": "Internationalization (i18n)",
      "page_notes": [
        {
          "content": ""
        }
      ]
    },
    {
      "title": "Database & Backend Architecture",
      "purpose": "Overview of the Supabase backend: database schema, migrations, RLS policies, edge functions, shared server modules, and external service integrations. Links to child pages for schema design, edge functions, and billing.",
      "page_notes": [
        {
          "content": ""
        }
      ]
    }
  ]
}