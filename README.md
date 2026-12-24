# Atune Agent Plugin & Remote MCP

Official **Remote MCP Server (Streamable HTTP + OAuth 2.1)** configuration and **Agent Skill (`atune-feedback`)** for [Atune](https://atune.dev).

Connect once via OAuth 2.1 (Google or Email OTP — no manual API keys, automatic default workspace provisioning for new users) and manage the entire user feedback lifecycle without leaving your AI coding agent:

- **Zero-Web Onboarding**: Create projects & feedback collection links directly from your IDE.
- **Automated Codebase Integration**: Retrieve exact URL parameter rules (`user_id`, 6-language `lang` mapping) and wire a single feedback entry into your app.
- **Feedback Triage & Bug Resolution**: Fetch incoming user feedback, inspect full details & reply threads, debug issues against your local codebase, and draft official replies (with explicit developer confirmation before sending public emails).
- **Analytics**: Query volume, resolution rate, priority/channel distribution, and satisfaction scores.

---

## Quick Install

### 1. Remote MCP Only (Works in Every MCP Client)

- **Endpoint**: `https://atune.dev/api/mcp`
- **Auth**: OAuth 2.1 (PKCE `S256` + Dynamic Client Registration, auto-discovered via `https://atune.dev/.well-known/oauth-protected-resource`)

**Claude Code**:
```bash
claude mcp add --transport http atune https://atune.dev/api/mcp
```

**Cursor / Windsurf / Antigravity (`mcp.json`)**:
```json
{
  "mcpServers": {
    "atune": {
      "type": "http",
      "url": "https://atune.dev/api/mcp"
    }
  }
}
```

### 2. Install Skill (`skills.sh` — 50+ Coding Agents)

```bash
npx skills add atune-dev/atune-agent
```

### 3. Install Full Plugin (Remote MCP + Skill Bundle)

- **Claude Code**:
  ```bash
  claude plugin marketplace add atune-dev/atune-agent
  claude plugin install atune@atune-plugins
  ```
- **Cursor / Open Agent Plugins**: Point your plugin directory or marketplace at `https://github.com/atune-dev/atune-agent`.

---

## Included Capabilities

### 12 MCP Tools
- **Account**: `get_account_context`
- **Projects & Links**: `list_projects`, `create_project`, `list_feedback_links`, `create_feedback_link`, `update_feedback_link`
- **Integration Spec**: `get_integration_spec`
- **Feedback & Replies**: `list_feedback`, `get_feedback_detail`, `reply_feedback`, `update_feedback`
- **Analytics**: `get_analytics`

### 3 Built-in MCP Prompts
- `integrate_feedback`: Create/find your Atune project & link and wire it into the current repository.
- `triage_feedback`: Pull open feedback, correlate bug reports with local code, and draft replies for confirmation.
- `feedback_summary`: Generate an executive feedback digest over a custom time window.

---

## Repository Manifests

| File | Target Ecosystem |
| :--- | :--- |
| `server.json` | [Official MCP Registry](https://registry.modelcontextprotocol.io) (`mcp-publisher`) |
| `.mcp.json` | Shared Remote HTTP MCP config (`https://atune.dev/api/mcp`) |
| `plugin.json` | Open Agent Plugins Standard (`agent-plugins.org`, Codex, etc.) |
| `.claude-plugin/plugin.json` & `marketplace.json` | Claude Code & Claude Official Directory |
| `.cursor-plugin/plugin.json` | Cursor Marketplace |
| `skills/atune-feedback/SKILL.md` | Agent Skills (`agentskills.io` / `skills.sh`) |

---

## Marketplace Publishing Commands

- **Official MCP Registry**:
  ```bash
  mcp-publisher login github
  mcp-publisher publish
  ```
- **skills.sh**: Automatically indexed on first `npx skills add atune-dev/atune-agent`.
- **Claude & Cursor Directories**: Submit `https://github.com/atune-dev/atune-agent` to `claude.ai/directory/manage` and `cursor.com/marketplace`.

## License

MIT
