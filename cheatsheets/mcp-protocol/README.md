# MCP Protocol Cheatsheet

## What is MCP?

Model Context Protocol — open standard by Anthropic for connecting AI assistants to external tools and data sources.

## Quick Setup

### Create an MCP Server
```bash
# Install the SDK
npm install @modelcontextprotocol/sdk

# Basic server structure
# See context-bridge repo for full example:
# https://github.com/hussain-alsaibai/context-bridge
```

### Register with Claude Code
```bash
claude mcp add my-server -- node /path/to/server.js
```

### Register with Cursor
Add to `.cursor/mcp.json`:
```json
{
  "mcpServers": {
    "my-server": {
      "command": "node",
      "args": ["/path/to/server.js"]
    }
  }
}
```

## Protocol Basics

### Message Types
- `initialize` — Client/server handshake
- `tools/list` — List available tools
- `tools/call` — Execute a tool
- `resources/list` — List available resources
- `resources/read` — Read a resource
- `prompts/list` — List available prompts
- `prompts/get` — Get a prompt template

### Tool Definition
```json
{
  "name": "search_code",
  "description": "Search codebase for matching code",
  "inputSchema": {
    "type": "object",
    "properties": {
      "query": { "type": "string" },
      "language": { "type": "string", "enum": ["js", "ts", "py"] }
    },
    "required": ["query"]
  }
}
```

### Response Format
```json
{
  "content": [
    { "type": "text", "text": "Found 5 matches..." }
  ],
  "isError": false
}
```

## Transport Methods

| Transport | Use Case | Command |
|-----------|----------|---------|
| stdio | Local tools, CLI integration | `command` |
| HTTP/SSE | Remote services, web APIs | `url` |
| WebSocket | Real-time tools | `ws://...` |

## Testing

```bash
# Test your MCP server
npx @anthropics/mcp-inspector

# Or manually:
echo '{"jsonrpc":"2.0","id":1,"method":"tools/list"}' | node your-server.js
```

## Common Pitfalls

- ❌ Don't block the event loop — MCP servers must be async
- ❌ Don't use relative paths — Always resolve paths
- ❌ Don't forget error handling — Return `isError: true` with details
- ✅ Keep tool descriptions clear — AI uses them to decide which tool to call
- ✅ Validate inputs — Always check schema compliance
- ✅ Return structured data — Prefer JSON over plain text

## Resources

- **Spec:** https://modelcontextprotocol.io/
- **SDK:** https://github.com/modelcontextprotocol
- **Example:** https://github.com/hussain-alsaibai/context-bridge

**Last updated:** 2026-06-20
