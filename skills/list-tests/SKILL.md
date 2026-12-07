---
description: Show failing SecureSlate compliance tests ranked by audit impact, and which ones this repository can fix
argument-hint: optional framework or integration, for example "SOC 2" or "AWS"
---

List the organization's failing SecureSlate tests and point out the ones a change in this repository could fix. Follow the rules in the `test-remediation` skill.

## Steps

1. **Fetch the failing tests.** Call `get_failing_tests_by_audit_impact` with `limit: 25`. A larger list can be too big for one tool result. If $ARGUMENTS names a framework (SOC 2, ISO 27001, HIPAA, …), pass it as `framework`. If it names an integration (AWS, GCP, Azure, GitHub, Okta, …), keep only tests with that `integration`; if none of the 25 match, call again with `limit: 50` before saying there are none.
   - Not connected or not signed in: tell them to run `/mcp`, pick **secureslate** and sign in. Stop.
   - Refused because MCP is part of the Ultra plan: say so, and that an Owner or Admin can upgrade or contact SecureSlate. Stop.
2. **See what this repository manages.** Look for both kinds of signal, as provider blocks are often missing from modules and Terragrunt:
   - Terraform or OpenTofu: `provider "aws"`, `"google"` or `"azurerm"`, and resources named `aws_`, `google_`, `azurerm_`, `github_`, `okta_`, `cloudflare_`.
   - CloudFormation (`AWSTemplateFormatVersion`), CDK (`cdk.json`), Pulumi (`Pulumi.yaml`), Kubernetes or Helm manifests.
   - CI and repository settings: `.github/workflows`, `.github/dependabot.yml`, `CODEOWNERS`, branch protection as code.
   - Application config and dependency manifests (`package.json`, `requirements.txt`, `go.mod`, Dockerfiles).
3. **Sort each test into one group:**
   - **Fixable here**: its integration matches what this repository manages, and the failing resources or settings could be defined here.
   - **Fixable elsewhere**: it's about code or infrastructure, but another repository or cloud seems to manage it.
   - **Done outside code**: it needs a person in SecureSlate or another tool, for example evidence, a policy approval, an access review, training or a vendor review. Tests whose `kind` is Policy or Manual go here unless their failing resources are defined in this repository.
   - Mark any test with `stale: true`: its result is old because its integration isn't syncing (`days_since_evaluated` says how old). Reconnecting the integration comes before any code change.
4. **Show the results.** One table per group, highest impact first:

   | Test | ID | Controls affected | Integration | Failing resources | Owner |
   | --- | --- | --- | --- | --- | --- |

   Link each test name to its `url` when there is one. Under **Fixable here**, add: run `/secureslate:fix-test <ID>`.
5. **Point out clusters.** If several failing tests share an integration or resource type (for example four S3 tests, or three IAM password tests), say so: one change may fix them together.
6. **Recommend where to start**: the fixable-here test with the most controls affected, then the most failing resources.

## Edge cases

- **No failing tests:** say everything passes. Don't show an empty table.
- **A filter matches nothing:** say so, then show the unfiltered list.
- **Many failures (over 25):** show the top 10 by impact and a count per integration, and offer the full list or one integration.
- **Fields left out with a note** (for example controls without the read:control scope): show what you have and repeat the note in one line.
