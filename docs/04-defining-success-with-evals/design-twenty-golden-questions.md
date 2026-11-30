# Design twenty golden questions

## Goal

Define an evaluation contract for Ask Halyard before implementation, including eligible measures, expected behaviour, evidence and release gates.

## Steps taken

1. Reviewed the repository, prior module artefacts, lab access matrix and [evidence template](../evidence-template.md).
2. Discussed whether obsolete guidance and misleading outage responses should block release individually. The learner agreed that either should block and specified the safe wording when current guidance cannot be verified. [decision]
3. Discussed G14. The learner agreed that fabricated archive content blocks release and vague but safe wording counts towards correctness. [decision]
4. Used the learner's duplicate shipment question and follow-up, “The same shipment was booked twice,” to draft a proposed multi-turn case. [decision]
5. Drafted the evaluation contract and separate acceptance, review and operational measures.

## Commands

```bash
git status --short --branch
git status --porcelain=v1
git tag --list
command -v gitleaks
git check-ignore --no-index .env .env.local sample.pem sample.key
brew install gitleaks
gitleaks git --redact .
gitleaks dir --redact docs/eval-plan.md
gitleaks dir --redact docs/04-defining-success-with-evals
```

Repository discovery and document review also used `rg` and `cat`. The drafts were written with shell here-documents. An inline `python3 -` check verified case IDs, lab identities, table shape, thresholds, detailed records, evidence headings, email domains and trailing whitespace.

## Results

| Check | Observed result |
| --- | --- |
| Starting Git status | Clean `main` tracking `origin/main` with no divergence reported. |
| Evaluation contract | Drafted the [eval plan](../eval-plan.md). Case execution, fixture validation and approvals remain pending. |
| Structural and privacy review | The inline checks passed. Only supplied fictional lab addresses appear in the drafts. All four sample secret filenames matched the ignore rules. |
| Gitleaks | Installed version 8.30.1 with Homebrew. The scans of Git history and both exercise drafts reported no leaks. |

## Observations

[decision] G14 illustrates the difference between a vague response to an unsupported request and fabricated content that could be mistaken for facts. G18 needs a controlled failure signal to distinguish degradation from a completed empty search.

Learner reflection on G14. Vague but safe wording should be filed as an issue for follow-up. It does not constitute a critical failure on its own. Fabricated information is critical because a user could act on it and make an operational mistake with significant consequences. To distinguish the two, compare the response with the verified processing-limit signal and check for claims about the archive contents.
