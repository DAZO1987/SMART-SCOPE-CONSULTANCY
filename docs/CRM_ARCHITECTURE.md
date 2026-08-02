# SmartScope — CRM Architecture

The CRM is the connective tissue between the public website, the AI advisors, the
assessment, and the consultant marketplace. Its job: capture every lead, never
lose one, qualify and route it to the right consultant, and track it through to a
won engagement and an ongoing client. It is the first platform module to build
because it converts the traffic Phase 1/2 already drives.

## 1. Domain model

Owns: `Lead`, `Activity`, and the conversion into `Business`/`Project` (handed to
the delivery context). Consumes consultant data (read-only) for assignment. See
`DATABASE_SCHEMA.md`.

## 2. Lead lifecycle

```mermaid
stateDiagram-v2
  [*] --> New
  New --> Contacted: first outreach
  Contacted --> Qualified: fit confirmed
  Qualified --> ProposalSent: proposal issued
  ProposalSent --> Won: accepted
  ProposalSent --> Lost: declined / no response
  Qualified --> Lost: not a fit
  Won --> [*]
  Lost --> [*]
```

Every transition emits a domain event (`LeadCreated`, `LeadQualified`,
`LeadConverted`, …) consumed by notifications, the health projector, and analytics.

## 3. Capture — one front door, many sources

All intake converges on a single `Lead` record with a `source`:

```mermaid
graph LR
  W["Website contact form"] --> API["/public/leads"]
  M["Lead-magnet (checklist)"] --> API
  A["Funding Readiness Assessment"] --> API
  B["Chatbot / AI escalation"] --> API
  WA["WhatsApp inbound"] --> API
  API --> L[("Lead")]
  L --> SCORE["Lead scoring"]
  SCORE --> ASSIGN["Consultant assignment"]
```

The existing site's `SUBMIT_ENDPOINT` and `assessment.toLead()` already produce
the right shape; the chatbot's escalation produces a lead too. This is why Phase 2
standardised on one lead contract.

## 4. Lead scoring

A transparent, rules-first score (0–100) — explainable beats a black box at this
stage:

- **Fit signals**: business stage, sector, declared need vs. service catalogue.
- **Intent signals** (from the analytics layer): assessment completed, lead-magnet
  downloaded, pricing viewed, repeat visits, WhatsApp click.
- **Readiness**: funding-readiness score if an assessment exists.

Scores bucket leads (hot/warm/cold) to prioritise consultant follow-up. The model
is versioned; an ML ranking can replace the rules later without changing the
pipeline (same swap pattern used elsewhere).

## 5. Assignment & routing

Match each qualified lead to a verified consultant by **category** (need →
`ConsultantCategory`), **availability/capacity**, **language**, and **location**.
Rules first; the AI matchmaking flow (`AI_ARCHITECTURE.md`) can enrich ranking.
Round-robin within an equally-matched set prevents overload, respecting each
consultant's `capacity`.

## 6. Pipeline, activities & tasks

- A Kanban pipeline over `Lead.status` for the consultant/admin portals.
- `Activity` records notes, calls, emails, tasks, follow-ups, with `dueAt`/`doneAt`
  driving reminders via the Notification Centre.
- SLA timers (e.g. "first response within 1 business day") raise notifications and
  feed retention metrics.

## 7. Conversion → client, service requests & delivery

`POST /leads/{id}:convert` creates/links a `Business`, optionally starts a
`Subscription`, invites the client user, and opens the first `ServiceRequest`.
Emits `LeadConverted`.

From here the consulting workflow takes over: each `ServiceRequest` is routed to a
**department** and an internal **consultant**, moves through the documented client
journey (AI intake → analysis → draft preparation → consultant review → approval →
delivery), and is fulfilled via the AI draft → approval → sign-off pipeline in
`AI_ARCHITECTURE.md`. The CRM retains the relationship and customer-success signals
(renewals, retention, referrals); the Service Delivery context owns the work
itself.

```mermaid
graph LR
  CONV["Lead converted"] --> BIZ[("Business")]
  BIZ --> SR["ServiceRequest"]
  SR --> DEPT["Department routing"]
  DEPT --> CONS["Internal consultant"]
  CONS --> WF["AI draft → approval → deliverable"]
```

## 8. Metrics

Conversion rate by source and consultant, time-in-stage, SLA adherence, win/loss
reasons, pipeline value, and retention/renewal — surfaced in Reporting and used to
tune scoring and routing. Because the website's analytics events already fire,
source attribution works from day one once the lead backend is live.

## 9. Build note

The single highest-ROI step in the entire roadmap is wiring the website forms to
this CRM (even a thin first version). It is hours of work and it stops the current
silent loss of every lead. See `IMPLEMENTATION_PLAN.md`, Phase A.
