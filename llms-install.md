# Installing the AYBIZA MCP server

AYBIZA is a remote MCP server. Nothing is installed or run on your computer.

Add the server to your client's MCP settings:

```json
{
  "mcpServers": {
    "aybiza": {
      "type": "streamableHttp",
      "url": "https://app.aybiza.com/mcp/connector"
    }
  }
}
```

When the client first connects, AYBIZA opens its sign-in page in your browser. Sign in with your AYBIZA account,
then choose what the client may do: everything you can do, or only the permissions you tick. No key or secret goes
in the settings.

To teach the client how to work with AYBIZA, also add the skill in `skills/aybiza/`.
