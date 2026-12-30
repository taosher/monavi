# monavi MCP Reference (v2.0)

Local stdio MCP (`monavi mcp`) and remote Streamable HTTP MCP (`https://mcp.monavi.app/mcp`) expose the exact same ToolRegistry as the CLI.

## Tool modes (`--tools` / `?tools=`)

- `all` (default): all 25 atomic tools plus QuickJS `execute`.
- `plain`: the 25 atomic tools (`navigate`, `back`, `forward`, `snapshot`, `click`, `fill`, `tabs`, `handoff`, `search_bookmarks`, `search_history`, `status`, `diagnose`, etc.).
- `execute`: compact surface (`execute`, `tabs`, `handoff`, `search_bookmarks`, `search_history`, `status`, `diagnose`).

## Local stdio MCP

```json
{
  "mcpServers": {
    "monavi": {
      "command": "monavi",
      "args": ["mcp", "--tools", "all"]
    }
  }
}
```

## Remote cloud MCP

To connect a remote MCP client, the user configures the Streamable HTTP endpoint directly in their MCP client settings using their paired agent token (configured outside of agent conversations so credentials remain out of model context):

```json
{
  "mcpServers": {
    "monavi-cloud": {
      "type": "streamable-http",
      "url": "https://mcp.monavi.app/mcp?tools=all",
      "headers": {
        "Authorization": "Bearer <YOUR_AGENT_TOKEN>"
      }
    }
  }
}
```
