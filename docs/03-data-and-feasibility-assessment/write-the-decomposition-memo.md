# Write the decomposition memo

## Goal

Recommend a timeboxed feasibility experiment for one Operations policy lookup
and define the evidence needed for the next delivery decision.

## Steps taken

1. Reviewed the [data inventory](../data-inventory.md), [charter](../engagement-charter.md),
   [discovery canvas](../discovery-canvas.md) and [question log](../discovery-question-log.md).
2. Drafted the [decomposition memo](../decomposition-memo.md) to compare three
   approaches, identify dependencies, and assign owners and exit criteria.
3. Recorded the proposed timebox, stop and continue rules, and the learner's
   decision to give a synthetic Friday demo while holding the pilot.

## Commands

```bash
rg '^## ' docs/decomposition-memo.md docs/evidence-template.md README.md
git status --short --branch
command -v gitleaks
```

## Results

The [decomposition memo](../decomposition-memo.md) contains the eight required
sections and the Friday demo decision. It compares three options and maps eight
work packages to owners and exit criteria. The pilot workflow is unchanged
from the discovery canvas. The exercise produced a plan. No feasibility
tests, timings or approvals were obtained. Git status reported that the
folder is outside a Git repository. Gitleaks returned no executable path.

## Observations

The proposed two-to-four-day range for fixtures, extraction and page/version
checks has the least supporting evidence. A short synthetic parsing run would
help calibrate the fixture work. For the real source, a representative set of
pages approved for sampling, checks against manually verified text and page
references, and evidence of scan quality would show whether OCR or another
source format changes the estimate. Reviewer availability affects elapsed
time separately.
