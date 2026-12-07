# SecureSlate Plugin for Claude Code

The official Claude Code plugin for [SecureSlate](https://getsecureslate.com). It connects Claude to the **[SecureSlate MCP server](https://getsecureslate.com/docs/secureslate-mcp-server)**, so you can see which compliance tests are failing and why, and fix them from your repository with code changes, pull requests and evidence, without leaving your Claude Code session.

> [!NOTE]
> Before connecting, check the following:
>
> **Plan:** MCP is included on the SecureSlate Ultra plan. On other plans, contact SecureSlate.
>
> **MCP turned on:** an Owner or Admin turns on MCP for your organization in SecureSlate under **Settings**, then **MCP**, and chooses which scopes assistants may use.
>
> **SecureSlate role:** Owners, Admins, Editors and View-only Admins can connect. Members and Auditors can't. You only ever see and change what your role allows in SecureSlate.

---

## Features

### SecureSlate MCP server

The plugin connects Claude Code to SecureSlate's hosted MCP server. There's nothing to run locally:

```
https://mcp.getsecureslate.com/mcp
```

This gives Claude tools to:

- **Remediate failing tests:** rank failing tests by how many controls and frameworks depend on them, see the failing resources and failed conditions behind each one, and get the steps to fix it
- **Manage controls and frameworks:** check readiness for SOC 2, ISO 27001, HIPAA, GDPR and more, browse controls and their framework mappings, and see the tests linked to each
- **Keep evidence current:** list the evidence on each test, attach new evidence to document tests, and set a test's owner and review interval
- **Close policy gaps:** find missing, unapproved and overdue policies and who owns them
- **Track risks and vendors:** review the risk register and vendor due diligence, log new risks and vendors, and update owners, treatment and risk levels
- **Watch vulnerabilities:** surface open findings from your scans, connected clouds and repositories
- **Follow up with people:** see personnel, groups and access, and create tasks for the right owner

Write tools need the matching scope and a role that allows the change, and Claude asks before using them.

### Slash commands

| Command | Description |
| --- | --- |
| `/secureslate:list-tests [framework or integration]` | Show failing tests ordered by how many controls depend on them, grouped by whether you can fix them from this repository |
| `/secureslate:fix-test <test ID, link or name>` | Find the failing resources in your code, make the smallest fix, open a pull request and record it on the test, asking before each step |

The plugin also brings the rules Claude follows whenever you ask about SecureSlate tests: link to the test, separate the real cause from upkeep such as a missing owner, warn before a change that can break something, and never weaken a security setting to make a test pass.

---

## Installation (Claude Code)

### 1. Add the marketplace

```
/plugin marketplace add secureslatehq/secureslate-claude-plugin
```

### 2. Install the plugin

```
/plugin install secureslate@secureslate
```

### 3. Reload plugins

```
/reload-plugins
```

This loads the plugin and starts the MCP server without restarting Claude Code.

### 4. Authenticate

In Claude Code, run `/mcp` and select **secureslate**. A browser window opens SecureSlate's consent page: check what Claude will be able to do and click **Approve**.

## Claude Desktop and Cowork

Open the plugin settings, add the marketplace `secureslatehq/secureslate-claude-plugin` and install **SecureSlate**. Connect it when prompted and approve the request in SecureSlate.

## Manual setup

Prefer to connect without the plugin? Claude Code, Claude, ChatGPT, Cursor and VS Code can all use the server directly. For Claude Code:

```
claude mcp add --transport http secureslate https://mcp.getsecureslate.com/mcp
```

For every assistant, see the [SecureSlate MCP server guide](https://getsecureslate.com/docs/secureslate-mcp-server).

## Authentication and access

All connections use **OAuth** against the MCP server. There are no API keys or tokens to manage, and your SecureSlate password is never shared with Claude.

The plugin adds no access of its own. Every call uses your sign-in, so Claude only sees and changes what your role and your organization's approved scopes allow. Owners and Admins can limit or revoke access at any time in **Settings**, then **MCP**, and every change made through MCP is recorded in SecureSlate's activity log.

Code changes stay in your local repository until you approve a push or pull request.

## Troubleshooting

- **New tools or filters don't show up:** after SecureSlate or the plugin updates, run `/mcp`, disconnect **secureslate** and connect again (or restart Claude Code), so the client reloads the tool list.
- **"SecureSlate MCP is part of the Ultra plan":** your organization's plan doesn't include MCP. An Owner or Admin can upgrade, or contact SecureSlate.
- **`/secureslate:fix-test` gives steps instead of a pull request:** it opens a pull request only in Claude Code, in the repository that manages the failing resources. Elsewhere, such as Claude in the browser, it gives console or CLI steps.

## Resources

- [SecureSlate MCP server guide](https://getsecureslate.com/docs/secureslate-mcp-server): setup for Claude, Claude Code, ChatGPT, Cursor and VS Code, scopes and troubleshooting
- [SecureSlate](https://getsecureslate.com)
- [Report an issue](https://github.com/secureslatehq/secureslate-claude-plugin/issues)
- [Privacy policy](https://getsecureslate.com/privacy-policy)

## License

This project is licensed under the terms of the MIT open source license. See the [LICENSE](LICENSE) file for details.
