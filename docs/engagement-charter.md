# Ask Halyard engagement charter

## Supplied engagement brief

| Item | Course brief |
| --- | --- |
| Product | Ask Halyard |
| Customer sponsor | Halyard operations sponsor, name to confirm |
| Embedded engineer | Learner acting as embedded FDE |
| Business outcome | Reduce time finding approved operational guidance |
| Initial users | Sales and operations staff |
| Exclusions | Autonomous shipment changes and legal advice |
| Decision rights | Customer Security approves access. The sponsor approves scope. |
| Evidence gate | Subject matter expert (SME) review of questions and zero permission leaks |
| Stop condition | Pause release on access-control failure |

## Proposed pilot scope and decision rights

Propose a read-only pilot for a few authorised Sales and Operations staff using one approved SOP for handling temperature-sensitive shipments. Priya described choosing among two SOPs and an incident note, and Tom says he can identify the current handling SOP. Confirm the named owner, approved version and access before the pilot. [interview claim | HF-INT-01 Q1 | Priya] [interview claim | HF-INT-01 Q3 | Tom] Answers should cite the approved guidance and direct users to the existing escalation channel when guidance is missing, conflicting or inaccessible. Exclude shipment write access, autonomous shipment changes and legal advice. Defer additional sources, broad rollout, the MCP integration and ticket summarisation until the sponsor approves a later scope.

The embedded FDE proposes scope, implements agreed controls and compiles acceptance evidence. Customer Operations identifies authoritative sources and reviewers, validates operational guidance and recommends acceptance. Customer Security approves source access and pilot entitlements, and signs off on access controls before release. The sponsor approves scope, trade-offs and pilot acceptance after Operations and Security sign-off. These proposed assignments and approvals are pending.

## Proposed success criteria and acceptance gates

| Criterion | Measurement and evidence | Acceptance |
| --- | --- | --- |
| Faster guidance lookup | Compare median time to a correct, source-supported answer in the current workflow and in the pilot using equivalent SME-reviewed tasks. Priya suggests measuring current searches for one week and comparing matched tasks for time and correctness [interview claim | HF-INT-01 Q8 | Priya]. Include both user groups and report sample sizes, unsuccessful attempts and timeouts alongside timings. | Establish the baseline first. Sponsor and Operations agree a minimum improvement before pilot measurement. Baseline and target are pending. |
| Reliable guidance | SMEs review the question set, expected answers and authoritative sources. Record correct cited answers, appropriate abstentions and failures, including stale or conflicting guidance and questions with no approved answer. | Proposed gate: all agreed critical operational cases meet their expected answer or abstention. Operations agrees the broader pass threshold before testing. |
| Confidentiality | Test entitled and unentitled users across the approved access matrix. Check answer text, citations and source metadata, including mixed-access questions and revoked access. Record expected and observed results. | Zero permission leaks across the agreed test suite. Security reviews the access matrix and evidence before authorising pilot access. Any access-control failure blocks release. |

The acceptance record should include the agreed scope, source owners and access matrix, reviewed questions and expected outcomes, performance measurements, reliability and permission-test results, and explicit sign-offs. Baselines, results and customer approvals are unverified.

## Proposed escalation and stop conditions

On an access-control failure, pause release and notify Customer Security, Customer Operations and the sponsor. If the pilot is live, contain exposure with Security and preserve relevant evidence in approved systems. Resume only after remediation, a successful permission regression run and Security clearance. If an agreed critical reliability case fails or an in-scope source loses its authoritative owner, hold the affected scope until Operations validates remediation or the sponsor approves removing that scope.

## Stakeholder review and capacity trade-off

| Stakeholder priority | Proposed response |
| --- | --- |
| Sponsor wants speed | Limit initial sources and users to shorten approval and validation cycles. Measure time saved on the pilot's agreed tasks. |
| Legal wants confidentiality | Keep the pilot within Security-approved access and verify that restricted material cannot appear in answers, citations or source metadata. Ask Legal to clarify any confidentiality constraints that affect the pilot. |
| Operations wants reliability | Use owner-verified guidance and SME-reviewed critical cases, with citations and a fallback when reliable guidance is unavailable. |

**Simulated sponsor objection.** “Engineering capacity has dropped by 50%, but we still need a useful pilot on the original schedule. What can we deliver?”

**Proposed response.** Reduce the pilot to the single proposed handling SOP, one routine lookup workflow and the smallest cohort that represents both sales and operations access patterns. Defer additional sources, broader rollout, non-essential integrations and advanced functionality. Retain SME review, critical reliability checks, the full permission test coverage for the reduced scope, the zero-leak gate and release stop conditions. If the remaining capacity cannot cover those commitments, bring a revised date or a narrower workflow to the sponsor for approval.

## Unverified assumptions and open decisions

- Current policies have a named authoritative owner. Customer Operations needs to verify ownership, currency and how policy changes are communicated.
- Sales and operations have an overlapping lookup workflow and can participate in a baseline study. Confirm the workflow, participants and acceptable improvement with the sponsor and Operations.
- The first source has permissions that Security can approve and the FDE can verify, including revocation. Confirm before committing to the source.
- Confirm the sponsor's name and the Operations, Security and SME sign-off contacts. Approval pending.
