# SecureSlate plugin for Claude Code: maintainer notes

What's here:
- `.claude-plugin/plugin.json`: the plugin manifest.
- `.claude-plugin/marketplace.json`: makes this repo its own marketplace.
- `.mcp.json`: the SecureSlate MCP server.
- `skills/`: `list-tests` and `fix-test` (slash commands), and `test-remediation` (picked up automatically when someone asks about SecureSlate tests).

The skills call these MCP tools: `get_failing_tests_by_audit_impact`, `get_test_remediation`, `list_tests` and `add_test_note`. If a tool's name, arguments or output fields change in the SecureSlate repo (`frontend/src/lib/mcp/`), update the skills in the same release.

## Check before every change

```bash
claude plugin validate .
```

It should pass with no warnings.

## Try it locally

Load the plugin from disk without installing it:

```bash
claude --plugin-dir /path/to/secureslate-claude-plugin
```

Then check:
- `/help` lists `/secureslate:list-tests`, `/secureslate:fix-test` and `/secureslate:test-remediation`.
- `/mcp` lists **secureslate**. Sign in.

Run `/reload-plugins` after editing to pick up changes.

To test against another SecureSlate environment, change the URL in `.mcp.json` in your local copy only. Don't commit it.

## Test the real install

This covers what customers run: the marketplace file, the copy into Claude Code's plugin cache, and loading from there.

```
/plugin marketplace add secureslatehq/secureslate-claude-plugin@<branch>
/plugin install secureslate@secureslate
```

Then repeat the checks above, and run both slash commands against a dev organization with failing automated tests.

## Releasing

Bump `version` in `.claude-plugin/plugin.json` (semver) and tag the commit `v<version>`.
