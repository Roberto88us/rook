# Rook

Personal AI ops agent for Antonio Manglaviti. Runs on Mac Mini, reached via Telegram through n8n, orchestrates Nexus CRM + QuickBooks Online operations.

## Architecture
- **Interface**: Telegram bot → n8n webhook
- **Orchestrator**: Claude Code (Sonnet 4.6) via SSH
- **Integrations**: Nexus CRM (2 workspaces), QBO MCP, Gmail (pending)
- **Subagents**: nexus-agent, qbo-agent, gmail-agent, codex-bridge
- **Skills**: self-writing SOP library at `.claude/skills/`

## Structure
- `.claude/agents/` — subagent definitions
- `.claude/skills/` — skills library (auto-expanding)
- `.claude/commands/` — slash commands
- `CLAUDE.md` — top-level operating instructions
- `.mcp.json` — MCP server config (tokens stripped for git)

## Setup
Not for public consumption. Client-specific.
