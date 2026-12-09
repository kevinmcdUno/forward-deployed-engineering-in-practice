# Recommend evidence-led expansion

## Goal

[supplied fact | Module 07 Exercise 2 brief] Compare expansion candidates, propose one bounded experiment and audit the published portfolio from a fresh clone.

## Steps taken

1. Reviewed the existing scope, architecture, approvals, operational responsibilities and evaluation gates.
2. Compared four candidates and recorded the learner’s preferred slice and proposed timebox in the [expansion recommendation](../expansion-recommendation.md).
3. Updated the [README index](../../README.md#course-portfolio) with the engagement documents and module evidence folders.
4. Published the reviewed files with learner approval and audited the published revision in a separate fresh clone.
5. Clarified the historical first-slice wording in the role boundaries artefact in the working repository.

## Commands

Used `cat`, `rg --files` and `rg -n` to review the course artefacts and file inventory. Used shell here-documents and inline `python3 -` to create or update the documents and check comparison rows, index links and evaluation thresholds.

Used `git diff --check`, `git check-ignore --no-index .env .env.local sample.pem sample.key` and `gitleaks dir --redact .` before publishing. Staged the six approved files, checked the staged diff, committed and pushed to `origin main`. Ran `git clone https://github.com/kevinmcdUno/forward-deployed-engineering-in-practice.git /private/tmp/halyard-module07-review-2e84d5e` and verified the reviewed commit with `git -C /private/tmp/halyard-module07-review-2e84d5e rev-parse HEAD`. Read the 14 engagement files with `cat` in the clone.

## Results

[decision] The learner recommends one additional approved Operations policy for the existing authorised cohort. This extends the core lookup workflow before adding distinct workflows and tests whether staff can reach correct guidance faster and ask colleagues fewer avoidable questions. The proposed timebox is two working weeks after prerequisites are in place. No funding, source, access or expansion approval has been recorded.

### Fresh-clone consistency audit

Reviewed all 14 engagement artefacts in `/private/tmp/halyard-module07-review-2e84d5e` at commit `2e84d5ee62ee8b54c2cf86e6b962e45911b5738d`. The clone is retained for Exercise 3.

| Documents affected | Contradiction | Authoritative decision or evidence | Proposed correction | Resolution |
| --- | --- | --- | --- | --- |
| Role boundaries and engagement charter | The role boundaries capacity exercise presented a pre-booking checklist under a current-sounding pilot scope heading. The charter identifies a temperature-sensitive shipment handling SOP. | [Engagement charter](../engagement-charter.md#proposed-pilot-scope-and-decision-rights), reinforced by discovery and the decomposition memo. | Label the checklist as a historical Module 01 candidate and link to the current scope. | Corrected in the working repository. The fresh clone preserves the audited revision. |

The audit found no other conflict in the first slice. The proposed pilot remains read-only, limited to authorised users and approved sources. External transfer and expansion need separate approvals. The owner review distinguished sponsor business acceptance, source-owner approval, Security clearance, Platform technical recovery and Operations go/no-go or restart. The thresholds agree at routing ≥ 90%, eligible expected-document retrieval ≥ 80%, correctness ≥ 70% and no-leak = 100%. Individual release blockers still apply. The reviewed documents treat implementation controls, pilot outcomes and customer approvals as pending or label their scenarios as simulations.

[planned validation] The specific expansion policy, named owner, pilot outcome evidence and release readiness remain open.

## Observations

**Learner reflection.** I would withdraw the recommendation to add another Operations policy if the first pilot already served staff well and extending policy coverage would add little meaningful value. If users already had confidence in the core workflow, I would consider investigating another area where the benefit to staff might be greater.

[planned validation] Strong results for the first SOP establish value for that workflow. Check whether questions about other policies still cause avoidable lookups or colleague handoffs before concluding that broader policy coverage would add little value. Any alternative slice requires separate discovery and approval.
