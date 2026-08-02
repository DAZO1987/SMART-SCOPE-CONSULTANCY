# SmartScope — CTO Review (v2)

Executive sign-off on the platform blueprint, updated for the v2 vision: SmartScope
is **a professional consulting company enhanced by AI** — AI prepares, consultants
approve and deliver. This is the document a board or an incoming engineering lead
should read first.

## 1. What this deliverable is

A complete, implementation-ready architecture to evolve the existing marketing site
into an AI-powered Business Operating System for SMEs, fulfilled by SmartScope's
internal consulting departments.

**Architecture & data**
- `SYSTEM_ARCHITECTURE.md` — context, containers, bounded contexts (now including
  Departments and the Service-Delivery workflow), stack justification, scaling.
- `DATABASE_SCHEMA.md` + `prisma/schema.prisma` — the data model, documented and as
  a **runnable Prisma schema** (36 models, 25 enums), including departments,
  internal consultants, and the draft → approval → sign-off → deliverable workflow.
- `API_SPECIFICATION.md` — REST conventions and the workflow endpoints.
- `SECURITY_ARCHITECTURE.md` — auth, RBAC, three-layer tenancy, vault, payments,
  approval/digital sign-off, audit, threat model.
- `AI_ARCHITECTURE.md` — internal department assistants and the
  prepare→review→approve→deliver pipeline.
- `CRM_ARCHITECTURE.md`, `CLIENT_PORTAL_ARCHITECTURE.md`,
  `CONSULTANT_PORTAL_ARCHITECTURE.md` (AI Workspace, Draft/Approval queues).

**Operations**
- `DEPLOYMENT_STRATEGY.md`, `TESTING_STRATEGY.md`, `MONITORING_STRATEGY.md`,
  `DISASTER_RECOVERY.md`, `DEVELOPER_GUIDELINES.md`, `TECHNICAL_STANDARDS.md`.

**Plan**
- `IMPLEMENTATION_PLAN.md` (engineering build order) and `ROADMAP.md` (product
  phases).

## 2. The decisions that matter most

1. **AI prepares; consultants approve and deliver — enforced, not implied.** The
   draft→approval→deliverable state machine, with digital sign-off, is a security
   control: an AI artifact cannot reach a client without a consultant's approved,
   signed `Approval`. This is the product's integrity guarantee and directly
   encodes the company philosophy.
2. **Internal departments first; marketplace-ready.** All consultants are internal
   SmartScope staff in departments (Business Advisory, Finance & Accounting, Legal,
   Tax, HR, Marketing, Funding Advisory, IT, Environmental, Health & Safety). The
   schema reserves external/verification fields so a verified marketplace can be
   switched on later **without a rewrite**.
3. **Modular monolith, not microservices.** Strict module boundaries + events give
   a small team velocity now and make service extraction mechanical later. The main
   cost-control decision.
4. **Multi-tenancy + Postgres RLS from the first migration.** Avoids the classic
   platform rewrite; makes "hundreds → hundreds of thousands of SMEs"without a
   re-architecture.
5. **Buy the commodities** (auth, payments, comms, storage, observability); build
   the SME consulting domain — the actual moat.
6. **The website is preserved and reused** unchanged: SEO, a11y, security headers,
   design tokens, the analytics layer, the chatbot (→ intake assistant seed), the
   assessment engine, and the typed contracts all carry forward and seed the
   platform.

## 3. What was deliberately NOT built (and why)

Per the brief — *"do not generate unnecessary placeholder code; do not scaffold
unused services; document future modules where implementation would create
premature technical debt."*

- **No NestJS/Prisma runtime, portals, or AI services scaffolded as code.** There
  is no backend, database, auth tenant, or team yet; committing a multi-module
  monorepo now produces thousands of lines of unrun, rotting scaffolding — the exact
  debt the brief forbids.
- **The high-leverage, low-waste artifact is committed:** the runnable Prisma schema
  (the longest-lived asset), plus the typed contracts in `types/platform.ts`.
  Everything else is specified precisely enough to implement without redesign.
- **The external marketplace is documented, not modelled into the UI/flows** — only
  the schema seams exist — because Phase 1 is internal-only.

`IMPLEMENTATION_PLAN.md` Phase A turns this into running software in ~4 weeks.

## 4. Risk register (top items)

| Risk | L | I | Mitigation |
|---|---|---|---|
| AI output reaches client without sign-off | Low | Critical | Enforced draft→approval state machine + digital signature |
| Scope overwhelms a small team | High | High | Strict phasing; modular monolith; buy commodities |
| Leads lost before Phase A ships | Med | High | Interim: point `SUBMIT_ENDPOINT` at Formspree/Apps Script now |
| Cross-tenant data leak | Low | Critical | App scoping + RLS + storage prefixing (3 layers), tested every release |
| Wrong/over-reaching AI advice | Med | High | Drafts only, mandatory disclaimers, consultant approval, department scoping |
| Payment/PCI exposure | Low | Critical | Hosted checkout only; signed idempotent webhooks |
| AI cost runaway | Med | Med | Tiered models, per-tenant/department quotas, caching, eval gates |
| Vendor lock-in | Low | Med | Provider-agnostic gateways for auth/AI/payments |

## 5. Compliance with the non-negotiables

| Requirement | Status |
|---|---|
| Preserve Phase 1/2; don't redesign/replace the site | ✅ untouched; reused as gateway/seed |
| Never remove functionality / no breaking changes | ✅ additive only |
| AI never replaces consultants | ✅ enforced approval + sign-off workflow |
| Internal consultants now; marketplace later without redesign | ✅ schema seams reserved |
| Department-organised | ✅ Department context + data model |
| Modular, documented, clean APIs | ✅ bounded contexts, this doc set, versioned REST |
| Scalable / multi-tenant ready | ✅ stateless API, RLS from first migration |
| SOLID / Clean Architecture / DDD | ✅ layered modules, bounded contexts |
| Security-by-design (RBAC, audit, versioning, sign-off, MFA-ready) | ✅ `SECURITY_ARCHITECTURE.md` |
| Production-grade only; no placeholder/unused scaffolding | ✅ real schema + types; rest documented |
| Deployment / testing / monitoring / DR / guidelines / standards | ✅ delivered |

## 6. Recommendation

**Proceed, in phases, starting with Phase A.** The architecture faithfully encodes
the consulting-first, AI-assists philosophy; costs are deferred to where they create
value; multi-tenancy and the approval guarantee are designed in from day one; and
the blueprint is detailed enough for a professional team to implement without
redesign.

Immediate action — not even a platform task: **connect the website's lead forms to a
real endpoint now.** Everything else follows the plan.
