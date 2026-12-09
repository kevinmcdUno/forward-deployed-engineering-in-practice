# Ask Halyard role boundaries

The [engagement charter](engagement-charter.md) sets the pilot outcome and
release gates. The course assigns access approval to Customer Security and
scope approval to the sponsor. The remaining assignments below are proposals.
The responsible role performs the work. The accountable role owns the named
decision.

| Activity | Responsible for the work | Accountable for the decision | Status |
| --- | --- | --- | --- |
| Discovery | The embedded FDE interviews Sales and Operations, drafts representative tasks and gathers baseline evidence. Operations validates that the tasks reflect daily work. | The sponsor approves the pilot scope. | Approval pending |
| Source access and approval | The policy owner confirms the current, approved checklist. The FDE integrates the approved source and tests the agreed permissions. | Customer Security approves source access and pilot entitlements. | Approval pending |
| Deployment | The FDE prepares the release, reports test results and known gaps, and recommends launch or hold. Operations confirms staff and support readiness. | Customer Operations owns the operational go/no-go after Customer Security clears access controls. The sponsor approves any scope change. | Approval pending |
| Incident response | The FDE records and escalates suspected exposure, helps contain it, implements the fix and reruns permission tests. Operations coordinates pilot communications and service recovery. | Customer Security owns the response to a suspected disclosure and clears the fix. Customer Operations authorises restart after clearance. | Approval pending |
| Acceptance | The FDE presents timing, correctness and permission evidence. Operations validates operational results against SME-reviewed tasks. Security reviews the permissions evidence. | The sponsor decides formal pilot acceptance after Operations and Security sign off. | Approval pending |

## Role directory

| Role | Responsibility in Ask Halyard | Basis and approval status |
| --- | --- | --- |
| Embedded forward-deployed engineer (FDE) | Works with the customer to define the workflow, design and verify controls, assemble evidence and recommend release or hold. | [supplied fact \| engagement brief] The learner acts as the embedded FDE. |
| Executive sponsor | Approves pilot scope and decides formal acceptance after Operations and Security sign-off. | [decision] Head of Operations is the proposed title. Confirm the named sponsor. See the [discovery question log](discovery-question-log.md). |
| Operations Lead | Works with the policy owner to identify the authoritative SOP and reviews shadow evidence for operational use. | [decision] Tom Reyes is identified in discovery. Shadow evaluation approval is proposed, subject to source-owner approval and Security clearance. |
| Customer Operations | Validates the workflow and fallback, confirms pilot readiness and authorises restart after Security clearance. | [decision] Confirm the named approver and backup. |
| Operations policy owner and SME | The policy owner verifies the approved version and permitted use. An SME reviews answer correctness and supporting references. | [assumption \| owner: Customer Operations] Confirm who fills each role. |
| Customer Security | Approves source access and pilot entitlements. Leads permission incident response and clears remediation. | [supplied fact \| engagement brief] Security owns access approval. Incident assignments and named contacts are pending. |
| Customer Platform | Proposed operator for deployment support, monitoring, recovery and on-call handover. Reviews proposed operating and recovery targets. | [assumption \| owner: Customer Platform] Ownership, duty contacts and targets are pending. |
| Sales and Operations staff | Proposed pilot users who look up guidance and provide workflow feedback. | [decision] The sponsor and Security still need to approve the cohort and entitlements. |
| Legal and Finance | Teams represented in permission testing. Legal advises on confidential metadata and data-handling terms. | [decision] Confirm who reviews Legal and Finance evidence where required. |

See the [lab access matrix](data-inventory.md#lab-test-identities) for team
and test identity permissions. Production entitlements require Security approval.

## Customer responsibilities

Customer Operations validates the workflow, identifies the authoritative policy
owner and reviewers, and owns operational readiness and the restart decision.
Customer Security retains authority over entitlements, disclosure response and
clearance to resume. The FDE supplies engineering work, evidence and a release
recommendation. Confirm the named approvers, backups and incident escalation
channel with the customer.

For business acceptance, compare median time to a correct, source-supported
answer on equivalent current-workflow and pilot tasks. Report wrong answers,
unanswered attempts and timeouts alongside timing. Set the improvement target
with the sponsor after measuring the baseline and before evaluating the pilot.
Operations agrees the broader reliability threshold before evaluation.
Both targets are **Approval pending**.

## Historical Module 01 scenario at 50% engineering capacity

[decision] This exercise used a pre-booking checklist as an early candidate.
The current proposed pilot is one read-only lookup of the approved
temperature-sensitive shipment handling SOP for a small authorised Sales and
Operations cohort. See the [engagement charter](engagement-charter.md#proposed-pilot-scope-and-decision-rights).

The exercise proposed one authoritative pre-booking checklist and one routine lookup workflow
with a few participants from **both Sales and Operations**. This keeps both
teams' perspectives in the comparison and lets the team verify access for
both roles. Defer extra sources, wider rollout, non-essential integrations and
advanced features such as ticket summarisation.

Keep the charter's SME review, critical reliability checks and full permission
coverage for the reduced scope. Verify that answers use current approved
guidance and cite the supporting document and page. Verify that Sales sees
neither the contents nor the title of a restricted Legal document, and that
the assistant says it cannot answer when permitted sources are insufficient.
The zero-leak requirement and release stop conditions apply. If the reduced
pilot still cannot meet the gates, take a narrower workflow or a revised date
to the sponsor for approval. This keeps the FDE accountable for the evidence
and leaves customer approval with the roles authorised to give it.
