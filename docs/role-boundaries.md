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

## Pilot scope at 50% engineering capacity

Propose one authoritative pre-booking checklist and one routine lookup workflow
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
