# AYBIZA agent skills

Agent skills for [AYBIZA](https://aybiza.com). A skill teaches your AI agent, such as your coding assistant or AI
client, how to work with your AYBIZA workspace.

| Skill | What it does |
|---|---|
| [`aybiza`](skills/aybiza/SKILL.md) | Connects your agent to your AYBIZA workspace over MCP, to read and update CRM records, search your knowledge base and start automations |

## Install

**Claude Code, as a plugin.** The plugin brings the skill and the AYBIZA MCP server together. In
Claude Code:

```
/plugin marketplace add aybizaos/aybiza-skills
/plugin install aybiza@aybiza
```

Or in a terminal:

```
claude plugin install aybiza --marketplace aybizaos/aybiza-skills
```

Then run `/mcp` in a Claude Code session, choose aybiza, and sign in in the browser. Be signed in
to `app.aybiza.com` in that browser first. On AYBIZA's sign-in page you choose what Claude may do: everything you can do, or only the permissions you tick.

**Gemini CLI, as an extension.** The extension brings the skill and the AYBIZA MCP server together:

```
gemini extensions install https://github.com/aybizaos/aybiza-skills
```

**Any other MCP client.** Add the server address `https://app.aybiza.com/mcp` (streamable HTTP) and
sign in when the client asks; [`llms-install.md`](llms-install.md) has the settings block.

**Any agent, the skill alone:**

```
npx skills add aybizaos/aybiza-skills --skill aybiza
```

Or copy `skills/aybiza/` into your agent's skills folder.

## What this repository holds

Plain text only: the skill's instructions, the plugin's description, and the address of the AYBIZA
MCP server (`.mcp.json`, `gemini-extension.json`, and `server.json` for the MCP Registry). No code runs on install, and no key
or secret is stored here. You sign in, or you create your own key in your AYBIZA workspace and keep
it in your own client.

## Security

To report a security issue, email security@aybiza.com.
