# SmartScope — Consultant Portal Architecture (v2)

The Consultant Portal is where SmartScope's **internal** consultants do their work
— and, critically, where they collaborate with AI before anything reaches a client.
It is organised around departments and the draft → approval → delivery workflow.

## 1. Who and what

- **Actor:** a `User` with the `consultant` role, linked 1:1 to a `Consultant`
  record that belongs to a `Department`. A consultant may also be a **department
  manager** (`isManager`).
- **Phase 1:** all consultants are internal (`type = INTERNAL`, pre-verified). The
  schema reserves `type = EXTERNAL` + verification so a future marketplace needs no
  redesign.
- **Access:** permissions (`requests:*`, `drafts:*`, `approvals:*`,
  `clients:read`, `documents:read`, `messaging:*`) **plus ownership** — a consultant
  sees the clients, requests, and drafts assigned to them or their department.
  Managers see their whole department. RLS enforces tenant isolation underneath.

## 2. The AI Workspace (the defining feature)

Where consultants work *with* AI, never letting it work *for* the client directly.

```mermaid
sequenceDiagram
  participant C as Consultant
  participant W as AI Workspace
  participant A as Dept AI Assistant
  participant Q as Approval Queue
  participant Cl as Client
  C->>W: open service request
  C->>A: run assistant (intake / draft)
  A-->>W: AiDraft (status=DRAFT) + citations
  C->>W: edit / request changes / iterate
  C->>Q: submit for approval
  Q->>C: consultant approves + digital sign-off
  Q-->>Cl: Deliverable released (APPROVED → DELIVERED)
```

In the workspace a consultant can: run any assistant for their department, generate
and iterate drafts (reports, contracts, proposals, summaries, checklists, emails,
action plans, working papers), compare document versions, pull from the Knowledge
Centre and templates, and attach drafts to a `ServiceRequest`.

## 3. Draft Queue & Approval Queue

Two queues make the workflow visible and enforce the control point:

- **AI Draft Queue** — drafts in progress (`DRAFT`, `IN_REVIEW`,
  `CHANGES_REQUESTED`) the consultant is iterating on.
- **Approval Queue** — drafts/deliverables awaiting a sign-off decision. Approval
  records the reviewer, decision, comments, `signedOffAt`, and a `signatureHash`
  (digital sign-off). Only an `APPROVED` draft can become a delivered `Deliverable`.

This is the system guarantee behind "consultants approve and deliver."

## 4. Portal surface

| Area | Backed by |
|---|---|
| Dashboard | Aggregated assignments, deadlines, queue counts |
| Calendar | Appointments |
| Assigned clients & requests | CRM + ServiceRequest (ownership-scoped) |
| Projects & tasks | Delivery context |
| AI Workspace | AI Services + AiDraft |
| Document review | Document Vault (read) + Extraction |
| Report / proposal generator | AI assistants → AiDraft → Deliverable |
| Knowledge base | Knowledge Centre (internal + templates) |
| Internal notes | Activity / private notes |
| Approval Queue | Approval + digital sign-off |
| Performance dashboard | Reviews, SLAs, throughput |
| Time tracking | TimeEntry |
| Revenue metrics | Invoices + TimeEntry (billable) |

## 5. Departments & managers

Each department (Business Advisory, Finance & Accounting, Legal, Tax, HR,
Marketing, Funding Advisory, IT, Environmental, Health & Safety) has a manager, a
roster of consultants, its own AI assistant, templates, knowledge base, reports,
and a performance dashboard. Managers assign incoming `ServiceRequest`s to
consultants by skill and `capacity`, and oversee the approval queue for quality.

## 6. AI-assisted, human-approved (the rule)

AI **drafts**; the consultant **edits, approves, and signs off**. AI never delivers
to the client for anything requiring professional judgment. For Legal/Finance/Tax
this is mandatory; the only content that may bypass sign-off is purely
administrative/informational, and it is explicitly flagged as such.

## 7. Performance, time & revenue

- **Time tracking** (`TimeEntry`) captures effort per request — productivity insight
  now, billing input later.
- **Performance**: throughput (drafts approved), review turnaround, SLA adherence,
  client feedback. The AI's purpose is measured here: faster, more consistent
  consultant output, not fewer consultants.
- **Revenue metrics**: billable time + invoices per consultant/department.

## 8. Frontend & integration

Same Next.js app, role-gated `/consultant/*` routes, shared design tokens, the same
versioned REST API and WebSocket namespace (new-assignment and approval
notifications). The **Administrator Portal** is a thin `admin` role over the same
contexts (department setup, staff management, oversight of the approval queue,
Knowledge Centre moderation, billing, audit) — not a separate system.
