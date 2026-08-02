# SmartScope — System Architecture

> **Status:** Blueprint / implementation-ready. This document and its siblings in
> `architecture/` describe the target platform. **No runtime has been scaffolded
> yet, by design** — see `CTO_REVIEW.md` for why building the NestJS/Prisma
> monorepo today would be premature technical debt. The live product remains the
> Phase 1/2 static marketing site, which becomes the platform's public gateway
> unchanged.

---

## 1. Purpose & scope

SmartScope is to become an AI-powered Digital Business Operating System for SMEs:
a single dashboard from which a business can start, operate, stay compliant,
secure funding, and collaborate with verified consultants — Botswana first, then
across Africa. The marketing website is the public entry point; everything behind
authentication is the platform.

This architecture is optimised for one outcome above all: **growing from hundreds
to hundreds of thousands of SMEs without a rewrite.** Every decision below is
justified against that and against the project's non-negotiables (modularity,
clean APIs, SOLID, Clean Architecture, DDD where it earns its keep,
security-by-design, multi-tenancy-ready).

---

## 2. Architectural principles

1. **Modular monolith first, services later.** Start as one deployable NestJS
   application with strict internal module boundaries (one module per bounded
   context). This gives a small team velocity and transactional simplicity now,
   while the boundaries make later extraction to services mechanical, not a
   rewrite. We do **not** start with microservices — that is operational
   complexity the business has not yet earned.
2. **Bounded contexts own their data.** No module reads another module's tables
   directly; it calls the owning module's service interface. This is what makes
   extraction possible later.
3. **Clean Architecture layering** inside each module: `domain` (entities, value
   objects, domain services — no framework imports) → `application` (use-cases,
   ports) → `infrastructure` (Prisma repositories, external adapters) →
   `interface` (controllers, DTOs). Dependencies point inward only (Dependency
   Inversion).
4. **Multi-tenancy from day one** at the data layer (a `tenantId` on every
   tenant-owned row + PostgreSQL Row-Level Security), even while the first tenant
   is SmartScope itself. Retrofitting tenancy later is the classic platform
   rewrite; we avoid it. See `SECURITY_ARCHITECTURE.md` §Tenancy.
5. **Security-by-design.** AuthN/AuthZ, tenant isolation, audit logging, and
   least privilege are cross-cutting concerns wired in at the framework level,
   not per-feature.
6. **AI is an adapter, never the system of record.** AI advisors read platform
   data and produce suggestions; humans and deterministic code make decisions of
   record. Model keys never touch the browser.
7. **AI prepares; consultants approve and deliver.** SmartScope is a consulting
   company enhanced by AI. Every AI artifact is an internal *draft* until an
   assigned consultant reviews, approves, and signs it off. This workflow is a
   first-class, enforced part of the architecture, not a convention.
8. **Internal departments first; marketplace-ready.** Phase 1 consultants are all
   internal SmartScope staff organised into departments. The data model reserves
   external/verification fields so a consultant marketplace can be enabled later
   without redesign.
9. **Buy before build.** Auth, payments, email/SMS, video, object storage, and
   observability are managed services. We build the SME consulting domain logic
   that is our actual differentiator.

---

## 3. System context (C4 Level 1)

```mermaid
graph TD
  SME["SME Owner / Staff"]
  CONS["Verified Consultant"]
  ADMIN["SmartScope Admin"]
  subgraph Platform["SmartScope Platform"]
    WEB["Public Website (static, Phase 1/2)"]
    APP["Web App (Next.js)"]
    API["API (NestJS modular monolith)"]
  end
  AUTH["Auth Provider (Clerk/Auth0)"]
  PAY["Payments (Stripe/Paystack/DPO)"]
  LLM["LLM Provider(s)"]
  COMMS["Email / SMS / WhatsApp"]
  STORE["Object Storage (S3/R2)"]

  SME --> WEB
  SME --> APP
  CONS --> APP
  ADMIN --> APP
  WEB -->|lead capture| API
  APP --> API
  API --> AUTH
  API --> PAY
  API --> LLM
  API --> COMMS
  API --> STORE
```

The static website (already built) posts leads to the API and links into the app;
it does not depend on the platform being up, preserving Phase 1/2 resilience.

---

## 4. Container view (C4 Level 2)

```mermaid
graph LR
  subgraph Client
    NEXT["Next.js App\n(SSR + React)"]
    SITE["Static Site\n(marketing)"]
  end
  subgraph Edge
    GW["API Gateway / BFF\n(NestJS HTTP + WS)"]
  end
  subgraph Services["Modular Monolith (NestJS)"]
    IDENT["Identity & RBAC"]
    CRM["CRM"]
    PORTAL["Client/Consultant/Admin"]
    AISVC["AI Services"]
    ASSESS["Funding Readiness"]
    DOCS["Document Vault"]
    BOOK["Appointments"]
    MSG["Messaging"]
    NOTIF["Notifications"]
    BILL["Billing & Subscriptions"]
    KNOW["Knowledge Centre"]
    AUDIT["Audit & Analytics"]
  end
  subgraph Data
    PG[("PostgreSQL\n+ RLS")]
    REDIS[("Redis\ncache + queues")]
    OBJ[("Object Storage")]
  end
  subgraph Async
    WORKER["Background Workers\n(BullMQ)"]
  end

  NEXT --> GW
  SITE --> GW
  GW --> Services
  Services --> PG
  Services --> REDIS
  DOCS --> OBJ
  REDIS --> WORKER
  WORKER --> Services
  MSG -. WebSocket .-> NEXT
```

---

## 5. Bounded contexts (modules)

Each maps to a NestJS module and a documented domain. Detailed designs live in
the per-module architecture files.

| Context | Owns | Detailed doc |
|---|---|---|
| Identity & Access | Users, roles, permissions, sessions, tenant membership | `SECURITY_ARCHITECTURE.md` |
| Departments | Departments, internal consultants, managers, templates | `CONSULTANT_PORTAL_ARCHITECTURE.md` |
| Service Delivery | Service requests, client journey, AI drafts, approvals, sign-off, deliverables | `AI_ARCHITECTURE.md`, `CONSULTANT_PORTAL_ARCHITECTURE.md` |
| CRM | Leads, pipeline, activities, assignment, conversion | `CRM_ARCHITECTURE.md` |
| Client Portal | Client profile, service requests, projects view, invoices, reports | `CLIENT_PORTAL_ARCHITECTURE.md` |
| Consultant Portal | Consultant workspace, AI draft/approval queues, workload | `CONSULTANT_PORTAL_ARCHITECTURE.md` |
| AI Services | Department assistants, RAG, guardrails, draft generation | `AI_ARCHITECTURE.md` |
| Funding Readiness | Assessments, scoring, recommendations, PDF reports | `AI_ARCHITECTURE.md` §Assessment, `API_SPECIFICATION.md` |
| Document Vault | Files, versions, metadata, extraction jobs | `SECURITY_ARCHITECTURE.md` §Vault |
| Appointments | Availability, bookings, reminders | `API_SPECIFICATION.md` |
| Messaging | Threads, messages, presence (WebSocket) | `API_SPECIFICATION.md` |
| Notifications | Multi-channel notification dispatch & preferences | `API_SPECIFICATION.md` |
| Billing | Plans, subscriptions, invoices, payment webhooks | `SECURITY_ARCHITECTURE.md` §Payments |
| Knowledge Centre | Articles, templates, tools, AI-search index | `AI_ARCHITECTURE.md` §Knowledge |
| Business Health | Aggregated scores & dashboard read-model | this doc §7 |
| Audit & Analytics | Immutable audit log, product analytics | `SECURITY_ARCHITECTURE.md` §Audit |

---

## 6. Technology stack & justification

| Layer | Choice | Why (vs alternative) |
|---|---|---|
| Web app | **Next.js + TypeScript** | SSR for authed dashboards, shared types with the API, mature ecosystem. The existing static site stays as-is; Next.js can serve marketing routes later if consolidation is wanted. |
| API | **NestJS** | Opinionated DI + modules map directly onto bounded contexts and Clean Architecture; testable, enterprise-proven. Express alone lacks the structure a platform this size needs. |
| DB | **PostgreSQL** | Relational integrity for money, RBAC, and tenancy; native Row-Level Security for tenant isolation; `pgvector` for AI retrieval avoids a separate vector DB early. |
| ORM | **Prisma** | Type-safe, great DX, migrations; shares the TS type system end-to-end. A real schema ships in `DATABASE_SCHEMA.md` / `prisma/schema.prisma`. |
| Cache/queues | **Redis + BullMQ** | Caching, rate limiting, and reliable background jobs (document extraction, PDF generation, notifications, AI calls) with one dependency. |
| Object storage | **S3-compatible (AWS S3 / Cloudflare R2)** | Documents never transit app memory; pre-signed URLs for up/download. |
| Realtime | **WebSocket (Socket.IO via Nest gateway)** | Messaging, presence, live notifications. |
| Auth | **Managed (Clerk or Auth0)** | Never hand-roll auth. MFA, social, session management out of the box; we keep RBAC/tenancy in our domain. |
| Payments | **Stripe / Paystack / DPO (hosted checkout)** | PCI scope stays with the provider; we never handle card data. Paystack/DPO for African rails. |
| AI | **Provider-agnostic gateway** (Anthropic/OpenAI/others) | Routed server-side; model choice per-advisor; no lock-in. |
| Deploy | **Containers (Docker) + managed Postgres/Redis** | Cloud-native, horizontally scalable, CI/CD-friendly. |
| Observability | **OpenTelemetry + a managed APM/log sink** | Tracing across modules and workers from day one. |

---

## 7. Business Health Dashboard — read model

The dashboard aggregates signals owned by other contexts. It must not couple to
their internals, so it is a **read model** (CQRS-lite): each owning context emits
domain events; a projector maintains a per-business `business_health` snapshot
that the dashboard reads in one query.

```mermaid
graph LR
  CRM -->|LeadConverted| PROJ["Health Projector"]
  ASSESS["Funding Readiness"] -->|AssessmentCompleted| PROJ
  DOCS["Document Vault"] -->|DocsAnalyzed| PROJ
  BILL["Billing"] -->|InvoiceStatus| PROJ
  PROJ --> SNAP[("business_health snapshot")]
  SNAP --> DASH["Dashboard API"]
```

Scores surfaced: Business Health, Funding Readiness, Financial, Compliance, Tax,
HR, Legal, Risk, Growth — each a 0–100 produced by its owning context, plus
recommended actions, upcoming deadlines, recent activity, and AI/consultant
recommendations. Scoring methods are deterministic and versioned (so historical
scores stay interpretable); AI only *explains* and *recommends*, it does not set
the score of record.

---

## 8. Cross-cutting concerns

- **AuthZ guard** resolves `(user, tenant, role, permission)` on every request;
  unit of enforcement is a permission string (`crm:lead:read`), not a role name.
- **Tenant context** is injected from the validated token into a request-scoped
  provider and applied as a Postgres session variable so RLS filters every query.
- **Idempotency** on all webhook and payment endpoints (idempotency keys in
  Redis).
- **Audit** is an interceptor: state-changing use-cases append an immutable audit
  record `(actor, tenant, action, entity, before/after hash, timestamp)`.
- **Rate limiting & quotas** at the gateway and per-tenant for AI usage (cost
  control).
- **Validation** at the edge (DTO schemas) and again at domain invariants.

---

## 9. Scalability path

1. **Vertical + read replicas** carry the first tens of thousands of tenants.
2. **Stateless API** behind a load balancer scales horizontally; sessions live in
   the auth provider / Redis, not in process.
3. **Workers scale independently** of the API for heavy async (AI, PDF,
   extraction).
4. **Extract hot contexts to services** only when a context's scaling profile
   diverges (AI Services and Messaging are the likely first extractions). Because
   contexts already communicate through interfaces and events, extraction is a
   deployment change, not a redesign.
5. **Partition by tenant** (schema-per-large-tenant or sharding) is available for
   the largest enterprise tenants without affecting the long tail.

See `IMPLEMENTATION_PLAN.md` for the sequencing that delivers value at each step.
