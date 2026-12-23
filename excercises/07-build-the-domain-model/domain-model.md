# Module 04 — Developing Domain Model Diagrams
## Exercise 1 — Build the Domain Model

### 1. Problem and evidence

How can a food bank reliably fill warehouse shifts when volunteers cancel or rotas change? The [revised problem definition](../05-write-and-test-a-problem-definition/problem-definition.md#5-revised-problem-definition) measures staffing by actual attendance. Training requirements remain a separate guardrail.

This conceptual model builds on the [working glossary](../06-build-a-project-glossary/project-glossary.md) and [fictional interview notes](../04-synthesise-interview-notes-into-insights/discovery-synthesis.md). All modelling decisions and rules are proposals for discussion. No stakeholder validation has taken place.

### 2. Selected concepts

| Concepts | Reason for inclusion |
|---|---|
| Warehouse, Coordinator, Shift | Identify the location, planning responsibility and period of work. |
| Volunteer, Availability | Distinguish the person from the periods they could work. |
| Slot, Booking | Separate capacity from commitments and retain cancellation history. |
| Attendance | Establish who actually arrived, including people awaiting work. |
| Task, Task Assignment | Separate a type of work from its allocation to a person for a shift. |
| QualificationType, Qualification | Distinguish what a task requires from what a volunteer holds. |

### 3. Excluded, merged and derived concepts

| Candidate | Treatment and rationale |
|---|---|
| Warehouse Manager | Defer until we know if individual oversight or allocation decisions must be tracked. |
| Rota | Defer. N04 suggests a versioning issue but does not establish an independent publication lifecycle. |
| Volunteer Schedule | Derive from a volunteer’s confirmed bookings for the period. |
| Eligibility | Evaluate the applicable task rules and credentials. Investigate any separate approval process. |
| Expiry Date | Optional detail of an individual Qualification. |
| Participation | Derive only if assignment progress reliably shows work actually undertaken. Allocation alone is insufficient. |
| Cancellation | Represent the event through Booking status and cancellation time. |
| Short-notice Cancellation | Compare cancellation time with shift start once a threshold is agreed. |
| Staffing Gap | Distinguish Booking Shortfall from Attendance Shortfall. Subtract active reservations at planning time or distinct attendees at the agreed counting point from required headcount, with a minimum of zero. |
| Understaffed Shift | Derive from a positive Attendance Shortfall. Unknown demand is not zero demand. |
| Task Slot | Merge capacity into the shift-level Slot for now. Investigate task-specific capacity separately. |

### 4. Relationship review

Read the number beside a concept as the number of those instances allowed per instance at the opposite end. Every row is a working decision.

| Forward reading | Reverse reading | Rationale or uncertainty |
|---|---|---|
| A Warehouse hosts zero or more Shifts. | Each Shift takes place at one Warehouse. | A site can precede its first shift. |
| A Coordinator is responsible for planning zero or more Shifts. | Each Shift has one responsible Coordinator. | Others may assist. |
| A Shift has zero or more Slots. | Each Slot belongs to one Shift. | Planning may start before capacity is set. |
| A Volunteer holds zero or more Bookings. | Each Booking belongs to one Volunteer. | Who makes the entry remains open. |
| Each Booking relates to one Slot. | A Slot has zero or more Bookings over time. | BR01 limits concurrent reservations. |
| A Volunteer holds zero or more Qualifications. | Each Qualification belongs to one Volunteer. | Registration does not imply credentials. |
| Each Qualification is of one QualificationType. | A QualificationType classifies zero or more Qualifications. | A type may exist before anyone holds it. |
| A Task requires zero or more QualificationTypes. | A QualificationType can be required by zero or more Tasks. | BR05 covers multiple requirements. |
| A Volunteer declares zero or more periods of Availability. | Each period belongs to one Volunteer. | No declaration can mean unknown availability. |
| A Volunteer has zero or more Attendance records. | Each Attendance record concerns one Volunteer. | Recording responsibility remains open. |
| Each Attendance occurs during one Shift. | A Shift has zero or more Attendance records. | Future shifts may have none. |
| Each Task Assignment is allocated to one Volunteer. | A Volunteer receives zero or more Task Assignments. | Separate assignments for people working together. |
| Each Task Assignment specifies one Task. | A Task appears in zero or more Task Assignments. | Two tasks for one person require separate assignments. |
| Each Task Assignment is for one Shift. | A Shift has zero or more Task Assignments. | Work may be allocated later. |

### 5. Conceptual diagram

[Editable Mermaid source](domain-model.mmd) · [Open full-size SVG](domain-model.svg)

![Food bank staffing, attendance and task eligibility relationships](domain-model.svg)

The source uses Mermaid classDiagram associations with verbs. A 1 means exactly one and 0..* means zero or more. Follow Booking through Slot to Shift. Task Assignment connects a person, work and shift independently. The absence of a direct booking link leaves the walk-in policy unresolved.

### 6. Clarifying attributes

| Concept | Attributes | Business meaning |
|---|---|---|
| Warehouse | name, address | Identify and locate the site. |
| Coordinator | name | Identify the planner in conversation. |
| Shift | date, startTime, endTime | Establish the work period. Overnight handling remains open. |
| Volunteer | name, contactPreference | Identify the person and preferred channel. N06 illustrates reach difficulties. |
| Availability | availableFrom, availableUntil | Bound a declared period without implying commitment. |
| Slot | status | Indicate whether capacity is available or reserved. This may be derived. |
| Booking | status, bookedAt, cancelledAt | Track the commitment and timing. Cancellation time applies only if cancelled. |
| Attendance | arrivedAt, departedAt | Describe presence and departure where known. |
| Task | name | Identify the work. |
| Task Assignment | assignedAt, status | Distinguish allocation from subsequent progress. Status meanings need validation. |
| QualificationType | name | Identify the category a task can require. |
| Qualification | issuedOn, expiresOn | Describe the credential’s dates. Expiry is optional and issue may differ from validity start. |

### 7. Proposed business rules

| ID | Business rule | Evidence or rationale | Concepts affected | Status |
|---|---|---|---|---|
| BR01 | At most one active Booking reserves a Slot at any time. | N04 reports duplicate arrivals. This rule cannot prevent someone reading an old rota. | Slot, Booking | Course proposal |
| BR02 | A Volunteer may hold at most one active Booking per Shift. | Prevent one person counting twice towards planned staffing. | Volunteer, Shift, Slot, Booking | Course proposal |
| BR03 | At allocation, verify that the volunteer holds credentials expected to remain valid when performing the task. Confirm validity again before work begins. | N02 and the scenario motivate checks. Planned training alone is insufficient. | Volunteer, Task Assignment, Task, Qualification, QualificationType | Adapted course proposal |
| BR04 | Cancelling an active Booking immediately releases its Slot and preserves booking history. | N01 illustrates replacement work after cancellations. | Slot, Booking | Refined course proposal |
| BR05 | All mandatory qualification types must be satisfied. A task requiring none passes this check. | Resolve multiple requirements without assuming alternatives. | Task, QualificationType, Qualification, Volunteer | Learner proposal |
| BR06 | A Booking automatically ceases to be active at shift end. | Prevent completed commitments from counting as current reservations. | Shift, Slot, Booking | Learner proposal |

Unlike the worked example, a Slot represents general shift capacity. A volunteer can book before a task is known. Booking-date checks alone could miss expiry before the shift. BR03 therefore applies to assignment and work. Each rule could inform later validation and tests, for example rejecting a second active reservation while allowing a replacement after cancellation.

### 8. Historical versus active Bookings

In a hypothetical Saturday slot, Alex books then cancels. Jamie books the same slot and cancels. Sam then books it. All three commitments relate to one Slot. Only Sam currently reserves it.

The many-to-one relationship preserves history. BR01 limits the active subset to one. A lifetime one-to-one relationship would prevent attaching a replacement while retaining earlier bookings. BR04 releases capacity without deleting history. BR06 ends active status without implying either cancellation or attendance.

### 9. Proposed glossary updates

These proposals leave the Module 03 glossary unchanged. All require stakeholder review.

| Term | Previous meaning | Proposed definition | Reason | Status |
|---|---|---|---|---|
| Booking | Confirmed shift commitment | A volunteer’s confirmed commitment to attend a Shift through reservation of one Slot. | Connect commitment to capacity. | Revised |
| Active Booking | Undefined | A confirmed Booking that has not been cancelled and whose Shift has not ended. | Distinguish current reservations from history. | New |
| QualificationType | Undefined | A category of credential a Task may require. | Distinguish category from individual award. | New |
| Qualification | Recognised credential or standard achieved by a volunteer | An individual credential held by a Volunteer and classified by one QualificationType. | Clarify ownership and validity. | Revised |
| Cancellation | Withdrawal before shift start | Withdrawal from a confirmed Booking before the Shift begins, immediately releasing the associated Slot. | Clarify the effect on capacity. | Revised |

### 10. Questions to validate

- Must the responsible coordinator be known during early planning? Must warehouse manager involvement or rota versions be tracked?
- Can a volunteer receive work without a booking? Who confirms bookings and records attendance?
- When is staffing demand final, and do tasks also require individual capacity limits?
- What counts as short notice? Can slots be blocked separately from reservations?
- How should overnight shifts, late arrivals, early departures and return visits affect coverage? Count distinct volunteers to avoid double-counting.
- How are recurring availability, task changes and evidence of participation handled?
- Which credentials are accepted and when does validity begin and end?

### 11. Personal engineering reflection

I want stakeholders to be able to spot mistakes in my understanding before we commit to a database or application design. Keeping the model focused makes the relationships behind the staffing problem easier to review.

Minimum and maximum multiplicities help me distinguish legitimate incomplete information from invalid combinations. The diagram alone permits several bookings for a slot. I need the active booking rule as well to explain why two current reservations would be wrong. Together these decisions give me concrete examples to test with the customer.
