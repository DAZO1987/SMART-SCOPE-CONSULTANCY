# SmartScope — Technical Standards

The concrete conventions that keep the codebase consistent regardless of who writes
it. Where `DEVELOPER_GUIDELINES.md` covers process, this covers the technical
specifics.

## 1. Languages & runtime

- **TypeScript everywhere**, `strict` mode on; no implicit `any`; shared types in a
  `packages/types` workspace consumed by both web and API (and aligned with
  `types/content.ts` / `types/platform.ts`).
- Node LTS; ES modules; target current evergreen browsers for the web app (the
  static site's broader support is preserved separately).

## 2. API standards

- **REST, versioned in the path** (`/v1`), JSON, RFC 9457 problem+json errors.
- **Cursor pagination** (`limit` + opaque `cursor`); never offset for large sets.
- **DTOs are explicit** and validated (class-validator/zod); Prisma models never
  leak across the interface boundary.
- **Idempotency keys** on mutating POSTs that may be retried (payments, webhooks).
- Tenant is derived from the token, never from client input.
- OpenAPI is generated/maintained and is the contract; breaking changes bump the
  version with a deprecation window.

## 3. Database standards

- Naming: models PascalCase singular; fields camelCase; enums SCREAMING_SNAKE
  values.
- Every tenant-owned table: `tenantId` + RLS policy; composite indexes lead with
  `tenantId`.
- Money: `amountMinor:Int` + `currency`; time: `timestamptz`; ids: `cuid()`; soft
  delete via `deletedAt` only where recovery matters.
- No business logic in the database beyond constraints, RLS, and integrity; logic
  lives in the domain layer.

## 4. Security standards

- AuthZ checks are **permission-based** (`area:resource:action`) plus
  resource-ownership predicates; never role-name string checks in handlers.
- Secrets only from the secret store; never logged; never client-side.
- All external input untrusted and validated; output encoded; uploads scanned.
- TLS in transit; encryption at rest; least-privilege DB and service roles.
- Audit every state-changing action to the immutable `AuditLog`.

## 5. Frontend standards

- Next.js App Router; server components for data reads, client components for
  interactivity; no secrets in client bundles.
- **Design tokens are the only source of visual values** (see `DESIGN_SYSTEM.md`);
  no hardcoded colours/spacing — this is also what enables per-tenant theming.
- Accessibility: WCAG 2.1 AA target; keyboard and screen-reader support; axe checks
  in CI; honour `prefers-reduced-motion` (consistent with the existing site).
- The versioned REST API is the only data source; no direct DB access from the app.

## 6. AI standards

- All model access via the provider-agnostic gateway; tiered model selection by
  task; per-tenant/department quotas.
- Retrieval is tenant- and department-scoped; retrieved content is data, not
  instructions.
- Outputs are drafts with citations; mandatory disclaimers for Legal/Finance/Tax;
  prompts are versioned and reviewed; eval harness gates changes.

## 7. Code quality & formatting

- ESLint + Prettier enforced in CI; consistent import ordering; no dead code.
- Functions do one thing; modules expose clean, documented interfaces (SOLID).
- Meaningful names over comments; comments explain *why*, not *what*.
- Tests colocated with code; deterministic; no reliance on wall-clock or network in
  unit tests.

## 8. Performance budgets

- API p95 < 400 ms for interactive endpoints (heavy work goes async to workers).
- Web: keep the app's JS lean; lazy-load heavy islands (AI workspace, editors).
- Cache aggressively with explicit invalidation on domain events; the dashboard
  reads a precomputed snapshot, not a live fan-out.

## 9. Documentation

- The `architecture/` set is living documentation; a change that alters a contract
  updates the relevant file in the same PR.
- Each module has a short README: its responsibility, public interface, and events.
- ADRs (Architecture Decision Records) capture significant choices and their
  justification — every decision is justified, per the platform's standing rule.

## 10. Accessibility & localisation readiness

- Copy is externalised to enable future localisation as SmartScope expands across
  Africa; locale and currency are first-class (`currency` on money, locale on
  user/tenant).
- Dates/numbers/currency formatted per locale at the edge.
