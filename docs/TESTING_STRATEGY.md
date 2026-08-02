# SmartScope — Testing Strategy

Tests exist to let a small team change a large platform safely. The strategy is a
classic pyramid, weighted to fast unit and use-case tests, with a thin layer of
end-to-end coverage on the flows that earn money or carry risk.

## 1. Test pyramid

```mermaid
graph TD
  E2E["E2E (few): headline journeys"] --> INT["Integration (some): module + DB + queue"]
  INT --> UC["Use-case / application tests (many)"]
  UC --> UNIT["Domain unit tests (most): entities, value objects, scoring"]
```

| Layer | Scope | Tools |
|---|---|---|
| Unit | Pure domain logic — scoring, lead scoring, invariants, guards | Jest/Vitest |
| Use-case | Application services with mocked ports | Jest + test doubles |
| Integration | Repositories against real Postgres (Testcontainers), queue jobs, RLS policies | Jest + Testcontainers |
| Contract | API request/response vs OpenAPI; provider/consumer | schema validation / Pact |
| E2E | Critical journeys through the real stack | Playwright |

## 2. What must be tested, by area

- **Tenancy/RLS (critical):** an integration test proves that a query under
  tenant A cannot read tenant B's rows even when the `WHERE tenantId` is omitted —
  RLS must catch it. This test gates every release.
- **AuthZ:** permission guards and resource-ownership predicates (a consultant
  cannot open another department's draft).
- **Approval workflow:** the draft→approval→deliverable state machine — a
  deliverable cannot be delivered without an `APPROVED` approval + signature.
- **Scoring engines:** the funding-readiness scorer (already unit-tested in
  `assessment.js`) and lead scoring — deterministic, golden-value tests.
- **AI layer:** an **evaluation harness** with golden intake/draft sets per
  assistant; assertions on grounding (claims cite retrieved context), refusal/
  escalation behaviour, and presence of mandatory disclaimers. Runs in CI before
  any prompt/model change.
- **Billing/webhooks:** signature verification, idempotency, reconciliation.
- **Document vault:** pre-signed URL scoping, malware-scan gating before
  availability.

## 3. Frontend testing

- Component tests for the portals' interactive pieces (AI workspace, approval
  queue, uploads, assessment island).
- Accessibility checks in CI (axe) — the marketing site's a11y baseline extends to
  the app.
- Visual regression on key screens (optional, as the design system matures).

## 4. Test data & isolation

- Factories/builders create valid aggregates; no shared mutable fixtures.
- Integration tests run against ephemeral Postgres (Testcontainers) with the real
  schema + RLS, reset per test file.
- AI providers are stubbed by default; a nightly job runs the eval harness against
  real models with a fixed seed/temperature where supported.

## 5. Coverage & gates

- Coverage is a signal, not a target; **critical-path modules (tenancy, authZ,
  approval, billing, scoring) require high coverage** and are blocking.
- CI gates a merge on: lint, typecheck, unit + use-case + integration green,
  contract tests green, security scans (SAST, dependency, secret), and the RLS
  isolation test.
- E2E smoke runs on staging post-deploy; failure blocks promotion.

## 6. Definition of "tested" for a feature

Domain logic unit-tested; use-case tested with mocked ports; any new tenant-owned
table has an RLS isolation test; the headline flow has one E2E; OpenAPI/contract
updated; and — for AI features — an eval-harness case added. No feature is "done"
(per `IMPLEMENTATION_PLAN.md`) until these exist.
