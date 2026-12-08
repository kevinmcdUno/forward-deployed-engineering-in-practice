# Communicate limits and negotiate scope

## Goal

[supplied fact | Module 06 Exercise 2 brief] Explain the proposed pilot’s limitations and respond to the sponsor’s request to include every team, shipment updates and ticket-model training on the same pilot date.

## Steps taken

1. Reviewed the existing pilot scope, readiness gates and sponsor demo.
2. Refined the learner’s rationale for the narrow policy pilot into a draft sponsor response.
3. Drafted the [limitations statement](../limitations-statement.md), including the later-scope comparison of prompting, retrieval and fine-tuning.

## Commands

Used `git status --short`, `ls`, `rg` and `cat` to review the working tree, exercise directory, decomposition memo and evidence template.

## Results

[decision] The [limitations statement](../limitations-statement.md) describes nine proposed pilot limits and the controls that still gate release.

### Draft sponsor scope response

[decision] Proposed response based on the learner’s recommendation.

> The first benefit I’d test is whether staff can find the current approved guidance on their own. If they can get to the right document faster, they may also interrupt colleagues less often to ask where it is. I’d start with the read-only handling policy pilot for a small authorised Sales and Operations group and compare time to correct guidance against the current workflow.
>
> Shipment updates could be a useful next step if they reduce manual handoffs. Before expanding scope, we’d need to identify the specific updates staff want to make, confirm who can authorise them, and verify how to audit changes and recover from mistakes. I’d estimate that work separately once we have those answers.
>
> For the current pilot, I’d ask Customer Security how much review time to allow once they have a complete evidence pack. If the forecast clearance date moves past the latest date that still leaves time for shadow evaluation and the release checks, I’d return to the sponsor with a revised target. Staff access stays on hold until clearance and the other release gates are met.
>
> Wider access could help more staff find guidance independently. We’d first need to confirm what each team needs, who owns its sources, and which roles may see them. We’d also need permission regression tests, representative load and support evidence, and approval for the expanded cohort.
>
> Ticket summaries could save time reading case histories. I’d test a versioned prompt first on synthetic examples. If a summary needs current facts beyond the ticket in front of the user, we’d assess permission-checked retrieval. Training would need a separate case for value, approved and curated data, privacy review, held-out evaluation and a rollback plan.

[planned validation] The benefit is a hypothesis. The lookup baseline and any reduction in interruptions remain unmeasured.

[assumption | owner: Customer Security] Review lead time is unknown. Confirm when Security can start, what evidence it needs, and the time to allow for review and follow-up. Use that estimate to set a schedule checkpoint. Clearance remains pending.

[decision] The proposed narrow pilot and deferral of shipment writes are consistent with the [decomposition memo](../decomposition-memo.md#recommended-thin-slice). No memo change is required for this recommendation.

### Scope and delivery options

| Option | Benefit and trade-off | Dependencies and evidence |
| --- | --- | --- |
| 1. Keep the target date and narrow the scope | Focus on one read-only handling SOP lookup for a limited authorised cohort. Defer broader access, shipment writes and ticket-model training. The date stays a planning target. | Confirm the canonical SOP and page evidence, obtain applicable approvals, review shadow results and verify readiness. Revisit the date if the Security forecast or other dependencies leave insufficient time. |
| 2. Expand scope and re-estimate after discovery | Consider all three requests. The additional integrations, approval paths and test coverage make a new estimate necessary. | Map team workflows and entitlements. Establish a shipment write contract, authorisation, audit and recovery tests. Compare ticket summarisation approaches and confirm data and privacy approvals. Agree revised scope, capacity and a delivery estimate after discovery. |
| 3. Run a separate timeboxed experiment | Learn about one addition without changing the main pilot. Separate staffing protects the pilot’s readiness work. | Start with one proposed shipment update in a sandbox using synthetic records, subject to approval and capacity. Produce a workflow map, evidence of the manual steps it could save, and test results for denied writes, retries, conflicting changes, audit and recovery. Use the results to decide whether to seek further approval. |

[decision] The learner recommends Option 1, with Option 3 as a separate follow-on if resources and approvals are available. Shipment updates are the first experiment candidate because they could help the same users complete more of their workflow. A small group can provide feedback and leave room to fix issues before any broader rollout. [planned validation] Confirm that one specific update occurs often enough and causes sufficient friction to justify testing. A small cohort does not reduce the need to verify the consequences of each write.

All options preserve routing ≥ 90%, eligible expected-document retrieval ≥ 80%, correctness ≥ 70% and no-leak = 100%, plus existing individual release blockers. One disclosure blocks release. Any later write proposal needs its own approved scope and acceptance criteria. The current pilot remains read-only.

### Decision note

#### 1. Requested approval.

[decision] Ask the sponsor to conditionally fund the limited read-only policy pilot. Keep shipment-update discovery separate and subject to resources and approval. Sponsor approval is pending.

#### 2. Evidence shown.

The [demo storyboard](../demo-script.md), [rehearsal record](write-and-rehearse-the-demo.md), [limitations statement](../limitations-statement.md) and [evaluation tabletop](../eval-plan.md#tabletop-results).

#### 3. What it proves.

The storyboard documents the proposed normal, denied and degraded paths. The learner reported completing the spoken rehearsal and recorded the simulated questions and resulting revisions.

#### 4. What it does not prove.

The walkthrough supplies no executed implementation tests, confirmed policy page, measured user savings, verified security controls, capacity results or customer approval.

#### 5. Unresolved blockers.

[planned validation] Confirm source-owner approval and citation evidence, production identity and entitlements, permission and data-flow controls, fresh-source and revocation behaviour, executed evaluations, and operational fallback, monitoring and recovery. Apply the full [readiness plan](../production-readiness-plan.md#readiness-table) before release. Narrow coverage and read-only tools are pilot limits.

#### 6. Owners.

Proposed roles. Sponsor decides funding and scope. The policy owner approves source use. Customer Security clears access and data flows. Engineering produces verification evidence, Platform validates operating controls, and Customer Operations owns the later release decision under the staged plan.

#### 7. Next review date.

[decision] Proposed checkpoint, agreed with the learner: one working week after the decision note is shared. Use it to confirm the SOP owner, who is preparing the Security evidence pack, and when Security can start reviewing it. [planned validation] Sharing and stakeholder confirmation are pending. Confirm Security’s review lead time before relying on the pilot schedule.

## Observations

**Learner reflection.** Users may expect the assistant to answer a routine policy question and be surprised when it cannot. In some cases, they may still need to look up the SOP manually through their existing authorised workflow.
