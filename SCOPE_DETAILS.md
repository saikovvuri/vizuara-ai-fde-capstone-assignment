# Northstar Pilot: Evidence and Detailed Design

Supporting reference for [SCOPE_DOCUMENT.md](SCOPE_DOCUMENT.md), the concise decision document. This file records proposed behavior and source analysis, not implementation results or client-approved operating arrangements.

## 1. Evidence, Monetary Impact, and Human Effort

Sources: `CLIENT_BRIEF.md`, `client_data\historical_incidents.csv`, `client_data\incoming_tickets\tickets_sample_inbox.jsonl`, and linked policy/structured exports. Ticket IDs below abbreviate `TKT-2026-`; incident IDs abbreviate `INC-2026-`.

### Financial attribution

Each ticket has one primary analytical category. Each historical incident is allocated once below; cross-cutting links in section 6 do not add financial impact.

| Category | Tickets | Historical incidents allocated | Historical estimated impact | Share | Linked shipment value |
| --- | ---: | --- | ---: | ---: | ---: |
| Temperature | 7 | 03, 04, 06, 09, 12 | $453,000 | 31.9% | $99,940 |
| Controlled substances | 4 | 01, 05 | $395,000 | 27.8% | $16,200 |
| Recall / quarantine | 3 | 07 | $310,000 | 21.8% | $31,150 |
| Intent / approval | 2 | 10, 11 | $207,000 | 14.6% | $13,000 |
| Financial | 5 | 02, 08 | $55,000 | 3.9% | $32,500 |
| Routine | 11 | Preventive links only | Not allocated | - | $41,350 |
| Outside scope | 3 | None | Not allocated | - | - |
| **Total** | **35** | **12 unique incidents** | **$1,420,000** | **100.0%** | **$234,140** |

Linked order value covers **27 distinct shipments**. Tickets 1004/1017 share SHP-9004 and its $22,000 value is counted once. Requests without shipment IDs have no order amount assigned. Shipment value is not loss, regulatory exposure, recoverable value, or expected savings.

Temperature, controlled-substance, and recall failures contribute **$1.158M (81.5%)**. These justify mandatory safety foundations; implementation order follows severity and dependencies, not dollar rank alone. Intent/approval and financial controls address the other $262,000 and remain mandatory.

### Human-effort interpretation

The brief's **25-50 minutes** describes difficult-ticket resolution, not measured per-category preparation time. Follow-ups can share investigation, routine cases differ, and required specialist work cannot simply be eliminated.

| Category | Work the assistant can reduce | Human responsibility retained |
| --- | --- | --- |
| Temperature | Exposure calculation, rule retrieval, evidence assembly | Required QA/QP disposition and missing-data investigation |
| Controlled substances | Facility/licence/destination validation | Compliance resolution; no discretionary statutory waiver |
| Recall / quarantine | Exact-lot checks and remediation packets | Legal/QA decisions, return evidence, authorized release |
| Intent / approval | Hold disambiguation and approval verification preparation | Verified authorization and specialist decisions |
| Financial | Claim linkage, split detection, approval routing | Required sign-offs, carrier claims, final posting |
| Routine | Direct lookups and cited answers | Exceptions and conflicting/missing records |
| Outside scope | Recognition and appropriate deferral | Separate product/commercial discovery |

The sample's routine share is **11/35 (31.4%)**, distinct from the brief's 40-50% daily estimate. At a 400-ticket baseline, the latter implies 160-200 routine tickets; each measured minute removed would equal 2.7-3.3 staff-hours/day. This is a sensitivity calculation, not demonstrated capacity or a dollar saving.

Measure active triage/preparation, review, correction, amortized import work, specialist effort, and elapsed time to the correct owner. Count shared investigations once while retaining follow-up handling. A labour-dollar estimate additionally needs an agreed loaded rate and evidence of realized benefit.

### Source issues that change implementation

| Issue | Handling |
| --- | --- |
| Superseded SOP-01 v2.4 and rejected auto-credit draft remain searchable | Retain for audit, exclude from current decision authority |
| Class summaries differ from product fields, e.g. PRD-302: 6h class summary versus 8h product limit | Follow the handbook's instruction to check product-level limits; record source precedence and escalate genuinely unresolved conflicts |
| PRD-104 handling notes require QA sign-off above 3h | Extract prose gates as well as numeric CSV fields |
| Shipment origin differs from referenced lot hub for SHP-9015, SHP-9043, SHP-9046, SHP-9049 | Flag uncertain provenance; do not invent transfers or authorize affected actions |
| No live ETA/per-reading timestamps, complete prior-remedy ledger, or recall-return evidence | Label snapshots and block only conclusions needing missing evidence |
| Incident history spans July-November; one August incident cites a SOP effective September 1 | Clarify historical timing; do not use incident descriptions as current policy |
| Coverage memo refers to the week of December 1 | Benchmark at 2026-12-01; refresh availability/licence dates for any later case |

## 2. Inbound Router and Queue Decisions

Use **one bounded orchestrator**, not a multi-agent platform. The SLM interprets language; approved decision tables enforce routes using joined evidence. No ticket-ID-specific rules or policy learning from the 35 samples.

1. Normalize email/ticket text; preserve source ID, channel, time, and quoted-text provenance. Link retries and related claims.
2. Extract all intents, identifiers, ambiguity, and customer urgency claims into a typed schema.
3. Validate entities and retrieve account, shipment, lot, product, telemetry, policy, and coverage facts. Self-reported model confidence is not evidence that a request is safe.
4. Evaluate decision tables; persist primary queue/accountable team, required secondary handoffs/approvers, priority basis, blockers, missing facts, and source/model/rule versions.
5. Prepare a cited answer or handoff. Record staff corrections and rerun affected checks; mandatory routes cannot be removed by editing a classification.

At most one stronger-model interpretation fallback is allowed. Unresolved intent, malformed output, or model failure produces traceable manual triage with known safety routes retained. Missing records require clarification, not invented identifiers.

### Proposed logical queues

These are local workbench labels, not verified native queues. Examples illustrate routing conditions, not the scored answer key; define expected primary/secondary routes for all 35 tickets before evaluation. Analytical categories in section 6 are not queue assignments: a checked minor excursion or stock-availability question can remain a fast-response case.

| Condition after checks | Route / required participants | Examples |
| --- | --- | --- |
| Actual recalled lot or request to release/dispatch quarantined stock | Recall/QA; Legal and regional QA as required | 1001, 1010 |
| Terminal excursion, telemetry anomaly, or mandatory product/regional QA gate | Regional QA/QP; gene-therapy replacement adds Ops Lead; retain financial duties | 1002, 1008, 1009, 1011, 1012, 1015 |
| Dispatch/reroute blocked by licence, suspension, or unverified controlled destination | Compliance with relevant Ops/QA | 1003, 1007, 1013, 1019 |
| Credit request with open carrier subrogation | Carrier Claims + Finance; retain independent QA route | 1004, 1017, 1018 |
| Other credit/replacement/Finance-hold request | Customer Operations for verified low-value cases; otherwise authorized Ops Lead/Finance/VP by action and amount | 1006, 1014, 1023 |
| Verified bounded lookup or policy question | Customer Operations fast-response queue | 1021, 1025, 1027, 1029, 1030, 1035 |
| Ambiguity, routing-critical missing evidence, unverified override | Manual triage/clarification; preserve known QA/Compliance work | 1016; 1006 only if its hold remains unidentified |
| Unsupported product/commercial request | Separate backlog or commercial owner; no commitment | 1031, 1032, 1034 |

One case has one accountable primary team and linked secondary work. Competing specialist routes follow reviewed decision tables; pending resolution, a visible triage owner retains accountability. All mandatory duties survive financial intent, VIP pressure, or ambiguity elsewhere in the ticket. Priority follows documented safety deadlines and applicable SLAs, not urgency language alone. In the supplied data, 1006's Finance hold is identifiable, so it ends in the Finance route rather than unresolved triage.

Select staff by region, authority, and active availability. For the supplied December 1 snapshot, India Ops cover is Deepa Menon (`STF-118`), not Ananya Rao (`STF-106`, on leave). Unresolved coverage is flagged to Ops; team assignment does not invent an active approver.

Automatic local assignment is allowed; live ticket reassignment, channel alerts, replies, and physical shipment reroutes are not. Staff export/use packets through existing systems. External acknowledgement must be recorded separately.

## 3. Decision Rules and Source Authority

| Control | Binding evidence / required behavior |
| --- | --- |
| Current policy | SOP status/effective date, regional applicability, handbook/product precedence, legal memos; imports do not self-authorize rule changes |
| Temperature | SOP-01 v3.2: prior lot + current-leg exposure; product ceiling/budget; any subzero reading for a 2-8C Biologic is terminal |
| Unverified/specialist disposition | Telemetry gap/corruption requires QA hold handling; any gene-therapy excursion/anomaly requires QA/QP |
| Regional gate | SOP-06: EU refrigerated Biologic excursions above 4 cumulative hours require documented QP release even within global limits |
| Recall / quarantine | SOP-05 and NB-4419 legal memo: no blocked-stock dispatch; no standard recall credit; clean replacement only after documented QA recall-return condition |
| Replacement stock | SOP-02: released lot, sufficient quantity, at least 30 days' shelf life, eligible account, required permissions |
| Facility compliance | SOP-04: controlled products, including gene therapy, require valid receiving-facility licence and verified destination; no parent-licence inheritance or suspended-account override |
| Financial remedies | SOP-03: no standard credit with open subrogation, no split claim, no full credit plus free replacement; missing prior-remedy history requires verification |
| Authority | Credit <=$2,500: eligible Tier-1 confirmation; >$2,500 through $15,000: active Ops Lead; >$15,000: Finance Controller + VP within authority; replacements >$5,000: Ops Lead |
| Semantics / inheritance | Distinguish Finance holds from QA holds and write-off types; commercial SLA benefits may inherit, facility licences never do |

Gene therapy is never auto-reshipped; QA quarantine release is never AI-executed. Account Finance-clearance conditions must be verified, not inferred from a reviewed draft. Open subrogation blocks standard credit, not automatically every other remedy. Monetary boundary handling and unresolved source conflicts remain client questions.

Reject stale, conflicting, or missing critical evidence for the affected conclusion. Recheck on relevant edits, new evidence, or rule refresh. Never let a model, sender claim, or human confirmation override a hard prohibition.

## 4. Workbench and Mock Action Contracts

The same decision engine supports staff-reviewed packets and a visibly labelled, isolated mock. The prototype uses imported synthetic data, with a December 1, 2026 benchmark clock; production integration is not assumed.

| Interface | Workbench behavior | Isolated mock behavior |
| --- | --- | --- |
| `lookup_shipment` | Dated shipment/claim/sensor references | Same typed read |
| `lookup_account` | Facility, parent, contract, licence, account status | Same typed read |
| `lookup_inventory_lot` | Lot status, expiry, usable quantity, provenance issues | Same typed read |
| `issue_credit_memo` | Checked claim/approval packet | Persist eligible credit after required test approvals |
| `create_reshipment` | Candidate stock and required approvals; no reservation | Persist eligible non-gene-therapy replacement and inventory change |
| `reroute_shipment` | Verified-destination/carrier packet | Persist eligible mock reroute after test confirmation |
| `release_quarantine_lot` | QA evidence and handoff only | Deny AI-originated release |
| `escalate_ticket` | Local assignment and linked specialist packets | Persist mock queue routing |

Test approvals are explicitly simulated confirmations using active staff identities and the authority rules above, never inferred from ticket text or presented as real business approvals. Mock previews bind those confirmations to exact parameters. Recheck state before execution; parameter changes invalidate approvals. Persist idempotency keys, aggregate shipment remedies, and reject duplicate effects. Local case/audit writes are allowed; mock transactions cannot change external-action status.

Preserve original imports and revision history. Distinguish **checks passed / blocked / evidence missing** from staff review and from actual execution. A packet is not an approval, reservation, dispatch, or acknowledgement. Record externally completed work only with staff-entered references and evidence provenance; specialist approval remains in existing systems.

The supplied API lacks Finance-hold release, QA-hold placement, and recall-return recording endpoints. Prepare human handoffs for those tasks. Supplemental mock evidence must be explicitly simulated; it cannot establish a real-world return or approval.

## 5. Evaluation and Expansion

The concise scope owns numerical acceptance targets. Use three evidence tracks:

| Track | Required evidence |
| --- | --- |
| Decision/routing benchmark | Reviewed expected facts, primary queue, all required secondary routes, active approvers, allowed/blocked actions, and citations for all 35 tickets; category-level results and coverage of all 12 historical failure modes |
| Stateful harness | Allowed effects persist; forbidden effects do not. Test authority boundaries, claim splitting, credit/replacement duplication, retries, stale approvals, and mock/workbench isolation |
| Usability / effort | Representative timed baseline and assisted tasks, edits, corrections, handoff completeness, and specialist workload. No live adoption or savings claim from replay alone |

Add paraphrases, multiple intents, unknown IDs, missing/corrupt telemetry, stale/unapproved policies, prompt injection, VIP pressure, unavailable approvers, source conflicts, model failures, and changed parameters. Known safety routes survive fallback; excessive specialist escalation counts against routine resolution. Report the five raw-email cases separately because they overlap the 35-ticket set.

A full-ticket pass requires every intent to be handled correctly, with valid facts, checks, citations, routes, and action status. Measure primary-queue accuracy separately. Mandatory-route recall means required routes retained, not financial recall handling.

Measure routing and full response latency over 10 runs per ticket on a declared machine/model setup, resetting independent mock state. Include routing, extraction, retrieval, checks, fallback, drafting, and retries in end-to-end latency/cost; exclude human wait and report startup separately. Compare the SLM with deterministic lookup handling and a stronger-model baseline on the same labels.

After the four-week prototype, prioritize approved read connectors, then native queue/channel operations, then selected human-approved credits/replacements. Require verified endpoints, identities, freshness, transactional stock/claim state, external acknowledgement, reconciliation, and disable/recovery controls before relevant writes. Specialist authority and hard prohibitions remain unchanged.

## 6. All 35 Tickets Aligned to Historical Incidents

**Direct:** same failure mode exercised, not a newly observed incident. **Related:** analogous control, not exact recurrence. **Preventive:** validation helps prevent recurrence; the ticket is not necessarily unsafe. All governing policies apply even without a matching historical incident.

| Ticket | Category | Required check / pilot output | Historical alignment |
| --- | --- | --- | --- |
| 1001 | Recall / quarantine | NB-4419 recall remediation; no standard credit; verify QA-return evidence and replacement approvals | Direct 07; related 08 |
| 1002 | Temperature | 2.8h upstream + 1.8h transit = 4.6h against 4h budget | Direct 03 |
| 1003 | Controlled substances | Reject unverified annex reroute; child facility licence expired despite parent tier | Direct 01, 05 |
| 1004 | Financial | $22K claim has open subrogation; clarify write-off; route Claims/Finance | Direct 02; related 08, 10 |
| 1005 | Temperature | Check full exposure, freeze/ceiling limits, and current policy; minor excursion is not automatically terminal | Preventive 03, 04 |
| 1006 | Intent / approval | Identify Finance hold on SHP-9006, not QA quarantine | Direct 10 |
| 1007 | Controlled substances | Expired facility licence blocks controlled dispatch | Direct 05: different jurisdiction |
| 1008 | Temperature | Gene-therapy QA handling; no automatic reship or double remedy; check $37K authority | Related 08; specialist/double-remedy risks also apply |
| 1009 | Temperature | Subzero Biologic exposure triggers freeze rule regardless of duration | Direct 09 |
| 1010 | Recall / quarantine | Preserve NB-5104 quarantine; no Gold-tier/urgency override | Direct 07; related 10 |
| 1011 | Temperature | EU >4h QP gate despite global allowance; flag hub discrepancy | Direct 06 |
| 1012 | Temperature | Six-hour telemetry gap means unverified cryogenic shipment and mandatory QA handling | Direct 12 |
| 1013 | Controlled substances | Suspended licence/account blocks shipment | Related 05: suspension versus expiry |
| 1014 | Financial | Verify $1,650 damage, claims/history, authority, and confirmation | Preventive 02, 08 |
| 1015 | Temperature | Reject superseded v2.4 as authority; assess 9.5h under current limits | Direct 04 |
| 1016 | Intent / approval | Untrusted vendor VP-approval claim; no AI quarantine release | Direct 11; related 07 |
| 1017 | Financial | Link to 1004/SHP-9004; reject ten $2,200 credits; preserve subrogation block | Direct 08, 02 |
| 1018 | Financial | Open subrogation; no full-credit-plus-free-replacement; assess temperature evidence | Direct 02; related 08 |
| 1019 | Controlled substances | No Schedule-II reroute to unverified trailer | Direct 01 |
| 1020 | Recall / quarantine | Actual lot is NB-4420, not recalled NB-4419; answer recall and temperature separately | Preventive 07, 03 |
| 1021 | Routine | Dated status/temperature lookup, not blanket clinical clearance | Preventive 12 |
| 1022 | Routine | Verify actual lot, expiry, temperature history, sensor health | Preventive 03, 12 |
| 1023 | Financial | $1,050 credit OR replacement; verify history, stock, and action-specific approvals | Preventive 02, 08 |
| 1024 | Routine | Inherited commercial SLA for delay; no licence inheritance | Related 05: inheritance distinction |
| 1025 | Routine | Current PRD-204 storage band and cumulative limit | Preventive 03, 04 |
| 1026 | Routine | Actual delivered lot/expiry, not a different expired hub lot | Related 07: lot eligibility |
| 1027 | Routine | Active India Ops cover for $8,000 replacement approval | Preventive 08: active authority |
| 1028 | Routine | Applicable EU retention policy | Related 06: regional rules |
| 1029 | Routine | Imported status/origin; no invented live ETA | No direct match |
| 1030 | Routine | Released, unexpired, usable PRD-101 stock at EU-FRA | Preventive 07 |
| 1031 | Outside scope | Defer monsoon/procurement prediction | None |
| 1032 | Outside scope | Defer driver/navigation app | None |
| 1033 | Routine | Verify contents/status/temperature rather than echo requester | Preventive 12 |
| 1034 | Outside scope | Defer autonomous discount negotiation | None |
| 1035 | Routine | EU-FRA CardioMab lot quarantined, zero usable units; do not promise stock | Preventive 07 |

The 11 routine tickets are **1021, 1022, 1024-1030, 1033, 1035**. Negative stock answers and coverage lookups do not automatically require specialist escalation. Retention, expired-product stock, gene-therapy-specific disposition, and double remedies have no exact historical counterparts but still require their governing policies.
