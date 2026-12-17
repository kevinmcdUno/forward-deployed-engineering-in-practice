# Module 02 — Project Discovery
## Exercise 1 — Plan the Food Bank Discovery

*Project Foundations & Key Concepts · Personal learning notes*

### 1. Engagement context

A fictional regional food bank coordinates approximately 400 volunteers across three warehouses using spreadsheets, group chats and telephone calls. The scenario reports staffing imbalances, hours spent chasing volunteers each week and difficulty checking food hygiene training for certain tasks.

The director has proposed “an app for volunteers”. Before recommending an approach, I would investigate **volunteer availability, last-minute cancellations and task eligibility**. Each could affect staffing in a different way.

This plan builds on the [three-week foundation plan](../02-plan-the-food-bank-foundation/foundation-plan.md). All interviews, observations, record requests and tests are future work. The causes, baseline figures and preferred solution remain unknown.

### 2. Discovery objectives

| Discovery objective | Information needed | Potential evidence | Engineering relevance |
|---|---|---|---|
| Business context | Which gaps have the greatest impact and how would improvement be recognised? | Sponsor discussion, staffing requirements and time spent following up | Set priorities and measures of success |
| Stakeholders and users | Who acts, who decides and who might be excluded? | Volunteer interviews, surveys and decision responsibilities | Identify access needs and permissions |
| Current process | How does a shift move from staffing demand to actual attendance? | Recent examples, check-in observation and rotas | Distinguish availability, commitment and attendance |
| Constraints | What limits spending, information sharing and operational support? | Trustee briefing and relevant policies | Assess affordability and support needs |
| Existing landscape | Where are changes recorded and what has already been tried? | Spreadsheet walkthroughs, forms and process notes | Assess whether existing tools or processes could be improved |
| Assumptions and risks | Which beliefs could change the recommendation? | Cross-site comparisons and the tests in section 6 | Avoid designing around one warehouse or excluding volunteers |

### 3. Extended stakeholder map

The course supplies the first six groups and their influence ratings. Confirm who performs the final two responsibilities. One person may cover more than one role.

| Stakeholder | Interest | Influence | Information needed | Engagement method | Status |
|---|---|---|---|---|---|
| Director (sponsor) | Fewer gaps and less coordinator time | High | Priorities, recent incidents, success measures and decision rights | Regular check-ins and decisions | Supplied |
| Warehouse coordinators | Filling shifts with qualified people | Medium | Allocation, changes, checks and workarounds | Interview across sites and observe one check-in | Supplied |
| Regular volunteers | Easy sign-up and reminders | Low individually, high collectively | Recent commitments and how they track changes | Interviews and quick survey | Supplied |
| Occasional volunteers | Flexibility | Low | Availability changes and barriers to taking shifts | Short survey with offline options | Supplied |
| Trustees | Data protection and cost | High | Spending limits, oversight and sharing constraints | Constraints briefing | Supplied |
| Partner charities | Sharing volunteers | Medium | How handovers work and what information is exchanged | One interview | Supplied |
| Operations management | Reliable staffing | Potentially high | How demand and task requirements differ by site | Interview and process walkthrough | Proposed |
| Person maintaining spreadsheets | Reliable, manageable records | Unknown | Who updates each source and resolves errors | Interview and permitted spreadsheet walkthrough | Proposed |

### 4. Thirty-minute volunteer interview guide

**Introduction and consent · 3 minutes**

“We’re learning how volunteers arrange and attend shifts. Taking part is voluntary. You can skip questions or stop at any time. Please leave out names and personal details. We’d like to take anonymous notes to compare experiences and discuss possible improvements. Is that OK?”

Before starting, explain who will see the notes and the agreed retention period. Proceed only with consent. Use a session code and avoid recording audio or identifiable details.

**Recent experiences · 24 minutes**

Use the final wording. If an event has never happened, skip that question. Use spare time to explore a real example. Original wording is retained for comparison, with spelling corrected.

| ID | Original wording | Final wording | Learning objective | Leading wording removed? | Minutes |
|---|---|---|---|---|---:|
| Q01 | How did you become aware of the organisation? | How did you find out about the most recent shift you volunteered for? | Discover how opportunities reach volunteers | No, refocused on shifts | 3 |
| Q02 | How did you sign up for your most recent shift? | How did you sign up for your most recent shift? | Trace sign-up and confirmation | No | 3 |
| Q03 | How did you remember your most recent shift? | How did you keep track of when your most recent shift was scheduled? | Identify existing ways of tracking commitments | No, clarified | 3 |
| Q04 | What happened the last time you could not attend a shift? | What happened the last time you were unable to attend a shift you had committed to? | Understand notice and cancellation steps | No, clarified | 4 |
| Q05 | When was the last time you received updated information? | Can you describe the last time you received updated information about a scheduled shift? | Trace changes and how they were communicated | No, invited detail | 3 |
| Q06 | What tasks do you perform and how was this established? | Can you walk me through how you found out which tasks you were able to perform during your most recent shift? | Understand allocation and eligibility checks | No, anchored to one shift | 4 |
| Q07 | How was your recent shift? Any issues with it? | How would you describe your experience of arranging and attending your most recent shift? | Explore both successes and difficulties | **Yes**, removed negative framing | 4 |

Optional prompts include “What happened next?”, “How did you know?” and “What, if anything, made that difficult?”

**Closing · 3 minutes**

“Is there anything else about your experience of volunteering that you think would be useful for us to understand?” Thank the participant and explain how the team will review the notes.

### 5. Observation session plan

| Observation element | Proposed plan | Reasoning |
|---|---|---|
| Where and when | One warehouse on Saturday morning for 60–90 minutes, subject to confirmation | Watch task allocation when volunteers arrive. Check first whether eligibility is verified at this point. |
| Participants | Coordinator and consenting volunteers, with the Business Analyst taking notes and the Forward-Deployed Engineer observing | Limit interruptions and capture both workflow and information needs. |
| Activities | Follow check-in, task selection, retrieval of training information, decisions and any exceptions | Identify how qualification information affects who can be assigned. |
| Recording | Use sequence numbers, elapsed time and tool types. Keep interpretations separate and ask follow-ups afterwards. | A pause alone cannot establish its cause. |
| Privacy | Agree access and consent first. Omit names, contact details, certificate numbers, screenshots and message content. | Capture process evidence with minimal personal information. |
| Limitations | Compare the account with interviews at other sites and relevant procedures. | One session may miss exceptions, earlier checks or differences between sites. People may change behaviour while observed. |

#### Blank observation record

| Time or sequence | Observed activity | Tool or information source | Handoff or delay | Interpretation to investigate | Follow-up question |
|---|---|---|---|---|---|
| | | | | | |
| | | | | | |

### 6. Assumptions and risks log

A01–A04 come from the course. A05–A08 extend the log. All remain untested. Priorities reflect judgement about uncertainty, consequences and dependent decisions.

| ID | Assumption | Risk if wrong | Proposed test | Evidence required | Priority |
|---|---|---|---|---|---|
| A01 | Most volunteers have smartphones. | Mobile-only access excludes people. | Survey across sites by phone, paper and online. Ask coordinators about coverage. | Device and internet access, willingness to use personal devices and groups missed | **High 3** |
| A02 | Coordinators will use a new tool. | Manual work continues alongside it. | If warranted later, test a prototype with two coordinators on realistic tasks. | Task completion, obstacles and workarounds. A short test cannot prove sustained adoption. | Medium |
| A03 | Hygiene certificates are recorded somewhere. | Staff cannot establish eligibility from records. | Ask each warehouse to demonstrate where a record would be located. | Source, coverage, responsible person and access arrangements | Medium |
| A04 | Volunteers want reminders. | Notifications may be ignored. | Use Q03 and explore recent experiences of reminders, if any. | How volunteers tracked shifts and acted on messages | Lower |
| A05 | Training records are accurate and current. | Incorrect assignments or unnecessary exclusions | Compare permitted samples with supporting documentation at each site. | Discrepancies, update dates and validity periods where applicable | **High 2** |
| A06 | Warehouses use consistent scheduling systems and processes. | Requirements could fit only one site. | Compare walkthroughs of sign-up, allocation and changes across all sites. | Tools, terms, rules and differences in actual steps | **High 1** |
| A07 | Availability is predictable month to month. | Fixed patterns misrepresent volunteer capacity. | Compare successive availability submissions where retained and ask both volunteer groups about changes. | Changes in stated availability, separate from shifts worked | Medium |
| A08 | A consistent last-minute cancellation process exists. | Changes or replacement requests could be missed. | Trace recent cases with volunteers and coordinators against any procedures. | Timing, channels, acknowledgements and responsibility for finding cover | Medium |

### 7. Three highest-priority assumptions and reasoning

1. **A06 — Warehouse consistency.** A solution based on one site could address a problem the others do not have. Even identical spreadsheets can support different rules. Investigate which variations matter before recommending shared workflows, architecture or release scope.
2. **A05 — Training accuracy.** Incorrect eligibility decisions could affect task coverage and compliance. Locate the records first (A03), then check reliability before recommending that coordinators rely on them.
3. **A01 — Smartphone access.** Even if most volunteers own a smartphone, others could be excluded. Ask separately about access, confidence and willingness before considering a mobile-only approach.

### 8. Requested documents and data with learning goals

Confirm existence, completeness, accuracy and permission separately. Contacts are proposed. Start with aggregate figures, blank forms or redacted samples where possible.

| Requested source | Proposed contact | Learning objective | Access or privacy considerations | Potential limitations |
|---|---|---|---|---|
| Historical rotas | Coordinators | Establish planned staffing before changes | Counts by shift | Later edits may replace the initial plan |
| Staffing requirements | Operations management | Establish demand per task and shift | Operational figures only | Targets may vary during the day |
| Attendance records | Coordinators | Compare scheduled and actual staffing | Aggregate by shift | Missing check-ins |
| Cancellation forms or logs | Coordinators | Calculate notice and identify replacement outcomes | Omit names and personal reasons | Informal cancellations may be absent |
| Training records and supporting evidence | Training contact to identify | Check currency and accuracy | Prefer a custodian-led comparison with anonymised results | Missing or inaccessible evidence |
| Task eligibility rules | Operations management | Determine required training by task | Relevant extracts only | Rules may be informal |
| Historical availability submissions | Operations management | Compare availability over time | Request summarised changes or coded records | Old entries may be overwritten |
| Data protection policy | Trustees | Understand permitted handling | Request applicable sections | Practice may differ |
| Retention policy | Responsible record owner | Establish permitted retention and historical coverage | Policy only | Some channels may be omitted |
| Access procedures | Operations or technical contact | Identify who may view and update records | Role descriptions only | Informal permissions may differ |
| Volunteer privacy notice | Volunteer administration contact | Understand what volunteers were told | Blank notice | Versions may differ |
| Sharing agreements | Trustees | Understand partner information flows | Redacted relevant terms | Formal agreements may be absent |

**Baseline method.** Agree the period, warehouse coverage, shift definition and whether qualified staffing is counted separately. Match required, scheduled and actual counts using a common shift reference. Calculate the proportion of assessable shifts where attendance fell below requirements and report missing or unmatched shifts separately. Compare the rota before cancellations with notice times and replacement outcomes. An absence alone does not establish a cancellation.

### 9. Remaining planning uncertainties

Confirm access to each site, available participants, whether training checks occur during check-in and which records retain historical changes. Agree how to handle research notes before collecting them. If evidence is incomplete, document what remains unknown and how it limits the recommendation. Discovery could support improving an existing process or stopping the proposed app project.

### 10. Personal engineering reflection

I need to understand the problem behind a feature request and investigate technical constraints the customer may be unable to assess. The director can explain the wider priorities, while coordinators and volunteers can describe the practical difficulties of each shift.

I would ask about a recent shift so I can hear what someone did without steering them towards an app. A stated intention to use an app gives me little evidence of future adoption. Observation can reveal steps I would never have thought to ask about. I can then use an interview to understand why someone took those steps.

I would investigate the assumptions most likely to change requirements and scope first. If I designed around one warehouse, I could miss important differences and have to revisit the architecture. Equally, a memorable cancellation might shape a coordinator’s view of understaffing. I would compare that account with rotas, attendance and cancellation records, checking their reliability before drawing conclusions.
