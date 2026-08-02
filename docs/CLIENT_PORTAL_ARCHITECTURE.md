# SmartScope — Client Portal Architecture

The Client Portal is the SME's home in SmartScope: where a business owner sees
their health scores, works with consultants, manages documents, and pays. It is
built on the Identity, CRM, Delivery, Document, and Billing contexts — it owns
little data itself and instead composes those contexts behind a clean,
role-scoped UI.

## 1. Who and what

- **Actor:** a `User` with the `client` role, scoped to one (or more) `Business`.
- **Access:** RBAC permissions (`business:read/write`, `documents:*`,
  `appointments:*`, `invoices:read`, `ai:use`) plus ownership checks limiting a
  client to *their* business's data. RLS guarantees tenant isolation underneath.

## 2. Capabilities (mapped to contexts)

| Capability | Backed by |
|---|---|
| Request consulting services | Service Delivery (ServiceRequest) |
| Manage business profile | Business context |
| Business Health Dashboard | Business Health read-model |
| Book appointments | Appointments + Consultant availability |
| Upload & manage documents | Document Vault (pre-signed URLs) |
| Track projects & requests | Delivery + Service Delivery contexts |
| Pay invoices | Billing (hosted checkout) |
| Receive final reports | Deliverables (consultant-approved) |
| View AI summaries **approved by a consultant** | Service Delivery (Deliverable) |
| Review consultant recommendations | Service Delivery |
| Secure chat with consultants | Messaging (WebSocket) |
| Complete assessments | Funding Readiness |
| Download templates | Knowledge Centre |
| Notifications & reminders | Notification Centre |

## 3. Dashboard composition

The landing view is the **Business Health Dashboard** — a single read from the
`business_health` snapshot plus a few recent-activity queries, so it loads in one
round trip rather than fanning out to every module live.

```mermaid
graph TD
  DASH["Client Dashboard"] --> H["Health snapshot (scores)"]
  DASH --> ACT["Recent activity"]
  DASH --> DEAD["Upcoming deadlines"]
  DASH --> REC["AI + consultant recommendations"]
  DASH --> CTA["Next best actions"]
```

Scores shown: Business Health, Funding Readiness, Financial, Compliance, Tax, HR,
Legal, Risk, Growth — each with a trend and a "what to do next" link that deep-links
into the relevant flow (e.g. low Funding Readiness → the assessment or a
consultant referral).

## 4. Key flows

**Onboarding** (post lead-conversion): accept invite (managed auth) → confirm
business profile → optional first assessment → dashboard. Minimal friction; the
profile is pre-filled from the lead.

**Document upload:** pre-signed direct-to-storage upload, then async extraction
surfaces a summary, missing-document hints, and risk flags in the vault — never
blocking the UI.

**Working with a consultant:** book an appointment against real availability,
exchange messages in a secure thread, receive deliverables/reports, and approve
proposals — all within the portal.

## 5. Frontend architecture

- **Next.js (App Router)**, server components for data-heavy reads, client
  components for interactive widgets (chat, assessment, uploads).
- Shared design tokens from `DESIGN_SYSTEM.md` — the portal inherits the brand
  without re-deriving it; multi-tenant theming is token swaps.
- Reuses the already-built `assessment.js` engine logic (ported to a React island)
  and the chatbot pattern.
- Strict separation: the portal calls the versioned REST API only; no direct DB
  access; DTOs decouple UI from storage.

## 6. Performance & offline-tolerance

- Cache the health snapshot and knowledge content at the edge; revalidate on
  events.
- Optimistic UI for messaging and task updates; reconcile on WebSocket confirm.
- Graceful degradation: if AI or a non-critical module is down, the dashboard
  still renders core data (the same resilience philosophy as the Phase 1 no-JS
  fallback).

## 7. Security specifics

- Every request authorised by permission **and** business-ownership.
- Document access only via short-lived pre-signed URLs minted after authorization.
- No payment data handled in-portal; checkout is hosted and redirected.
- All client actions audited.
