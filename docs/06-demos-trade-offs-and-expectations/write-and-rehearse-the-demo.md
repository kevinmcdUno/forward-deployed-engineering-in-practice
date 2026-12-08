# Write and rehearse the demo

## Goal

[supplied fact | Module 06 Exercise 1 brief] Prepare a ten-minute sponsor demonstration as a paper storyboard that supports one decision and makes release conditions visible. Rehearse aloud and record the actual feedback and revisions.

## Steps taken

1. Reviewed the existing course artefacts and evidence conventions, including the source and permission assumptions, evaluation contract and release plan.
2. [decision] The learner chose the Sponsor. The script uses the proposed ask to conditionally fund a limited read-only pilot, subject to source-owner approval and Security clearance.
3. Drafted the [demo script](../demo-script.md) with seven timed segments, an incident stop condition and trade-off notes.
4. Recorded the learner’s second rehearsal on 7 December 2026 and revised the script using the reported feedback.

## Commands

Used `git status --short --branch`, `cat`, `rg --files`, `rg` and `sed` for repository review. Used `mkdir -p` and shell here-documents to write the draft files. Used an inline `python3 -` check for segment timings, required fields, local links and evidence headings, and `git diff --check` for tracked changes.

For the rehearsal update, used `git status --short`, `cat`, `sed` and `rg` to review the files and readiness plan. Applied the edits with the patch tool.

## Results

| Item | Evidence |
| --- | --- |
| Script | [Sponsor demo script](../demo-script.md). Storyboard only. Planned length is ten minutes. |
| Rehearsal date and mode | 7 December 2026. AI-assisted self-review with ChatGPT simulating the Executive Sponsor. No human peer participated. |
| Actual duration | 7 minutes and 20 seconds for the second rehearsal, as reported by the learner. All seven segments were completed, including simulated stakeholder questions. |

**Questions raised**

[simulated finding | AI-assisted sponsor rehearsal] ChatGPT asked these questions during the rehearsal.

1. How will you prove the assistant is faster than the current process, and what is the baseline?
2. Does the storyboard clearly show the supporting page, version and citation?
3. How will staff know it is an outage rather than a mistake on their part?

**Resulting changes**

- Strengthened the distinction between a completed search with insufficient approved evidence and an unavailable search service.
- Clarified when staff use the Operations fallback and when Platform receives the planned alert.
- Added speaker notes on recognising an outage, handling a slow fallback, verifying safe recovery and identifying escalation owners.
- Revised the closing wording to distinguish conditional sponsor funding from the Customer Operations release decision.

## Observations

[assumption | owner: Customer Operations] The approved SOP version, exact supporting page, named policy owner and fallback ownership need confirmation. [planned validation] Security, source and readiness approvals remain pending.

**Learner-reported rehearsal feedback.** The second rehearsal showed improved confidence in answering unexpected stakeholder questions independently. Further practice is needed to explain operational reliability, escalation and recovery without making unverified commitments.

**Learner reflection.** The missing evidence or outage segment is most likely to go wrong in front of a real audience. The distinction between insufficient approved evidence and a service outage may be difficult for the sponsor to understand. As an FDE, I also anticipate this being one of the more challenging areas to prepare for because stakeholder questions about service reliability, recovery and human escalation can be unpredictable.

[decision] In a follow-up after the rehearsal, the learner proposed Tom Reyes as primary contact for urgent policy questions during an outage, another Operations lead as first backup and a senior Operations team member as second backup. [planned validation] Operations still needs to confirm coverage, authority and SOP access, then rehearse and time the handoff when Tom is unavailable.
