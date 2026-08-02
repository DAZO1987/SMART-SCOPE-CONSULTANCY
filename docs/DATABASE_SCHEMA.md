# SmartScope — Database Schema

PostgreSQL via Prisma. This document is the authoritative data model; the runnable
schema lives at `prisma/schema.prisma` (kept in sync with the entities here). It
is coherent with the TypeScript contracts already in `types/platform.ts`.

## Design rules

- **Every tenant-owned table carries `tenantId`** and is protected by PostgreSQL
  Row-Level Security (see `SECURITY_ARCHITECTURE.md`). The model below marks
  tenant-scoped tables explicitly.
- **Money is stored in minor units** (`amountMinor:int`) with an explicit
  `currency` — never floats.
- **Timestamps** are `timestamptz`. All tables have `createdAt`; mutable tables
  have `updatedAt`.
- **Soft delete** (`deletedAt`) on user-recoverable entities (documents,
  messages); hard delete is an admin/audited operation only.
- **Enums** are Postgres enums via Prisma for closed sets.
- **IDs** are `cuid()` strings (sortable-ish, opaque, collision-safe).

## Entity-relationship overview

```mermaid
erDiagram
  TENANT ||--o{ USER : has
  TENANT ||--o{ BUSINESS : owns
  USER ||--o{ MEMBERSHIP : has
  ROLE ||--o{ MEMBERSHIP : grants
  ROLE ||--o{ ROLE_PERMISSION : has
  PERMISSION ||--o{ ROLE_PERMISSION : in

  BUSINESS ||--o{ LEAD : generates
  BUSINESS ||--o{ PROJECT : has
  BUSINESS ||--o{ ASSESSMENT : takes
  BUSINESS ||--o{ DOCUMENT : stores
  BUSINESS ||--|| BUSINESS_HEALTH : snapshot

  LEAD ||--o{ ACTIVITY : logs
  LEAD }o--|| CONSULTANT : assigned

  CONSULTANT ||--o{ APPOINTMENT : attends
  BUSINESS ||--o{ APPOINTMENT : books
  CONSULTANT ||--o{ AVAILABILITY : sets
  CONSULTANT ||--o{ REVIEW : receives
  DEPARTMENT ||--o{ CONSULTANT : staffs
  DEPARTMENT ||--o| CONSULTANT : "managed by"

  BUSINESS ||--o{ SERVICE_REQUEST : raises
  DEPARTMENT ||--o{ SERVICE_REQUEST : handles
  CONSULTANT ||--o{ SERVICE_REQUEST : assigned
  SERVICE_REQUEST ||--o{ AI_DRAFT : produces
  AI_DRAFT ||--o{ APPROVAL : "reviewed by"
  AI_DRAFT ||--o| DELIVERABLE : "becomes"
  CONSULTANT ||--o{ APPROVAL : "signs off"
  DELIVERABLE }o--|| BUSINESS : "delivered to"
  CONSULTANT ||--o{ TIME_ENTRY : logs

  PROJECT ||--o{ MILESTONE : contains
  PROJECT ||--o{ PROPOSAL : from
  PROJECT ||--o{ INVOICE : bills

  BUSINESS ||--o{ SUBSCRIPTION : on
  SUBSCRIPTION }o--|| PLAN : of
  SUBSCRIPTION ||--o{ INVOICE : issues

  THREAD ||--o{ MESSAGE : contains
  USER ||--o{ MESSAGE : sends

  DOCUMENT ||--o{ DOCUMENT_VERSION : versioned
  DOCUMENT ||--o{ EXTRACTION : analyzed

  KNOWLEDGE_ARTICLE ||--o{ ARTICLE_TAG : tagged
  USER ||--o{ AUDIT_LOG : actor
  USER ||--o{ NOTIFICATION : receives
```

## Core domains

### Identity, tenancy & RBAC
- **Tenant** — the top isolation boundary (SmartScope itself is the first tenant;
  later, partner firms/institutions). `id, name, slug, status, createdAt`.
- **User** — a person; belongs to a tenant via Membership. Auth identity is the
  external provider's subject (`authSubject`), so we never store passwords.
- **Role / Permission / RolePermission / Membership** — RBAC. Roles are
  per-tenant; permissions are global strings (`crm:lead:read`). Membership links
  `(user, tenant, role)`.

### Business (the SME)
- **Business** — the SME record (a client's company). `stage`, profile fields,
  links to assessments, documents, projects.
- **BusinessHealth** — 1:1 read-model snapshot of all scores for the dashboard.

### CRM
- **Lead** — capture → qualification → conversion. `source, status, score,
  assignedConsultantId, businessId?`.
- **Activity** — notes, calls, tasks, follow-ups against a lead/business.

### Departments & internal consultants
- **Department** — a SmartScope operating department (Business Advisory, Finance &
  Accounting, Legal, Tax, HR, Marketing, Funding Advisory, IT, Environmental,
  Health & Safety). Has a manager, members, its own AI assistant, templates, and
  knowledge.
- **Consultant** — an **internal** staff member (`type = INTERNAL`, pre-verified)
  belonging to a department; may be a department manager. Marketplace fields
  (`rateMinor`, `verificationStatus`, `type = EXTERNAL`) are present but optional,
  so a verified external marketplace can be switched on later with no rewrite.
- **Availability / Review** — booking slots and post-engagement feedback.

### Client journey & AI workflow (the spine)
- **ServiceRequest** — a client's request for consulting work, moving through the
  documented `JourneyStage` (client request → AI intake → analysis → info
  collection → draft prep → department assignment → consultant review →
  discussion → approval → final deliverable → feedback → CRM update).
- **AiDraft** — an AI-produced working artifact (report, contract, proposal,
  summary, checklist, email, action plan, working paper, meeting summary,
  template). **Always a draft** (`status` DRAFT…APPROVED) until a consultant signs
  off; records the assistant and model used, for audit.
- **Approval** — a consultant's review decision and **digital sign-off**
  (`signedOffAt`, `signatureHash`) on a draft or deliverable.
- **Deliverable** — the consultant-approved artifact actually delivered to the
  client; links back to its source draft and the approving consultant.
- **TimeEntry** — consultant time tracking (productivity now, billing later).

### Delivery
- **Project / Milestone / Proposal / Invoice** — engagement lifecycle.
- **Appointment** — booking between a business and a consultant.

### Assessment & funding
- **Assessment** — answers, overall + section scores, band, `configVersion`.
  Mirrors the running `assessment.js` output and `types/platform.ts`.

### Documents
- **Document / DocumentVersion / Extraction** — vault with version history and
  AI extraction results (summary, extracted fields, risk flags).

### Collaboration & comms
- **Thread / Message** — secure messaging (WebSocket-backed).
- **Notification** — multi-channel dispatch + read state.

### Billing
- **Plan / Subscription / Invoice** — plans, per-business subscriptions, invoices
  reconciled from payment-provider webhooks.

### Knowledge & audit
- **KnowledgeArticle / ArticleTag** — knowledge centre; `embedding vector` for AI
  search (pgvector).
- **AuditLog** — immutable; append-only; `(actor, tenant, action, entity,
  hashBefore, hashAfter, at)`.

## Indexing & performance notes

- Composite indexes lead with `tenantId` (e.g. `@@index([tenantId, status])` on
  Lead) so tenant-scoped queries stay selective.
- `KnowledgeArticle.embedding` uses an `ivfflat`/`hnsw` index (pgvector) for
  similarity search.
- High-write tables (AuditLog, Message, Notification) are candidates for monthly
  partitioning once volume warrants; the schema avoids cross-partition FKs there.

## Migrations & seeding

- Prisma Migrate for schema evolution; every migration reviewed and reversible.
- A seed creates the SmartScope tenant, baseline roles/permissions, the live
  service catalogue, and imports the existing `/content/*.json` (insights, case
  studies) as `KnowledgeArticle`s — connecting Phase 1/2 content to the platform.

> The full runnable schema is in `prisma/schema.prisma`. It is intentionally the
> *foundational* set of models (the entities above). Domain-specific value
> objects and a few high-volume sub-tables are documented in the per-module files
> and added as their phases are implemented, to avoid shipping unused tables.
