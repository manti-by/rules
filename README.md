# rules

Sandbox repo for validating GitHub repository rulesets before rolling them out
org-wide under [PPAY-10325](https://jira001.suvoda.cloud/browse/PPAY-10325)
("Enforce PR and merge rules in GitHub").

## What this is for

PPAY-10325 asks for two merge rules to become tool-enforced in GitHub:

1. Only the reviewer who opened a PR discussion thread can resolve it.
2. No PR can merge while any discussion thread is unresolved.

This repo exists to empirically test what GitHub rulesets can and can't
enforce for those two rules — a repo-level ruleset (`develop`/`main`, "Require
conversation resolution before merging", empty bypass list, etc.) — with real
PRs, real reviewer accounts, and real merge attempts, before asking someone
with org-owner access to apply the equivalent ruleset across the ~30
`Greenphire` repos that make up the ClinCard/PPAY platform.

It is not application code. There is nothing to build or run here.

## Test plan

See `PPAY-10325-repo-ruleset-testing.md` in the
[`clincard-development`](https://github.com/Greenphire/clincard-development)
repo for the full setup steps and the nine test cases (TC-01…TC-09) exercised
against this repo.
TC-02: clean PR test 1787751824
TC-03: unresolved thread test 1787751863
TC-05: author resolves reviewer thread test 1787753292
TC-06: admin bypass test 1787753401
TC-07: approval required test 1787753483
TC-08: unresolve reverts test 1787753630
