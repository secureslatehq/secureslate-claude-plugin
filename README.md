# SecureSlate Plugin for Claude

The official Claude plugin for [SecureSlate](https://getsecureslate.com). It connects Claude to the **[SecureSlate MCP server](https://getsecureslate.com/docs/secureslate-mcp-server)**, so you can see which compliance tests are failing and why, and fix them from your repository with code changes, pull requests and evidence.

> [!NOTE]
> Before connecting, check the following:
>
> **MCP turned on:** an Owner or Admin turns on MCP for your organization in SecureSlate under **Settings**, then **MCP**, and chooses which scopes assistants may use.
>
> **SecureSlate role:** Owners, Admins, Editors and View-only Admins can connect. Members and Auditors can't. You only ever see and change what your role allows in SecureSlate.

---

## Features

### SecureSlate MCP server

The plugin connects Claude to SecureSlate's hosted MCP server, so there's nothing to run locally. This gives Claude tools to:

- **Remediate failing tests:** rank failing tests by how many controls and frameworks depend on them, see the failing resources and failed conditions behind each one, and get the steps to fix it
- **Manage controls and frameworks:** check readiness for SOC 2, ISO 27001, HIPAA, GDPR and more, browse controls and their framework mappings, and see the tests linked to each
- **Keep evidence current:** list the evidence on each test, attach new evidence to document tests, and set a test's owner and review interval
- **Close policy gaps:** find missing, unapproved and overdue policies and who owns them
- **Track risks and vendors:** review the risk register and vendor due diligence, log new risks and vendors, and update owners, treatment and risk levels
- **Watch vulnerabilities:** surface open findings from your scans, connected clouds and repositories
- **Follow up with people:** see personnel, groups and access, and create tasks for the right owner

Write tools need the matching scope and a role that allows the change, and Claude asks before using them.

### What the write tools can do

Most write tools change records inside your SecureSlate account. Some of them also send email, send tickets to other tools, or change access. In plain words:

- **Send email:** `update_test`, `update_policy` and `update_control` can set a new owner. SecureSlate then emails that person, the same email the app sends.
- **Send to other tools:** if your organization has connected Jira, ClickUp or Shortcut for tasks, `create_task` can also create the ticket in that tracker. `enrich_vendor` asks SecureSlate's AI to research a vendor. It only saves the result after you approve it.
- **Change access:** `record_access_decision` records a reviewer's keep, revoke or change-role decision on an account in an access review. `set_access_account_owner` sets who owns an account on a connected platform. Neither tool removes access on the platform itself: you do that on the platform. `update_personnel` changes only a person's name or start date. It can't change roles, sign-in or group membership.
- **Remove or hide:** no tool deletes a record. `update_control` can remove a control's framework mappings. `update_vulnerability` can ignore or snooze a vulnerability, which takes it out of the active queue until you restore it.
- **Change compliance status:** `update_test`, `update_policy` and `add_test_evidence` recalculate a test's or policy's status, as the app does. `revise_policy` and `import_policy_document` add a new version of a policy, and the policy then needs approval again. No tool approves a policy: during an import from another platform, `import_policy_document` can only record an approval made there. No tool publishes anything to your Trust Center.
- **Pay:** no tool makes or changes a payment.

Every change through MCP is recorded in SecureSlate's activity log.

### Skills

| Skill | Description |
| --- | --- |
| `list-tests` | Show failing tests ordered by how many controls depend on them, grouped by whether you can fix them from this repository |
| `fix-test` | Find the failing resources in your code, make the smallest fix, open a pull request and record it on the test, asking before each step |
| `test-remediation` | The rules Claude follows whenever you ask about SecureSlate tests: link to the test, separate the real cause from upkeep such as a missing owner, warn before a change that can break something, and never weaken a security setting to make a test pass |

## Sign-in and access

You sign in to SecureSlate with OAuth when you first connect, and approve what Claude will be able to do. Your SecureSlate sign-in is never shared with Claude.

The plugin adds no access of its own. Every call uses your sign-in, so Claude only sees and changes what your role and your organization's approved scopes allow. Owners and Admins can limit or revoke access at any time in **Settings**, then **MCP**, and every change made through MCP is recorded in SecureSlate's activity log.

Code changes stay in your local repository until you approve a pull request.

## Troubleshooting

- **New tools or filters don't show up:** after SecureSlate or the plugin updates, disconnect SecureSlate and connect it again, so Claude reloads the tool list.
- **"SecureSlate MCP is part of the Ultra plan":** your organization's plan doesn't include MCP. An Owner or Admin can upgrade, or contact SecureSlate.
- **The fix-test skill gives steps instead of a pull request:** it opens a pull request only when Claude is working in the repository that manages the failing resources. Elsewhere, such as Claude in the browser, it gives console steps.

## Resources

- [SecureSlate MCP server guide](https://getsecureslate.com/docs/secureslate-mcp-server): setup for every assistant, scopes and troubleshooting
- [SecureSlate](https://getsecureslate.com)
- [Report an issue](https://github.com/secureslatehq/secureslate-claude-plugin/issues)
- [Privacy policy](https://getsecureslate.com/privacy-policy)

## License

This project is licensed under the terms of the MIT open source license. See the [LICENSE](LICENSE) file for details.
