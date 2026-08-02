# SmartScope Consulting — Product Roadmap

This roadmap describes the evolution from a marketing website to a multi-tenant
SaaS platform. It is intentionally **incremental and feature-triggered**: each
phase ships standalone value, and heavier architecture is adopted only when a
concrete feature needs it. The guiding principle from the Phase 1/2 work holds
throughout — *integrate mature services before building bespoke systems, and add
complexity only where it pays for itself.*

This document complements `ARCHITECTURE.md` (which covers the technical migration
path, e.g. adopting Astro) and `DESIGN_SYSTEM.md` (the visual contract that
carries forward into every phase). The data contracts referenced below live in
`types/content.ts` and `types/platform.ts`.

---

## Phase 1 — Marketing Website ✅ (complete)

**Goal:** a fast, credible, discoverable site that converts SME visitors into
enquiries.

Delivered: hardened static site (3 pages), full SEO (canonical, Open Graph,
sitemap, robots, JSON-LD), accessibility (landmarks, skip-link, no-JS
resilience, form validation), security headers + CSP, a CMS-ready content layer
(`/content/*.json`), and the Phase 2 foundations described below.

**Status:** feature-complete. Primary open action: connect a real lead backend
(the forms validate and are wired to a single `SUBMIT_ENDPOINT`, but no provider
is attached yet).

---

## Phase 2 — CRM & Lead Management

**Goal:** never lose a lead, and understand where leads come from.

- Wire the contact and lead-magnet forms to a real backend (Formspree / Google
  Apps Script first; a hosted CRM such as HubSpot or Zoho as volume grows).
- One canonical **Lead** record (`types/platform.ts → Lead`) written by the
  contact form, the lead-magnet form, the chatbot handoff, and the funding
  assessment alike.
- Activate the analytics layer (`analytics.js`) by adding real GA4 / Meta /
  Clarity IDs — the event hooks (Book Consultation, form started/submitted,
  WhatsApp/Email/Phone clicks, downloads, case-study/insight views, scroll
  depth) already fire; they just need a provider.
- Lead source attribution, basic lifecycle stages, and email notification on new
  lead.

**Foundations already in place:** the analytics event layer, the `Lead`
interface, declarative `data-analytics-event` hooks, and the assessment’s
`toLead()` projection.

---

## Phase 3 — Client Portal

**Goal:** give engaged clients a private space to work with SmartScope.

- Authentication via a managed provider (Clerk / Auth0 / Supabase Auth) — never
  hand-rolled.
- Authenticated `/app/*` route group; document upload via pre-signed URLs to
  object storage (files never transit the app server).
- **Client**, **Project**, **Appointment**, and **Proposal** records become live
  (interfaces already stubbed in `types/platform.ts`).
- Appointment booking embedded (Cal.com / Calendly) — viable even earlier.
- Consultant-side view (the **Consultant** record + role-based access).

**Trigger:** repeated demand for document exchange and status visibility.

---

## Phase 4 — AI Business Advisor

**Goal:** turn the rule-based chatbot into a genuine advisor.

- Swap the chatbot’s default rule responder for an LLM in one line
  (`SmartScope.chat.setResponder(fn)` — the integration point already exists).
- The responder calls a **server-side** endpoint so model keys never reach the
  browser; the endpoint is grounded in SmartScope’s own content (Insights, FAQs,
  funding criteria) via retrieval over the **KnowledgeArticle** collection.
- Guardrails: scope answers to SmartScope’s services, hand off to a human
  (WhatsApp) on low confidence or commercial intent.
- Capture chatbot conversations as **Lead** signals.

**Foundations already in place:** the chatbot’s pluggable responder API, event
emitters, WhatsApp handoff, and the `KnowledgeArticle` interface.

---

## Phase 5 — Funding Readiness Platform

**Goal:** make funding readiness a self-serve, data-rich product.

- Promote the **Funding Readiness Assessment** (`assessment.js`) from an opt-in
  widget to a first-class funnel: richer question sets, per-section guidance, and
  a saved **Assessment** record per client.
- Personalised action plans generated from the score breakdown; progress
  tracking over time as clients close gaps.
- AI advisor (Phase 4) reads assessment results to give tailored next steps.
- Matchmaking: route each assessment to the right **Consultant** by stage,
  need, and score (rules first, learned ranking later — see `ARCHITECTURE.md`).

**Foundations already in place:** the JSON-driven assessment engine, pure
scoring, banding, and the `toLead()` / `Assessment` data shape.

---

## Phase 6 — Multi-tenant SaaS Platform

**Goal:** offer the platform to other advisory firms / institutions (e.g.
incubators, lenders) as tenants.

- Tenant isolation (row-level security or schema-per-tenant), per-tenant
  branding driven by the **design tokens** (re-theme by swapping token values),
  and per-tenant configuration of the chatbot and assessment via the same JSON
  config pattern used today.
- Billing & subscriptions via hosted checkout (Stripe / Paystack / DPO) — the
  platform never handles card data directly.
- Admin, roles, audit logging, usage metering, and a public API.
- White-label client portals built on the Phase 3 foundation.

**Trigger:** proven single-tenant product with external demand.

---

## Sequencing principles

1. **Capture data before building intelligence.** Leads and assessments first;
   matching and AI second.
2. **Integrate before you build.** Auth, CRM, booking, payments, and even early
   AI are bought, not built, until volume justifies otherwise.
3. **Server-side secrets, always.** Model keys, payment webhooks, and document
   storage credentials never reach the browser.
4. **The design system is the through-line.** Every phase reuses the tokens and
   patterns in `DESIGN_SYSTEM.md`; multi-tenant theming is just token swapping.
5. **Config over code.** The chatbot and assessment are JSON-configured today;
   that same pattern becomes per-tenant configuration in Phase 6.
