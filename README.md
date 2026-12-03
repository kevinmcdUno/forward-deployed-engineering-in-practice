# Forward Deployed Engineering in Practice

Course portfolio for Ask Halyard, a planned assistant that helps Sales and
Operations staff at fictional freight forwarder Halyard Freight find approved
operational guidance they are allowed to access, with citations. The course artefacts define the engagement, establish decision
rights and turn discovery evidence into a pilot plan.

## Where to resume

**Module 05, Exercise 2 — Record the Architecture Decision.** Review the
[proposed ADR](docs/adr/0001-permission-aware-policy-pilot.md) and the
[citation cache tabletop](docs/production-readiness-plan.md#tabletop-citation-cache-leak).
The [exercise evidence](docs/05-from-prototype-to-production/record-the-architecture-decision.md)
records the simulated no-go and the learner’s reflection on the choice of
PostgreSQL. Both Module 05 exercises are ready for learner review.

## Module 03

**Exercise 2 — Write the Decomposition Memo.** The
[decomposition memo](docs/decomposition-memo.md) proposes a synthetic
comparison of improved search and permission-aware retrieval. The
[Exercise 2 evidence](docs/03-data-and-feasibility-assessment/write-the-decomposition-memo.md)
records the plan and the Friday demo decision. Review both drafts before
submission.

**Exercise 1 — Build the Data Inventory.** The
[data inventory](docs/data-inventory.md) covers the proposed Operations SOP,
support tickets, four CRM sources, the ACL configuration, the search index
and the lakehouse. Use the
[lab test identities and folder permissions](docs/data-inventory.md#lab-test-identities)
as the reference for synthetic access checks. The role-change test uses
Sales to Operations so the user loses access to `sales/` and retains
access to `ops/`. Production entitlements and revocation timing are pending.

The [document ingestion plan](docs/data-inventory.md#planned-document-ingestion-checks)
covers seven stages and a proposed handover rehearsal. Review the
[inventory findings and sample plan](docs/data-inventory.md#what-the-inventory-tells-us)
and the [Exercise 1 evidence](docs/03-data-and-feasibility-assessment/build-the-data-inventory.md).
The first pilot remains a single read-only handling SOP lookup. CRM status
lookup and ticket summarisation are outside that scope. No ingestion or
profiling checks have been run. Commits and pushes require review and approval.


## Module 02

**Exercise 2 — Resolve Discovery Unknowns.** See the drafted
[discovery question log](docs/discovery-question-log.md) and
[Exercise 2 evidence](docs/02-discovery-for-ai-engagements/resolve-discovery-unknowns.md).
The proposed workflow is one read-only lookup of the approved SOP for
temperature-sensitive shipments. Source ownership, access, targets and dates
remain pending. The Head of Operations is the proposed executive sponsor
title. Tom Reyes is the Operations Lead.

Exercise 1's [discovery canvas](docs/discovery-canvas.md),
[engagement charter](docs/engagement-charter.md) and
[Exercise 1 evidence](docs/02-discovery-for-ai-engagements/build-the-discovery-canvas.md)
are drafted. After reviewing both exercises, check submission readiness.
Commits and pushes require the learner's approval.

## Module 01

See the [role boundaries](docs/role-boundaries.md),
[charter evidence](docs/01-the-forward-deployed-engineer-role/write-the-engagement-charter.md)
and [role-mapping evidence](docs/01-the-forward-deployed-engineer-role/map-role-boundaries.md).
Module 01 explored pre-booking lookup. Module 02 uses the interview evidence
to propose temperature-sensitive handling policy lookup.

See [AGENTS.md](AGENTS.md) for the mentoring workflow and repository rules.
