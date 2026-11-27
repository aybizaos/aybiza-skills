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

Claude Code then opens AYBIZA's sign-in page in your browser. Be signed in to `app.aybiza.com` in
that browser first. On that page you choose what Claude may do: everything you can do, or only the
permissions you tick.

**Any agent, the skill alone:**

```
npx skills add aybizaos/aybiza-skills --skill aybiza
```

Or copy `skills/aybiza/` into your agent's skills folder.

## What this repository holds

Plain text only: the skill's instructions, the plugin's description, and the address of the AYBIZA
MCP server (`.mcp.json`, and `server.json` for the MCP Registry). No code runs on install, and no key
or secret is stored here. You sign in, or you create your own key in your AYBIZA workspace and keep
it in your own client.

## Security

To report a security issue, email security@aybiza.com.
