# SmartScope — Security Architecture

Security is a cross-cutting, framework-level concern, not a per-feature add-on.
This document covers identity, authorization, multi-tenant isolation, the document
vault, payments, audit, and the threat model. It assumes the data model in
`DATABASE_SCHEMA.md`.

## 1. Authentication

- **Managed provider** (Clerk or Auth0). We never store passwords or roll our own
  crypto. The provider handles MFA, social login, password reset, session
  management, and breach detection.
- The provider issues a short-lived **JWT**; the API validates signature, issuer,
  audience, and expiry on every request. Refresh is handled by the provider SDK.
- The JWT carries the user's `authSubject`; the API maps it to `User` +
  `Membership` to derive tenant and roles. **Tenant and roles are resolved
  server-side from trusted records, never read from client input.**

## 2. Authorization (RBAC)

- The unit of enforcement is a **permission string** (`crm:lead:read`,
  `documents:write`, `billing:manage`), grouped into roles (`client`,
  `consultant`, `admin`, plus tenant-custom roles).
- A global `PermissionGuard` decorates endpoints (`@RequirePermission('crm:lead:read')`);
  the guard checks the resolved permission set. Roles are convenience groupings;
  code checks permissions, so role changes never require code changes.
- **Resource-level checks** beyond RBAC: a consultant may hold `projects:read`
  but only for projects they are assigned to. These ownership predicates live in
  the application layer and are unit-tested.

```mermaid
graph LR
  REQ[Request + JWT] --> V[Validate token]
  V --> CTX[Resolve user, tenant, permissions]
  CTX --> G{PermissionGuard}
  G -->|denied| F[403]
  G -->|granted| O{Ownership check}
  O -->|fail| F
  O -->|pass| H[Handler]
```

## 3. Multi-tenant isolation (defense in depth)

Three independent layers, so a bug in one does not breach tenants:

1. **Application scoping** — every repository query is tenant-scoped via injected
   request context.
2. **PostgreSQL Row-Level Security** — the real guarantee. Every tenant-owned
   table has an RLS policy `tenant_id = current_setting('app.tenant_id')::text`.
   Each request opens its transaction with `SET LOCAL app.tenant_id = '<id>'`.
   Even a query that forgets its `WHERE tenantId` cannot cross tenants.
3. **Separate keys per tenant for object storage** prefixes, so pre-signed URLs
   can't be crafted across tenants.

```sql
ALTER TABLE "Lead" ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON "Lead"
  USING ("tenantId" = current_setting('app.tenant_id', true));
```

For the largest enterprise tenants, schema-per-tenant or a dedicated database is
available without changing application code (the tenant context just selects a
different connection).

## 4. Document Vault security

- Files **never transit the API process**. Upload and download use short-lived,
  scoped, pre-signed URLs to S3-compatible storage.
- Server-side encryption at rest (provider-managed KMS); TLS in transit.
- On upload-commit, an async job runs **malware scanning** and (if a document
  type warrants) AI extraction. A document is not "available" until scanned.
- Object keys are tenant- and business-prefixed and opaque; access is always
  authorized through the API which then mints the pre-signed URL — clients can't
  enumerate.
- **Version history is immutable**; "delete" is a soft delete with an audit
  entry; hard delete is an admin, audited, rate-limited operation.

## 5. Payments & PCI

- **We never touch card data.** Hosted checkout (Stripe/Paystack/DPO) keeps PCI
  scope with the provider.
- Subscription/invoice state is reconciled from **signature-verified, idempotent
  webhooks**; the provider is the source of truth for payment status.
- No card numbers, CVVs, or full bank details are stored or logged, ever.

## 6. Audit logging

- An interceptor records every state-changing use-case to an **append-only**
  `AuditLog`: `(actor, tenant, action, entityType, entityId, hashBefore,
  hashAfter, metadata, at)`.
- Audit rows are never updated or deleted by application code; retention and
  export are admin operations. Hashes (not full snapshots) keep PII out of the
  audit trail while still proving change.

## 7. Data protection & privacy

- **PII minimisation**: collect only what a feature needs; the static site
  already validates and limits lead fields.
- **Encryption**: TLS 1.2+ everywhere; at-rest encryption for DB and storage.
- **Secrets**: managed secrets store (never in code or client). The browser never
  receives provider keys (auth, payments, LLM, storage are all server-side).
- **Right to erasure / export**: per-business data export and deletion workflows
  (audited), important for trust and future regulatory alignment as the platform
  expands across Africa.
- **Least privilege** for service credentials and DB roles; the app's DB role
  cannot disable RLS.

## 8. Application security baseline (OWASP-aligned)

- Input validation at the edge (DTO schemas) and domain invariants within.
- Output encoding; the existing site already escapes user input in JS.
- CSRF not applicable to the token-based API; the website keeps its CSP/HSTS
  headers (`_headers`, Phase 1).
- Dependency scanning, SAST, and secret scanning in CI (see
  `IMPLEMENTATION_PLAN.md`).
- Rate limiting + bot defence on public endpoints (lead intake, AI).

## 9. Approval workflow & digital sign-off

The "AI prepares, consultants approve and deliver" rule is enforced as a security
control, not just a UX flow:

- An `AiDraft` cannot transition to a delivered `Deliverable` except through an
  `Approval` whose `decision = APPROVED`, made by a `Consultant` with the
  `approvals:write` permission for that department.
- **Digital sign-off** records `reviewerId`, `signedOffAt`, and a `signatureHash`
  computed over the approved content + reviewer identity + timestamp, giving a
  tamper-evident record of who approved exactly what, when.
- Every approval and delivery is written to the immutable `AuditLog`.
- Document permissions: access to a draft/deliverable/vault item is granted by
  role **and** by assignment/ownership (the consultant on the request, the
  department manager, the owning client) — never by link possession alone.
- **MFA readiness:** the managed auth provider supplies MFA; it is required for
  privileged roles (admin, department manager) and for sign-off actions on
  regulated deliverables.

## 10. Threat model (top risks & mitigations)

| Threat | Mitigation |
|---|---|
| Cross-tenant data access | RLS + app scoping + storage key prefixing (3 layers) |
| Stolen/forged token | Short-lived JWTs, provider rotation, signature+aud+iss checks |
| Privilege escalation | Permission-based guards + resource ownership checks, audited role changes |
| Malicious file upload | Pre-signed direct upload + mandatory malware scan before availability |
| Prompt injection / data exfil via AI | Server-side retrieval only on tenant-scoped data, output guardrails, no secrets in prompts (see `AI_ARCHITECTURE.md`) |
| AI output reaching a client without sign-off | Enforced draft→approval state machine; delivery requires an APPROVED Approval with signatureHash |
| Payment fraud / replay | Hosted checkout, signed idempotent webhooks |
| PII leakage in logs/audit | Hash-based audit, PII scrubbing in logs |
| DoS on public/AI endpoints | Per-tenant quotas, rate limits, queue back-pressure |

Security review is a gate at each phase boundary in `IMPLEMENTATION_PLAN.md`.
