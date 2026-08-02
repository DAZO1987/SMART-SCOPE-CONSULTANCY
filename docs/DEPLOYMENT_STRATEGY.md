# SmartScope — Deployment Strategy

How the platform ships and runs. The guiding aim is a boring, repeatable, reversible
deployment that a small team can operate, scaling cleanly as load grows. The static
marketing site keeps its existing, separate, zero-ops deployment.

## 1. Environments

| Env | Purpose | Data |
|---|---|---|
| Local | Developer machines; Docker Compose (Postgres, Redis, app) | Seeded/synthetic |
| Preview | Per-pull-request ephemeral environment | Synthetic |
| Staging | Production mirror for QA + migrations rehearsal | Anonymised |
| Production | Live | Real |

Config is environment-variable driven (12-factor); no secrets in code. Secrets come
from a managed secret store, injected at deploy time.

## 2. Topology

- **Static site** stays on Netlify/Cloudflare Pages (keeps the Phase 1 `_headers`
  CSP/HSTS). Unchanged.
- **Next.js web app**: containerised, behind a CDN; SSR on managed compute.
- **NestJS API**: containerised, stateless, horizontally scalable behind a load
  balancer.
- **Workers** (BullMQ): separate container/scale group for async jobs (AI calls,
  document extraction, PDF generation, notifications).
- **PostgreSQL**: managed (primary + read replica when needed); `pgvector`
  extension.
- **Redis**: managed (cache + queues).
- **Object storage**: S3-compatible (AWS S3 / Cloudflare R2).

```mermaid
graph TD
  CDN["CDN / Edge"] --> WEB["Next.js (SSR)"]
  CDN --> SITE["Static marketing site"]
  WEB --> LB["Load balancer"]
  LB --> API1["API replica"]
  LB --> API2["API replica"]
  API1 --> PG[("Managed Postgres + replica")]
  API1 --> REDIS[("Managed Redis")]
  REDIS --> WK["Workers (autoscaled)"]
  API1 --> OBJ[("Object storage")]
```

## 3. CI/CD pipeline

```mermaid
graph LR
  PR["Pull request"] --> CI["CI: lint, typecheck, unit, contract, scans"]
  CI --> PREV["Ephemeral preview env"]
  PREV --> REV["Review + QA"]
  REV --> MAIN["Merge to main"]
  MAIN --> BUILD["Build + push image"]
  BUILD --> STG["Deploy staging + run migrations"]
  STG --> E2E["E2E smoke + migration verify"]
  E2E --> PROD["Promote to production"]
```

- **Migrations** run as a discrete, gated step (`prisma migrate deploy`) before the
  new image serves traffic; every migration is reviewed and reversible.
- **Image promotion**: the exact artifact tested in staging is promoted to prod (no
  rebuild).

## 4. Release strategy

- **Rolling deploys** by default (stateless API drains and replaces replicas).
- **Blue/green or canary** for risky releases (new tenant-facing surfaces, auth or
  billing changes): route a small slice, watch SLOs, then shift.
- **Feature flags** decouple deploy from release; new modules ship dark and are
  enabled per-tenant (mirrors how the chatbot/assessment already ship behind config
  toggles).
- **Backward-compatible migrations** (expand/contract): add columns first, deploy
  code that writes both, backfill, then drop — so rollback never loses data.

## 5. Scaling & cost

- API and workers autoscale on CPU/queue-depth; DB scales vertically then via read
  replicas; heavy AI/PDF work is isolated on workers so it never degrades request
  latency.
- Per-tenant AI quotas and caching cap variable cost.
- Largest enterprise tenants can be moved to a dedicated DB/schema without code
  change.

## 6. Rollback

Every deploy is one command to roll back (previous image + reverse-compatible
schema). Because migrations are expand/contract and images are promoted unchanged,
rollback is safe and fast. DR for data loss is covered in `DISASTER_RECOVERY.md`.
