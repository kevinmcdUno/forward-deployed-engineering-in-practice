# Make a release decision

## Goal

Apply supplied tabletop results to Ask Halyard’s release gates and design a baseline and proposed operational budgets for a later pilot.

## Steps taken

1. Reviewed Exercise 1, the evidence template, discovery and feasibility artefacts, and the starting Git status.
2. Calculated the simulated rates using the supplied twenty-case denominator and checked the original thresholds.
3. Recorded the learner’s decision to hold release, establish whether a routine request or edge case triggered the disclosure, and investigate related permission boundaries.
4. Recorded the learner’s choice of matched baseline and pilot tasks and agreement with the proposed latency targets.
5. Drafted the one-week baseline and provisional cost cap formula. Customer approvals remain pending.

## Commands

```bash
git status --short --branch
git log -2 --oneline
rg --files
git diff --check
git diff --stat
git tag --list module-04
gitleaks dir --redact docs
gitleaks git --redact .
```

Used `cat` and `rg` to review the contract and prior artefacts. Appended the plan sections and wrote this record with shell here-documents. An inline Python check verified that the Exercise 1 plan text was preserved, the four new plan sections were present and both evidence files followed the template.

## Results

| Check | Observed result |
| --- | --- |
| Starting Git status | Clean `main` tracking `origin/main` at `1b39c99`. |
| [Tabletop results](../eval-plan.md#tabletop-results) | Simulated routing 95%, retrieval 85%, correctness 80% and no-leak 95%. The permission gate failed in the tabletop. |
| [Release decision](../eval-plan.md#release-decision) | Hold release. Proposed Security ownership, investigation hypotheses and re-test requirements documented. |
| [Baseline design](../eval-plan.md#baseline-design) | One working week using matched tasks. No baseline has been collected. |
| [Proposed budgets](../eval-plan.md#proposed-budgets) | Provisional latency targets and cost cap formula. Sponsor and Platform approval is pending. |
| Submission checks | Both evidence files are present. Gitleaks reported no findings in the documentation or Git history. The `module-04` tag was absent. |

## Observations

[simulated finding | Module 04 Exercise 2 tabletop] The Legal title disclosure is enough to hold release. Its triggering case, affected layer and scope are unknown. No investigation, evaluation run or re-test has taken place.

Learner reflection. I would be most cautious about interpreting a future pass on `no_leak` from only twenty cases. Any leak can have serious consequences, and a clean run leaves uncertainty about permission edge cases that the cases did not cover. More tests across roles, document categories and request patterns would improve coverage. The zero-leak gate still applies to every run.
