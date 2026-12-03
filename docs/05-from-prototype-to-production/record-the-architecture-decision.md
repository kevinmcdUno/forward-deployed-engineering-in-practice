# Record the architecture decision

## Goal

[decision] Explain the proposed local policy pilot architecture and test its design reasoning against a hypothetical cached citation disclosure.

## Steps taken

1. [planned validation] Reviewed the earlier artefacts and verified that both Exercise 1 deliverables are present.
2. [decision] Compared the three course options and drafted the proposed local PostgreSQL-first recommendation.
3. [decision] Recorded a hypothetical no-go and linked the existing ACL readiness row to explicit cache regression evidence.

## Commands

[planned validation] Used `cat`, `rg`, `git status --short --branch`, `git log -3 --oneline --decorate` and `git tag --list module-05` for the initial review. Wrote the draft with shell here-documents and an inline Python edit.

## Results

- [decision] [ADR 0001](../adr/0001-permission-aware-policy-pilot.md) is proposed. Production approvals and controls are not verified.
- [simulated finding | Module 05 Exercise 2 scenario] The [citation cache tabletop](../production-readiness-plan.md#tabletop-citation-cache-leak) concludes no-go. Containment, rollback, invalidation and re-tests are plans. No production incident was observed.

## Observations

[decision] Learner reflection. I’d expect a future engineer to ask, “Why did you use PostgreSQL instead of a different option?”

I’d also expect them to ask:

- What evidence would make us revisit the decision to use PostgreSQL?
- How do we prove that someone who loses access can no longer see a cached citation or filename?
- Did generated answers help staff find the correct guidance faster than direct source search?

[decision] Learner sign-off evidence. Before re-enabling citation caching, I’d require a screenshot of the same question asked after the test user’s access was revoked, showing that the response no longer exposes the restricted citation or filename.
