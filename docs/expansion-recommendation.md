# Ask Halyard expansion recommendation

Status: Proposed experiment. Pilot outcomes, source approval and expansion approval are pending.

## Candidate comparison

[decision] These are qualitative assessments. See the [discovery findings](discovery-canvas.md), [data inventory](data-inventory.md) and [limitations statement](limitations-statement.md) for current evidence and unknowns. Costs and benefits are unmeasured.

| Candidate slice | User value | Evidence readiness | Permission complexity | Operating cost | Reversibility | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| More approved Operations policies | Staff could answer more routine guidance questions without asking colleagues where to find the source. | Existing workflow is relevant. Confirm demand for one specific policy and obtain its canonical version, dated approval and locators from its named Operations policy owner. Owner and source pending. | Reuse permission-aware retrieval. Verify source-specific entitlements, citations, revocation and conflicts with existing guidance. | Reuse the proposed ingestion and retrieval path. Add review, refresh, indexing, support and regression work for each policy. | Withdraw the source and verify deletion from retrieval and citations, including derived state and any applicable caches. | Recommend a bounded experiment after pilot evidence and applicable approvals. |
| Account-specific rate-card lookup | Could reduce time spent determining the applicable rate and avoid misquotes. | Sales expressed interest. Finance or Pricing authority and CRM owner must confirm ownership, approved rate source, account linkage, effective dates and exceptions. | Verify account-level access and commercial confidentiality. Test exact identifiers and access to derived metadata. | Adds source linkage, exact-match evaluation, change monitoring and a route for disputes. | Disable the lookup and remove derived data. Review any affected quotes separately. | Keep in discovery until source authority, linkage and entitlement evidence are available. |
| Read-only CRM tools | Could reduce tool switching for a recurring approved record lookup. | Candidate CRM records are inventoried. Confirm the workflow, system of record, named business owner, API and permitted use with the CRM administrator and Security. | Requires trusted identity, record and field controls, tool authorisation and denial tests. | Adds integration, credential rotation, dependency monitoring and tool regression coverage. | Disable the tool, revoke its credentials and verify retained results cannot still be served. | Reconsider after a specific recurring task and safe integration path are established. |
| Ticket summarisation | Could shorten ticket review and handoffs. | Confirm the use case, output rubric, approved examples and named Support ticket owner. Real-data access and use require owner and Security approval. | Preserve ticket entitlements across inputs, retrieved context, outputs, logs and any training data. | Start with a versioned prompt. Retrieval adds source freshness and access controls. Training adds data preparation, model maintenance and rollback. | Disable summarisation and return staff to the existing ticket workflow. Apply approved retention and removal to derived data and any trained models. | Keep in separate discovery. Consider training only if simpler approaches fall short and approvals and evaluation support it. |

[decision] Prompting changes instructions and is the first summarisation experiment. Retrieval supplies approved current facts when the task needs information beyond the ticket. Fine-tuning changes learned behaviour and requires approved scrubbed training data, privacy controls, a frozen held-out evaluation set, comparison against an untuned baseline and rollback. It is unsuitable for maintaining live confidential policies or enforcing permissions.

[decision] Shipment updates are a separate write workflow requiring authorisation, audit, human control and recovery. They are outside this recommendation.

## Proposed experiment

### Original user problem

[interview claim | HF-INT-01 Q1 | Priya] Staff encountered competing documents and needed a colleague to identify the current guidance. [decision] The learner recommends strengthening the core lookup workflow before adding distinct workflows. More useful coverage could build confidence, but one cohort cannot establish confidence across Halyard.

### Hypothesis

[planned validation] On equivalent SME-reviewed tasks for one additional policy, the existing cohort can reach correct, source-supported guidance in less median elapsed time and make fewer avoidable colleague requests than through the existing workflow. Measure from task handoff through verifying the supporting page. Record sample sizes, wrong answers, timeouts, unanswered cases and appropriate escalations. Agree what counts as meaningful improvement with the sponsor and Operations before evaluation. Targets and results are pending.

### Proposed scope

[decision] Select one regularly requested Operations policy for the existing authorised Sales and Operations cohort. Preserve read-only behaviour and the proposed local PostgreSQL/pgvector-first architecture. Use synthetic fixtures until applicable approvals are in place. Exclude additional teams, shipment writes, rate cards, CRM tools, ticket summarisation and unapproved external data flows.

### Source owner

[assumption | owner: Customer Operations] Identify the named Operations policy owner and confirm the canonical version, permitted use, effective date, locators and update and withdrawal process. Obtain source-owner approval and Customer Security approval for access and applicable data flows. Sponsor scope approval remains pending.

### Experiment timebox

[decision] The learner proposes two working weeks, pending customer agreement. [planned validation] Start after the applicable experiment approvals, approved fixtures or sources, and owners are in place. End with a review of evidence, unresolved gaps and a proceed, revise or stop recommendation.

### Acceptance evidence and gates

[planned validation] First establish that the original pilot meets the agreed business and release criteria. For the new source, require owner-approved source and page evidence, approved entitlements, validated freshness and withdrawal, matched-task findings and reviewed operating and support impact. Compare both workflows under equivalent conditions.

Apply the [canonical evaluation plan](eval-plan.md#thresholds): routing ≥ 90%, eligible expected-document retrieval ≥ 80%, correctness ≥ 70%, and no-leak = 100%. Preserve case eligibility, SME review, complete evidence, all individual release blockers and the staged approvals. One disclosure blocks release. Additional proposed checks cover policy-specific source selection, overlapping guidance, withdrawal and the two business outcome measures above.

### Stop rule

[decision] If the original pilot does not improve matched-task outcomes, investigate or stop before expanding. Stop affected work on suspected disclosure and follow the [runbook](runbook.md#5-suspected-permission-leak). Hold progression for missing approvals, unsafe or stale evidence, failed gates, unaccepted support or insufficient measured user value. Withdraw the added policy and verify its exclusion if a rollback is needed.

### Dependencies and unresolved blockers

[planned validation] The original pilot and this experiment are unverified. Source and citation evidence, production identity, permissions, approved data flows, freshness, recovery, capacity and accepted operational ownership still gate release. See the [readiness plan](production-readiness-plan.md), [handover pack](handover-pack.md), [limitations statement](limitations-statement.md) and [ADR](adr/0001-permission-aware-policy-pilot.md).
