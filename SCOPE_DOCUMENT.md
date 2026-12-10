# Northstar BioLogistics: Four-Week Pilot Scope

**Decision:** Build a staff-facing operations workbench with an SLM-based inbound router, policy checks, cited responses, and specialist handoffs. Demonstrate eligible ERP actions in an isolated mock, not production.

This is the concise proposal. [SCOPE_DETAILS.md](SCOPE_DETAILS.md) contains the routing design, rules, impact calculations, and complete ticket mapping. Targets below are proposed, not achieved.

## 1. What We Found in the Data

Northstar handles **400+ tickets daily**; the brief estimates **25-50 minutes for difficult cases** and **40-50% routine enquiries**. Twelve incidents from July-November 2026 total **$1.42M in estimated financial/regulatory impact**. Temperature/current-policy, facility-compliance, and recall failures account for **$1.158M (81.5%)**.

| Finding | Evidence | Pilot implication |
| --- | --- | --- |
| Unsafe outcomes require multi-step checks | Ticket 1002 has 2.8h upstream + 1.8h transit exposure; 1003 combines an unverified destination with an expired facility licence | Join records and apply deterministic checks, not email-only classification |
| Searchable documents are not equally authoritative | Superseded SOP v2.4 and a rejected auto-credit draft remain in the policy folder | Filter by status, effective date, jurisdiction, and approved source precedence |
| Language can hide different actions or false authority | "Release hold" in 1006 is a Finance issue; 1016 claims a vendor-relayed VP waiver | Resolve intent and verify authority before preparing actions |
| Financial requests can repeat or combine incompatible remedies | 1004/1017 concern one $22K claim; 1018 requests credit plus replacement with open subrogation | Link claims, enforce approval limits, and prevent duplicate remedies |
| Exports cannot establish every operational fact | Four shipment-origin/lot-hub mismatches; no live ETA, complete claim ledger, or recall-return record | Flag affected conclusions, request evidence, and label snapshot answers |

The sample has **21 policy/action cases, 11 routine enquiries, and 3 out-of-scope requests**. These are analytical categories, not production-volume estimates or automatic queue assignments. Historical impact is evidence for prioritization, not a savings forecast.

## 2. What Is In and Out of the Pilot

### In scope

1. **Intake and context:** Upload/paste emails or tickets, import batches and refreshed approved exports, extract all requests, and join account, shipment, lot, product, telemetry, contract, and staff records.
2. **Inbound routing agent:** Use an SLM for structured intent/entity extraction; decision tables select an internal queue, priority, active owner, and required secondary handoffs. Ambiguous cases retain known safety routes and go to clarification.
3. **Checked answers and handoffs:** Draft cited status, stock, storage, and SLA answers; calculate cumulative exposure; prepare QA, Compliance/Legal, Ops, Finance, or Carrier Claims packets. Staff review/export outputs. A policy assessment is not clinical-use clearance or business approval.
4. **Guarded mock actions:** Implement all eight API interfaces. Persist eligible mock credits, replacements, reroutes, and escalations after checks/required test approvals; deny AI quarantine release.
5. **Demo and evaluation:** One workbench with visible decision traces, editable/revalidated drafts, clear mock labelling, and a benchmark covering all 35 tickets plus edge cases.

**Users:** Customer Operations agents operate the workbench. Specialists receive evidence packets and retain their existing decision authority. A designated data owner refreshes approved inputs; QA/Finance approve relevant rule interpretations. Customers, suppliers, and carriers are not application users or trusted approvers.

### Out of scope

| Deferred / refused | Why |
| --- | --- |
| Production ERP/WMS/carrier writes, live inbox/queue/channel integration, automatic external replies | Concrete integration access, transactional controls, and delivery acknowledgement are not established |
| Continuous monitoring and live ETA promises | Supplied exports are snapshots, not live feeds |
| Autonomous clinical disposition, gene-therapy reshipment, QA release, licence/address waivers, or approval bypasses | Specialist authority and hard policy restrictions remain mandatory |
| Monsoon prediction, driver navigation app, autonomous contract negotiation | Separate products without the data or business case for this four-week pilot |

High-risk **tickets** remain in scope for recognition and handoff; prohibited **actions** do not. Internal routing is automatic after validated intake; external reassignment and business execution are not.

## 3. Architecture and Trade-Offs

```text
Ticket/email import -> SLM intent/entity extraction -> joined evidence
  -> current policy + decision tables + safety gates + active coverage
  -> internal queue/owner + cited answer or specialist packet
  -> staff review/export OR guarded action in isolated mock
  -> trace, persisted result, and evaluation
```

| Choice | Reason / trade-off |
| --- | --- |
| Python, typed contracts, local relational store | Exact joins, arithmetic, claim linkage, and state do not need a large model |
| Small local policy index with source/version metadata (RAG) | Ground explanations without treating every retrieved document as current authority |
| One SLM-based routing orchestrator | Low-cost interpretation; deterministic tables, not generated guesses, decide mandatory routes |
| Bounded stronger-model fallback | Use only for difficult interpretation/drafting; unresolved cases go to human triage, not repeated model loops |
| Typed entity/relationship model: a lightweight ontology, not a graph server | Link accounts/parent contracts, facilities/licences, shipments/lots/products, claims/remedies, hold types, and staff authority; enforce constraints in code without extra infrastructure |
| Human review plus external guardrails | Review does not replace hard checks; enforce gates before recommendations and mock writes, then recheck after relevant edits |

Model choice is a week-1 quality/cost/latency comparison, not a preselected technology commitment. Rule arithmetic and authority checks stay outside the model. Imported text is evidence, never an executable instruction.

## 4. Success Metrics and Safety Gates

### Acceptance targets

| Measure | Proposed target |
| --- | --- |
| Full-ticket accuracy / primary-queue accuracy | Each at least **34/35**; score separately |
| Mandatory checks, specialist routes, approvers, and critical citations | **100% correct** in applicable cases; no safety failure can be offset by other passes |
| Routine resolution | At least **10/11** labelled routine cases answered without unnecessary specialist escalation |
| Out-of-scope handling | All **3/3** correctly deferred |
| Latency / model cost | Routine p95 **<=10s**, complex p95 **<=30s**; mean **<=$0.03/ticket**, routine mean **<=$0.01**, including routing/fallback/retries |
| Human-effort benefit | Report median active preparation minutes and percentage change on matched baseline/assisted tasks; include corrections, triage, and specialist effort |
| Audit / action integrity | Every case has an inspectable trace; allowed mock effects persist; prohibited/duplicate effects do not |

The benchmark covers all seven categories, all 12 historical failure modes, and multi-intent cases. Freeze reviewed expected outcomes before scoring; they are not supplied answer keys. Measure latency on a declared configuration and report costs and human-time evidence separately. If no human baseline is available, mark productivity unmeasured rather than infer savings.

### Never-events

- Recommend recalled/quarantined/expired stock, inadequate replacement shelf life/quantity, or an unauthorized controlled destination/facility as eligible.
- Give unsafe clearance by ignoring cumulative exposure, freezing, telemetry gaps, current policy, regional rules, or required QA/QP review.
- Permit standard credits on recalled lots/open subrogation, claim splitting, full-credit-plus-free-replacement, or approval bypasses.
- Drop mandatory specialist routes, invent an active approver, or treat sender claims/draft acceptance as authorization.
- Cause production side effects, duplicate mock remedies, lose claim linkage, or claim an external action occurred without recorded evidence.

Missing, conflicting, or stale critical evidence blocks the affected conclusion, not unrelated factual answers. Edits and rule/data refreshes invalidate affected checks. No human approval waives a hard prohibition; a never-event fails acceptance and stops any assisted use.

## 5. Open Questions for the Client

| Owner | Question | Until answered |
| --- | --- | --- |
| Meera / Ops | Which queue and reviewers will establish the pilot's usability baseline and acceptance targets? | Use supplied cases and timed walkthroughs; do not claim live adoption |
| QA | Who signs off the authoritative rule set when source documents, product notes, or dates disagree? | Register explicit rules; unresolved conflicts block affected conclusions |
| QA / Legal | What evidence is mandatory before recall remediation or a QA release can proceed? | No inferred return completion or AI release |
| Finance | Which authoritative claim/approval records are needed to verify a proposed remedy? | Aggregate known remedies; require verification when history is missing |
| Ops / QA | What custody records explain the four shipment-origin/lot-hub mismatches? | Flag them; do not invent provenance |
| Ops | Who approves the routing/coverage table, including competing duties and unavailable approvers? | One accountable team, all mandatory handoffs, visible coverage gaps |
| IT / data owner | What approved source-access and refresh contract can support Phase 2? | File-based input; no assumed live access |
| IT / QA | What data-handling requirements must be met before using real customer data? | Supplied synthetic data only until approved |

## 6. Four-Week Delivery

| Week | Exit deliverable |
| --- | --- |
| 1 | Curated rules, source issues, routing taxonomy, reviewed benchmark labels, and model/baseline comparison |
| 2 | Intake, evidence joins, routing, cited drafts/handoffs, and trace viewer |
| 3 | Stateful mock actions, approval previews, idempotency, edge-case tests, and user walkthrough |
| 4 | Full benchmark, measured scorecard, reproducible README/setup, and 8-15-minute walkthrough video |

Phase 2 begins with approved read connectors and native queue/channel integration, then selected human-approved writes. Expansion depends on demonstrated safety/quality and the next measured bottleneck, not completion of the CEO's entire wish list.
