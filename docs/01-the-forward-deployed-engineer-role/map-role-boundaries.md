# Map role boundaries

## Goal

Identify who performs and who approves each pilot activity. Show how a 50%
engineering capacity reduction changes the proposed scope while preserving
the charter's release gates.

## Steps taken

1. Reviewed the [engagement charter](../engagement-charter.md) and the roles
   discussed in the simulated pilot scenarios.
2. Documented the five activities and pending decisions in
   [role boundaries](../role-boundaries.md).
3. Recorded the learner's decision to retain a few Sales and Operations
   participants and reduce the workflow and source scope.

## Commands

```bash
wc -c docs/role-boundaries.md docs/01-the-forward-deployed-engineer-role/map-role-boundaries.md
rg '^##' docs/engagement-charter.md docs/evidence-template.md
```

## Results

The initial file-size check reported zero bytes for both Exercise 2 files.
The [completed draft matrix](../role-boundaries.md) covers discovery, source
access and approval, deployment, incident response and acceptance. The reduced
pilot proposes one checklist and one workflow with participants from both
teams. Customer approvals, pilot measurements and application test results
are pending.

## Observations

A limited pilot can retain input from both teams by cutting sources and
features first. Passing permission tests gives Security evidence for its
decision. The sponsor still needs evidence against the agreed business target
to make the formal acceptance decision. Confirm the named customer approvers
and agree the numeric targets before pilot evaluation.
