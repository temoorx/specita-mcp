# Specita MCP server

Read-only release evidence for coding agents.

[![Specita MCP connector](https://glama.ai/mcp/connectors/com.specita/release-evidence/badges/score.svg)](https://glama.ai/mcp/connectors/com.specita/release-evidence)

[Specita](https://specita.com) tracks releases for teams that ship web apps, APIs, iOS and Android apps. The Specita MCP server lets a coding agent such as Claude Code, Cursor or VS Code Copilot read that evidence while it investigates a problem: which releases exist, what changed in the source, where each build was delivered, and runtime data matched to the exact version.

- **Endpoint:** `https://api.specita.com/mcp`
- **Transport:** Streamable HTTP (remote, nothing to install)
- **Auth:** OAuth 2.1 with PKCE, browser sign-in, one approved workspace per connection
- **Scope:** `specita:read`
- **Registry:** listed in the [official MCP Registry](https://registry.modelcontextprotocol.io) as `com.specita/release-evidence`
- **Docs:** [specita.com/docs/mcp](https://specita.com/docs/mcp)

This repository holds documentation and registry metadata only. The server is hosted by Specita; there is no code to run locally.

## Tools

All tools are read-only (`readOnlyHint: true`). They cannot change Specita records, refresh providers, run analysis, manage billing or deploy.

| Tool | What it does | Inputs |
| --- | --- | --- |
| `products_list` | Find apps and their platforms in the approved workspace | Optional: `limit` (1–50, default 20), `cursor` |
| `releases_list` | List recorded releases, optionally for one app. Returns release IDs and Specita links | Optional: `productId`, `limit` (1–50, default 20), `cursor` |
| `release_investigation_get` | Read a release or one finding: findings, cited source files, repository and comparison commits, deliveries, runtime observations and missing evidence | Required: `releaseId`. Optional: `findingId` |

Your agent discovers the full input and output schemas after it connects.

## Connect

You need a Specita account with access to the workspace you want the agent to read. The free plan includes MCP access.

### Claude Code

```bash
claude mcp add --transport http specita https://api.specita.com/mcp
```

### Cursor

Add to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "specita": {
      "url": "https://api.specita.com/mcp"
    }
  }
}
```

### VS Code

Add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "specita": {
      "type": "http",
      "url": "https://api.specita.com/mcp"
    }
  }
}
```

### Other clients

Add `https://api.specita.com/mcp` as a remote MCP server, choose Streamable HTTP if asked, and use browser OAuth sign-in.

On first use, the agent opens a browser page. Check the agent name and callback, pick one workspace, and approve read access. Passwords and verification codes stay in the browser.

## Check the connection

Ask the agent to call `products_list` with `limit: 5`. An empty list means the connection works but the workspace has no apps yet.

## Fix a finding

1. In Specita, open **Releases**, choose the version, and expand a finding.
2. Select **Copy fix prompt** and paste it into your connected agent, with the matching repository open.
3. The agent calls `release_investigation_get`, reads the evidence, checks the cited code, and proposes a fix through its own repository access.

Specita does not give the agent repository access. Findings and runtime matches are leads for investigation, not proof of cause.

## Security

- Each connection is bound to one user, one client, one workspace and the `specita:read` scope.
- Tokens are opaque and stored only as hashes. Membership is checked on every call.
- Requests have rate limits, and tool responses have size limits.
- Revoke a connection at any time in Specita under **MCP → Your authorized agents**.

## Registry metadata

[`server.json`](server.json) is the entry published to the official MCP Registry.

## Support

Questions or problems: [specita.com](https://specita.com) or open an issue in this repository.
