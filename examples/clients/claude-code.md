# Claude Code

```shell
claude mcp add --transport http zyte https://mcp.zyte.com/v1/mcp
claude mcp login zyte
```

Or run `/mcp` in Claude Code and sign in to Zyte.

Add it for one project only, shared with your team, by putting this in `.mcp.json` at the project root:

```json
{
  "mcpServers": {
    "zyte": { "type": "http", "url": "https://mcp.zyte.com/v1/mcp" }
  }
}
```

Check it works: `Fetch https://example.com with Zyte and tell me the title of the page.`
