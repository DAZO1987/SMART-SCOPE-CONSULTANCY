# SmartScope — Disaster Recovery Plan

What we do when something serious breaks: data loss, a region outage, a bad deploy,
a security incident. The plan favours managed services with strong built-in
durability, clear recovery objectives, and **rehearsed** procedures — an untested
backup is not a backup.

## 1. Recovery objectives

| Tier | Examples | RPO (max data loss) | RTO (max downtime) |
|---|---|---|---|
| Critical | Postgres (clients, deliverables, audit, billing) | ≤ 5 min | ≤ 1 hour |
| Important | Object storage (documents) | ≤ 15 min | ≤ 4 hours |
| Standard | Redis cache/queues | Cache: 0 (rebuildable); Queues: ≤ 5 min | ≤ 1 hour |
| Static site | Marketing site | 0 (in git) | minutes (redeploy) |

These are starting targets, ratified with the business and revisited as scale grows.

## 2. Backups

- **PostgreSQL:** managed automated backups + **point-in-time recovery (PITR)** via
  WAL, giving the ≤ 5 min RPO. Daily full snapshots retained per policy; periodic
  restore drills.
- **Object storage:** versioning + cross-region replication; lifecycle rules retain
  prior document versions (the vault is version-history-critical).
- **Redis:** treated as rebuildable cache; durable queues use AOF persistence, and
  job producers are idempotent so re-runs are safe.
- **Secrets/config:** stored in the managed secret store with its own backup;
  infrastructure is defined as code (reproducible).
- **Backup integrity:** backups are encrypted, access-controlled, and **test-
  restored on a schedule** — a restore that has never been run is assumed broken.

## 3. Failure scenarios & response

| Scenario | Response |
|---|---|
| Bad deploy | Roll back to previous image; reverse-compatible (expand/contract) migrations make this safe and fast (see `DEPLOYMENT_STRATEGY.md`) |
| Data corruption / bad migration | PITR to just before the event; replay idempotent jobs from queues |
| DB primary failure | Managed failover to standby; readiness probes drain traffic until healthy |
| Region outage | Restore into a secondary region from cross-region backups/replicas; DNS/CDN failover |
| Object storage loss | Restore from versioned/replicated copy |
| Compromised credential | Rotate via secret store; revoke provider tokens; audit-log review; forced re-auth |
| Provider outage (auth/AI/payments) | Degrade gracefully: queue work, disable affected feature, show status; reconcile on recovery |

## 4. Security incident response (summary)

Detect (monitoring/security alerts) → contain (revoke/rotate, isolate) →
eradicate → recover (from clean backups) → review (blameless post-mortem). The
immutable `AuditLog` supports forensic reconstruction. Tenant isolation (RLS +
storage prefixing) limits blast radius to, at most, the affected tenant. A breach
notification process is defined as the platform expands across jurisdictions.

## 5. High availability (reducing the need for DR)

- Stateless API + multiple replicas across availability zones.
- Managed Postgres with a standby for automatic failover.
- Workers and queues so transient failures retry rather than fail.
- Health checks remove unhealthy instances automatically.

## 6. Runbooks & rehearsal

Each critical scenario has a step-by-step runbook (linked from alerts). DR is
**rehearsed**: scheduled restore drills, a periodic game-day exercising failover and
rollback, and post-incident reviews that feed fixes back into the runbooks. On-call
rotation, escalation contacts, and communication templates are maintained alongside.

## 7. Ownership

DR objectives, backup health, and drill cadence are reviewed at each phase boundary
in `IMPLEMENTATION_PLAN.md`. No critical data store goes live without automated
backups, a tested restore, and a runbook.
