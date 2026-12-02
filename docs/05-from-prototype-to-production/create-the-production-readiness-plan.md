# Create the production readiness plan

## Goal

[decision] Define the evidence, owners and release gates for taking one approved policy lookup workflow from synthetic rehearsal to monitored use.

## Steps taken

1. [planned validation] Reviewed the charter, role boundaries, discovery notes, data inventory, decomposition memo and evaluation contract for scope, approval dependencies and release gates.
2. [decision] Drafted the prototype debt register, readiness table and staged release plan. The learner selected the Operations Lead as the proposed shadow evaluation approver. Source-owner approval and Security clearance are entry conditions.
3. [decision] Added a role directory for responsibilities and approval authority, with a link to the existing lab access matrix.

## Commands

[planned validation] Used `git status --short --branch`, `git ls-files src`, `rg` and `cat` for repository review.

[planned validation] Used an inline `python3 -` check to count table rows and fields, and ran `git diff --check` to review tracked changes.

[planned validation] Final checks used an inline `python3 -` review of table structure, status, threshold values, evidence headings and internal links, plus `git check-ignore --no-index .env .env.local sample.pem sample.key`, `gitleaks dir --redact docs` and `gitleaks git --redact .`.

## Results

| Check | Observed result |
| --- | --- |
| [Production readiness plan](../production-readiness-plan.md) | [decision] Drafted six prototype debt entries, twelve readiness rows and four release stages. Planned controls and stage completion are not verified. |
| [Role directory](../role-boundaries.md#role-directory) | [decision] Documented roles and proposed decision rights. Customer approvals are pending. |
| Evaluation contract | [supplied fact \| Module 04 evaluation contract] Routing ≥ 90%, retrieval ≥ 80%, answer correctness ≥ 70% and no-leak = 100%. One permission leak blocks release. |
| Implementation evidence | [planned validation] Repository review found no tracked source files under `src/`. Operational verification and approval are pending. |

## Observations

[decision] Learner reflection. I would expect **Recovery** to be the most expensive unverified readiness row. It requires provisioning an isolated, representative environment, restoring databases, indexes and configuration, replaying source changes, and reconciling the recovered state with approved sources. The rehearsal must also show that recovery preserves deletions and access revocations, and measure time to safe service and data loss against the proposed RTO and RPO. The main costs are infrastructure, specialist engineering time and coordination with the Platform owner. An existing restore environment, automated backups and repeatable procedures could reduce that effort. Their availability is not verified.

- [decision] **Permission-aware retrieval** has a broad test matrix across users, roles, permission states, routes, tools, citations, caches and logs. It needs allowed and denied tests, permission-change tests and maintained regression coverage. The main cost is Engineering and Security testing time. Automated tests and a central retrieval chokepoint can reduce repeated work.
- [decision] **Freshness, deletion and revocation** require testing how source updates, deletions and access changes propagate through ingestion, indexes and caches. Verification includes cache invalidation, propagation delays and behaviour when a dependency is unavailable.

[decision] In the hypothetical recovery scenario, I would keep the pilot closed. Restoring the index within four business hours demonstrates restore speed. A deleted SOP reappearing shows the restored data is unsafe to serve. Before reopening, I would require evidence that the root cause was identified and resolved, source changes were replayed including deletions and permission revocations, the restored index reconciled with approved sources, and affected caches were invalidated. I would also require passing deletion and permission regressions, a repeat recovery rehearsal that meets the existing evaluation gates, and approval from the relevant release owners. [planned validation] These checks have not been run.
