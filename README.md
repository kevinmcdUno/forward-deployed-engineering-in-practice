# Forward Deployed Engineering in Practice

Course portfolio for Ask Halyard, a planned assistant that helps Sales and
Operations staff at fictional freight forwarder Halyard Freight find approved
operational guidance they are allowed to access, with citations. The course artefacts define the engagement, establish decision
rights and turn discovery evidence into a pilot plan.

## Where to resume

### Project Foundations & Key Concepts

#### Module 04 — Developing Domain Model Diagrams

**Exercise 1 complete.** Review the [domain model notes](excercises/07-build-the-domain-model/domain-model.md),
[editable Mermaid source](excercises/07-build-the-domain-model/domain-model.mmd)
and [rendered diagram](excercises/07-build-the-domain-model/domain-model.svg).
The six business rules and glossary changes are proposals pending validation.

**Exercise 2 complete.** Review the [five scenario walkthroughs](excercises/08-validate-the-model-with-scenarios/scenario-validation.md),
[revised Mermaid source](excercises/08-validate-the-model-with-scenarios/revised-domain-model.mmd)
and [revised diagram](excercises/08-validate-the-model-with-scenarios/revised-domain-model.svg).
The proposed rules and open stakeholder questions are recorded alongside the model.

**Module 04 complete. Next up — Module 05, Scoping.** Wait for the learner’s brief.

#### Module 03 — Problem Definition and Project Glossary

**Exercise 1 complete.** The [food bank problem definition](excercises/05-write-and-test-a-problem-definition/problem-definition.md)
focuses on filling shifts with available volunteers. The proposed Saturday
understaffing target of 20% or less still needs baseline validation and sponsor agreement.

**Exercise 2 complete.** The [project glossary](excercises/06-build-a-project-glossary/project-glossary.md)
records 20 working definitions and seven open business questions. Module 03 is complete.

#### Module 02 — Project Discovery

**Module complete.** The [Exercise 2 discovery synthesis](excercises/04-synthesise-interview-notes-into-insights/discovery-synthesis.md)
traces four insights to nine fictional interview notes supplied by the course.
It includes four open questions and a proposed validation plan.

**Exercise 1 complete.** The [food bank discovery plan](excercises/03-plan-the-food-bank-discovery/discovery-plan.md)
covers the stakeholder map, volunteer interviews, qualification checks,
assumptions and evidence requests. The priority risks concern warehouse
consistency, training record accuracy and smartphone access.
Discovery is planned. No research has been conducted.

#### Module 01 — Project Foundations

**Exercise 2 complete.** The [food bank foundation plan](excercises/02-plan-the-food-bank-foundation/foundation-plan.md)
sets out three weeks of proposed discovery, starting with volunteer scheduling.
It includes the five priority assumptions, three opening questions for the
director and personal reflection. The app remains a proposal.

The [Exercise 1 retrospective](excercises/01-analyse-a-project-without-a-foundation/retrospective.md)
is saved. It recommends documenting scope and agreeing changes before taking
on additional work.

### Forward-Deployed Engineering in Practice

Module 07 coursework is ready for course submission. See the
[submission evidence](docs/07-handover-operations-and-expansion/prepare-and-submit-your-course-repository.md)
and the [portfolio consistency audit](docs/07-handover-operations-and-expansion/recommend-evidence-led-expansion.md#fresh-clone-consistency-audit).

## Review from a fresh clone

Prerequisites are Git and a browser. The portfolio is Markdown documentation
for a planned service. Reviewing it requires no build, dependencies or credentials.

```sh
git clone https://github.com/kevinmcdUno/forward-deployed-engineering-in-practice.git
cd forward-deployed-engineering-in-practice
```

Open `README.md` in your editor, or use the
[rendered README on GitHub](https://github.com/kevinmcdUno/forward-deployed-engineering-in-practice#readme)
to view the tables and Mermaid diagrams. Follow the index in module order from
engagement scope through handover and expansion. Each evidence folder contains
the exercise records for that module.

For the current pilot, start with the [scope and decision rights](docs/engagement-charter.md#proposed-pilot-scope-and-decision-rights).
Then read the [evaluation gates](docs/eval-plan.md#thresholds),
[release readiness checks](docs/production-readiness-plan.md#readiness-table)
and [handover acceptance decisions](docs/handover-pack.md#acceptance).

## Course portfolio

| Module | Key artefacts and exercise evidence | Evidence folder | Module tag |
| --- | --- | --- | --- |
| 01 · The Forward Deployed Engineer Role | [Engagement charter](docs/engagement-charter.md) and [role boundaries](docs/role-boundaries.md) | [Evidence folder](docs/01-the-forward-deployed-engineer-role/) | [module-01](https://github.com/kevinmcdUno/forward-deployed-engineering-in-practice/tree/module-01) |
| 02 · Discovery for AI Engagements | [Discovery canvas](docs/discovery-canvas.md) and [discovery question log](docs/discovery-question-log.md) | [Evidence folder](docs/02-discovery-for-ai-engagements/) | [module-02](https://github.com/kevinmcdUno/forward-deployed-engineering-in-practice/tree/module-02) |
| 03 · Data and Feasibility Assessment | [Data inventory](docs/data-inventory.md) and [decomposition memo](docs/decomposition-memo.md) | [Evidence folder](docs/03-data-and-feasibility-assessment/) | [module-03](https://github.com/kevinmcdUno/forward-deployed-engineering-in-practice/tree/module-03) |
| 04 · Defining Success with Evals | [Evaluation plan](docs/eval-plan.md), [golden questions evidence](docs/04-defining-success-with-evals/design-twenty-golden-questions.md), and [release decision](docs/04-defining-success-with-evals/make-a-release-decision.md) | [Evidence folder](docs/04-defining-success-with-evals/) | [module-04](https://github.com/kevinmcdUno/forward-deployed-engineering-in-practice/tree/module-04) |
| 05 · From Prototype to Production | [Production readiness plan](docs/production-readiness-plan.md), [proposed PostgreSQL architecture](docs/adr/0001-permission-aware-policy-pilot.md), and [citation-cache tabletop and reflection](docs/05-from-prototype-to-production/record-the-architecture-decision.md) | [Evidence folder](docs/05-from-prototype-to-production/) | [module-05](https://github.com/kevinmcdUno/forward-deployed-engineering-in-practice/tree/module-05) |
| 06 · Demos, Trade-offs and Expectations | [Sponsor demo script](docs/demo-script.md), [rehearsal evidence](docs/06-demos-trade-offs-and-expectations/write-and-rehearse-the-demo.md), [limitations statement](docs/limitations-statement.md), and [scope negotiation and decision note](docs/06-demos-trade-offs-and-expectations/communicate-limits-and-negotiate-scope.md) | [Evidence folder](docs/06-demos-trade-offs-and-expectations/) | [module-06](https://github.com/kevinmcdUno/forward-deployed-engineering-in-practice/tree/module-06) |
| 07 · Handover, Operations and Expansion | [Handover pack](docs/handover-pack.md), [operational runbook](docs/runbook.md), and [expansion recommendation](docs/expansion-recommendation.md) | [Evidence folder](docs/07-handover-operations-and-expansion/) | [module-07](https://github.com/kevinmcdUno/forward-deployed-engineering-in-practice/tree/module-07) |


See [AGENTS.md](AGENTS.md) for the mentoring workflow and repository rules.
