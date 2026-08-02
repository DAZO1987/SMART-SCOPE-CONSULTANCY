# SmartScope — Monitoring & Observability Strategy

You cannot operate what you cannot see. Observability is wired in from the first
service, not bolted on after the first incident. Three pillars — metrics, logs,
traces — plus product analytics and alerting tied to user-facing SLOs.

## 1. The three pillars

- **Tracing (OpenTelemetry):** every request carries a trace across the API,
  workers, DB, and external calls (auth, AI, payments, storage). A trace ID is on
  every log line, so any error is one click from its full context. Essential in a
  modular monolith to see cross-module timing before deciding what to extract.
- **Metrics:** RED for services (Rate, Errors, Duration) and USE for resources
  (Utilisation, Saturation, Errors), plus domain metrics (drafts generated, drafts
  approved, time-to-approval, leads captured, assessments completed).
- **Logs:** structured JSON, correlated by trace + tenant + request id. **No
  secrets or raw PII in logs** (scrubbed at the logger); audit goes to the
  immutable `AuditLog`, not application logs.

All three flow to a managed APM/log sink so the team runs no observability infra.

## 2. SLOs (what we promise, what we watch)

| Journey | SLI | Initial SLO |
|---|---|---|
| Public lead capture | success rate of `POST /public/leads` | ≥ 99.9% |
| App API | p95 latency / error rate | < 400 ms / < 0.5% |
| AI draft generation | job success / p95 duration | ≥ 99% / < 30 s |
| Document upload→available | scan+extract completion | < 2 min p95 |
| Billing webhook | processed & reconciled | ≥ 99.9%, 0 lost |

Error budgets gate risky releases: burn the budget, slow down.

## 3. Domain & business dashboards

Beyond infra: a consulting-operations view — service requests by stage and
department, approval-queue depth and turnaround, consultant throughput and
utilisation, lead→client conversion, assessment completions. These make the
"AI makes consultants faster" thesis measurable, and feed the per-department
performance dashboards.

## 4. Alerting

- **Symptom-based, user-facing alerts** (SLO burn, elevated 5xx, queue backlog,
  webhook failures) page on-call; cause-based noise does not.
- **Security alerts:** auth anomalies, RLS policy errors, repeated authZ denials,
  spikes in pre-signed-URL minting, payment signature failures.
- **AI cost/quota alerts:** per-tenant spend and token anomalies.
- Every alert links to a runbook (see `DISASTER_RECOVERY.md` and per-service
  runbooks).

## 5. Health checks & uptime

- Liveness/readiness probes on API and workers (readiness fails if DB/Redis
  unreachable, so the LB stops routing).
- Synthetic checks hit the public lead endpoint and a logged-in app smoke path.
- Dependency health (auth, AI, payments, storage) surfaced on a status view;
  graceful degradation when a non-critical dependency is down (same philosophy as
  the site's no-JS fallback).

## 6. Audit vs. monitoring (kept separate)

Monitoring answers "is the system healthy?"; audit answers "who did what?". They
have different retention, access controls, and tamper guarantees. The immutable
`AuditLog` is never used as a debugging log and vice-versa.

## 7. Rollout

Observability lands in Phase A (foundations) with the first service: tracing,
structured logging, RED metrics, and the lead-capture SLO. Domain dashboards and
AI-cost monitoring arrive with their features. No module ships without health
checks, metrics, and a runbook.
