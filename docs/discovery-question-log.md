# Ask Halyard discovery question log

The [discovery canvas](discovery-canvas.md) proposes one read-only lookup of
the approved procedure for temperature-sensitive shipments. The dates below
are fictional planning targets for resolving questions. Owners and dates
require confirmation with Halyard. All decisions are **Approval pending**.
Head of Operations is the proposed title for the executive sponsor. Tom Reyes
is the Operations Lead.

| Topic | Question | Responsible owner or role | Evidence required | Proposed resolution date | Decision affected |
| --- | --- | --- | --- | --- | --- |
| Source authority | Which exact handling SOP is approved and who owns it? | Tom Reyes, with the policy owner | Canonical link, exact version and dated approval from the named owner. Obtain separate source-owner approval for real-data sampling. (HF-INT-01 Q3) | 2026-12-01 | Whether the source can enter the real-data pilot. |
| Source freshness | Who notifies the team when the SOP is superseded, and how do we verify the change took effect? | Operations policy owner, with FDE verification | Change notice, effective date, superseded version record and a check that representative answers cite only the new approved version as current. (HF-INT-01 Q3) | 2026-12-02 | Whether the team can keep guidance current during the pilot. |
| User identity | Which identity source and group mapping govern access, and how quickly must a role change revoke former access? | Customer Security, with FDE testing | Approved entitlement matrix and revocation window. Test a synthetic Operations-to-Sales role change and check that restricted content, titles, snippets and existence are withheld. (HF-INT-01 Q4) | 2026-12-03 | Whether access can be approved for the pilot. |
| Financial risk | Who resolves conflicting account rates, and which CRM and spreadsheet rules establish the approved rate? | Sales representative, with Finance or pricing authority to confirm | CRM-to-rate-card linkage, dated approved version, effective dates, interpretation of exceptions and a named approver for disputed rates. (HF-INT-01 Q6) | 2026-12-09 | Whether rate-card lookup merits separate feasibility work. |
| Retention | Which pilot fields may be logged, who can see them, and when must they be deleted? | Customer Security and Legal, with formal approver to confirm | Data-flow diagram covering prompts and traces, field list, access and deletion rules, and documented review of any external transfer. Start the review with aggregate metrics and no raw prompt history. (HF-INT-01 Q5) | 2026-12-03 | Whether real-data logging and the proposed data flow can be approved. |
| Operational ownership | Who supports the pilot and who accepts ownership after handover? | Platform lead to confirm, with Operations | Written support and handover agreement, named escalation contacts and evidence of a runbook rehearsal. (HF-INT-01 Q10) | 2026-12-04 | Whether pilot support is ready and handover can be scheduled. |
| Baseline measurement | Which equivalent tasks and timing rules will we use to compare current lookup with the pilot? | Embedded FDE, with Operations validation | Operations-approved tasks, expected document and page, and a baseline measurement plan. Time from task handoff until the participant shows the correct approved guidance and citation. Apply the same rules to both workflows, including tool-opening time, and record wrong answers and timeouts separately. Collect one week of current lookups once the plan is approved. (HF-INT-01 Q1, Q8) | 2026-12-04 | Whether the comparison design is agreed and baseline collection can begin. |
| Pilot acceptance | What improvement is meaningful and what evidence will the sponsor require for acceptance? | Executive sponsor, with Operations and Security sign-off | Measured baseline, agreed speed and reliability criteria, matched-task results, SME-reviewed checks, and Security evidence of zero permission leaks. Agree targets after baseline collection and before evaluating the pilot. (HF-INT-01 Q8, Q11) | 2026-12-15, subject to baseline completion | Whether the sponsor accepts the pilot against its business goal. |

## Response to the sponsor's shipment-change request

Allowing staff to make authorised shipment changes could reduce handoffs.
The proposed pilot holds to the read-only boundary described by Tom
(HF-INT-01 Q9) and routes change requests to the existing human workflow.
I propose separate discovery for shipment changes to establish who can
authorise them, how they would be audited, and what happens when a change
fails. We can bring that scope proposal to the sponsor once those questions
are answered.

## Self-review

**Assumption challenged:** Tom's ability to identify the current SOP means
we can admit it to the real-data pilot. Q3 identifies someone to ask. The
exact version, named owner and approval record still need verification.

**Resulting change:** The source authority entry now asks for dated approval
tied to the exact canonical version and separate permission to sample real
data. The freshness entry asks for a supersession record and a verification
check after a change.

**Pilot blocker:** Can Operations verify the approved version and named
owner and obtain the required sampling approval? Hold this real-data workflow
until those are confirmed. Synthetic lab work can continue.
