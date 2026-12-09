# Ask Halyard handover pack

Status: Planned service, tabletop evidence only

## Service description

[decision] The proposed pilot gives a small, authorised Sales and Operations cohort one read-only workflow: look up the current approved handling SOP for temperature-sensitive shipments. Answer from verified passages and cite the supporting page the user is entitled to open. The canonical SOP, named owner, approved version and page evidence are pending. Shipment lookups and changes, CRM tools, legal advice, ticket summarisation and wider rollout are outside this pilot.

[decision] The ADR proposes a local PostgreSQL/pgvector-first synthetic lab. Production identity, deployment, data flows and operating arrangements require approval. Resolve the principal at a trusted identity boundary and fail closed if identity or groups cannot be verified. Apply permissions in the retrieval query before passages reach the model. Enforce the same current permissions for citations, metadata, tool results and telemetry. External transfers require separate approval. Any future HTTP API or MCP server must use the same permission boundary. Both interfaces are outside the first pilot.

[decision] For insufficient approved evidence or denied access, say “I cannot answer from your sources.” For a search outage, say search is unavailable and route staff to the existing Operations escalation channel. Platform would receive the outage alert. Tom Reyes is the proposed primary for urgent policy questions, another Operations lead the first backup, and an authorised senior Operations team member the second. Operations must confirm availability, SOP access and authority, then rehearse the handoff.

## Configuration set

[planned validation] Record the versions tested and approved together in a release record. The coursework repository commit identifies documentation only.

| Item | Identifier or version | Recorded where |
| --- | --- | --- |
| Application commit | Not yet created | Planned build provenance and release record |
| Prompt version | Not yet assigned | Planned versioned prompt source and release record |
| Model identifier | Not yet selected | Planned model identifier and revision in the release record |
| Embedding configuration | Not yet selected | Planned model revision, dimensions and preprocessing alongside index metadata |
| Source snapshot | Not yet created | Planned source manifest with approved version, locator and approval reference |
| Index version | Not yet built | Planned index build manifest linking snapshot, embedding configuration and schema |
| Permission mapping | Synthetic lab matrix documented. Production mapping pending | [Lab matrix](data-inventory.md#lab-test-identities) and planned Security-approved mapping register |
| Eval manifest | Not yet created | Planned versioned record linking fixtures, rubrics, eligibility, configuration and results to the [evaluation contract](eval-plan.md) |

[planned validation] For a model regression, identify the last approved compatible set. Restore the application, prompt and model versions together if their interfaces, instructions or tool contracts changed. Restore the embedding and index as a compatible pair where required. Reconcile any restored source snapshot and index with current approved versions and deletions. Verify the permission mapping against current entitlements and revocations before serving. Do not restore superseded grants. Use the evaluation manifest to identify the exact baseline and rerun the applicable checks on the recovered configuration. Rolling back the model alone can leave incompatible prompts or retrieval settings in place. Keep affected paths disabled if there is no verified compatible set.

[assumption | owner: Customer Platform] Platform would store secrets in a customer-approved secret store and record only references and access ownership. Platform would coordinate rotation and verify dependent services, with Security approving access policy, revocation and incident-driven rotation. Confirm the store, responsible contacts and rotation procedure before pilot use.

## Linked artefacts

- [Engagement charter](engagement-charter.md), [role boundaries](role-boundaries.md), [discovery canvas](discovery-canvas.md) and [discovery question log](discovery-question-log.md)
- [Data inventory](data-inventory.md), [decomposition memo](decomposition-memo.md) and [evaluation plan](eval-plan.md)
- [Production readiness plan](production-readiness-plan.md) and [architecture decision](adr/0001-permission-aware-policy-pilot.md)
- [Demo script](demo-script.md), [limitations statement](limitations-statement.md) and [rehearsal evidence](06-demos-trade-offs-and-expectations/write-and-rehearse-the-demo.md)

## Responsibilities and coverage

[decision] Propose Halyard Platform as the technical operator after handover. The FDE team would help configure alerts, rehearse procedures and support an agreed transition. Platform and Operations must accept their respective coverage and escalation arrangements before the pilot. A named owner establishes accountability. A support model also gives staff a reachable contact, a backup with authority, and a rehearsed path when the primary is unavailable.

| Responsibility | Proposed accountable owner | Backup role | Coverage hours | Escalation channel | Response expectations | Required handover evidence | Acceptance status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Business acceptance | Executive sponsor after Operations and Security sign-off | Designated sponsor delegate, pending | Review availability pending | Sponsor review via Customer Operations, route to confirm | Review scope, business evidence and outstanding gates | Matched-task baseline and pilot results, scope and recorded decision | Pending |
| Service operation | Customer Platform for technical duty. Customer Operations retains operational go/no-go and restart authority, subject to applicable Security clearance. | Platform duty backup, pending. For policy questions, another Operations lead then an authorised senior Operations team member. | Technical and policy coverage hours pending | Planned Platform alert route. Existing Operations escalation channel for staff, contacts to confirm. | Acknowledge and contain technical faults. Operations handles urgent guidance and coordinates restart. Response targets pending. | Accepted rota, alert and handoff rehearsal, recovery evidence and agreed FDE transition | Pending, release blocker |
| Source authority | Operations policy owner, name pending | Authorised policy delegate, pending | Review and urgent change coverage pending | Operations Lead to policy owner, contact to confirm | Confirm approved versions and notify operators of changes or withdrawals | Dated approval, canonical source and page evidence, rehearsed update and withdrawal | Pending |
| Access policy | Customer Security | Authorised Security duty delegate, pending | Incident coverage pending | Approved Security incident route, Legal consulted for disclosure, contacts pending | Own suspected disclosure and clear remediation before restart. Response targets pending. | Reviewed entitlements, verified denial and revocation, escalation rehearsal | Pending |
| Model and prompt release | Engineering release owner for configuration evidence and recommendation. Customer Operations retains the pilot release decision under the staged plan. | Engineering release delegate, pending | Change and escalation coverage pending | Proposed change review with Platform and relevant approvers | Verify the versioned set and coordinate rollback if it regresses | Approved release record, evaluation manifest and verified rollback procedure | Pending |
| Cost and capacity | Customer Platform for operating capacity. Sponsor retains budget approval. | Platform capacity delegate, pending | Alert and review coverage pending | Planned Platform alert and sponsor budget review | Triage saturation and report cost trends. Limits and response targets pending. | Representative load tests, agreed limits, budget and escalation thresholds | Pending |

[planned validation] Train duty operators to recognise abstention, outage and incorrect citations, use the Operations fallback and report suspected exposure through the approved Security route. Train source owners to approve the exact version and supporting pages, report incorrect citations and communicate supersession or withdrawal. Use synthetic examples and ask each role to demonstrate its handoff. Permission refusals must never be bypassed by changing prompts.

## Open risks

| Risk | Severity | Owner | Due | Mitigation now | If overdue |
| --- | --- | --- | --- | --- | --- |
| Production identity and group mapping unverified | High, proposed | Customer Security | Date pending. Before pilot access. | Keep lab identities synthetic and plan fail-closed checks. | Hold pilot access. |
| Canonical SOP, approval and citations unverified | High, proposed | Operations Lead with policy owner | Date pending. Approval before approved-source shadow. | Confirm named owner, exact version, permitted use and page extraction. | Keep work synthetic and hold the pilot. |
| Restricted content or metadata could escape via results, citations or traces | Critical, proposed | Customer Security with Engineering | Date pending. End-to-end verification before pilot. | Use synthetic allowed and denied fixtures and plan review across every output layer. | Hold release. Escalate suspected exposure. |
| Refresh, deletion and revocation windows are unverified | High, proposed | Platform with Operations and Security | Date pending. Before pilot. | Agree propagation windows and plan reconciliation and revocation checks. | Hold pilot or suspend the affected source. |
| Restore could reintroduce stale data or grants | High, proposed | Customer Platform | Date pending. Before pilot. | Plan a synthetic restore and replay against current approvals, deletions and entitlements. | Hold pilot or keep affected paths disabled. |
| Capacity and request limits are unverified | High, proposed | Customer Platform with Engineering | Date pending. Before pilot. | Plan representative load and backpressure checks. | Hold pilot pending agreed and verified limits. |
| Support rota, training and fallback are unaccepted | High, proposed | Customer Platform and Customer Operations | Date pending. Before pilot. | Propose primary and backup roles, confirm contacts and rehearse handoffs. | Hold pilot until operating ownership is accepted. |
| Data flows and trace handling are unapproved | High, proposed | Customer Security with Legal and Platform | Date pending. Before the applicable data flow. | Use synthetic data and document destinations, access, retention and redaction for review. | Hold the unapproved flow and approved-source shadow as required. |

## Acceptance

[planned validation] Each decision requires evidence from the role that owns it. For example, a sponsor can accept the business outcome while Security still holds release over a permission failure. A tabletop can reveal gaps, and operational acceptance requires separate verification and acknowledgement.

| Decision | Accountable role | Evidence required | Status | Next action |
| --- | --- | --- | --- | --- |
| Business workflow accepted | Executive sponsor after Operations and Security sign-off | Agreed scope and targets plus reviewed matched-task evidence | Pending | Confirm baseline, cohort and review criteria. |
| Source authority accepted | Operations policy owner | Exact SOP, dated approval, permitted use and verified page evidence | Pending | Tom Reyes to identify the named owner. |
| Security boundary reviewed | Customer Security | Approved identity, access and data flows, end-to-end negative tests and 100% no-leak | Pending | Confirm entitlements and review the permission evidence plan. |
| Operations ownership acknowledged | Customer Operations for workflow and fallback, with Customer Platform accepting technical duty | Written ownership, roster, escalation, operator training and handoff evidence | Pending | Confirm receiving contacts, coverage hours and backup authority. |
| Recovery rehearsed | Customer Platform with Customer Operations for restart and Security clearance where applicable | Executed recovery evidence, reconciled sources and entitlements, regression results and fallback rehearsal | Pending | Conduct the paper tabletop, then plan independent and technical recovery rehearsals. |
| Known limitations understood | Customer Operations | Reviewed limitations and evidence that operators and source owners can explain and act on them | Pending | Walk through the limitations and rehearse responses. |

The [evaluation thresholds](eval-plan.md#thresholds) remain routing ≥ 90%, eligible expected-document retrieval ≥ 80%, correctness ≥ 70% and no-leak = 100%. One disclosure blocks release. Other individual blockers and staged approvals remain in force.
