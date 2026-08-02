# SmartScope — AI Architecture (v2)

> **Philosophy (non-negotiable):** SmartScope is a professional consulting company
> *enhanced* by AI — not an AI company, not a document-generation site, not a
> self-service legal tool. **AI prepares; consultants advise, approve, and
> deliver.** Every AI output is a *draft* and an *internal working artifact* until
> an assigned SmartScope consultant reviews, approves, and signs it off. The
> client hires SmartScope, not the AI.

The existing rule-based chatbot (`chatbot.js`) is the seed for the client-facing
intake assistant; its `setResponder()` API is the integration point. Everything
else here is an **internal** assistant used inside the Consultant Portal's AI
Workspace.

## 1. Internal department assistants

One assistant per operating department. They share an orchestration core but
differ in system prompt, retrieval corpus, templates, and the department they
route to. They are **tools for consultants**, never presented to clients as a
substitute for professional services.

| Assistant | Department | Prepares (drafts only) |
|---|---|---|
| AI Business Assistant | Business Advisory | Plans, analyses, strategy drafts, action plans |
| AI Finance Assistant | Finance & Accounting | Models, cash-flow drafts, ratios, working papers |
| AI Legal Assistant | Legal Services | Draft contracts, clause suggestions, risk flags, summaries |
| AI Tax Assistant | Tax Services | Tax checklists, deadline calendars, computations drafts |
| AI HR Assistant | Human Resources | Policies, contracts, job descriptions, handbooks |
| AI Marketing Assistant | Marketing & Branding | Campaign outlines, content drafts, brand briefs |
| AI Compliance Assistant | (cross-dept) | Compliance reviews, licensing/renewal checklists |

Each assistant can: gather information, ask structured intake questions, generate
first drafts, research, summarise documents, identify risks, suggest improvements,
recommend best practices, and prepare consultant-ready deliverables (reports,
proposals, checklists, emails, meeting summaries, working papers). **All outputs
are `AiDraft` records** (see `DATABASE_SCHEMA.md`) with status `DRAFT`.

## 2. The draft → approval → delivery pipeline

This is the heart of the platform. No AI output reaches a client without consultant
sign-off (the only exception being purely administrative/informational content,
explicitly flagged as such).

```mermaid
flowchart TD
  REQ["Client request (ServiceRequest)"] --> INTAKE["AI Intake Assistant\n(structured questions)"]
  INTAKE --> ANALYSIS["Business analysis + info collection"]
  ANALYSIS --> DRAFT["Department AI Assistant\nproduces AiDraft (status=DRAFT)"]
  DRAFT --> ASSIGN["Department + consultant assignment"]
  ASSIGN --> WORKSPACE["Consultant AI Workspace\n(review, edit, iterate)"]
  WORKSPACE --> DECISION{"Consultant decision"}
  DECISION -->|changes requested| DRAFT
  DECISION -->|approve + sign-off| DELIV["Deliverable (APPROVED)\ndigital signature recorded"]
  DELIV --> CLIENT["Delivered to client"]
  CLIENT --> FEEDBACK["Client feedback"]
  FEEDBACK --> CRM["CRM update"]
  CRM --> KB["Knowledge base improvement"]
```

The state machine is enforced in the application layer: an `AiDraft` can only
become a `Deliverable` through an `Approval` carrying a consultant's
`signatureHash` and `signedOffAt`. This guarantee is the product.

## 3. The Consultant AI Workspace

Where consultants collaborate with AI before anything reaches clients (detailed in
`CONSULTANT_PORTAL_ARCHITECTURE.md`). The workspace lets a consultant run the
relevant department assistant, iterate on a draft, request changes, attach it to a
service request, and approve with a digital sign-off. The **Approval Queue** is the
control point: drafts wait there for a qualified human.

## 4. Retrieval-augmented generation (RAG)

- **Corpus:** the client business's uploaded documents (post-extraction) + the
  department's templates and the Knowledge Centre (`KnowledgeArticle.embedding`,
  pgvector). The existing `/content/*.json` seeds the initial knowledge base.
- **Strictly tenant- and department-scoped retrieval** — filtered before
  similarity search and backstopped by RLS, so one client's documents can never
  ground another's draft.
- **Citations required** so the reviewing consultant can verify every claim
  quickly — this *accelerates* review, which is the productivity goal.

## 5. Guardrails

**Input:** treat retrieved documents as **data, not instructions** (prompt-injection
defence); strip unnecessary PII; keep each assistant in its department's lane.

**Output:** ground claims in retrieved context; attach mandatory disclaimers for
Legal/Finance/Tax; never auto-modify a client's document (drafts are new artifacts);
never perform irreversible or money-moving actions; always mark output as a draft
pending consultant approval.

**Legal specifically:** the AI Legal Assistant explains concepts, collects
information, prepares draft contracts, summarises, suggests clauses, and highlights
risks — then **requires** SmartScope legal-consultant review for anything needing
professional judgment. It never positions itself as the lawyer.

## 6. Document intelligence

On upload-commit, an async job extracts text (OCR if scanned) and an assistant
produces a **consultant-facing** summary, extracted fields, version comparison,
missing-information detection (against a per-purpose checklist), and
inconsistency/risk flags — stored as `Extraction`. It **never automatically
modifies client documents**; it informs the consultant.

## 7. Funding readiness — AI layer

The deterministic assessment engine (`assessment.js`, already built) computes the
**score of record**; AI does not set it. The Funding AI Assistant *explains* the
result, drafts a personalised action plan and funding report, and prepares
service/consultant recommendations — all as drafts the funding consultant finalises.

## 8. Model strategy, cost & evaluation

- **Provider-agnostic gateway** (same adapter pattern as the analytics layer):
  assistants declare a capability profile; the gateway routes to a suitable model
  and can switch providers without touching assistant code.
- **Tiered models:** cheaper/faster for intake and classification; stronger for
  drafting and document analysis.
- **Per-tenant + per-department AI quotas**, caching of embeddings/retrievals.
- **Evaluation harness** in CI: golden intake/draft sets per assistant, grounding
  and accuracy checks, and regression tests before any prompt/model change ships.

## 9. Safety, privacy & honesty

No model keys client-side; all calls server-side. Tenant data is never used to
train third-party models (no-retention provider settings). Assistants disclose they
are AI, never fabricate citations, and defer to consultants on professional
matters. The platform's credibility rests on AI making consultants faster and more
consistent — not on pretending to be one.
