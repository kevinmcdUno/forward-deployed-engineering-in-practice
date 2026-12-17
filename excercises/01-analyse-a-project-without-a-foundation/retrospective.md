# Exercise 1 — Analyse a Project Without a Foundation

*Project Foundations & Key Concepts · Anonymised professional retrospective*

## 1. Project overview

Clinical Data Curators manually assembled information about patients’ genetic profiles and associated diseases. The process was slow and repetitive. Our team developed a healthcare web application to reduce repeated data entry while maintaining or improving accuracy.

I understood the work I had agreed to deliver, but we had not explicitly recorded what was included and excluded. When the client requested additional features and changes to existing functionality, I took on an estimated **20–40 extra hours** of work. My main concern was how we agreed to those changes.

The stakeholders relevant to this analysis were the curators, the client representatives requesting changes and the engineers implementing them. I can describe the sequence of events, but I cannot establish the original dates, release schedule or approval arrangements.

## 2. Evidence register

I reconstructed the engagement from memory. I did not review the original agreement, time records or stakeholder accounts. The dates below refer to historical events.

| Evidence ID | Claim or observation | Source | Date | Relevance | Limitations |
|---|---|---|---|---|---|
| E01 | The client requested work beyond my understanding of our agreement. | My recollection | Unknown | Delivery boundaries | Original agreement unavailable for comparison. |
| E02 | We did not explicitly document inclusions and exclusions. | My recollection | Unknown | Scope | Other records may have captured individual commitments. |
| E03 | The client and I appeared to expect different things. | Inference from E01–E02 | Unknown | Ambiguity | I cannot confirm the client’s interpretation. |
| E04 | I took on extra work and worked additional hours. | My recollection | Unknown | Effort | Billing arrangements unknown. |
| E05 | I estimate 20–40 additional hours. | My estimate | Unknown | Scale of effort | No time records checked. |
| E06 | Manual curation of genetic and disease information was slow and inefficient. | My recollection | Unknown | User need | No baseline task times. |
| E07 | Less repetitive entry and maintained or improved accuracy were general objectives. | My recollection | Unknown | Success criteria | I recall no agreed targets. |
| E08 | I learned the terminology during development. | My recollection | Unknown | Shared language | Team definitions and glossary use unknown. |
| E09 | We understood the main entities initially and refined our understanding later. | My recollection | Unknown | Domain model | Initial relationship definitions unknown. |
| E10 | We documented some risks and assumptions. Others emerged later. | My recollection | Unknown | Risk planning | Original entries and subsequent reviews unknown. |
| E11 | I built new features and changed existing functionality. | My recollection | Unknown | Rework | Hours per category unknown. |

## 3. Assessment of the six foundation questions

| Foundation question | Rating | Example | Evidence reference | Engineering impact | Uncertainty |
|---|---|---|---|---|---|
| What problem were we solving, and for whom? | Answered clearly | Curators spent too long manually assembling information. | E06 | Gave us a workflow to improve. | Based on my understanding. Initial agreement across stakeholders is unverified. |
| Why did it matter, and how would we measure success? | Partly answered | Reduce repeated entry while preserving accuracy. | E07 | Without a baseline or target, acceptance tests could miss whether the workflow improved. | Historical measurements unavailable. |
| Which words had agreed meanings? | Unknown | I learned clinical terms as development progressed. | E08 | Different interpretations could affect field names and validation rules. | Shared definitions or examples of misunderstandings would help establish a rating. |
| What were the main entities and relationships? | Partly answered | We knew the main entities. My account does not establish how we related patients, genetic findings and diseases. | E06, E09 | Those relationships influence database structure and queries. | An early schema or walkthrough could establish how complete the model was. |
| What was included in the first release and excluded? | Partly answered | I had an initial understanding, but we lacked explicit boundaries. | E01–E03, E11 | We had less evidence to refer to when deciding whether a request changed delivery commitments. | The original release plan and change decisions are unavailable. |
| What assumptions and risks did we identify? | Partly answered | We recorded some uncertainties and encountered others later. | E10 | Reviewing assumptions about scope could have prompted an earlier discussion of who could approve changes. | I cannot tell whether the later risks were foreseeable or how we managed them. |

The ratings reflect what I can support today. Learning terminology, refining a model and discovering risks during development are normal. None of those observations alone proves a foundation weakness.

For a future engagement, I would propose measuring manual entries per comparable task and checking the accuracy of curated records before and after the change. The curators and client would need to agree how to judge accuracy and what improvement would count as success.

## 4. Observed consequences

| Consequence | Assessment | Evidence | Related foundation gap | Alternative explanations |
|---|---|---|---|---|
| Building the wrong thing | Not established | E06–E07 describe intent. No outcome data. | No demonstrated gap | The application may have addressed the original need. |
| Rework | Observed | E11. I changed existing functionality. | Unclear boundaries may have left expected behaviour open to interpretation. | New business needs may have justified the changes. |
| Ambiguity | Observed from my perspective | E01–E03. I understood some requests to exceed the agreement. | No explicit inclusions and exclusions | The client may have understood these as new requests too. |
| Scope creep | Uncertain | E01, E04, E11 establish additional work. | No clear written baseline for comparing requests | Changes may have been agreed informally. |
| Lost trust | Uncertain | E03 suggests differing expectations only. | Unclear commitments could strain the relationship. | Trust may have remained intact. Client feedback would help. |

The missing boundaries and extra hours occurred in the same engagement. That association alone does not establish causation. The plausible link is that without explicit exclusions, it was harder to decide when a request required a new agreement. I could end up starting work before its effect on existing commitments was clear.

To establish scope creep, I would look for a specific request, compare it with the original commitment and check whether we agreed the impact before implementation. Rework alone cannot answer that question.

## 5. Rough cost and effort comparison

Engineering effort measures working time. Calendar duration measures elapsed time. Extra hours could have been spread over several weeks without changing the release date.

| Cost or effort category | Value or range | Basis | Assumptions | Confidence |
|---|---|---|---|---|
| Additional engineering effort | 20–40 hours | E05, retrospective estimate | Covers new features and changes together | Moderate |
| Equivalent effort | 2.5–5 person-days or 0.5–1 person-week | Hours divided by 8 or 40 | Eight-hour day, five-day week | Depends on E05 |
| Hypothetical foundation effort | 6–10 engineering hours | Illustrative time box below | Small engagement, few stakeholders, excludes their time | Low |
| Additional effort divided by foundation effort | 2–6.7 times | 20 ÷ 10 to 40 ÷ 6 | Compares engineering hours only | Low |
| Calendar delay | Unknown | No schedule comparison | Extra hours need not delay release | Unknown |
| Financial cost | Unknown | No rates or billing records | Payment status unknown | Unknown |
| Opportunity cost | Unknown | No record of displaced work | Other commitments may have been affected | Unknown |
| Avoidable rework | Unknown | E11 lacks a breakdown | Some changes may have been necessary | Unknown |

The hypothetical time box allows 2–3 hours for discovery, 2–3 for clarifying deliverables, 1–2 for documenting boundaries and risks, and 1–2 for client review. It estimates a focused planning exercise. The time needed for the actual engagement is unknown.

The ratio compares the size of two efforts. It cannot tell me how many hours I would have saved. Even if the client still wanted every change, earlier agreement could have helped us plan the work.

## 6. Recommended foundation artefact

**I would choose a scope document within the engagement charter.** It would record what we agreed to deliver, explicit exclusions, acceptance criteria, responsibilities, timing and how to handle changes.

Curators would explain the workflow and review expected behaviour. I would assess feasibility, dependencies and effort. The authorised client representative would confirm priorities and approve revised commitments with the delivery team.

For a new request, I would compare it with the agreed scope, estimate the impact including testing, and present options. We could extend the timeline, defer another feature, agree a budget change where extra capacity would help, or schedule the request for a later release. I would record the decision before starting the additional work.

## 7. Reasoning and limitations

Discovery notes capture stakeholder needs, and a problem definition explains why the project matters. I could already describe the users and the main problem. A glossary would clarify terms, and a domain model would clarify relationships. I have no evidence that either caused the extra hours. An assumptions and risks log could have flagged differing expectations, but the scope document would give both parties a direct way to assess each request.

A written scope only helps if both parties use it and update it when commitments change. It cannot prevent legitimate new requirements or guarantee that every disagreement will be resolved.

## 8. Personal engineering reflection

I took on new features and changed existing functionality when the client’s requests went beyond what I understood we had agreed. My main reason for using an engagement charter is to make sure we agree additional work before I take it on.

In a similar situation, I would point out where the request falls outside the current scope and explain what it would take to deliver it. If the client wants to keep all existing commitments, I would discuss whether we need more time. I would also give them the option to move a lower-priority feature to a later release.

This is where I see the connection to Forward-Deployed Engineering. I can assess the engineering impact and make the trade-offs clear enough for the client to decide what matters most. I still cannot tell how much of the extra work was avoidable or how the client understood our original agreement.
