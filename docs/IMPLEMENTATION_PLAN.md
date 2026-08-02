# SmartScope — Implementation Plan

How to build the platform in `SYSTEM_ARCHITECTURE.md` incrementally, with each
step shipping value and never blocking the next. This plan is sequenced by ROI and
risk, not by org-chart. It complements the product `ROADMAP.md` (the six business
phases) by giving the engineering build order, milestones, and definition of done.

## Guiding rules

- **Each phase is independently valuable and shippable.**
- **Build the data + API for a capability before its UI.**
- **Buy before build** (auth, payments, comms, storage, video).
- **Security review and a migration are gates at every phase boundary.**
- **Preserve Phase 1/2**: the static site keeps running and converting throughout.

## Team shape (lean start)

A 3–4 person core can begin: 1 full-stack lead (architecture/API), 1 frontend
(Next.js/portal), 1 full-stack (CRM/integrations), plus fractional design/QA.
Scale per phase. The modular monolith is chosen specifically so a small team is
productive without microservice overhead.

## Phase A — Foundations + lead capture (weeks 1–4)

**Goal:** stop losing leads; stand up the spine.
- Repo, CI/CD, container build, environments, secrets management, observability
  baseline.
- NestJS modular monolith skeleton; Prisma + Postgres with **RLS and tenancy from
  the first migration**; seed (SmartScope tenant, roles/permissions, service
  catalogue, import `/content/*.json` as KnowledgeArticles).
- Managed auth integration; Identity & RBAC module.
- **CRM v1 + `POST /public/leads`**, and wire the existing website
  `SUBMIT_ENDPOINT` to it. Email/notification on new lead.
- Activate analytics IDs (GA4/Clarity/Meta) — hooks already fire.

**DoD:** a lead submitted on the live site is stored, attributed, and notified; RLS
verified by test; CI green with SAST/dependency/secret scans.

> Interim option while Phase A lands: point `SUBMIT_ENDPOINT` at Formspree/Apps
> Script so leads are captured *this week*, then cut over to the API. No website
> change needed beyond the endpoint value.

## Phase B — Consultants + appointments + messaging (weeks 5–10)

- Consultant context + verification workflow + admin review.
- Availability + Appointments (embed Cal.com/Calendly initially, then native).
- Messaging (WebSocket) + Notification Centre.
- Lead scoring + assignment/routing.

**DoD:** a verified consultant can be matched to a lead, booked, and messaged.

## Phase C — Client Portal + Document Vault + Billing (weeks 11–18)

- Client Portal shell, onboarding, profile, Business Health dashboard (read-model
  + projector).
- Document Vault (pre-signed uploads, versioning, malware scan).
- Billing: plans, subscriptions, hosted checkout, webhook reconciliation.
- Delivery: projects, milestones, proposals, invoices.

**DoD:** a converted client logs in, uploads documents, books/pays, and sees their
dashboard.

## Phase D — AI advisors + document intelligence (weeks 19–26)

- AI Services module + provider-agnostic gateway + RAG over tenant-scoped corpus.
- Swap the chatbot's responder to the Business advisor (one-line integration
  point already exists); roll out advisors incrementally.
- Guardrails, escalation-to-consultant, evaluation harness in CI.
- Document extraction jobs (summary, missing-doc detection, risk flags).

**DoD:** an advisor answers grounded questions with citations and escalates
correctly; Legal/Finance/Tax disclaimers and human-approval enforced.

## Phase E — Funding Readiness Platform (weeks 27–32)

- Promote the assessment to a first-class module: richer questions, section
  guidance, saved `Assessment`s, progress tracking, PDF reports, service +
  consultant recommendations.
- Feed scores into Business Health and matchmaking.

**DoD:** a business completes an assessment, gets a report + action plan + referral,
and tracks progress over time.

## Phase F — Multi-tenant SaaS hardening (weeks 33+)

- Tenant self-service onboarding, per-tenant branding (token swaps), per-tenant
  config of chatbot/assessment, usage metering, public API + API gateway polish.
- Scale work: read replicas, worker autoscaling, extract AI/Messaging to services
  if their load profile demands it.

**DoD:** a second tenant can be provisioned, branded, billed, and isolated.

## Migration timeline (Mermaid Gantt)

```mermaid
gantt
  dateFormat  YYYY-MM-DD
  title SmartScope build sequence (indicative)
  section Spine
  Foundations + Lead capture      :a, 2026-07-01, 28d
  section Marketplace
  Consultants + Appts + Messaging :b, after a, 42d
  section Platform
  Client Portal + Vault + Billing :c, after b, 56d
  section Intelligence
  AI advisors + Doc intelligence  :d, after c, 56d
  Funding Readiness Platform      :e, after d, 42d
  section SaaS
  Multi-tenant hardening          :f, after e, 60d
```

## Cross-cutting, every phase

- A reversible Prisma migration; RLS policy for any new tenant-owned table.
- DTOs + OpenAPI updates; contract tests.
- Security review checklist (authZ, ownership, audit, rate limits).
- Tests: domain unit tests, use-case tests, and e2e for the phase's headline flow.
- Docs updated (the architecture set is living documentation).

## Definition of done (platform-wide)

A feature is done when it is: permission-guarded and ownership-checked,
tenant-isolated (RLS), audited, validated at the edge, covered by tests, documented
in the relevant architecture file and OpenAPI, observable (traced/logged), and
shipped behind CI with scans passing — with **no regression to the Phase 1/2 site.**
