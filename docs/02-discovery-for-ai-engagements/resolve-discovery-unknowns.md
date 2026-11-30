# Resolve discovery unknowns

## Goal

Turn open discovery questions into owned actions and identify what evidence
the customer needs to approve a read-only pilot.

## Steps taken

1. Reviewed the [discovery canvas](../discovery-canvas.md) and the learner's
   decisions on role changes, retention, baseline timing and pilot acceptance.
2. Recorded eight questions with owners, evidence, proposed dates and
   decisions in the [discovery question log](../discovery-question-log.md).
3. Drafted the sponsor response using HF-INT-01 Q9 and self-reviewed the
   assumption about source authority.

## Commands

```bash
wc -c docs/discovery-question-log.md
test -e docs/02-discovery-for-ai-engagements/resolve-discovery-unknowns.md
rg -n 'Where to resume|Exercise 2|baseline measurement' README.md
cat docs/evidence-template.md
```

## Results

The initial size check returned zero bytes for the question log. The draft
now covers all eight required topics. The self-review added a requirement
for dated approval tied to the exact SOP version before real-data use, plus
a separate sampling approval. The sponsor response preserves the read-only
boundary and proposes separate discovery for shipment changes.

## Observations

Each proposed date schedules a decision or evidence review. Ask the owner
to confirm it before relying on it. Tom can help identify the source, and
the executive sponsor decides formal acceptance. Baseline measurements,
customer approvals and application test results are pending.
