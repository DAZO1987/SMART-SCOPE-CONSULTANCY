# SmartScope Logix — Technical Design Specification (TDS)
**Version 1.0 · Status: for engineering approval · Supersedes: prototype phase (frozen as product blueprint)**

This document is the build contract. The four prototypes (homepage, diagnosis, strategy studio, client command center) are frozen as the approved UX blueprint; nothing below changes their look and feel — the locked design tokens are the styling source of truth. The TDS defines how those experiences become one production SaaS platform: one application, one navigation system, one state model, one database, one design system.

---

## 0. Guiding Principles

1. **One application, not four pages.** A single Next.js app; the prototype "phases" become routes/segments within it. No page-to-page demo feel.
2. **The Engagement is the aggregate root.** Every client has their own workspace, knowledge, history, AI memory, documents and dashboards. Engagements accrete value over time; nothing starts from scratch.
3. **AI drafts, humans are accountable.** Every AI artifact is a draft carrying confidence + provenance until a consultant approves it. This is a hard state-machine rule, not a convention.
4. **Everything is auditable.** Every AI generation and human decision appends an immutable audit record naming the model/agent and the responsible person.
5. **Workflow moves engagements automatically.** State transitions fire background jobs (generation, notification, task creation) without manual coordination unless a human gate requires it.

---

## 1. System Architecture

### 1.1 High-level topology
```
                         ┌────────────────────────────────────────┐
   Browser (client &     │           Next.js (App Router)         │
   consultant, one app)  │  ├─ Public marketing routes (static/ISR)│
        │  HTTPS          │  ├─ (app) authenticated segment         │
        └────────────────►│  │    client workspace · consultant     │
                          │  │    console (RSC + client components)  │
                          │  └─ Route Handlers / Server Actions (API)│
                          └───────┬───────────────┬────────────────┘
                                  │               │
                    ┌─────────────▼──┐   ┌────────▼───────────┐
                    │ Postgres +      │   │ AI Orchestration    │
                    │ Prisma          │   │ Service (Scope)     │
                    │ (engagement,    │   │  orchestrator +     │
                    │ docs, audit,    │   │  specialist agents  │
                    │ vectors/pgvector)│   │  OpenAI + Claude    │
                    └───────┬─────────┘   └────┬────────────────┘
                            │                  │
              ┌─────────────▼───┐   ┌──────────▼─────────┐   ┌──────────────┐
              │ Object storage   │   │ Background jobs     │   │ n8n workflow │
              │ (Supabase/R2)    │   │ (Inngest/Trigger)   │   │ automations  │
              │ documents, PDFs  │   │ gen · notify · tasks│   │ integrations │
              └──────────────────┘   └─────────────────────┘   └──────────────┘
                            │
                    ┌───────▼────────┐
                    │ External svcs   │  Clerk/Auth · Resend/email · Cal.com ·
                    │                 │  Stripe · PostHog · Sentry
                    └─────────────────┘
```

### 1.2 Logical services (modular monolith at launch, extractable later)
Ship as a **modular monolith** inside Next.js — clean service boundaries in code, one deployable — so a small team moves fast; each module can later extract to its own service without redesign. Modules:

- **Auth Service** — identity, sessions, org/role resolution.
- **Engagement Service** — the aggregate root; lifecycle state machine; owns profile, assessment, recommendations, proposal, project.
- **AI Agent Service** — the orchestrator + specialist agents; the only caller of LLM providers.
- **Knowledge Service** — the SmartScope Knowledge Engine; ingestion, chunking, embeddings, retrieval (RAG).
- **Document Service** — template-driven generation, versioning, rendering to PDF/DOCX, storage.
- **Workflow Service** — event-driven orchestration; maps domain events → background jobs.
- **Notification Service** — email/in-app/(optional) WhatsApp fan-out.
- **Audit Service** — append-only event log for every AI action and human decision.

### 1.3 Rendering strategy
- **Marketing routes:** static / ISR, edge-cached, zero auth — the locked homepage lives here.
- **Authenticated app:** React Server Components for data-heavy views (dashboard, document center, console), client components for interactive surfaces (Scope chat, generator modal, approval actions). Server Actions for mutations; Route Handlers for webhooks and streaming AI responses.

---

## 2. User Roles & Permissions

| Role | Scope | Key capabilities |
|---|---|---|
| **Visitor** | Public | Homepage, run diagnosis (anonymous, in-memory until they identify) |
| **Lead** | Self | Owns a diagnosis result; can request/accept a proposal; pre-client |
| **Client** | Own org's engagement(s) | Portal: dashboard, documents (approved + own drafts), AI workspace (approved data only), tasks, generator, library (read), consultant collab |
| **Consultant** | Assigned engagements | Everything client sees **plus** the superuser console (§8): review queue, draft compare, version/prompt/agent history, override, internal notes, approve/reject, analytics |
| **Lead Consultant / Manager** | Portfolio | All consultant powers across a portfolio + reassignment, capacity, cross-engagement analytics |
| **Admin** | Platform | Users, orgs, knowledge base curation, templates, billing, feature flags |

**Authorization model:** role- and relationship-based. A permission check answers "does actor A hold role R with an access relationship to engagement E?" Enforced server-side on every Server Action / Route Handler via a central `authorize(actor, action, resource)` guard — never trust the client. Row-level checks scope every query by `engagementId ∈ actor.accessibleEngagements`.

---

## 3. Authentication

- **Provider:** Clerk (fastest path: orgs, MFA, social + email, session management out of the box) or Auth.js if self-hosted identity is required. Decision default: **Clerk** for launch; abstract behind an `AuthProvider` interface so it's swappable.
- **Orgs & membership:** Clerk Organizations map to client companies; a user belongs to one client org (client) or the SmartScope internal org (consultant/admin). Role stored as org-role claim, mirrored to `User.role` on sync webhook.
- **Session:** short-lived JWT + refresh; server reads session in RSC/Route Handlers. Consultant sessions require MFA.
- **Anonymous → Lead promotion:** the public diagnosis runs anonymously (client-side state). On "email me my report" or "book," we create a `Lead` + `Engagement(stage=DIAGNOSED)` and email a magic link that binds the anonymous result to the new account — the no-friction top-of-funnel from the prototype, persisted.
- **Security:** MFA mandatory for consultant/admin; optional for clients; SSO (SAML/OIDC) available for enterprise clients as a later add.

---

## 4. Data Model (Prisma schema — core entities)

```prisma
// ——— Identity ———
model Organization { id String @id @default(cuid())
  name String; type OrgType // CLIENT | INTERNAL
  clientProfile ClientProfile?
  engagements Engagement[]; members User[]; createdAt DateTime @default(now()) }

model User { id String @id @default(cuid())
  authId String @unique // Clerk id
  email String @unique; name String
  role Role // CLIENT | CONSULTANT | LEAD_CONSULTANT | ADMIN
  orgId String; org Organization @relation(fields:[orgId], references:[id])
  assignedEngagements Engagement[] @relation("consultantAssignments")
  auditEvents AuditEvent[]; createdAt DateTime @default(now()) }

// ——— Engagement aggregate root ———
model Engagement { id String @id @default(cuid())
  orgId String; org Organization @relation(fields:[orgId], references:[id])
  leadConsultantId String?; leadConsultant User? @relation("consultantAssignments", fields:[leadConsultantId], references:[id])
  stage EngagementStage // DIAGNOSED | STRATEGY_DRAFT | IN_REVIEW | PROPOSED | APPROVED | ACTIVE | COMPLETED
  compositeIndex Int?; transformationScore Int?; transformationTarget Int?
  profile Json      // discovery: industry, size, revenue, challenges[], objectives[], techStack[], budget, painPoints[]
  assessment Json?  // 7 dimension scores, benchmarks, SWOT
  recommendations Json?
  documents Document[]; tasks Task[]; proposal Proposal?
  messages Message[]; meetings Meeting[]; aiMemory AiMemoryChunk[]
  auditEvents AuditEvent[]; createdAt DateTime @default(now()); updatedAt DateTime @updatedAt }

// ——— Documents & versioning ———
model Document { id String @id @default(cuid())
  engagementId String; engagement Engagement @relation(fields:[engagementId], references:[id])
  type DocumentType // EXEC_REPORT | FINANCIAL_MODEL | STRATEGY | RISK_REGISTER | SOP | BOARD_PAPER | FUNDING_PROPOSAL | BUSINESS_PLAN ...
  category String; title String
  currentVersionId String?
  versions DocumentVersion[]; createdAt DateTime @default(now()) }

model DocumentVersion { id String @id @default(cuid())
  documentId String; document Document @relation(fields:[documentId], references:[id])
  version String // "0.9","1.0","1.2"
  status DocStatus // AI_DRAFT | IN_REVIEW | APPROVED | ARCHIVED
  contentRef String       // object-storage key (structured JSON + rendered PDF/DOCX)
  aiConfidence Confidence // HIGH | MEDIUM | LOW
  sources Json            // provenance: knowledge refs, approved client docs, benchmarks
  generatedByAgent String?; modelUsed String?; promptRef String?
  aiDraftedAt DateTime?
  reviewedById String?; reviewedBy User? @relation(fields:[reviewedById], references:[id])
  approvedAt DateTime?
  changeLog Json          // diff summary vs previous version
  createdAt DateTime @default(now()) }

// ——— Proposal ———
model Proposal { id String @id @default(cuid())
  engagementId String @unique; engagement Engagement @relation(fields:[engagementId], references:[id])
  status ProposalStatus // DRAFT | PENDING_APPROVAL | APPROVED | SENT | SIGNED | DECLINED
  scope Json; deliverables Json; timeline Json
  priceEstimate Int; expectedRoi String; assumptions Json; successMeasures Json
  consultantNotes String? // consultant-only; never serialized to client responses
  approvedById String?; approvedAt DateTime?; signedAt DateTime? }

// ——— Tasks, collaboration ———
model Task { id String @id @default(cuid())
  engagementId String; engagement Engagement @relation(fields:[engagementId], references:[id])
  title String; detail String?; status TaskStatus // OPEN | DONE
  assigneeRole Role; dueAt DateTime?; source TaskSource // AI | CONSULTANT | WORKFLOW
  createdAt DateTime @default(now()) }

model Message { id String @id @default(cuid())
  engagementId String; engagement Engagement @relation(fields:[engagementId], references:[id])
  authorId String; body String; internal Boolean @default(false) // internal=consultant-only
  createdAt DateTime @default(now()) }

model Meeting { id String @id @default(cuid())
  engagementId String; engagement Engagement @relation(fields:[engagementId], references:[id])
  title String; scheduledAt DateTime; externalRef String? /* Cal.com */ ; notes String? }

// ——— Knowledge Engine ———
model KnowledgeItem { id String @id @default(cuid())
  category String // Strategy|Finance|Operations|AI|Governance|Risk|...
  title String; kind KnowledgeKind // METHODOLOGY | PLAYBOOK | TEMPLATE | SOP | STANDARD | POLICY
  contentRef String; approved Boolean @default(false)
  chunks KnowledgeChunk[]; createdAt DateTime @default(now()) }

model KnowledgeChunk { id String @id @default(cuid())
  itemId String; item KnowledgeItem @relation(fields:[itemId], references:[id])
  text String; embedding Unsupported("vector(1536)") // pgvector
  }

// ——— Per-engagement AI memory (private, isolated) ———
model AiMemoryChunk { id String @id @default(cuid())
  engagementId String; engagement Engagement @relation(fields:[engagementId], references:[id])
  text String; embedding Unsupported("vector(1536)"); kind String; createdAt DateTime @default(now()) }

// ——— Audit (append-only) ———
model AuditEvent { id String @id @default(cuid())
  engagementId String?; engagement Engagement? @relation(fields:[engagementId], references:[id])
  actorId String?; actor User? @relation(fields:[actorId], references:[id])
  actorKind ActorKind // HUMAN | AGENT | WORKFLOW | SYSTEM
  action String; resourceType String; resourceId String?
  metadata Json // model, agent, confidence, diff ref, prompt ref
  createdAt DateTime @default(now()) @map("ts") }
```

**Isolation guarantees:** every AI-readable row is scoped by `engagementId`. The AI workspace query path can *only* retrieve `AiMemoryChunk` + approved `DocumentVersion` + global `KnowledgeChunk` for the actor's engagement — enforced at the repository layer, so cross-client leakage is impossible by construction, not by prompt.
---

## 5. AI Orchestration

### 5.1 The Orchestrator pattern
Clients and workflows never call a specialist agent directly. They call the **Scope Orchestrator**, which plans, dispatches to specialists, composes, QA-checks, and returns a draft tagged for review.

```
Request (client question | workflow generation task)
        │
        ▼
  Scope Orchestrator ── classifies intent, builds a plan
        │   needs finance? risk? strategy? ops?
        ├──► Finance Agent ──┐
        ├──► Risk Agent ─────┤  each agent:
        ├──► Strategy Agent ─┤   1. retrieves from Knowledge Engine (RAG)
        ├──► Operations Agent┤   2. retrieves engagement memory (scoped)
        └──► Discovery Agent ┘   3. produces a typed section w/ sources+confidence
        │
        ▼
  Composer ── merges sections into the target artifact
        │
        ▼
  QA Agent ── consistency, completeness, numeric sanity, tone, no-fabrication check
        │        → attaches overall confidence + flags
        ▼
  Draft persisted (status=AI_DRAFT) → routed to Consultant Review
        │
        ▼
  Consultant approves/edits/rejects → status=APPROVED → release
```

### 5.2 Agent roster (each a typed function with a system prompt, tool set, and output schema)
Discovery · Strategy · Finance · Risk · Operations · Proposal · QA. Adding an agent = adding a config entry + schema; the orchestrator discovers it via a registry. Each agent output conforms to a Zod schema so the composer and UI never parse free text.

### 5.3 Provider strategy
- **Abstraction:** an `LLMProvider` interface; concrete adapters for OpenAI and Claude. Agents declare a *capability* (e.g. `reasoning.long`, `draft.creative`, `extract.structured`); a router maps capability → provider/model, so models are swappable per-agent via config without code changes.
- **Determinism where it matters:** scoring and financial math run in **deterministic code**, not the LLM (the prototype's rule-based scorer becomes a typed scoring module). The LLM narrates and contextualizes; it does not invent numbers. This is a correctness and trust requirement.
- **Streaming:** client-facing answers stream via Route Handler + ReadableStream; generation jobs run server-side in the background.

### 5.4 Confidence & provenance (contract)
Every generated section returns `{ content, confidence: HIGH|MEDIUM|LOW, sources: Source[] }`. Confidence is derived, not vibes: a function of retrieval hit quality, input completeness (e.g. missing Q2 financials → LOW on financial docs), and QA-agent flags. This drives the **AI Confidence & Review Panel** already designed in the prototype and tells consultants where to spend review effort.

---

## 6. Knowledge Retrieval (SmartScope Knowledge Engine)

### 6.1 Contents
Consulting methodologies, industry playbooks, SOPs, funding templates, financial-modelling standards, proposal templates, risk frameworks, governance documents, internal policies. Curated and **approved** by admins before becoming retrievable (`KnowledgeItem.approved`).

### 6.2 Pipeline
Ingest (upload/author) → normalize → chunk (semantic, ~500–800 tokens, overlap) → embed (`text-embedding-3-small`, 1536-d) → store in `KnowledgeChunk.embedding` (pgvector, HNSW index). Re-embed on model upgrade via a versioned embedding tag.

### 6.3 Retrieval at draft time
For each agent request: hybrid search (pgvector cosine + keyword) over (a) global `KnowledgeChunk` filtered by relevant category, and (b) the engagement's own `AiMemoryChunk` + approved documents. Top-k passed as grounded context; retrieved IDs become the `sources` provenance on the output. **No retrieval hit above threshold → agent lowers confidence and flags the gap rather than fabricating.**

### 6.4 Per-engagement memory
Approved documents, meeting notes, and key decisions are embedded into `AiMemoryChunk` scoped to that engagement — so each engagement "remembers" itself and gets richer over time, while remaining fully isolated from other clients.

---

## 7. Workflow Engine

### 7.1 Event-driven automation
Domain events emitted by the Engagement state machine are consumed by the Workflow Service, which enqueues background jobs (Inngest/Trigger.dev). The canonical chain:

```
AssessmentCompleted → generate ExecReport(draft) → generate StrategyDraft
   → NotifyConsultant(review) → [human gate] ConsultantApproved
   → generate Proposal(draft) → NotifyConsultant(review) → [gate] ProposalApproved
   → NotifyClient → [gate] ClientSigned
   → create ProjectWorkspace → scheduleKickoff → generate InitialTasks
```

### 7.2 Rules
- **Human gates are explicit states**, never skipped: `IN_REVIEW`, `PENDING_APPROVAL`, `PENDING_SIGNATURE`. Automation stops at a gate and waits for the event.
- **Idempotency:** every job keyed by `(engagementId, step, version)`; safe to retry. Failures surface to an ops dashboard + Sentry; no silent drops.
- **n8n** handles external-integration automations (CRM sync, calendar, email sequences); **Inngest/Trigger.dev** handles in-app domain jobs (generation, task creation). Clear split: domain logic in-app, integration glue in n8n.

---

## 8. Consultant Console (superuser surface)

Richer than the client portal. Beyond everything a client sees:
- **Review queue** — all `AI_DRAFT`/`IN_REVIEW` artifacts across assigned engagements, sorted by confidence (LOW first) and age.
- **AI confidence alerts** — proactive flags where QA or retrieval confidence is LOW.
- **Draft comparison** — side-by-side diff of any two `DocumentVersion`s.
- **Version history + change log** per document.
- **Prompt history & agent activity log** — which agent, which model, which knowledge sources, which prompt produced a draft (read from `AuditEvent` + `DocumentVersion` metadata).
- **Override & edit** — consultant edits become a new version with `reviewedBy` set; original AI draft retained for audit.
- **Internal notes** (`Message.internal=true`, `Proposal.consultantNotes`) — never serialized into any client-facing response (enforced at the DTO layer).
- **Approval workflow** — approve/request-revision/reject, each emitting a domain event.
- **Engagement analytics** — cycle time, AI-acceptance rate, revision counts, portfolio throughput.

This console is the operational heart of the consultancy — the place where AI leverage and human accountability meet.

---

## 9. Document Generation, Versioning & Audit

### 9.1 Generation
Template-driven (the competitive advantage). Each `DocumentType` maps to a structured template with typed slots; the orchestrator fills slots from engagement data + knowledge; the renderer produces both a structured JSON body (for on-platform viewing/AI reference) and a branded PDF/DOCX (for delivery). Rendering reuses the document-skill tooling (docx/pdf/pptx) server-side.

### 9.2 Versioning
- Immutable `DocumentVersion` rows; `Document.currentVersionId` points at the live one.
- Semantic-ish versions: AI draft = `x.9`/`0.n`; consultant-approved bump to `1.0`, `2.0`; minor edits `1.1`.
- Every version stores status, confidence, sources, generating agent/model, reviewer, timestamps, and a diff-based `changeLog`.

### 9.3 Audit trail
Append-only `AuditEvent` for: every AI generation (actorKind=AGENT, model+agent+sources in metadata), every human decision (approve/edit/reject/sign), every state transition, every document access/download. This is what substantiates "reviewed and approved by a named consultant" as fact, and provides compliance-grade traceability. Audit rows are never updated or deleted; retention per policy.

---

## 10. Notifications
Unified Notification Service, channel-agnostic: in-app (bell + feed), email (Resend + React Email), optional WhatsApp for client-facing nudges (reusing the deep-link pattern from the SME work). Triggered by domain events (review needed, approval done, client action required, task due). User-level preferences; digest batching to avoid noise.
---

## 11. API Design

**Style:** server-first. Mutations via **Server Actions**; queries via RSC data loaders; **Route Handlers** reserved for streaming AI, webhooks, and any external API. Internal contracts are typed end-to-end (Zod schemas shared client/server); no hand-written REST layer for the app itself. A versioned public REST/GraphQL API is a later phase for enterprise integrations.

**Representative surface (Route Handlers where a network boundary is genuinely needed):**
```
POST /api/diagnosis/score        // deterministic scoring (anon-safe)
POST /api/ai/ask                 // streaming; orchestrator; auth+engagement-scoped
POST /api/documents/generate     // enqueue generation job → returns job id
GET  /api/documents/:id/versions // version history
POST /api/reviews/:versionId/approve   // consultant; emits ConsultantApproved
POST /api/reviews/:versionId/request-revision
POST /api/proposals/:id/sign     // client; emits ClientSigned
POST /api/webhooks/clerk         // identity sync
POST /api/webhooks/stripe        // billing
POST /api/webhooks/caldotcom     // meetings
```
**Every handler:** authenticate → `authorize(actor, action, resource)` → validate (Zod) → execute → append `AuditEvent` → emit domain event. This five-step spine is mandatory and centralized as middleware/util.

---

## 12. Security Model

- **AuthZ everywhere, server-side.** No client-trusted role checks; every query scoped by accessible engagements (§2). Central guard + repository-layer engagement filters.
- **Tenant isolation.** Client orgs cannot see each other's data by construction: all engagement-scoped queries carry the `engagementId` filter; AI retrieval is physically limited to the actor's engagement + global approved knowledge.
- **Consultant-only data** (`internal` messages, `consultantNotes`) stripped at the DTO/serializer layer for client responses — never merely hidden in the UI.
- **Secrets** in a managed vault (Vercel/host env + rotation); no secrets client-side; LLM keys server-only.
- **Input validation** with Zod on every boundary; output encoding to prevent injection into generated docs/emails (no raw user HTML into rendered artifacts).
- **PII & data protection.** Encryption in transit (TLS) and at rest (DB + object storage). Botswana Data Protection Act alignment: lawful basis, data-subject access/erasure workflows (erasure respects audit-retention law by anonymizing rather than breaking the audit chain), documented retention. Data residency configurable per enterprise contract.
- **AI-specific.** Prompt-injection defense (retrieved content treated as data, not instructions; tool use allow-listed); no training on client data by providers (zero-retention API tiers where available); fabrication guard via QA agent + confidence flooring.
- **Rate limiting** on `/api/ai/*` and generation; abuse/DoS protection at the edge.
- **Monitoring:** Sentry (errors), PostHog (product analytics), structured audit (security events), uptime alerting.

---

## 13. Deployment

- **Hosting:** Vercel for the Next.js app (edge for marketing, serverless/functions for app + handlers). Alternative: containerized on Fly.io/Railway if long-running orchestration favors it — abstract compute so it's portable.
- **Database:** managed Postgres with pgvector (Supabase or Neon); read-replica when needed. Prisma Migrate for schema; migrations gated in CI.
- **Object storage:** Supabase Storage or Cloudflare R2 for documents/PDFs; signed, time-limited URLs; no public buckets.
- **Background jobs:** Inngest or Trigger.dev (managed) for domain jobs; n8n (self-hosted or cloud) for integrations.
- **Environments:** `preview` (per-PR), `staging` (prod-like, seeded), `production`. Secrets per environment.
- **CI/CD:** typecheck + lint + unit + integration + Prisma migrate check on PR; preview deploy; protected `main` → production with migration step and smoke tests.

---

## 14. Scaling Strategy

- **Start:** modular monolith on serverless; scales horizontally by default. Postgres is the first bottleneck — index deliberately, use connection pooling (PgBouncer/Prisma Data Proxy).
- **AI cost & latency:** cache deterministic sub-results; reuse retrieval; route cheap tasks to smaller models via the capability router; stream to mask latency; queue heavy generation. Track cost per engagement as a first-class metric.
- **Vector search:** HNSW indexes; partition by category; move to dedicated vector store (Pinecone) only if pgvector limits are hit — the Knowledge Service interface makes this swappable.
- **Extraction path:** if any module becomes a hotspot (likely AI Orchestration), extract it to its own service behind the existing interface — no rewrite because boundaries already exist.
- **Multi-region:** marketing at edge globally; app region pinned to data residency; enterprise clients can get dedicated regions.

---

## 15. Application Structure (one app, one design system)

```
/app
  /(marketing)               // static/ISR — LOCKED homepage & public pages
  /(auth)                    // sign-in, magic-link, org onboarding
  /(app)                     // authenticated shell (one nav, one state)
     /diagnosis              // Phase A experience, now persisted
     /engagement/[id]
        /studio              // Phase B strategy studio
        /portal              // Phase C client command center
        /documents ; /workspace ; /tasks ; /library ; /consultant
     /console                // consultant superuser surface (role-gated)
/lib
  /design                    // locked tokens as Tailwind theme + shadcn config
  /auth ; /engagement ; /ai ; /knowledge ; /documents ; /workflow ; /notify ; /audit
/prisma/schema.prisma
```
- **Design system:** the locked tokens (`--ink/--navy/--gold/--blue`, Manrope/IBM Plex Mono, radii/shadows/eases, 1220px) become the Tailwind theme + shadcn/ui base. Prototype CSS is the reference; every component maps to these variables so public and authenticated areas are visually identical — one product, not four demos.
- **State:** server state via RSC + a typed data layer; minimal client state (Zustand/context) for interactive surfaces (Scope chat, generator). One session, one engagement context.

---

## 16. Testing & Quality

- **Unit:** scoring module, confidence function, authorization guard, DTO serializers (assert consultant-only fields never leak).
- **Integration:** engagement state machine transitions; workflow job chains (idempotency, gates hold); retrieval isolation (engagement A never retrieves engagement B).
- **E2E (Playwright):** the full journey — diagnosis → strategy → approval → portal — as one flow; role-based access (client cannot reach console; cannot see internal notes).
- **AI evals:** golden-set tests for agent outputs (schema conformance, no-fabrication, confidence calibration); regression on prompt/model changes.
- **Accessibility & performance:** axe-clean, keyboard paths, Lighthouse budgets carried over from the prototype (marketing ≥95).

---

## 17. Phased Build Roadmap (engineering)

| Phase | Scope | Exit criterion |
|---|---|---|
| **0 · Foundation** | Next.js app, design-system theme from locked tokens, Prisma schema, auth, one-app shell | Sign in; empty portal renders in locked design |
| **1 · Engagement + Diagnosis** | Engagement aggregate, deterministic scoring, persisted diagnosis, anon→lead promotion | A real diagnosis creates a stored Engagement |
| **2 · AI + Knowledge** | LLM provider abstraction, orchestrator + agents, Knowledge Engine + RAG, streaming workspace | Grounded, cited, confidence-tagged drafts generated |
| **3 · Studio + Review + Workflow** | Strategy studio, document versioning, consultant console + approval, workflow chain to proposal | AI draft → consultant approval → client release, automated |
| **4 · Portal + Generator + Docs** | Client command center, document generator + templates, PDF/DOCX rendering, tasks, collab | Client generates a doc; it routes to review; approved doc downloadable |
| **5 · Ops hardening** | Billing (Stripe), scheduling (Cal.com), notifications, analytics, audit UI, security review, load test | Production readiness sign-off |
| **6 · Wire the front door** | Connect homepage "Start assessment" CTA into the live journey | End-to-end public → client flow live |

**The homepage CTA connects only at Phase 6** — visitors enter a complete platform, never a partial one, exactly as instructed.

---

## 18. Open Decisions (for sign-off before Phase 0)
1. **Auth:** confirm Clerk vs Auth.js (default: Clerk).
2. **Jobs:** Inngest vs Trigger.dev (default: Inngest).
3. **Audience tiering:** enterprise-only vs enterprise + SME self-serve tier — affects pricing surfaces and proposal depth (the earlier P250/SME funnel can live as a lighter engagement type in the same model).
4. **Providers:** confirm OpenAI + Claude dual-provider from day one vs single-provider launch.
5. **Data residency:** default region and any enterprise residency commitments.
6. **Billing model:** per-engagement, subscription, or hybrid — determines Stripe object design.

---

*End of TDS v1.0. On approval of §18, engineering begins at Phase 0. The prototypes remain the frozen visual/UX blueprint; this document governs the build.*
