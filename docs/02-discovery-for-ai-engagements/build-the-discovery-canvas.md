# Build the discovery canvas

## Goal

Use the fictional brief and interview to define a bounded pilot, evidence needs
and customer approvals.

## Steps taken

1. Reviewed the supplied module brief and interview exchanges Q1–Q11.
2. Recorded claims, assumptions and decisions in the
   [discovery canvas](../discovery-canvas.md).
3. Updated the [engagement charter](../engagement-charter.md) for the proposed
   workflow and baseline method, citing the relevant exchanges.

## Commands

```bash
rg --files docs
rg -n 'Start with|Faster guidance|Reliable guidance' docs/engagement-charter.md
mkdir -p docs/02-discovery-for-ai-engagements
```

## Results

The canvas has eight evidence sections and a two-paragraph recommendation.
The charter now cites Q1 and Q3 for the handling SOP proposal and Q8 for
baseline design. The fifteen-minute estimate is an interview claim. Pilot
measurements and approvals are pending.

## Observations

Tom's ability to identify the current SOP makes the handling workflow a
stronger candidate than a demo question with unconfirmed source authority.
Confirm the approved version and named owner before sampling real data.
