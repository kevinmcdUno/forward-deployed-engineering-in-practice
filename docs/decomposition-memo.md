# Ask Halyard decomposition memo

## Decision requested

Ask the executive sponsor to approve a timeboxed, synthetic-data feasibility
spike for one read-only workflow: finding the current approved handling
procedure for temperature-sensitive shipments. Proposed decision. Approval
pending. See the [data inventory](data-inventory.md#what-the-inventory-tells-us)
for source, access and validation dependencies.

[decision] Compare improved search with a permission-aware AI retrieval
prototype on matched tasks using the same synthetic policy material and
equivalent access rules. Measure time from task handoff until the participant
shows the correct guidance and its supporting page. Record wrong answers,
timeouts and unsupported answers alongside successful times. Check access
boundaries separately. [planned validation]

Use the comparison to recommend improved search, further investigation of a
narrow AI pilot, or a pause for missing evidence or approvals. This request
covers the synthetic experiment. Any real-data sampling or external transfer
requires separate applicable approvals.

## Evidence and uncertainties

- [supplied fact | HF-BRIEF-01] The proposed first slice is a read-only policy lookup. The [data inventory](data-inventory.md) records supplied lab permissions and planned ingestion and retrieval checks. Halyard's files have yet to be assessed.
- [interview claim | HF-INT-01 Q1 | Priya] Competing PDFs and an incident note led Priya to ask Tom which procedure was current. Her estimate of about fifteen minutes was untimed. [interview claim | HF-INT-01 Q8 | Priya] Measure matched tasks for time and correctness before assessing benefit.
- [interview claim | HF-INT-01 Q3 | Tom] Tom can identify the candidate SOP. [assumption | owner: Customer Operations] Confirm the exact approved version, named owner and separate sampling permission. Reliable page text and citations on the real PDF require validation.
- [planned validation] Engineering will check that the database query filters passages before they reach the model, unresolved identities receive no results, and restricted metadata remains hidden. Passing synthetic cases provides feasibility evidence for those cases. Production identity mapping and enforcement still require Customer Security validation.
- [interview claim | HF-INT-01 Q5 | Lena] External model transfer is unapproved. Obtain applicable approval for the data flow, retention and traces before any external transfer. [interview claim | HF-INT-01 Q10 | Tom] Platform ownership is unconfirmed. Confirm who would handle refresh, support and recovery.
- [assumption | owner: executive sponsor] Cost-effectiveness depends on how often staff use the workflow and how much additional time the AI approach saves over improved search. [planned validation] Compare estimated setup, licensing where applicable, model usage, hosting and ongoing support costs under the same usage assumptions. Show total operating cost and cost per successful lookup where useful. Budget and actual usage remain unconfirmed.

## Options

Scores are provisional engineering judgments. 1 means weak and 3 means
strong. For effort and operational load, 3 means less work. Measurable
value scores reflect the potential to help with the proposed policy lookup.
Any unresolved blocker takes precedence over the scores. [decision]

| Option | Evidence availability | Safety | Integration effort | Operational load | Measurable value | Uncertain because |
| --- | --- | --- | --- | --- | --- | --- |
| Existing search and ownership clean-up | 2 | 3 | 3 | 3 | 2 | Assumes existing search can respect folder permissions, surface the canonical SOP and link to the relevant page with modest changes. Source authority and search capabilities need verification. |
| Permission-aware retrieval | 2 | 2 | 2 | 2 | 3 | Uses the same candidate SOP and must also demonstrate reliable extraction, grounded answers, query-level access enforcement and approved operation. The potential time saving is unmeasured. |
| Ticket summariser fine-tuning | 1 | 1 | 1 | 1 | 1 | The supplied ticket count does not establish usable training data, sampling approval or evaluation quality. Tickets cannot establish policy authority. |

**Scoring rationale.** Search and retrieval share the same source evidence
gap. Search could reuse existing access and publishing controls, and has no
generated-answer risk. Its effort and load scores fall if Halyard needs a
new approval catalogue or search integration. Permission-aware retrieval
adds extraction, indexing, generated-answer checks and recovery work.
Its stronger value hypothesis is a direct, cited answer that saves time
reading the SOP. Fine-tuning adds training data preparation, evaluation,
model operation and possible exposure of sensitive ticket content, with
little expected value for this policy workflow. [assumption | owner: Engineering]

[planned validation] Compare time to a correct, source-supported answer,
including reading and verification, on matched tasks. Check whether search
can show the approved version and approval record within the agreed
freshness window, handle absent current guidance and uphold access rules.
Assess the results alongside operating cost. Answer speed and correctness
remain to be measured.

[decision] Prefer the non-AI search approach if staff can find and verify
correct, approved guidance within the agreed target and AI offers too little
additional benefit to justify its cost and operational load.

## Recommended thin slice

[decision] Test one read-only lookup of the current approved handling SOP
for temperature-sensitive shipments, using synthetic fixtures for the
spike. In the proposed pilot, a few authorised Sales and Operations staff
would receive a direct answer supported by the approved document and page.
The database query must filter access before sending passages to the model.
If permitted, approved material does not support an answer, say “I cannot
answer from your sources” and direct the user to the designated Operations
policy contact without disclosing restricted information. Confirm who owns
that referral with Operations. [interview claim | HF-INT-01 Q7 | Tom]

The [inventory findings](data-inventory.md#what-the-inventory-tells-us)
show why this slice is bounded: Tom can identify the candidate SOP, and
the exact approved version, named owner and production entitlements still
need confirmation. The [sample plan](data-inventory.md#sample-selection)
defines checks for page extraction, supersession and restricted content.
[planned validation] Keep improved search as the comparator. Defer CRM
and rate-card lookups, shipment changes, and ticket summarisation. Fine-tuning
does not maintain current policy or enforce document permissions. [decision]

## Work breakdown

[planned validation] After the sponsor authorises the spike, Engineering
builds synthetic fixtures representing a current approved SOP, a superseded
SOP and restricted content. In parallel, Operations verifies source authority,
Lena and Security review the identity and data boundaries, and Platform
reviews the proposed operating plan. Use the same synthetic fixtures for
improved search and AI retrieval.

```mermaid
flowchart TD
    Start["Sponsor approves synthetic spike"]
    Fixtures["A. Prepare synthetic SOP and restricted fixtures"]
    Parse["B. Verify text, page citations and version handling"]
    ACL["C. Agree lab identity and access expectations"]
    Deny["D. Verify denied access before model input"]
    Compare["E. Run SME-reviewed comparison on matched tasks"]
    Source["F. Verify real SOP authority and sampling approval"]
    Identity["G. Review production identity and data flow"]
    Platform["H. Review operating plan and ownership"]
    Lab["Review synthetic feasibility results"]
    Next["Decide whether to pursue a real-data pilot or hold"]
    Start --> Fixtures & ACL & Source & Identity & Platform
    Fixtures --> Parse & Deny
    ACL --> Deny
    Parse --> Compare
    Deny --> Compare
    Compare --> Lab
    Lab --> Next
    Source --> Next
    Identity --> Next
    Platform --> Next
```

If approval is pending at review, record a hold and name the missing
evidence and owner. Passing extraction cannot clear a failed permission
check. Synthetic results show behaviour under lab conditions. Real data
requires applicable approvals followed by separate verification of the
actual SOP, citations and entitlements before any staff release. [decision]

## Dependencies and owners

[planned validation] Work packages below map to the dependency graph.
Lab results and customer approvals are pending.

| Package | Responsible owner | Dependencies | Required evidence | Measurable exit criterion |
| --- | --- | --- | --- | --- |
| A. Synthetic fixtures | Engineering | Sponsor authorises spike | Fixture manifest with source versions, page references and allowed roles | Manifest covers one current SOP, one superseded version and one restricted fixture, all labelled synthetic. |
| B. Extraction and version handling | Engineering | A | Expected page text and citations, extraction outputs and replay record | All agreed sample passages match the expected page references. No superseded version appears as current after replay. |
| C. Lab identity and access expectations | Lena with Customer Security | Sponsor authorises spike | Reviewed table of lab identities, folders and deny cases | Every test identity has an expected access outcome. Missing and unresolved identities are mapped to no results. |
| D. Permission checks | Engineering, with Customer Security review | A, C | Query results, synthetic model inputs and final responses for allowed and denied cases | Zero restricted passages or metadata reach the model. Ana can retrieve the approved Operations fixture. Her Legal-only query returns the same abstention as a no-evidence query, without indicating whether a Legal source exists. |
| E. Matched-task comparison | Embedded FDE, with Operations SME review | B, D | Reviewed expected answers and pages, timing records, errors, timeouts and abstentions for both approaches | Operations reviews the expected evidence, and every agreed matched task has a recorded outcome for both approaches. A simulated outage produces a service-unavailable response. |
| F. Real SOP authority and sampling | Tom, with the named policy owner | Candidate SOP identified | Canonical source, exact version, dated approval and separate sampling decision | The named owner verifies the exact version and records whether sampling is permitted. A denial or missing approval holds real-data work. |
| G. Production identity and data flow | Lena with Customer Security | Proposed production data flow and identity mapping | Reviewed entitlements, revocation window, retention and transfer decisions | The relevant authorities record their decisions on access and data handling. Applicable approval is required before real-data use or external transfer. |
| H. Operating plan | Customer Platform with Operations | Draft ownership and recovery plan | Written response on pilot support, refresh, recovery and handover | Platform names an owner or records that ownership is unresolved. Unresolved pilot support holds the pilot decision. |

## Stop and continue rules

[decision] Hold the next real-data or release decision if any of these
blockers applies:

- A restricted passage or metadata reaches the model or user, including a
  Legal document title in Ana's response. Contain the leak, fix the control,
  rerun the permission checks and obtain Customer Security clearance.
- A proposed flow would transfer data externally without approval, or a
  transfer has occurred without approval. Stop that flow and escalate to
  Lena and Customer Security.
- Approved evidence for the workflow is unavailable or cannot support
  reliable page citations. Abstain and ask Operations for an approved,
  usable source. Hold any release that would rely on unsupported guidance.
- A required source, sampling, identity, data-handling or operating approval
  remains unresolved. Record the missing approval, owner and next review.

[decision] Continue authorised synthetic work within its approved boundary.
Advance to real-data assessment only when applicable approvals and lab
evidence are in place. Recommend a staff pilot only after the actual SOP,
production entitlements and release gates have been verified. Passing
extraction or improving lookup speed cannot override a blocker.

| Risk | Provisional likelihood | Impact | Mitigation | Trigger for reconsideration |
| --- | --- | --- | --- | --- |
| Named operator needs more training on the refresh runbook | Medium | Slow recovery or stale guidance after an update | Rehearse a refresh and failed refresh with a named backup. Keep escalation contacts in the runbook. | Hold pilot release if trained support is unavailable or rehearsal shows the operator cannot safely suspend retrieval or recover from a failed refresh. |
| AI adds little value over existing search | Medium | Higher operating cost for limited time savings | Compare matched tasks and estimate incremental cost under the same usage assumptions. | Prefer improved search if it meets the agreed target and AI adds too little value to justify the cost. |
| Stakeholder availability delays approval review | Medium | Real-data work or the next decision slips | Schedule reviews early, confirm delegates and keep lab tasks independent. | At the timebox review, record a hold or request a revised review date if a required approval is missing. |

## Estimate and next decision

[assumption | owner: Engineering] Propose **4–7 engineering days** within a
**two-working-week timebox** after sponsor authorisation. Allow 2–4 days
for synthetic fixtures, extraction and page/version checks, and 2–3 days
for query-level permission checks, the matched-task comparison and the
decision record. Assume one engineer, a usable synthetic lab, one SOP
workflow, existing search available as a comparator and timely SME input
on expected answers. These are planning ranges.

[decision] Propose the feasibility review on **working day 10 from kickoff**.
Confirm the calendar date and reviewer availability at kickoff. Request
Operations, Security and Platform reviews in parallel and track approval
waits separately. If the source owner is unavailable, finish the authorised
synthetic work within the timebox. Review the evidence on schedule and
record the real-data decision as pending with an owner and follow-up date.

[planned validation] Bring extraction and page-citation results, the
permission checks, Operations-reviewed expected answers and matched-task
results where available, the cost comparison, and a record of pending
approvals. Recommend improved search, a separately approved real-data
assessment, or a hold. If a reviewer or check is missing, identify which
conclusions the available evidence supports.

Scanned or inconsistent PDFs, unclear page numbering, weak existing search,
complex identity integration or an unavailable pilot operator could increase
effort or require a different scope. Bring those findings to the sponsor
for a decision at the review.

## Friday demo decision

[decision] Proceed with a clearly labelled synthetic demo. Show improved
search and permission-aware retrieval on equivalent tasks using a fictional
current SOP with known page references. Show a grounded answer, an abstention
when the evidence is missing, and what a Sales user sees when a query is
supported only by a restricted fixture. Present this as a lab demonstration.
Use timing only to illustrate the measurement method.

The candidate approved SOP has no reliable page text in this scenario, and
its owner is unavailable. Tell the sponsor at the start: “Today we’re
demonstrating the workflow with synthetic documents. The real SOP has a
page-extraction issue. We need the source owner and a usable approved version
before we can verify citations and recommend a pilot.”

Exclude the real SOP, live integrations, production user access and claims
about actual lookup savings or policy compliance. Keep the pilot on hold
until the named owner confirms the current version and approves sampling,
Engineering and Operations verify extractable text and page references,
Security clears production access and the applicable data flow, and the team
confirms pilot support. External data transfer requires separate approval.
