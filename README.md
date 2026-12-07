# Omada Plugin

Connect your [Omada](https://www.omada.ws) workspace to **Google Antigravity** (App, CLI, IDE extensions, and Remote Agents), **Claude Code**, and **OpenAI Codex / ChatGPT** over MCP with OAuth 2.1.

## Capabilities

- **Issues & Tickets**: Search, read, create, update, comment on, and organize tasks, stories, bugs, epics, and sub-issues by display ID (e.g., `STY-068`, `BUG-014`).
- **Documents & Knowledge**: Search and read workspace documents, specs, and notes.
- **Workspaces & Collaboration**: Scope queries to your default workspace or pass a `spaceCode` to work across spaces.

## Prerequisites

- An Omada account with API / MCP access enabled for your workspace.

## Authentication

Omada uses **OAuth 2.1** with open **RFC 7591 Dynamic Client Registration (DCR)** over Streamable HTTP (`https://www.omada.ws/api/mcp`).

1. Install and enable the **Omada** plugin in Antigravity or Claude Code.
2. Complete the OAuth sign-in flow in your browser when prompted.
3. No manual API keys or client IDs are required.

## Installation

### Google Antigravity

```bash
agy plugin install https://github.com/MetraTechnologies/omada-plugin
```

### Claude Code

Install directly from GitHub in Claude Code:

```text
/plugin install omada --marketplace MetraTechnologies/omada-plugin
```

Or connect the remote MCP server directly:

```bash
claude mcp add --transport http omada https://www.omada.ws/api/mcp
```

### OpenAI Codex

```bash
codex plugin marketplace add MetraTechnologies/omada-plugin
codex plugin add omada@omada
```

## Example Workflows

- *"List the open issues assigned to me in Omada"*
- *"Fetch `BUG-014` and summarize its comments and sub-issues"*
- *"Search Omada for recent documents related to authentication"*
- *"Create a new story in Omada under `EPC-011`"*

## Local Validation (Antigravity)

Because this is a multi-tool repository (shipping both `.antigravity-plugin/plugin.json` and `.claude-plugin/plugin.json`), validate without `--strict` (or filter expected other-tool warnings on `.mcp.json`):

```bash
agy plugin validate ./clients/plugin
agy plugin install ./clients/plugin
agy plugin list
```

## Privacy & Support

- **Privacy Policy:** https://www.omada.ws/privacy-policy
- **Documentation:** https://www.omada.ws/docs
