# Module 03 — Problem Definition and Project Glossary
## Exercise 2 — Build a Project Glossary

*Project Foundations & Key Concepts · Personal learning notes*

### 1. Project context

The fictional food bank coordinates approximately 400 volunteers across three warehouses. The glossary gives volunteers, operational staff and engineers a shared way to describe staffing decisions. A coordinator asking to “cancel a shift” might mean withdrawing one volunteer’s booking. The distinction matters to everyone else due to attend.

### 2. Problem definition reference

The [revised problem definition](../05-write-and-test-a-problem-definition/problem-definition.md#5-revised-problem-definition) focuses on filling shifts reliably when volunteers cancel at short notice or rotas change. Its [success measures](../05-write-and-test-a-problem-definition/problem-definition.md#8-post-launch-success-measures) use actual attendance to assess understaffing. Qualification coverage and access for volunteers without smartphones are separate guardrails.

The Saturday understaffing baseline of approximately 30% is illustrative. The proposed target of 20% or less within three months of launch still requires baseline validation and sponsor agreement.

### 3. Domain term inventory

N01–N09 refer to the [fictional interview notes](../04-synthesise-interview-notes-into-insights/discovery-synthesis.md#3-nine-individual-interview-notes). Hearing a word establishes its use in that account. Its meaning across the organisation still needs checking.

| Candidate term | Source | Context or current meaning | Ambiguity | Status |
|---|---|---|---|---|
| Coordinator, Warehouse Manager | N01, N03, N08, N09 | Scheduling and operational planning | Responsibilities may overlap | Reported roles |
| Volunteer, registration, sign-up | N03, N05–N07 | Joining the organisation or arranging work | Signing up on the website may only register a person | Reported language |
| Member, helper, user | Course terminology examples | Potential alternatives to Volunteer | Membership, unpaid work and system access differ | Candidates only |
| Shift, slot, rota | N04, N05, course examples | Working periods, places and timetable | Time, capacity and commitment can be confused | Reported terms with proposed meanings |
| Shift schedule, Volunteer Schedule | Course alias example and working discussion | Overall or personal timetable | Whose commitments are included? | Proposed terminology |
| Cancellation, cover, short notice | N01, revised definition | Withdrawal and replacement | Notice threshold unknown | Reported and derived |
| Paper list, hygiene training, form, spreadsheet | N02, N03 | Recording training and registration | Record format does not establish accuracy | Reported sources |
| Qualification, eligibility, certificate | Course examples and task requirements | Credentials, permission to perform work and supporting evidence | Evidence and expiry rules unknown | Concepts to clarify |
| Warehouse, Task, Task Assignment | Scenario and revised definition | Location, work and allocation | Allocation may change during a shift | Working concepts |
| Availability, Booking, Attendance, Participation | Revised definition and working discussion | Willingness, commitment, presence and work | These can occur separately | Proposed distinctions |
| Staffing Gap, Booking Shortfall, Attendance Shortfall, Understaffed Shift | Exercise 1 measures and working discussion | Planned versus actual coverage | Headcount and qualification coverage differ | Proposed measures |
| Group messages, calls, reminders, attendance visibility | N01, N06–N09 | Communication and planning | Receiving information does not establish commitment | Context for review |
| Parcel delivery, on-time delivery | Course worked example and Exercise 1 measures | Wider business outcome | Delivery deadline unknown | Measurement context |

### 4. Working glossary

**Course** means retained from the supplied examples. **Adapted** means revised from a course entry. **Proposed** means developed during the exercise. All examples are illustrative. No stakeholder validation has occurred.

| Term | Definition | Not to be confused with | Example | Source |
|---|---|---|---|---|
| Volunteer | A person registered to work unpaid shifts. | System user or member | A registered volunteer books a Saturday shift. | Course |
| Coordinator | A staff member who plans volunteer shifts at one or more warehouses. | Warehouse Manager | A coordinator arranges replacement cover. | Adapted |
| Warehouse Manager | A person overseeing warehouse operations, directing volunteers and making operational decisions during a shift. | Coordinator | A manager redirects help from sorting to packing. | Proposed |
| Warehouse | A physical location where the food bank carries out operational activities. | A work area within a warehouse | A warehouse contains a sorting area. | Proposed |
| Rota | A timetable of scheduled shifts and volunteer assignments covering a defined period. | Volunteer Schedule | A weekly rota shows morning and afternoon shifts and who is booked. | Proposed |
| Volunteer Schedule | One volunteer’s confirmed bookings over a defined period. | Rota or Availability | A volunteer has Monday and Saturday bookings this week. | Proposed |
| Shift | A defined period during which work is scheduled at a particular warehouse. | Task, Slot or calendar entry | Saturday from 09:00 to 13:00 at Warehouse A. | Adapted |
| Task | A type of work performed during a shift, such as sorting or driving. | Shift or Task Assignment | Sorting donated food. | Course |
| Slot | A place for one volunteer on a scheduled shift. | Booking or Task Assignment | A shift with space for ten volunteers has ten slots. | Adapted |
| Availability | A volunteer being willing and able to work during a specified period. | Booking | A volunteer is free on Saturday morning but has made no commitment. | Proposed |
| Booking | A confirmed commitment by a volunteer to attend a particular shift. | Availability, Attendance or Task Assignment | A volunteer commits to Saturday morning before a task is allocated. | Proposed |
| Task Assignment | Allocation of a specific task to a volunteer for a shift. | Booking or Task | A manager assigns a volunteer to packing. | Proposed |
| Qualification | A recognised credential or standard achieved by a volunteer that may be required to perform certain tasks. | Training activity, certificate or task eligibility | A volunteer holds a recognised food hygiene qualification. | Proposed |
| Cancellation | A volunteer withdrawing from a confirmed booking before the scheduled start of the shift. | Failure to attend without cancelling, or cancelling the whole shift | A volunteer withdraws on Friday from a Saturday booking. | Adapted |
| Short-notice Cancellation | A cancellation close enough to the scheduled start that arranging replacement cover may be difficult. | Any cancellation or a no-show | A Friday evening withdrawal for Saturday morning could qualify. | Proposed |
| Attendance | A volunteer being physically present at a scheduled shift. | Booking or Participation | A volunteer arrives and waits for instructions. | Proposed |
| Participation | A volunteer undertaking work during a shift. | Attendance alone | The volunteer starts packing parcels. | Proposed |
| Booking Shortfall | The number of additional confirmed bookings needed to meet a shift’s staffing requirement. | Attendance Shortfall | Ten required and eight booked gives a shortfall of two. | Proposed |
| Attendance Shortfall | The number of additional volunteers needed when attendance falls below a shift’s required headcount. | Booking Shortfall | Ten required and seven present gives a shortfall of three. | Proposed |
| Understaffed Shift | A shift where actual volunteer attendance falls below the required staffing level. | A booking shortfall or a shortage of qualified people alone | Ten required and eight present counts as one understaffed shift. | Proposed |

The course example ties a slot to a task. We chose shift-level bookings and a single term for capacity so that allocating work remains a separate decision. The qualification definition leaves evidence and expiry rules open.

### 5. Synonyms and aliases

| Candidate terms | Same concept? | Preferred term | Aliases | Reasoning | Status |
|---|---|---|---|---|---|
| Rota, shift schedule | Only if both include the same timetable and assignments | Rota | Shift schedule, when equivalent | N04 uses rota. A list of times alone would have a different meaning. | Proposed, confirm with coordinators |
| Volunteer, helper, member, user | Only helper is a candidate for equivalence | Volunteer | Helper, only for registered unpaid volunteers | Membership may be separate. A coordinator could use a system and a volunteer could work without using it. | Proposed, confirm with volunteers and registration staff |

### 6. Resolving the multiple meanings of shift

| Ambiguous term | Existing meanings in the course example | Proposed resolution | Resulting terms | Engineering implications |
|---|---|---|---|---|
| Shift | Coordinator’s four-hour block, manager’s task, volunteer’s calendar event | Reserve Shift for the scheduled period at a warehouse. Describe work separately. A calendar entry may represent a commitment. | Shift, Task, Booking, Volunteer Schedule | A request to withdraw one booking must leave the shift and other volunteers’ bookings intact. |

The example does not establish a fixed duration or a same-day rule. Confirm these meanings with each group.

### 7. Acronyms and overloaded terms

No food bank-specific acronyms were identified in the scenario, interview notes or revised definition. The following abbreviations belong to professional discussions.

| Abbreviation | Expanded meaning | Context | Usage decision | Reasoning |
|---|---|---|---|---|
| BA | Business Analyst | Glossary ownership | Expand on first use | Makes the proposed responsibility clear |
| FDE | Forward-Deployed Engineer | Engineering collaboration | Expand on first use | Avoids assuming familiarity with the role |
| DDD | Domain-Driven Design | Shared vocabulary | Use in engineering discussions | Describes an approach to design |
| API | Application Programming Interface | Technical naming | Use in technical documentation | Describes a technical interface |

Use **Status** alone when its subject is unmistakable. In requirements or a mixed overview, specify Booking Status, Attendance Status or Qualification Status. Each answers a different question.

### 8. Problem definition coverage check

| Important noun or concept | Problem definition context | Glossary coverage | Required action |
|---|---|---|---|
| Volunteers, coordinators and warehouse managers | People affected | Three role entries | Confirm overlaps and authority separately |
| Warehouse, shift and schedule changes | When and where work happens | Warehouse, Shift, Rota, Volunteer Schedule | Confirm whether shift schedule is equivalent to rota |
| Finding cover and staffing gaps | Filling places after withdrawals | Availability, Slot, Booking and both shortfalls | Use Staffing Gap only as an umbrella term. Specify the shortfall for reporting. |
| Cancellations and short notice | Replacement pressure | Cancellation and Short-notice Cancellation | Agree a threshold before counting cases |
| Expected attendance and actual arrivals | Planning and reporting | Booking, Attendance, Participation | Use confirmed bookings for planning and physical presence for actual headcount |
| Understaffed Saturday shifts | Primary success measure | Understaffed Shift and Attendance Shortfall | Agree required headcount, counting time and Saturday attribution for overnight shifts |
| Task assignments and training requirements | Qualification guardrail | Task, Task Assignment, Qualification | Confirm which evidence establishes eligibility for each task |
| Coordination work and parcel delays | Supporting measures | Exercise 1 measurement definitions | Retain active time and delivery deadlines there. Clarify counting rules before evaluation. |
| Smartphone access and a workable way to participate | Inclusion guardrail | Participation has a narrower glossary meaning | Clarify how volunteers receive information and respond without a smartphone |

**Proposed clarification to Exercise 1.** Replace “a workable way to participate” with “a workable way to receive shift information and respond to it without a smartphone”. This distinguishes communication access from undertaking work. The original definition remains unchanged.

For the primary rate, divide understaffed Saturday shifts by all assessable Saturday shifts and multiply by 100. A shortfall of two on one shift contributes one shift to the numerator. Check qualification coverage separately even when the headcount is sufficient.

### 9. Proposed stakeholder validation

| Term | Proposed reviewer | Question |
|---|---|---|
| Booking | Warehouse coordinator | At what point did you consider the last volunteer you scheduled committed to attending? |
| Understaffed Shift | Operations manager, if confirmed | How did you decide whether the most recent Saturday shift had enough people? |
| Short-notice Cancellation | Warehouse coordinator | Thinking of the last cancellation, what affected your ability to find cover in time? |

Compare examples across sites, record disagreements and revise the wording with reviewers. No feedback or approvals have been received.

### 10. Glossary maintenance

The Business Analyst would maintain a shared copy with the Forward-Deployed Engineer. Link it from relevant project notes and backlog items. Record unfamiliar terms with sources, check meanings with the people doing the work and use preferred terms in conversation, requirements, code and tests. Review at the end of each Sprint for the first few weeks, then monthly. Check affected stories, measures and tests when a definition changes.

### 11. Remaining uncertainties for domain modelling

| ID | Open business question | Why it matters |
|---|---|---|
| OQ01 | Can a volunteer undertake multiple tasks in one shift? | Number of assignments per volunteer |
| OQ02 | Do tasks need independently managed staffing capacity? | Whether a shift-level slot is sufficient |
| OQ03 | When and how are qualifications verified? | Eligibility and evidence rules |
| OQ04 | Can assignments change during a shift? | Reallocation and work history |
| OQ05 | What notice makes a cancellation short notice? | Consistent classification and reporting |
| OQ06 | Who confirms a booking? | When a commitment counts towards planned coverage |
| OQ07 | How are late arrivals and early departures recorded? | When a person counts towards actual coverage |

### 12. Personal engineering reflection

I want stakeholders and engineers to agree what the words mean before we define requirements. Separating a booking from a task assignment lets me describe a commitment without assuming the work has already been allocated. Separating attendance from participation prevents me from treating someone waiting for instructions as absent.

I would use these distinctions in a user story, in naming an API operation and in tests. For example, withdrawing a volunteer’s booking should preserve other bookings. A staffing report that used bookings alone could give the wrong answer even if its tests passed. The future model needs to preserve these distinctions without assuming that each term needs a separate table or class.

The same principle applied to Ask Halyard. A person’s role, their permissions and the rules for accessing a document answer different questions. Treating a role as automatic permission could expose information to the wrong person.
