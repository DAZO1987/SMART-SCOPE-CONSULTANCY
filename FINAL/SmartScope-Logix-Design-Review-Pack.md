# SmartScope Logix — Design Review Pack
**Version 1.0 · The pre-Phase-0 gate · A workshop, not a checklist**

**The question this pack answers:** *If we built exactly what's documented today, would we be proud to launch it?*

**How to use it:** each of the six sessions below is worked through from its stated viewpoints. Every session records what holds up, what was found (gaps/risks/frictions), and the resulting improvements to fold back into the PRD / TDS / Governance Manual before any code. Sessions end with an explicit approval status. The four registers (Part 2) capture the decisions, assumptions, risks, and metrics surfaced here.

---

## SESSION 1 — Business Review
**Viewpoints:** CEO · Managing Director · Investor

**What holds up.** The wedge is real and defensible: not "AI consulting" (crowded, distrusted) but *AI-enabled management consulting* where a named consultant approves every deliverable. That single design choice is simultaneously the trust story, the quality story, and the scaling story. The two-tier model (enterprise engagements + productised SME engagements on one platform) means one codebase monetises two markets. The knowledge library compounds — each engagement makes the next cheaper to deliver and harder to copy.

**Findings.**
- **F1.1 — Pricing model is under-specified.** The SME tier has concrete numbers (P250 diagnostic, from-P3,500); the enterprise tier has none. Per-engagement vs retainer vs subscription is still open (TDS §18.6). *Investor lens:* revenue predictability depends on this.
- **F1.2 — Unit economics of AI cost per engagement are asserted but not modelled.** We track "AI cost per engagement" as a metric but have no target margin. A LOW-confidence engagement that triggers many regenerations could erode margin silently.
- **F1.3 — International scaling has a hidden dependency.** The knowledge library and benchmarks are Botswana/region-specific. International expansion isn't "flip a switch" — it needs sector benchmarks and regulatory playbooks per market. This is a *strength* (defensible local depth) but must be named as a deliberate expansion cost, not a surprise.
- **F1.4 — Founder/consultant dependency at launch.** The model scales consultant *leverage*, but still needs enough qualified consultants to be the accountable gate. Growth is capped by consultant hiring, not just software.

**Improvements to fold in.**
- Add an enterprise pricing model decision to the Decision Register with options (per-engagement, tiered subscription, hybrid) and pick a launch default.
- Add "target gross margin per engagement" and "max regenerations before margin alert" to Success Metrics.
- PRD §2/§9: name international expansion as a knowledge-authoring phase, not a technical one.
- Add consultant-capacity as an explicit scaling constraint in TDS §14.

**Status:** ✅ Approved *conditional* on pricing-model decision (F1.1) being logged before Phase 0.

---

## SESSION 2 — Client Journey Review
**Walk:** Visitor → Assessment → Diagnosis → Strategy Studio → Proposal → Portal → Delivery → Ongoing Monitoring

**Where trust is built (working).** The free diagnosis delivers value before any ask. The Confidence & Review Panel and the visible consultant gate make "a real expert stands behind this" tangible. The command-center-first portal (state before documents) reassures. The premium locked design carries authority throughout.

**Findings (where clients hesitate / friction appears).**
- **F2.1 — The identification moment is a cliff.** The diagnosis is anonymous and frictionless; then "email me my report" suddenly asks for identity. If mishandled, the best moment of curiosity leaks. *Improvement:* make the value exchange explicit ("your full executive report + a consultant's read, sent to you") and keep the on-screen result visible even if they don't convert.
- **F2.2 — Enterprise buyers don't self-serve a proposal.** The journey as drawn (assessment → auto-proposal → sign) fits SME/productised engagements. A government or enterprise buyer expects a human conversation *before* a proposal, and procurement rules may forbid click-to-sign. *Improvement:* the workflow must support two entry modes — "productised" (assessment-led, faster) and "advisory" (consultant-led from first contact) — branching at the engagement-type level. This is a real workflow gap, logged as a risk.
- **F2.3 — Ongoing Monitoring is named but undefined.** The journey ends at "continuous AI monitoring" but no artifact specifies what it monitors, how often, or what the client sees. *Improvement:* either scope it (a periodic re-score + KPI digest) or move it explicitly to a later phase so it isn't an implied promise.
- **F2.4 — "Every next step obvious?" — mostly, except after proposal decline.** No defined path for a client who declines or goes quiet. *Improvement:* define a nurture/re-engagement state.

**Improvements to fold in.** Add engagement-type branching (productised vs advisory) to PRD §5 and TDS §7 as a first-class concept; define or defer Ongoing Monitoring; define the declined/dormant path.

**Status:** ⚠️ Approved *with required changes* — F2.2 (dual engagement modes) must be reflected in the PRD/TDS before Phase 0; it's a workflow foundation, not a feature.

---

## SESSION 3 — Consultant Review (most important)
**Viewpoint:** a SmartScope consultant living in the console daily.

**What works.** AI removing the blank page is the core win. Review queue sorted by confidence (LOW first) aims effort correctly. Draft compare, version/prompt/agent history, and one-click approve/reject are the right primitives. Internal notes stay internal by construction.

**Findings (unnecessary work / operational friction).**
- **F3.1 — Approval granularity is too coarse.** The model approves a *document version* as one unit. A consultant will often accept 90% and reject one section. Forcing full re-generation for one bad section is wasted effort. *Improvement:* support section-level accept/edit/regenerate within a version. This changes the Document/version model (TDS §4, §9) — better found now than after build.
- **F3.2 — No "bulk trust" for HIGH confidence.** If an experienced consultant trusts the engine for a routine SOP at HIGH confidence, forcing the same ceremony as a LOW-confidence financial model is friction. *Governance tension:* §2 mandates approval for everything. *Resolution:* keep mandatory approval (accountability is non-negotiable) but make HIGH-confidence approval a single frictionless action with the provenance one click away — approval stays, ceremony shrinks. Logged as a governance-reviewed decision.
- **F3.3 — Consultant edits must be first-class training signal.** When a consultant rewrites an AI section, that delta is the most valuable quality data we have. Nothing currently specifies capturing it to improve prompts/knowledge. *Improvement:* consultant edits feed the eval/knowledge-improvement loop (Governance §6/§11).
- **F3.4 — Escalation path missing.** What does a consultant do when the AI draft is fundamentally wrong, not just imperfect? *Improvement:* a "reject + author manually" path that still versions and audits, so the human can always take over cleanly.

**Improvements to fold in.** Section-level review (TDS §4/§9); frictionless-but-mandatory HIGH-confidence approval (Governance §3); capture consultant edits as training signal (Governance §6); manual-authoring escalation.

**Status:** ⚠️ Approved *with required changes* — F3.1 (section-level review) affects the data model and must be resolved before Phase 0.

---

## SESSION 4 — AI Review
**Treat each agent as a team member.** Discovery · Strategy · Finance · Risk · Operations · Proposal · QA + Orchestrator.

**What works.** Orchestrator pattern with a QA gate is sound. Deterministic math outside the LLM removes the biggest hallucination class. Grounding + provenance + confidence flooring is the right anti-fabrication stack.

**Findings.**
- **F4.1 — Agent contracts exist in prose, not as specs.** The TDS says each agent has a schema; the review needs each agent's *mandatory inputs, forbidden actions, expected outputs, and quality bar* written explicitly. *Improvement:* produce a one-page spec per agent (deliverable of this session — outlined below).
- **F4.2 — Orchestrator routing rules are implicit.** "Needs finance? call Finance agent" — but *what* triggers that decision must be deterministic and testable, not left to model whim. *Improvement:* define routing as explicit rules/intents, evaluable.
- **F4.3 — QA agent is a single point of quality failure.** If QA itself hallucinates a pass, a bad draft advances (still to a human, but with false confidence). *Improvement:* QA checks must be partly deterministic (schema present? numbers reconcile? required sections non-empty? sources attached?) — not purely generative.
- **F4.4 — Discovery agent input-quality gate.** Garbage discovery → confident-looking garbage downstream. *Improvement:* Discovery must score input completeness and refuse to hand off below a threshold, forcing a "we need X before we can proceed" instead of fabricating.

**Agent spec template (to be completed per agent):** *Purpose · Mandatory inputs · Retrieval scope (which knowledge domains) · Forbidden actions · Output schema · Quality bar · When the orchestrator invokes it · Confidence inputs.*

**Improvements to fold in.** Add an "Agent Specifications" appendix to the TDS (one page each), with deterministic QA checks and explicit orchestrator routing rules.

**Status:** ⚠️ Approved *with required changes* — agent specs (F4.1) and deterministic QA (F4.3) written before those agents are built (can be produced in Phase 2, not Phase 0).

---

## SESSION 5 — Technical Review
**Engineering only.** Architecture · DB · APIs · Auth · Workflow · Storage · Scaling · Performance · Security · Monitoring · Backups · Recovery · Logging · Testing.

**What holds up.** Modular monolith is the correct launch choice. Server-first Next.js with typed end-to-end contracts is maintainable. Engagement-as-aggregate with engagement-scoped queries gives tenant isolation by construction. pgvector-first with a swappable interface is pragmatic.

**Findings.**
- **F5.1 — Backups & disaster recovery are absent from the TDS.** Deployment covers hosting, not RPO/RTO, backup cadence, or restore testing. *Improvement:* add a Backup & Recovery section (daily automated DB backups, point-in-time recovery, object-storage versioning, documented restore drill, stated RPO/RTO).
- **F5.2 — LLM provider outage has no fallback defined.** If OpenAI or Claude is down, generation stalls. *Improvement:* the capability-router already abstracts providers — specify automatic failover to the alternate provider, and a graceful "generation delayed" state rather than an error.
- **F5.3 — Audit log growth and immutability need an explicit store strategy.** Append-only + long retention on the primary Postgres will bloat. *Improvement:* partition/archive audit to cold storage while keeping it queryable; guarantee immutability (write-once).
- **F5.4 — Cost observability is a feature, not an afterthought.** "AI cost per engagement" needs instrumentation from day one (token/cost logging per generation, attributed to engagement). *Improvement:* bake cost telemetry into the AI Agent Service.
- **F5.5 — Streaming + serverless timeouts.** Long generations on serverless can hit execution limits. *Improvement:* confirm heavy generation runs in background jobs (already specified) and only *answers* stream; verify timeout budgets.

**Improvements to fold in.** Add Backup/Recovery and Provider-Failover sections to TDS §13/§14; audit archival strategy to §9; cost telemetry to §5.

**Status:** ⚠️ Approved *with required changes* — F5.1 (backup/recovery) is non-negotiable before production but not before Phase 0; log all as TDS updates.

---

## SESSION 6 — Governance Review
**Review:** AI ethics · privacy · compliance · audit · consultant accountability · knowledge mgmt · prompt mgmt · retention · versioning · security.

**What works.** The Governance Manual is strong and largely publishable. Mandatory human approval, confidence-directed review, deterministic numbers, provenance, and immutable audit form a coherent, defensible posture. Botswana Data Protection Act alignment is named.

**Findings.**
- **F6.1 — Erasure vs immutable audit is a genuine tension.** "Anonymize rather than break the chain" is stated but needs a concrete procedure: what's anonymized, what's legally retained, who authorises. *Improvement:* write the data-subject-erasure procedure explicitly.
- **F6.2 — Client disclosure wording should be standardised.** "AI-drafted, consultant-approved" appears in the product, but the exact client-facing disclosure statement (and consent language) isn't fixed. *Improvement:* author the canonical disclosure text once, use everywhere.
- **F6.3 — Knowledge review schedule is asserted, not scheduled.** "Reviewed quarterly" needs an owner and a trigger. *Improvement:* assign knowledge-base review to an accountable role with a cadence and a staleness flag on items.
- **F6.4 — Prompt-change governance needs teeth.** Versioning prompts is specified; who *approves* a prompt change and how it's eval-gated should be explicit (ties to F4/Session 4). *Improvement:* prompt changes require the same review+eval gate as code.

**Improvements to fold in.** Erasure procedure, canonical disclosure/consent text, knowledge-review ownership + cadence, prompt-change approval gate — all into the Governance Manual.

**Status:** ✅ Approved *conditional* on the erasure procedure (F6.1) and canonical disclosure text (F6.2) being authored before any client data is handled (Phase 5 at latest, but logged now).
---

## PART 2 — Registers & Freeze Protocol

The sessions above surfaced decisions, assumptions, risks, and metrics. These are captured here as living registers.

---

## 7. Decision Register

| # | Decision | Rationale | Date | Owner |
|---|---|---|---|---|
| D-01 | Human consultant approval required before any client delivery | Preserve accountability; core positioning | 2026-07-08 | Product |
| D-02 | Financial/quantitative calculations are deterministic code, not LLM | Eliminate hallucinated numbers | 2026-07-08 | Engineering |
| D-03 | Single platform serves enterprise and SME | Shared codebase, different workflows/tiers | 2026-07-08 | Product |
| D-04 | Position as "AI-enabled management consulting," not "AI consulting" | Consulting-first, accountable, differentiated | 2026-07-08 | Product |
| D-05 | Locked SmartScope Logix design is the visual source of truth | Consistency; prototype frozen as blueprint | 2026-07-08 | Product/Design |
| D-06 | Modular monolith at launch, extractable services later | Small-team velocity without lock-in | 2026-07-08 | Engineering |
| D-07 | Tenant isolation enforced at repository layer (engagement-scoped) | Cross-client leakage impossible by construction | 2026-07-08 | Engineering |
| D-08 | Confidence directs review effort but never lowers the approval bar | Trust + efficiency reconciled | 2026-07-08 | Governance |
| D-09 | *(from F2.2)* Support two engagement modes: productised & advisory | Enterprise/gov buyers need consultant-led entry | 2026-07-08 | Product |
| D-10 | *(from F3.1)* Review is section-level, not whole-document only | Avoid wasteful full regeneration | 2026-07-08 | Product/Eng |
| D-11 | *(from F3.2)* HIGH-confidence approval is frictionless but still mandatory | Keep accountability, cut ceremony | 2026-07-08 | Governance |
| D-12 | *(from F5.2)* Automatic LLM provider failover via capability router | Resilience to provider outage | 2026-07-08 | Engineering |
| D-13 | *(OPEN — required before Phase 0)* Enterprise pricing model | Revenue predictability | — | Product/Founder |
| D-14 | *(OPEN — §18)* Auth provider, job runner, single vs dual LLM, residency, billing object | Confirm TDS §18 defaults | — | Eng/Product |

Every future material decision appends here. Changing a logged decision requires a change request (§11).

---

## 8. Assumption Register

Each assumption is a bet to be validated with real users; if it fails, the linked artifact changes.

| # | Assumption | If false → | Validate by |
|---|---|---|---|
| A-01 | Clients will complete a structured assessment to get value | Diagnosis funnel underperforms; simplify/shorten | Diagnosis completion rate |
| A-02 | Consultants are comfortable reviewing AI drafts (vs authoring) | Console redesign; more authoring tools | Consultant interviews; acceptance rate |
| A-03 | High-quality seed knowledge is available to author | Framework Library thin; slower quality ramp | Framework Library coverage audit |
| A-04 | Confidence scores correlate with actual review effort | Recalibrate confidence function | Compare confidence vs edit magnitude |
| A-05 | The 7-stage workflow fits most engagements | Add engagement-mode branching (already D-09) | Pilot across 3 engagement types |
| A-06 | Enterprise buyers will accept AI-drafted (consultant-approved) work | Lead harder on human accountability in positioning | Enterprise pilot feedback |
| A-07 | SME tier can be productised profitably at low price | Rework SME pricing/scope | SME margin per engagement |
| A-08 | One design system serves public + app without divergence | Separate systems; more design cost | Build audit at Phase 4 |

---

## 9. Risk Register (pre-development)

| # | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| R-01 | AI produces incorrect strategic advice | Med | High | Mandatory consultant approval (D-01); grounding; QA gate |
| R-02 | Poor assessment input → confident-looking bad output | Med | High | Confidence flooring; missing-data prompts (F4.4); deterministic checks |
| R-03 | Clients distrust AI involvement | Med | High | Transparent review workflow; publishable governance; visible consultant |
| R-04 | Knowledge base becomes outdated | High | Med | Governance review schedule + owner (F6.3); staleness flags |
| R-05 | Scope grows faster than delivery | High | High | Phased roadmap; **feature freeze** (§11); change-request discipline |
| R-06 | Consultant capacity caps growth | Med | High | Hiring plan tied to pipeline; AI leverage raises ceiling but doesn't remove it (F1.4) |
| R-07 | AI cost erodes engagement margin | Med | Med | Cost telemetry per engagement (F5.4); regeneration cap alert |
| R-08 | LLM provider outage stalls delivery | Med | Med | Provider failover (D-12); graceful delayed state |
| R-09 | Enterprise/gov procurement rules reject click-to-sign flow | Med | Med | Advisory engagement mode (D-09); human-led contracting path |
| R-10 | Data breach / cross-tenant leak | Low | Critical | Isolation by construction (D-07); security review; encryption; audit |
| R-11 | Over-reliance on AI erodes consultant skill/judgement over time | Low | Med | Consultants author + edit (F3.4); AI as draft, not authority |
| R-12 | Erasure vs immutable audit legal conflict | Low | High | Documented anonymisation procedure (F6.1) |

---

## 10. Success Metrics & North Star

### North Star Metric
> **Consultant-approved business recommendations delivered.**

Chosen because it captures the whole thesis in one number: AI accelerates the work, but value is realised *only* when a consultant validates and delivers. It cannot be gamed by shipping more AI output (that's just drafts) or by consultant hours alone (that's the old model). It rises only when leverage and accountability both work.

### Supporting metrics
**Business:** lead→consultation conversion · proposal acceptance rate · consultant utilisation · revenue per engagement · **gross margin per engagement (target set with F1.2)**.
**Product:** assessment completion rate · AI draft acceptance rate · average consultant review time · document generation time · portal adoption.
**Quality:** consultant override/edit rate · confidence-score accuracy (calibration) · client satisfaction · time to first recommendation · **% LOW-confidence drafts caught before client exposure (target 100%)**.
**Guardrail (from review):** AI cost per engagement · regenerations per deliverable.

---

## 11. Consolidated Action List (before Phase 0)

**Must resolve before Phase 0 begins:**
1. Log enterprise **pricing-model** decision (D-13; F1.1).
2. Add **dual engagement modes** (productised/advisory) to PRD §5 & TDS §7 (D-09; F2.2).
3. Reflect **section-level review** in the data model, TDS §4/§9 (D-10; F3.1).
4. Confirm **TDS §18 open decisions** (D-14).

**Resolve within the phase that needs them (logged now, not blocking Phase 0):**
5. Agent specifications + deterministic QA checks → before Phase 2 (F4.1, F4.3).
6. Backup/Recovery + provider failover + cost telemetry → before Phase 5/production (F5.1, F5.2, F5.4).
7. Erasure procedure + canonical disclosure text + knowledge-review ownership → before any real client data (F6.1–F6.3).
8. Define or defer **Ongoing Monitoring** and the **declined/dormant** path (F2.3, F2.4).

**Documentation updates triggered by this review:** PRD (engagement modes, monitoring scope, international-as-knowledge-phase); TDS (agent specs appendix, backup/recovery, provider failover, audit archival, cost telemetry, section-level versioning); Governance Manual (erasure procedure, disclosure text, knowledge-review cadence, prompt-change gate); Success Metrics (margin, cost guardrails, North Star).

---

## 12. Overall Verdict

**Would we be proud to launch exactly what's documented today?** — *Almost.* The foundation is strong and the positioning is defensible. Four workflow/model issues (pricing, dual engagement modes, section-level review, TDS §18 confirmations) are the kind that are cheap to fix now and expensive after code — which is precisely why this review exists. None are fatal; all are addressable in documentation this week.

**Gate decision:** **Conditional GO.** Proceed to Phase 0 once the four "must resolve" items (§11.1–4) are logged and the affected documents updated. All other findings are scheduled against the phase that needs them.

---

## 13. Feature Freeze Protocol

On approval of this pack and completion of §11.1–4, **declare feature freeze.** From that point:
- **No new features** without a documented **Change Request** (problem, proposed change, affected documents, owner, decision) appended to the Decision Register.
- **No architectural change** without updating the **TDS**.
- **No workflow change** without updating the **PRD**.
- **No AI-behaviour change** without updating the **Governance Manual** (and passing the eval gate).
- **No visual change** to the locked design without explicit sign-off (D-05).

The current documentation set — Prototypes (frozen blueprint) · PRD · TDS · Governance Manual · Knowledge Architecture · Framework Library · this Design Review Pack — is hereby the **authoritative blueprint for engineering.** Phase 0 begins against it, with confidence.
