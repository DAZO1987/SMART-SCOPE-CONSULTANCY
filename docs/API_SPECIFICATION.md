# SmartScope — API Specification

Conventions and the resource surface for the platform API. The API is a versioned
REST interface served by the NestJS gateway, with WebSocket channels for realtime.
GraphQL is deliberately deferred (REST first; the resource model below is
GraphQL-compatible if a BFF needs it later).

## Conventions

- **Base:** `https://api.smartscope.africa/v1` — the major version is in the path;
  breaking changes bump the version, additive changes do not.
- **Auth:** `Authorization: Bearer <JWT>` issued by the managed auth provider.
  The gateway validates the token, resolves tenant + permissions, and injects
  request context. Tenant is taken from the token, **never** from a client-set
  header or body.
- **Tenancy:** all data endpoints are implicitly tenant-scoped server-side via RLS.
- **Content type:** `application/json`; document up/download uses pre-signed URLs.
- **Idempotency:** mutating POSTs accept `Idempotency-Key`; required on payment
  and webhook endpoints.
- **Pagination:** cursor-based — `?limit=20&cursor=<opaque>`; responses return
  `{ data: [...], nextCursor }`.
- **Filtering/sorting:** `?status=qualified&sort=-createdAt`.
- **Errors:** RFC 9457 problem+json:
  ```json
  { "type": "https://errors.smartscope.africa/validation",
    "title": "Validation failed", "status": 422,
    "detail": "email must be valid", "errors": [{ "field": "email", "code": "invalid" }] }
  ```
- **Rate limits:** per-tenant and per-user token buckets; AI endpoints have a
  separate per-tenant quota. `429` with `Retry-After`.

## Resource surface (representative, not exhaustive)

| Domain | Resource | Methods |
|---|---|---|
| Identity | `/me`, `/tenants/{id}`, `/roles`, `/permissions`, `/memberships` | GET/POST/PATCH/DELETE |
| Departments | `/departments`, `/departments/{id}`, `/departments/{id}/consultants` | GET/POST/PATCH |
| Service requests | `/service-requests`, `/service-requests/{id}`, `/service-requests/{id}:assign` | GET/POST/PATCH |
| AI workspace | `/ai/assistants/{dept}/drafts`, `/drafts/{id}`, `/drafts/{id}:submit` | GET/POST/PATCH |
| Approvals | `/drafts/{id}:approve`, `/drafts/{id}:request-changes`, `/approvals` | POST/GET |
| Deliverables | `/deliverables`, `/deliverables/{id}:deliver` | GET/POST |
| CRM | `/leads`, `/leads/{id}`, `/leads/{id}/activities`, `/leads/{id}:convert` | GET/POST/PATCH |
| Public intake | `/public/leads` (unauthenticated; the website posts here) | POST |
| Consultants | `/consultants`, `/consultants/{id}`, `/consultants/{id}/availability`, `/consultants/{id}/reviews` | GET/POST/PATCH |
| Appointments | `/appointments`, `/appointments/{id}`, `/appointments/{id}:cancel` | GET/POST/PATCH |
| Projects | `/projects`, `/projects/{id}`, `/projects/{id}/milestones`, `/projects/{id}/invoices` | GET/POST/PATCH |
| Proposals | `/proposals`, `/proposals/{id}:send`, `/proposals/{id}:accept` | GET/POST |
| Assessments | `/assessments`, `/assessments/{id}`, `/assessments/{id}/report.pdf` | GET/POST |
| Documents | `/documents`, `/documents/{id}`, `/documents/{id}/versions`, `/documents:upload-url` | GET/POST |
| Business health | `/businesses/{id}/health` | GET |
| AI | `/ai/advisors/{advisor}/messages`, `/ai/escalations` | POST |
| Knowledge | `/knowledge/articles`, `/knowledge/search` | GET |
| Messaging | `/threads`, `/threads/{id}/messages` | GET/POST |
| Notifications | `/notifications`, `/notifications/{id}:read` | GET/POST |
| Billing | `/plans`, `/subscriptions`, `/invoices`, `/billing/webhook` | GET/POST |
| Audit | `/audit-logs` (admin) | GET |

## Selected contracts

### Public lead intake (the website → platform)
The existing static site already collects and validates leads; this is the
endpoint its `SUBMIT_ENDPOINT` targets. Unauthenticated, heavily rate-limited,
captcha-gated, writes a `Lead(source=MAIN_CONTACT_FORM|...)`.

```
POST /v1/public/leads
{ "fullName","email","phone","companyName","stage","need","source","details" }
→ 202 { "id": "lead_..." }   // 202: queued for processing + notification
```

### Document upload (pre-signed, vault-safe)
```mermaid
sequenceDiagram
  participant C as Client App
  participant API
  participant S3 as Object Storage
  C->>API: POST /documents:upload-url {name,type,sizeBytes,checksum}
  API->>API: authz + tenant scope + virus-scan policy
  API-->>C: { uploadUrl, documentId, versionId }
  C->>S3: PUT file to uploadUrl (direct, never via API)
  C->>API: POST /documents/{id}/versions:commit {versionId}
  API->>API: enqueue extraction job (BullMQ)
  API-->>C: 201 { document }
```

### AI draft generation + consultant approval (internal workflow)
AI prepares; a consultant approves and delivers. Drafts are internal until signed
off.
```
POST /v1/ai/assistants/legal/drafts
{ "serviceRequestId", "type":"CONTRACT", "inputs": { ... } }
→ 201 { "draftId", "status":"DRAFT", "citations":[...] }

POST /v1/drafts/{id}:approve            // consultant only; records digital sign-off
{ "comments?" }
→ 200 { "draftId", "status":"APPROVED", "signedOffAt", "signatureHash" }

POST /v1/deliverables/{id}:deliver      // releases the approved artifact to client
→ 200 { "deliverableId", "status":"DELIVERED", "deliveredAt" }
```
The API enforces the state machine: a deliverable cannot be delivered unless its
source draft has an `APPROVED` approval with a signature.

```mermaid
sequenceDiagram
  participant Co as Consultant
  participant API
  participant AI as AI Service
  Co->>API: POST /ai/assistants/legal/drafts
  API->>AI: generate (RAG, guardrails)
  AI-->>API: draft + citations
  API-->>Co: 201 draft (DRAFT)
  Co->>API: POST /drafts/{id}:approve (sign-off)
  API-->>Co: 200 APPROVED + signatureHash
  Co->>API: POST /deliverables/{id}:deliver
  API-->>Co: 200 DELIVERED
```

### Lead conversion (CRM → delivery)
```
POST /v1/leads/{id}:convert  { "businessName", "planKey?" }
→ 201 { "businessId", "clientUserInvited": true }
```
Creates/links a `Business`, optionally a `Subscription`, invites the client user,
and emits `LeadConverted` (consumed by the health projector and notifications).

## Realtime (WebSocket)

- Namespace `/ws` authenticated by the same JWT.
- Channels: `thread:{id}` (messages, typing, read receipts), `notifications:{userId}`,
  `presence:{tenantId}`.
- Server emits domain events; clients never trust client-emitted authority.

## Webhooks (inbound)

- `POST /v1/billing/webhook` — payment provider events (signature-verified,
  idempotent) reconcile `Subscription`/`Invoice`. The platform treats the
  provider as the source of truth for payment state.
- All webhook handlers verify signatures, are idempotent, and respond fast
  (work is enqueued).

## Versioning & deprecation

Additive by default. Breaking changes ship under `/v2` with an overlap window and
`Deprecation`/`Sunset` headers on `/v1`. DTOs are explicit (no leaking Prisma
models); response shapes are owned by the interface layer, decoupled from storage.
