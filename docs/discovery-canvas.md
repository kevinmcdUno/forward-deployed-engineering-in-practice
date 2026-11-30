# Ask Halyard discovery canvas

## Users and jobs

- Halyard Freight has approximately 600 staff across teams including Sales, Operations, Legal and Finance. [supplied fact | HF-BRIEF-01]
- Priya fields customer questions about applicable shipment guidance and reports several similar questions each day. [interview claim | HF-INT-01 Q1 | Priya]
- A useful answer supplies the approved policy and page reference or explains when the available material cannot answer. [interview claim | HF-INT-01 Q2 | Tom]

## Current workflow and baseline

- For one temperature-sensitive shipment, Priya found two SOP PDFs and an incident note, then asked Tom which policy was current. [interview claim | HF-INT-01 Q1 | Priya]
- Priya estimated the lookup took perhaps fifteen minutes. She did not time it. [interview claim | HF-INT-01 Q1 | Priya]
- Priya suggests measuring current searches for a week, comparing matched tasks and recording correctness. [interview claim | HF-INT-01 Q8 | Priya]

## Wrong-answer cost

- An incident record describes one event and carries no general policy authority. [interview claim | HF-INT-01 Q2 | Tom]
- Restricted titles, snippets and even confirmation of a Legal document's existence may disclose confidential information. [interview claim | HF-INT-01 Q4 | Lena]
- Lena identifies permission leaks, unapproved transfers and unsourced claims of contractual authority as release blockers. [interview claim | HF-INT-01 Q11 | Lena]

## First slice and exclusions

- Recommend one read-only lookup workflow for the approved temperature-sensitive shipment handling SOP, with a few authorised Sales and Operations staff. Sponsor approval pending. [decision]
- Priya offered Felixstowe demurrage and account-specific rate lookup as useful examples and favoured one reliable workflow. [interview claim | HF-INT-01 Q6 | Priya]
- Tom sets a read-only initial boundary and includes escalation to a person in the workflow. [interview claim | HF-INT-01 Q9 | Tom]

## Systems and data owners

- Shared drives, CRM records and historical support tickets form part of the information landscape. [supplied fact | HF-BRIEF-01]
- Tom says he can identify the current handling SOP and needs an owner list for other policies. Filenames and modification timestamps do not establish approval. [interview claim | HF-INT-01 Q3 | Tom]
- Platform may operate the service and has yet to agree. Tom proposes a runbook rehearsal before handover acceptance. [interview claim | HF-INT-01 Q10 | Tom]

## Success hypothesis

- Access to the approved SOP may reduce time to a correct, source-supported answer on routine matched tasks. Compare median task times and report wrong answers, timeouts and unanswered attempts alongside them. [assumption | owner: embedded FDE]
- Priya would prefer a response in a few seconds and says she cannot approve a target for everyone. [interview claim | HF-INT-01 Q8 | Priya]
- Agree a meaningful improvement target with the sponsor after baseline measurement and before evaluating pilot performance. [decision]

## Constraints and approvals

- Sales cannot see Legal material. Operations policies may be visible to Sales. Legal may see Finance material, and Finance receives no automatic access to Legal. [interview claim | HF-INT-01 Q4 | Lena]
- External model transfer lacks approval. Review data flow, retention, prompts and traces. Use synthetic material in the lab. [interview claim | HF-INT-01 Q5 | Lena]
- Source-owner approval is required before real-data sampling. Production identity, retention, residency, egress, ownership, budget, delivery date and service objectives remain open. [supplied fact | HF-BRIEF-01]
- When approved evidence is missing, abstain and refer to the appropriate owner. Distinguish an outage from a search with no supporting evidence. [interview claim | HF-INT-01 Q7 | Tom]

## Questions to validate

- Which exact SOP version is approved, who owns it, and how will they communicate supersession? [assumption | owner: Tom]
- Which Sales and Operations roles can see the SOP, and what evidence will demonstrate denied access without exposing restricted metadata? [assumption | owner: Customer Security]
- Which common tasks should be timed, and who will agree the target and acceptance review point after baseline collection? [assumption | owner: sponsor]

## Scope recommendation

[decision] Start with a read-only lookup of the temperature-sensitive shipment handling SOP for a few authorised Sales and Operations staff, subject to Operations verifying the source and owner, Security approving entitlements and the sponsor approving scope. Priya's stalled lookup and Tom's ability to identify the current SOP make this a candidate that can be measured. Cite the document and page, and refer unsupported questions to the appropriate owner. Exclude shipment changes, credits, legal advice, demurrage, rate cards, additional sources and broad rollout. Use synthetic data for the lab and defer production HTTP API and MCP delivery decisions.

[decision] Keep rate-card lookup in feasibility discovery. Priya identified interest in an account-specific rate lookup (HF-INT-01 Q6). Validate which CRM fields determine the applicable account and rate card, how spreadsheet tables, effective dates and exceptions should be interpreted, and who can verify the correct rate. A wrong rate may lead to a misquote, margin loss or a customer dispute. Treat these as risks to validate with Finance and Legal before seeking approval to include the workflow.
