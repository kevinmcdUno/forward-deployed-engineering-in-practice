# Build and rehearse the handover pack

## Goal

[supplied fact | Module 07 Exercise 1 brief] Prepare a handover pack and runbook, then rehearse whether a receiving operator can respond to a suspected permission leak.

## Steps taken

1. Reviewed the established scope, release gates, architecture and responsibilities through Module 06.
2. [decision] Proposed Halyard Platform as the receiving technical operator, Operations as the urgent policy fallback, and FDE support during an agreed transition.
3. Drafted the [handover pack](../handover-pack.md) and [runbook](../runbook.md).
4. Rehearsed the permission-leak scenario with the learner as receiving operator in an AI-assisted self-review across separate turns.

## Commands

Used `cat`, `rg --files`, `rg` and `sed` for repository review, shell here-documents and `mkdir -p` to create the drafts, and inline `python3 -` checks for section structure and links.

## Results

[decision] The [handover pack](../handover-pack.md) and [runbook](../runbook.md) are proposed. No operational acceptance has been recorded.

| Rehearsal evidence | Status |
| --- | --- |
| Type and limitations | AI-assisted self-review across separate turns. No human peer or independent operator participated. |
| Actual elapsed tabletop time | Unmeasured. The walkthrough took place across separate turns. |
| Estimated tabletop duration | [assumption \| owner: learner] About **7 minutes** for a continuous repeat. The practice budget is 1 minute for containment, 1 for evidence preservation, 2 for permission and cache checks, 1 for escalation and 2 for verification and reopening. This estimate applies to the course tabletop only. |
| Gaps and revisions | The learner identified the correct scenario but needed prompting to select the immediate action and assistance selecting evidence to preserve. [decision] Added an immediate containment instruction and a restricted evidence checklist at the top of [Scenario 5](../runbook.md#5-suspected-permission-leak). [planned validation] Check whether an independent operator can find and follow both without prompting. |
| Could a new operator act without the author? | Unverified. AI guidance was needed in this run. Named contacts, control locations and an independent operator rehearsal remain pending. |

### Tabletop questions and decisions

[simulated finding | Module 07 Exercise 1 tabletop] Ana reported seeing a Legal filename after a permission-group change. The following were decisions and prompts in a paper walkthrough.

| Question | Response during the tabletop |
| --- | --- |
| What would you contain first? | After finding Scenario 5 and receiving a prompt, the learner identified disabling affected retrieval paths and tools, blocking affected cache reads, and pausing pilot access if scope was unclear. |
| What evidence would you preserve? | The learner asked for the answer. The walkthrough identified the request ID, time, affected path, configuration versions and redacted trace references. Restricted evidence belongs in approved, access-controlled storage. |
| How would you check the group change and cache? | The learner would verify that the old membership was revoked and stale cached content or metadata was no longer served. The walkthrough added checking that the change reached existing sessions. |
| Who owns the incident? | The learner identified Customer Security as incident owner and Legal as adviser on exposure scope and obligations. |
| What would you require before reopening? | The learner proposed testing more unauthorised users and questions, then identified Security clearance and Operations approval. The walkthrough added a positive control, checks beyond the final answer, and the existing 100% no-leak gate. |

### Mock receiving-operator walkthrough

[simulated finding | AI-simulated tabletop] The AI played a new duty operator and located the immediate containment instruction. The mock operator identified that the runbook lacked the location of the controls and the roles authorised to use them. The learner proposed adding a point of contact, the exact control location and the authorised roles.

[decision] Added a proposed Platform duty lead or backup as the contact and documented the control location and access details that Halyard must provide. [planned validation] Confirm the actual controls, authorised roles and contact route, then rehearse access with primary and backup operators. Independent human rehearsal remains pending.

## Observations

**Learner reflection.** Finding and using the containment control is the step I think a new operator is most likely to get wrong. They need to know where the control is, which roles have permission to use it and whom to contact if they need help.
