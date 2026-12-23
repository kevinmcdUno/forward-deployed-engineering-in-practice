# Module 04 · Exercise 2 — Validate the model with scenarios

## Goal

Check whether the food bank model can explain five realistic staffing situations. Separate what the diagram can represent from what the food bank permits.

## Steps taken

Compare the Exercise 1 baseline with five written walkthroughs, identify decisions for stakeholder review, revise the model and repeat the walkthroughs. These are conceptual checks. No application tests, interviews or peer reviews took place.

### 1. Problem definition

The [revised problem definition](../05-write-and-test-a-problem-definition/problem-definition.md#5-revised-problem-definition) focuses on filling warehouse shifts reliably, especially after late cancellations or rota changes. Count actual attendance for staffing and check task eligibility separately. The proposed Saturday understaffing target of 20% or less within three months uses an illustrative 30% baseline. Both need validation. Volunteers without smartphones must retain a workable route to participation.

### 2. Baseline

| Artefact | Starting point | Status |
|---|---|---|
| [Exercise 1 source](../07-build-the-domain-model/domain-model.mmd) · [diagram](../07-build-the-domain-model/domain-model.svg) | 12 concepts and 14 relationships with multiplicities. Slot has status and Booking has status, bookedAt and cancelledAt. | Preserved for comparison |
| [Rules and multiplicities](../07-build-the-domain-model/domain-model.md) | BR01–06 separate reservations, task eligibility and attendance. Each Shift has one responsible Coordinator and can initially have no Slots. | Exercise proposals |
| [Glossary](../06-build-a-project-glossary/project-glossary.md) and Exercise 1 amendments | A Slot represents capacity. A Booking reserves a place. A Task Assignment allocates work. | Working meanings |
| [Discovery synthesis](../04-synthesise-interview-notes-into-insights/discovery-synthesis.md) | N01–04 motivate the cases below. | Fictional participant accounts. Frequency and applicability across warehouses remain unknown. |

### 3. Scenario selection

Names, timings and event sequences illustrate possible situations. The notes provide motivation only.

| ID | Scenario | Source | Concepts and validation objective |
|---|---|---|---|
| S01 | Sam cancels on Friday and Alex replaces her on Saturday’s rota. | Course cancellation case and N01, individual texts after cancellations | Slot and Booking history versus current reservation |
| S02 | A Volunteer with an expired hygiene certificate wants food handling work. | Course expiry case and N02, paper training list | Qualification, QualificationType and Task eligibility |
| S03 | Alex wants to sort and pack during one Shift. | Course edge case. N04 motivates checking capacity, without establishing multi-task practice. | Booking limit versus multiple Task Assignments |
| S04 | Alex and Jamie arrive for the same place after Alex follows an old rota. | N04, duplicate arrivals | Attendance, Booking and authority to work |
| S05 | A coordinator copies a new volunteer’s website details into a spreadsheet before any shifts are booked. | N03, manual copying | Volunteer registration versus commitment |

### 4. Initial walkthroughs

| Step | Business event | Entity or relationship | Baseline rule | Result or uncertainty |
|---|---|---|---|---|
| S01.1 | On Monday Sam confirms a place for Saturday. | Each Booking links one Volunteer to one Slot in one Shift. Record bookedAt and status. | BR01–02 | Assume no competing reservation or other active Booking for Sam in this Shift. |
| S01.2 | Sam withdraws on Friday evening. | Change Booking.status and record cancelledAt. | BR04 | Retain the link and release the place immediately. Slot.status could disagree with Booking.status. |
| S01.3 | Alex confirms the replacement before shift start. | A Slot can have 0..* Bookings. | BR01–02 | Assuming Alex has no conflicting Booking, there are now two historical records including one active reservation. |
| S02.1 | A volunteer books a place for tomorrow. Their hygiene credential expired yesterday. | One Volunteer can hold 0..* Qualifications, each of one QualificationType. | BR01–03 | The place is independent of the Task. A valid reservation is possible. |
| S02.2 | A coordinator considers food handling requiring hygiene training. | Compare issuedOn and expiresOn with work time for all required types. | BR03, BR05 | With no other valid credential, decline this allocation. Sorting with no required types would pass this check. |
| S02.3 | Consider a credential valid today but expiring before the work. | Task Assignment.assignedAt records allocation time. | BR03 | Withhold allocation if expiry is known. Planned training is insufficient. An unexpected later withdrawal of a credential raises a separate question. |
| S03.1 | Alex has one active Booking for Saturday 09:00–13:00. | One Shift has 0..* Slots. | BR02 | A second active Booking for Alex in that Shift is prohibited. |
| S03.2 | Allocate sorting 09:00–11:00 and packing 11:00–13:00, assuming eligibility. | Each Task Assignment specifies one Task, Volunteer and Shift. Each can have many assignments. | BR03, BR05 | Two assignments fit one commitment. The model cannot distinguish planned times from assignedAt. |
| S03.3 | Move packing to 10:30. | Same assignments and relationships | No overlap rule | Compatibility of the two activities is unclear. |
| S04.1 | Alex cancels and Jamie books the released place. | Two Bookings relate to one Slot. | BR01, BR04 | Only Jamie reserves it. |
| S04.2 | Both arrive after Alex reads an old rota. | Each Attendance has one Volunteer and one Shift. Both can have 0..* records. | BR01 | Record both arrivals using arrivedAt. Neither arrival creates a Booking. |
| S04.3 | Alex asks to help. | Attendance and Task Assignment are independent. | BR03, BR05 | Eligibility alone cannot establish permission to participate. |
| S05.1 | A website form arrives. | Volunteer has name and contactPreference. | No registration rule | A form could express interest. Registration is uncertain. |
| S05.2 | Assume registration is confirmed and the coordinator copies the details. | Volunteer may have zero Availability declarations, Bookings, Qualifications, Attendance records and Task Assignments. | BR02 sets a maximum | The model can represent a registered person with no commitments. It cannot distinguish an applicant. |

### 5. Gaps

| Gap | Case | Gap and impact | Status |
|---|---|---|---|
| G01 | S01 | Separate reservation indicators could disagree and hide a vacancy. | Proposed simplification |
| G02 | S02 | Dates alone cannot show early revocation. A planned assignment could become unsuitable. | Partly deferred |
| G03 | S03 | Allocation time cannot reveal simultaneous work. | Proposed attributes |
| G04 | S04 | Arrival alone could be mistaken for permission to work. | Proposed clarification |
| G05 | S05 | Treating enquiries as registrations could overstate volunteer numbers. | Deferred |
| G06 | S01 repeat | Every completed Shift becomes unreserved. Treating that as bookable would reopen past capacity. | Proposed rule |

### 6. Stakeholder questions

| Gap | Question | Decision informed |
|---|---|---|
| G01 | Coordinators, when might an unreserved place be unavailable? | Whether independent blocking needs representation |
| G02 | Training lead, how do you determine validity at allocation and work time, including early withdrawal? | Expiry boundaries, evidence and revocation |
| G03 | Warehouse managers, how do you decide whether overlapping duties are compatible? | Timing requirements and review authority |
| G04 | Warehouse managers, who decides what happens when someone arrives without a current reservation? | Authority, recording and participation |
| G05 | Registration contact, what turns a submitted form into a registered volunteer? | Whether an application stage exists |
| G06 | Coordinators, at what point do you stop accepting bookings for a Shift? | Cut-off for in-progress shifts |

### 7. Decision record

All decisions below are provisional. The food bank has supplied no approvals.

| Decision | Gap | Alternatives and reasoning | Status |
|---|---|---|---|
| D01 | G01 | Derive reservation from active Bookings. Remove Slot.status to avoid duplicating that fact. Retain cancelledAt for timing. | Proposed |
| D02 | G02 | Reassess only affected work and retain the Booking. Defer Qualification.status until withdrawal practice is known. | Proposed with deferral |
| D03 | G03 | Add optional scheduled times to each assignment. Review overlaps because some duties may be compatible. | Proposed |
| D04 | G04 | Record a decision on Attendance. A separate approval history would need evidence of that requirement. | Proposed |
| D05 | G05 | Keep registered Volunteers with no bookings. Defer registrationStatus or a Volunteer Application concept. | Deferred |
| D06 | G06 | Close ended Shifts to bookings even when no reservation remains active. Leave earlier cut-offs open. | Proposed after repeat check |

## Results

### 8. Revised model

[Editable Mermaid source](revised-domain-model.mmd) · [Full-size diagram](revised-domain-model.svg)

![Revised volunteer staffing domain model](revised-domain-model.svg)

All 14 relationships retain their original names and multiplicities. A Slot still has zero or more Bookings over time. BR01 limits the active subset. Optional details and conditional rules are explained below.

### 9. Business rules

| ID | Working rule | Basis |
|---|---|---|
| BR01 | At most one active Booking reserves a Slot at any instant. | Course proposal, S01 and S04 |
| BR02 | A Volunteer may hold at most one active Booking per Shift. | Course proposal, S03 |
| BR03 | At allocation check credentials are held and expected to remain valid during the work. Check again before work starts. | Exercise 1 adaptation, S02. The course example checks at booking. |
| BR04 | Cancelling an active Booking immediately releases its Slot and preserves the Booking. | Refined course proposal, S01 |
| BR05 | All mandatory QualificationTypes must be satisfied. No required types means this check passes. | Exercise 1, S02 |
| BR06 | A Booking ceases to be active at shift end. | Exercise 1, S01 repeat |
| BR07 | A Slot is reserved exactly when it has an active Booking. | D01 |
| BR08 | If a required credential becomes invalid before work, reassess the affected assignment and prevent ineligible work. Keep the Booking. | D02 |
| BR09 | Review overlapping assignments for the same Volunteer before allowing both. Compatibility and review authority require confirmation. | D03 |
| BR10 | Record arrival independently. A Volunteer without an active Booking needs operational authorisation and applicable qualifications before participating. | D04 |
| BR11 | An ended Shift accepts no new Bookings. | D06 |

### 10. Glossary amendments

These proposed meanings supplement the baseline glossary.

| Term | Previous meaning or gap | Proposed clarification |
|---|---|---|
| Reserved Slot | Slot.status unspecified | A place held by an active Booking. |
| Unreserved Slot | No explicit distinction | A place with no active Booking, including after shift end. |
| Available Slot | Potentially conflated with unreserved | An unreserved place currently open for booking under applicable rules. |
| Overlapping Task Assignments | No work times | Planned work periods for one Volunteer that share time. Adjacent periods have no overlap. Missing times leave overlap unknown. |
| Participation Authorisation | Attendance established presence | A decision permitting or declining participation. It proves neither eligibility nor work performed. |

### 11. Change record

| ID | Previous | Revised | Reason and reference |
|---|---|---|---|
| C01 | Slot.status | Removed. BR07 derives reservation. | Avoid conflicting state, S01/D01 |
| C02 | Credential dates and BR03 | BR08 clarifies reassessment. No revocation field yet. | Preserve the shift commitment, S02/D02 |
| C03 | Task Assignment.assignedAt and status | Retain both. Add optional scheduledStartTime and scheduledEndTime plus BR09. | Distinguish allocation from planned work, S03/D03 |
| C04 | Attendance arrival and departure | Add optional participationAuthorised and BR10. True means approved, false declined, unspecified pending or inapplicable. Unspecified never grants required permission. | Separate presence and permission, S04/D04 |
| C05 | Volunteer with optional commitments | Unchanged | Registration workflow unconfirmed, S05/D05 |
| C06 | BR06 ends reservations | Add BR11 and clarify availability. | Prevent reopening completed Shifts, S01/D06 |

### 12. Repeat walkthroughs

| Case | Recheck against revised rules | Conceptual outcome |
|---|---|---|
| S01 | Cancel Sam, retain history, book Alex, then end the Shift. BR06 removes the active reservation. BR07 gives unreserved and BR11 prevents rebooking. | Representable and clear under proposed rules |
| S02 | Keep the Booking, check all credentials, block expired food handling and reconsider suitable work. Approval under BR10 cannot override BR03. | Expiry representable pending business confirmation. Early revocation history is not yet representable. |
| S03 | Retain one Booking and two assignments. The 11:00 handover is adjacent. A 10:30 start creates 30 minutes of overlap for review. | Representable pending business confirmation |
| S04 | Retain Jamie’s reservation, record both arrivals, require an explicit decision for Alex and verify eligibility. No duplicate reservation. | Representable pending business confirmation. Delivery of rota updates is outside this model. |
| S05 | Once registered, record the Volunteer with no Bookings. No task or attendance is implied. | Registered case representable and clear. Pre-registration processing remains deferred. |

## Observations

### 13. Remaining uncertainties and engineering implications

Confirm the six questions above before treating the proposals as policy. Also revisit overnight timing, incomplete assignment times, recurring availability, rota versions and how partial attendance or return visits count towards staffing. Count distinct people and check how to report arrivals declined permission to work.

A coordinator’s story about replacing Sam could use retained history and one current reservation as acceptance criteria. If two volunteers request the same place simultaneously, domain logic and storage constraints must preserve BR01. An API should communicate the conflict. A future automated test could check that at most one reservation succeeds. This is a hypothetical engineering risk.

Permission checks would need to establish who can authorise participation. As with Ask Halyard’s golden questions, each example pairs a situation with an expected outcome. Where policy remains open, record the question before treating an answer as a test expectation.

### 14. Personal engineering reflection

Walking through scenarios helped me spot details I could have missed by reviewing the diagram alone. I added planned work times where the allocation time could not explain overlapping tasks. I also simplified the model by deriving a Slot’s reservation from its Bookings. Considering alternatives helped me decide when an extra attribute would clarify the work and when it would duplicate information.

## Commands

Run from the repository root using a temporary offline Mermaid renderer.

```sh
node /private/tmp/foodbank.ksUPPi/render08.cjs excercises/08-validate-the-model-with-scenarios
gitleaks dir excercises/08-validate-the-model-with-scenarios --redact
gitleaks stdin --redact < README.md
```
