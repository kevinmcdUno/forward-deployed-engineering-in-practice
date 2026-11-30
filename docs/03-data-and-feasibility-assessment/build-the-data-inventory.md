# Build the data inventory

## Goal

Assess the data sources and the evidence needed for a secure, read-only SOP
lookup. Define feasible synthetic checks and identify customer approvals.

## Steps taken

1. Reviewed the [charter](../engagement-charter.md), [discovery canvas](../discovery-canvas.md)
   and [question log](../discovery-question-log.md).
2. Built the [inventory](../data-inventory.md) with thirteen fields per source,
   supplied volumes and owners for unresolved questions.
3. Recorded planned CRM and document ingestion checks, three decision-linked
   findings and eight sample checks with failure classifications.

## Commands

```bash
rg -n '^## ' docs/data-inventory.md README.md
mkdir -p docs/03-data-and-feasibility-assessment
```

## Results

The [data inventory](../data-inventory.md) contains nine source entries,
three findings and eight representative samples. All validation is planned.
No customer files were accessed, profiled or ingested.

## Observations

I would refuse to ingest the real Operations handling SOP today. Tom can
identify the candidate, and the exact current version, approval by a named
owner, real-data sampling permission and production entitlements still
need confirmation. The synthetic lab can exercise extraction and permissions
without using customer data.
