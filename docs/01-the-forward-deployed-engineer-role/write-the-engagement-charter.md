# Write the engagement charter

## Goal

Define a measurable pilot for Ask Halyard with clear customer decision rights, acceptance evidence and release stop conditions. Test whether the scope can shrink under a simulated 50% engineering capacity reduction while preserving mandatory gates.

## Steps taken

1. Inspected the repository structure and read the existing charter and template.
2. Completed the [reusable evidence template](../evidence-template.md) and added public-repository ignore rules in [.gitignore](../../.gitignore).
3. Expanded the [engagement charter](../engagement-charter.md) with proposed pilot scope, measures, approval rights and escalation, preserving the supplied brief.
4. Reviewed the charter against sponsor, Legal and Operations priorities and recorded a simulated sponsor objection and response.

## Commands

```bash
rg --files --hidden -g '!.git' -g 'AGENTS.md' -g 'README.md' -g '.gitignore' -g 'docs/**'
wc -c README.md .gitignore docs/*.md docs/01-the-forward-deployed-engineer-role/*.md
git status --short --branch
command -v gitleaks
rg -n 'Approval pending|Zero permission leaks|50%' docs/engagement-charter.md
ignore_check_dir=$(mktemp -d /tmp/halyard-ignore.XXXXXX)
git init -q "$ignore_check_dir"
cp .gitignore "$ignore_check_dir/"
git -C "$ignore_check_dir" -c core.excludesFile=/dev/null check-ignore --no-index .env .env.local sample.pem sample.key
git -C "$ignore_check_dir" -c core.excludesFile=/dev/null check-ignore --no-index .env.example
test "$?" -eq 1
```

Drafts were written with shell here-documents. An inline `python3 -` check asserted that the template and this evidence file have a title and all five required section headings in order.

## Results

| Check | Observed result |
| --- | --- |
| Evidence format | The heading-order check passed for the template and this exercise evidence file. |
| Required structure | All seven required files were present. The charter and evidence template held drafts. The README, ignore file, role matrix and two exercise evidence files were empty. |
| Git status | `fatal: not a git repository (or any of the parent directories): .git` |
| Ignore rules | In a temporary Git repository, `.env`, `.env.local`, `sample.pem` and `sample.key` matched. `.env.example` did not match. |
| Gitleaks availability | `command -v gitleaks` returned no executable path. No Gitleaks scan was run. |
| Charter review | The proposed reduced pilot uses one approved policy collection and one workflow while retaining SME review, critical reliability checks and zero permission leaks as release gates. |
| Pilot measurements and approvals | None. The charter records proposed measures and gates for later verification. |

## Observations

Reducing the number of sources and workflows lowers the work needed to approve, curate and test the pilot. Customer Security must still approve access, and the sponsor must still approve scope. The next decisions are to identify the first workflow and source, confirm the authoritative owner and agree how to measure the current lookup time before setting a target.
