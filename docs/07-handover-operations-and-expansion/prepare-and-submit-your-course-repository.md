# Prepare and submit the course repository

## Goal

[supplied fact | Module 07 Exercise 3 brief] Make the public coursework reviewable from a fresh clone, verify evidence and tags, and prepare the repository URL for submission.

## Steps taken

1. Updated the README with fresh-clone instructions, an index of engagement artefacts and evidence folders, and module tag links. Added ignore patterns for dependencies and build output.
2. Verified the existing remote tags and published the earlier missing tags with learner approval.
3. Scanned Git history and checked the working directory for secrets before the preparation commit.
4. Published the preparation commit and reviewed it from a fresh clone.
5. Added a short reviewer path to the current scope, evaluation gates, readiness and handover acceptance.
6. The learner confirmed that the public repository and its documentation were accessible in a private browser window without signing in.

## Commands

- `git ls-remote --tags origin 'module-*'` before and after publishing the earlier missing tags.
- `gitleaks git --redact .` and `gitleaks dir --redact .`.
- `git clone https://github.com/kevinmcdUno/forward-deployed-engineering-in-practice.git /private/tmp/halyard-submission-review` and `git -C /private/tmp/halyard-submission-review rev-parse HEAD`.
- Used `rg` to inventory Markdown tables and Mermaid fences. Used `curl` for the unauthenticated repository page and inline `python3 -` checks for index paths, evidence headings and published GitHub HTML.

## Results

| Check | Observed result |
| --- | --- |
| Fresh clone | Reviewed `ac8d7e3b3b7e37f27e79137266a2c6dff3e66ee0` in `/private/tmp/halyard-submission-review`. |
| Index and evidence | The 14 engagement artefacts and seven evidence folders resolved in the clone. All 14 existing exercise records had five nonempty template sections. This submission record was added after that review. |
| Public access and rendering | An unauthenticated request to the repository page returned HTTP 200. The automated check found table markup on all pages with tables, across 51 expected tables, and a Mermaid renderer container on the decomposition memo. The learner visually confirmed that the decomposition diagram displayed correctly on GitHub. |
| Remote tags | Confirmed `module-01` through `module-06`. `module-01` through `module-03` point to their shared original coursework commit. `module-07` is pending the final submission commit. |
| Secret scans | Git history scan reported no leaks across the eight commits checked. The working directory scan before the preparation commit also reported no leaks. [planned validation] Rescan the final revision before tagging. |
| Submission | The learner confirmed private-browser access. [planned validation] Final publication, tag and course URL submission are pending. |

## Observations

[decision] The hardest part to follow was finding the current proposed pilot before reading the module history. The README now links directly to the scope, gates, readiness checks and handover acceptance. The navigation change is local pending publication.
