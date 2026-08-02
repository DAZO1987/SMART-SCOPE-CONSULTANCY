# SmartScope — Developer Guidelines

How we write, review, and ship code so a growing team stays fast and the platform
stays coherent. These are working rules, not aspirations; CI enforces the ones that
can be automated.

## 1. Repository & structure

- **Monorepo** (pnpm/turborepo): `apps/web` (Next.js), `apps/api` (NestJS),
  `packages/*` (shared types, UI, config), `prisma/` (schema + migrations). The
  static marketing site stays in its own deployable folder, untouched.
- Inside the API, **one module per bounded context**, each with Clean Architecture
  layers: `domain/`, `application/`, `infrastructure/`, `interface/`. Dependencies
  point inward; `domain` imports no framework.
- A module never imports another module's `infrastructure` or touches its tables —
  it calls the owning module's application service or subscribes to its events.

## 2. Branching & commits

- Trunk-based: short-lived feature branches off `main`, small PRs, frequent merges.
- **Conventional Commits** (`feat:`, `fix:`, `refactor:`, `docs:`…) drive
  changelogs and semver of internal packages.
- A PR is small, focused, and green before review; it includes tests and doc
  updates for what it changes.

## 3. Code review

- At least one reviewer; security-sensitive areas (auth, tenancy, billing, approval
  workflow, AI guardrails) require a second, designated reviewer.
- Review checklist: correct layer placement, tenant scoping + authZ present, inputs
  validated, errors handled, no secrets/PII in logs, tests added, docs/OpenAPI
  updated, migration reversible.
- Reviews are kind and direct; we critique code, not people.

## 4. Definition of Done (engineering)

A change is done when it is: permission-guarded and ownership-checked,
tenant-isolated (RLS for any new tenant table), audited if state-changing, validated
at the edge, covered by appropriate tests (incl. the RLS isolation test for new
tenant tables), documented in the relevant architecture file and OpenAPI,
observable (traced/logged/metered), and shipped behind CI with scans passing — with
**no regression to the Phase 1/2 marketing site.**

## 5. Working with AI features

- Assistants live in the AI Services module behind the provider-agnostic gateway;
  never call a model SDK directly from a feature module.
- **All AI output is a draft**; code must route it through the approval workflow,
  never deliver to a client directly (except explicitly-flagged administrative
  content).
- Add an eval-harness case with any new/changed assistant prompt; prompts are
  versioned and code-reviewed like code.
- No model keys client-side, ever.

## 6. Data & migrations

- Prisma is the single source of truth for schema; every change is a reviewed,
  reversible migration using expand/contract for zero-downtime.
- New tenant-owned table ⇒ add `tenantId`, an RLS policy in the migration, and an
  isolation test in the same PR.
- Money as minor units + currency; timestamps as `timestamptz`; IDs as `cuid()`.

## 7. Errors, logging, config

- Throw typed domain errors; map to RFC 9457 problem+json at the interface layer.
- Structured logs with trace/tenant/request ids; scrub secrets/PII.
- 12-factor config via env; secrets only from the secret store; no `.env` in git.

## 8. Dependencies & security hygiene

- Prefer the standard library and existing deps; justify new ones in the PR.
- Dependency, SAST, and secret scanning run in CI and block on high severity.
- Treat all external input (including document contents and AI output) as
  untrusted.

## 9. Onboarding

`docker compose up` + `prisma migrate dev` + seed gives a working local stack in
minutes. A new engineer's first PR is a small, well-scoped change that exercises the
full pipeline (code → test → preview → review → merge). Read order: `CTO_REVIEW.md`
→ `SYSTEM_ARCHITECTURE.md` → this file → `TECHNICAL_STANDARDS.md`.
