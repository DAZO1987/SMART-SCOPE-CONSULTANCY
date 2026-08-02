# SmartScope Logix — AI Consulting Operating System
## Architecture Blueprint (v1)

**Design constraint (absolute):** the locked `smartscope-logix_1.html` look and feel is unchanged. Every module below inherits its tokens — Manrope/IBM Plex Mono, the ink→navy field, gold + electric-blue accents, glass surfaces, 1220px max width, the shadow and easing scales. This document defines *what gets built and in what order*, never a new visual direction.

**One-line thesis:** Not a consultancy website — a platform with a marketing website attached. AI performs ~80% of analysis and drafting; consultants provide judgment, context, accountability, and final approval. That human-approval step is the product's credibility, not a limitation.

---

## 1. The System in One Diagram

```
PUBLIC (unauthenticated)                    AUTHENTICATED
──────────────────────────                  ─────────────────────────────
Marketing site (LOCKED design)              Client Portal      Consultant Console
   │                                          │                   │
   └── AI Consultant "Scope" ─┐               │                   │
         guided conversation  │               │                   │
                              ▼               ▼                   ▼
                    ┌───────────────────────────────────────────────────┐
                    │            ENGAGEMENT RECORD (one per client)      │
                    │  profile · assessment · scores · recommendations  │
                    │  proposal · deliverables · approvals · messages   │
                    └───────────────────────────────────────────────────┘
                              ▲               ▲                   ▲
                    ┌─────────┴───────┐ ┌─────┴──────┐  ┌─────────┴────────┐
                    │  AI ORCHESTRATION│ │ KNOWLEDGE  │  │  DOCUMENT ENGINE │
                    │  specialist agents│ │ BASE (RAG) │  │  templated output│
                    └──────────────────┘ └────────────┘  └──────────────────┘
```

The **Engagement Record** is the spine. Every module reads from and writes to it. Public AI conversation creates it; the portal and console operate on it; the AI layers enrich it; the document engine renders from it.

---

## 2. The Seven-Stage Funnel (the core value chain)

| # | Stage | Who acts | Output written to Engagement Record |
|---|---|---|---|
| 1 | **Curiosity** — homepage | Visitor | (anonymous session) |
| 2 | **AI Consultant** — Scope opens with intent choice (Increase Revenue / Reduce Costs / Expand / Digital Transformation / Funding / Efficiency) | Visitor + AI | intent, first-party profile fields |
| 3 | **Business Discovery** — AI asks: industry, headcount, revenue band, challenges, objectives, tech stack, growth plans, budget, pain points | Visitor + AI | full business profile |
| 4 | **AI Assessment** — Maturity, Digital Readiness, Financial Health, Risk, AI Adoption, Growth Potential, Operational Efficiency + benchmarks, radar, SWOT | AI | scores + visualised report |
| 5 | **AI Recommendations** — exec summary, strategic priorities, quick wins, medium/long-term, tech + AI opportunities, cost/revenue ideas | AI | recommendation set |
| 6 | **AI Proposal** — scope, timeline, deliverables, price estimate, expected ROI, engagement model | AI | draft proposal |
| 7 | **Consultant Review** — human validates, edits, approves, sends | Consultant | approved proposal → client |

Stages 1–6 are automated and near-instant; stage 7 is the deliberate human gate. **This is the defensibility:** competitors bolt AI onto consultants; here AI is the producer and the consultant is the accountable reviewer — a claim clients trust *because* a named professional signs off.

---

## 3. The Seven Modules

**M1 · Marketing Website** *(exists — LOCKED)* — lead generation. The front door. No rebuild; future work only ever *adds* pages in the locked system.

**M2 · AI Consultant (Scope)** — the guided conversation replacing "Contact Us." Public, no login. Runs stages 2–3, hands off to the assessment engine. Inherits the chat styling already in the locked file.

**M3 · Client Portal** *(authenticated)* — clients log in to: track project status, upload documents, review + approve deliverables, book meetings, message the team, see their live assessment scores.

**M4 · Consultant Console** *(authenticated, role-gated)* — pipeline, tasks, client list, **AI drafts awaiting review**, approvals queue, documents, meetings, KPIs, revenue. This is where stage-7 review happens.

**M5 · Knowledge Base** — the firm's frameworks, templates, methodologies, policies, industry knowledge. Vector-indexed; it is the AI's "brain" (RAG source), so outputs sound like *your* firm, not generic model text.

**M6 · Document Generator** — one-click rendering of strategy docs, business plans, funding proposals, financial models, process maps, SOPs, risk registers, transformation roadmaps, board reports, exec summaries. Renders from the Engagement Record through branded templates (this reuses the Phase-4/skills document tooling).

**M7 · AI Agents** — specialist roles (CEO Advisor, Financial Analyst, Operations, HR, Marketing, Funding, Digital Transformation, Risk, Data Analyst, Proposal Writer) that collaborate on one engagement, each contributing its section under an orchestrator.

---

## 4. Honest Build Reality — Sequencing & Tensions

The vision doc's target architecture (Postgres, Prisma, Clerk/Auth, Stripe, pgvector, n8n, HubSpot, multi-agent orchestration) is the **destination**, and it is sound. Two things must be said plainly:

**(a) This supersedes the "no database / no auth" constraint.** The original SME brief mandated no database, no auth, no portal. A client portal and consultant console *require* both. That's not a contradiction to flag later — it's a deliberate scope upgrade, and the new stack (Postgres + Prisma + Auth + Stripe) is correct for it. The earlier no-DB architecture now applies only to the *public marketing site*, which can stay static/edge-rendered in front of the authenticated platform.

**(b) Two audiences are now in play.** The locked design speaks to *enterprises, governments, institutions*. The earlier Phase 1–3 copy (P250 Growth Session, from-P3,500, WhatsApp-first, CIPA/CEDA) was written for *Botswana SMEs*. An enterprise/government buyer and an SME owner want different funnels. Parked decision (unchanged until you rule): does Logix replace the SME positioning, or does the SME platform become a lower tier *inside* Logix (e.g. self-serve assessment → productised packages) while enterprise engagements run the full 7-agent chain? The architecture below supports either — the funnel is identical; only pricing, agent depth, and copy differ per tier.

**Recommended phasing (each phase shippable, each inherits locked design):**

- **Phase A — Front door + funnel top.** Locked marketing site + Scope conversation (M2) + AI Assessment (stage 4) producing an on-screen Executive Report. No login yet; report emailed or shown live. Delivers lead-gen value immediately.
- **Phase B — Recommendations + Proposal + human gate.** Stages 5–7. Adds a minimal Consultant Console (M4, review queue only) and auth. First real "AI drafts, human approves" loop.
- **Phase C — Portal + Documents.** Client Portal (M3) + Document Generator (M6) + Knowledge Base (M5) as RAG. Clients now log in and receive rendered deliverables.
- **Phase D — Agent mesh + ops.** Full M7 multi-agent orchestration, Stripe, scheduling, analytics, CRM. The complete Operating System.

---

## 5. Data Spine (minimum Engagement Record)

```
Engagement
  ├─ client { org, industry, size, revenueBand, contacts }
  ├─ profile { challenges[], objectives[], techStack[], growthPlans, budgetBand, painPoints[] }
  ├─ assessment { maturity, digitalReadiness, financialHealth, risk, aiAdoption, growth, opsEfficiency, benchmarks, swot }
  ├─ recommendations { execSummary, priorities[], quickWins[], midTerm[], longTerm[], techOps[], costIdeas[], revenueIdeas[] }
  ├─ proposal { scope, timeline, deliverables[], priceEstimate, expectedROI, model, status }
  ├─ deliverables[] { type, version, aiDraft, reviewedBy, approvedAt, fileRef }
  └─ activity[] { actor, action, ts }   // audit trail = the accountability record
```

Every AI action appends to `activity` with the model and the reviewing human — so "a qualified consultant reviewed this" is provable, not just claimed.

---

## 6. What I Need From You to Proceed

1. **Audience ruling** (§4b): Logix-only (enterprise), or Logix-with-SME-tier?
2. **Phase A green-light**: shall I build the Scope conversation + AI Assessment as the next artefact, inheriting the locked design, so you can see the funnel top working?
3. **Confirm the stack upgrade** (§4a): acknowledge that portal/console introduce database + auth, superseding no-DB for the authenticated platform.

Nothing here touches the locked file. On your word, I build Phase A.


---

## APPENDIX — Phase B delivered: Executive Strategy Studio

Phase B was built as the **Executive Strategy Studio** (not a simple recommendations page): an enterprise-software workspace where the assessment becomes a consultant-ready engagement. Seven modules in a sidebar-navigated app shell, all inheriting the locked design tokens:

1. **Executive Summary** — situation, strengths, risks, immediate priorities
2. **AI Strategy Canvas** — six value vectors (growth, cost, digital, AI, ops, market)
3. **Financial Snapshot** — indicative revenue/cost/productivity/ROI, labelled indicative
4. **Risk Dashboard** — 5-domain likelihood×impact heat map
5. **Implementation Roadmap** — 30-day / 90-day / 6-month / 12-month phases
6. **Recommended Services** — SmartScope services matched to the assessment with per-item rationale
7. **Proposal** — full engagement doc (scope, deliverables, timeline, pricing, assumptions, success measures)

**Draft-until-approved is enforced throughout:** every module carries an AI-generated status chip; the proposal is watermarked "pending consultant approval." A **role switch (Client / Consultant)** reveals the model: consultants see a role-gated **Consultant Notes** editor and an **Approve & release / Request AI revision** bar; clients never see internal notes and see only "awaiting approval." Approving flips every status to green and "releases to client portal" — the seam into Phase C.

**Not yet wired:** the homepage "Start a business assessment" CTA stays disconnected until the full assessment→strategy→proposal→approval→portal flow is complete, per instruction. Next: Phase C (Client Portal + Document Generator + Knowledge Base).

**Agent model reflected in UI:** section by-lines credit specialist agents (Strategy, Finance, Risk, Proposal) with a QA/Consultant gate — the multi-agent architecture surfaced as provenance labels.
