# 0001: Permission-aware policy pilot

Status: Proposed; approval pending

## Context

[decision] The first workflow gives authorised Sales and Operations staff a read-only answer from one current approved handling SOP for temperature-sensitive shipments, with page citations and a human fallback. Restricted Legal filenames count as disclosure. Confirm enterprise identity, production entitlements, the approved SOP and its owner, and Platform operating ownership before promotion. See the [engagement charter](../engagement-charter.md), [data inventory](../data-inventory.md) and [production readiness plan](../production-readiness-plan.md).

[interview claim | HF-INT-01 Q5 | Lena] The [discovery summary](../discovery-canvas.md#constraints-and-approvals) records external model transfer as unapproved and calls for review of data flow, retention, prompts and traces. The original interview transcript was not found in the tracked artefacts reviewed. Obtain separate approval for any proposed hosted search transfer.

## Options

| Option | Advantage for Halyard | Drawback for Halyard |
| --- | --- | --- |
| Permission-aware PostgreSQL/pgvector retrieval [decision] | Local processing fits the synthetic lab and one SQL query can enforce the access boundary while selecting passages. | Platform ownership remains open. The team would own index sizing, query performance, backup and restore, and local inference capacity. |
| External managed search [decision] | Could reduce index maintenance if Halyard has limited Platform capacity. | Proposed transfers of source content, queries, derived data or metadata require specific approval. Revocation, result filtering and metadata need verification across the hosted boundary. |
| Non-generative source-search interface [decision] | Presents approved passages directly and avoids inference load. Provides a comparison for the proposed time-to-correct-guidance outcome. | Staff still locate and interpret the applicable text, which matters when competing SOP versions already complicate lookups. Access and freshness checks still apply. |

## Decision

[decision] Recommend a local PostgreSQL-first synthetic lab with permission-aware retrieval and grounded answers. Compare it with non-generative source search on equivalent tasks. This decision covers one approved-policy workflow. Shipment lookup, writes, CRM, ticket summarisation, MCP, HTTP API and hosted deployment are outside scope. Production promotion requires approved identity and entitlements, source-owner permission, Security clearance, Platform ownership and the staged release approvals.

## Consequences

- [decision] Use the course-proposed `searchChunks(principal, query, options)` boundary. Enforce ACLs in the retrieval query and test permitted and denied results. Every citation and metadata path must respect the same current permissions. Implementation is not verified.
- [decision] Defer reusable citation caching for the first pilot. If later evidence supports it, require current authorisation and approved source version on each read before rendering metadata. Deny on unresolved identity or permissions. Invalidate on revocation, deletion and incompatible configuration changes. Versioned keys alone cannot establish access.
- [decision] Dense retrieval may help with paraphrases. Hybrid retrieval can recover exact identifiers and policy terms at the cost of another retrieval path to maintain and measure. Reranking can improve ordering of authorised candidates and adds compute and latency. Compare missed-case patterns, eligible retrieval and correctness scores, and end-to-end latency on the same approved corpus and tasks before changing approach.
- [assumption | owner: Platform] Local inference capacity and maintenance effort are unmeasured. No throughput or availability commitment is implied. An outage requires explicit degraded status and a human fallback. Non-generative search is a deliberate product option with its own acceptance checks.

## Verification

- [planned validation] Engineering runs query and end-to-end negative ACL tests, including the [citation-cache scenario](../production-readiness-plan.md#tabletop-citation-cache-leak). Security reviews denials, metadata and traces. Not verified.
- [planned validation] Operations validates source versions, passage locators and answer quality. Apply the [Module 04 gates](../eval-plan.md#thresholds) with recorded eligibility. One disclosure blocks release. Not verified.
- [planned validation] Platform rehearses restore, replay and reconciliation against current source approvals, deletions and entitlements before re-enabling access. Not verified.

## Revisit triggers

- [decision] Representative load tests exceed the proposed p50 of 3 seconds or p95 of 8 seconds, or show sustained queue growth or indexing that misses the agreed refresh window. The [latency budget](../eval-plan.md#proposed-budgets) is pending approval. Load and refresh limits remain to be agreed.
- [decision] Approved-source evaluation misses 80% eligible retrieval or repeated misses reveal that relevant passages are omitted or poorly ordered. Compare dense, hybrid and reranked variants before switching.
- [decision] A recorded change to deployment capacity or approved egress permits a viable alternative. Recompare operating effort, access controls and measured performance.
- [decision] Any citation permission failure triggers a release hold and design review. Consider introducing a cache only if measured citation lookup materially contributes to missing the latency budget and authorisation and invalidation can be verified.
