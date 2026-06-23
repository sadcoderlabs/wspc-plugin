# wspc plugin for Claude Code

Connects Claude Code to [wspc](https://wspc.ai) — manage your todos, calendar,
email, and organization through the wspc MCP server.

The plugin bundles a single remote MCP server (`https://mcp.wspc.ai/mcp`). On
first use, Claude Code walks you through the wspc OAuth flow in your browser;
no API keys or local setup required.

## Install

From the community marketplace:

```
/plugin marketplace add anthropics/claude-plugins-community
/plugin install wspc@claude-community
```

## What you get

Once connected, Claude can read and act on your wspc data through MCP tools,
including:

- **Todos** — create, list, update, complete, and organize tasks and projects
- **Calendar** — list, create, and update events
- **Email** — read, send, and manage messages, aliases, and domains
- **Org** — manage members and invites

The live tool list is the authoritative contract; run `/mcp` in Claude Code to
inspect the connected tools.

## License

MIT
