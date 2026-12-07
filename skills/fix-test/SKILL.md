---
description: Fix a failing SecureSlate compliance test with a code change and a pull request, then note the pull request on the test
argument-hint: test ID, test link, or a few words from the test name
---

Fix the SecureSlate test given in $ARGUMENTS with a change to this repository. Follow the rules in the `test-remediation` skill.

## Steps

1. **Work out which test.**
   - A link such as `https://app.getsecureslate.com/tests?id=<id>`: use the `id` value.
   - Something that looks like an ID: use it as is.
   - Words: call `list_tests` with `query` set to them. One match: use it. Several: show them (name, ID, status) and ask which. None: show the top failing tests from `get_failing_tests_by_audit_impact`.
   - Empty: show the top failing tests and ask which to fix.
2. **Get the remediation.** Call `get_test_remediation` with `test_id`.
   - Not found: search with `list_tests` using the words in $ARGUMENTS and offer the closest matches.
   - Not connected or not signed in: tell them to run `/mcp`, pick **secureslate** and sign in. Stop.
   - Refused because MCP is part of the Ultra plan: say so, and that an Owner or Admin can upgrade or contact SecureSlate. Stop.
   - `stale: true`: the result is old because the integration isn't syncing. Say to reconnect it and let the test run again first; a code change may not be needed.
   - Status is passing: say no fix is needed and offer the failing list.
3. **Understand what fails.** Read `likely_reasons`, `fix`, `remediation_suggestions`, `conditions_failed`, `integration` and `failing_resources` (`failing_resource_total` may be larger than the 50 listed). If there are no failing resources (a manual test, or an older SecureSlate server), work from `description`, `fix` and the linked controls.
4. **Find it in this repository.** Search for the failing resource ids, names and types, for example a bucket name in `aws_s3_bucket`, a security group id, a repository name in `github_branch_protection`.
   - **No infrastructure files here:** say so, then offer: open Claude Code in the repository that manages it, write new infrastructure code for it, or give the console or CLI steps.
   - **Infrastructure files, but not these resources:** say which files you checked, then offer: import the resources into code and fix them, fix them in another repository, or give the console or CLI steps.
   - **Not a code fix** (evidence, policy, training, access review): summarize the steps for the owner from `next_steps`, link the test, and stop. For a policy test, name the policy from `linked_policies` and link it: it's approved in SecureSlate, not here.
5. **Propose the change.** List the files, what changes and why it makes the check pass, and any cost. If the total is above 50, say the rest need the same change. Wait for a yes.
6. **Make the change.** Keep it minimal and follow the repository's conventions. Run the checks that cover it if they exist (`terraform fmt` and `validate`, linters, tests).
7. **Open the pull request, after asking.** Ask before creating a branch, committing, pushing and opening it. In the description include the test name, ID and link (`url`), the resources fixed, and that SecureSlate will re-check after the change is deployed.
8. **Record it on the test, after asking.**
   - Automated test: offer `add_test_note` with the pull request link. The note doesn't change the status; the next automated run does once the change is live.
   - Document test (passes on evidence): once the pull request is merged, offer `add_test_evidence` with its link or a text export of the new setting. Say it can change the test's status and review date.
   - If either is refused, give the text to add by hand.
9. **Next step.** Offer the next fixable test from the same cluster or integration.
