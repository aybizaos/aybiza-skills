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

**Any other MCP client.** Add the server address `https://app.aybiza.com/mcp/connector` (streamable HTTP) and
sign in when the client asks; [`llms-install.md`](llms-install.md) has the settings block.

**Any agent, the skill alone:**

```
npx skills add aybizaos/aybiza-skills --skill aybiza
```

Or copy `skills/aybiza/` into your agent's skills folder.

## Connect Claude, ChatGPT or Codex directly

Each client connects to your AYBIZA workspace over MCP at one address:

```
https://app.aybiza.com/mcp/connector
```

That address offers the everyday tools: contacts, deals, notes, tasks, projects, calls, website chats,
tickets, knowledge, agents, the calendar and reports. `https://app.aybiza.com/mcp` offers every tool you
can use, settings and administration included, for a client that handles a long tool list.

The client signs in to AYBIZA as you. Be signed in to `app.aybiza.com` in the browser you will use.
AYBIZA then opens a page that asks what the client may do: everything you can do, or only the
permissions you tick. A client never does more than you can do yourself.

**Use a business plan.** Connect from Claude Team or Enterprise, or ChatGPT Business, Enterprise or
Edu. On those plans an admin decides which connectors exist and which actions ask first. Your AI
vendor handles what the client reads under your own agreement with that vendor.

**Keep health and card data out.** Do not use the connection for patient health information or
payment card numbers.

**Claude, on the web and the desktop app**

1. An owner adds AYBIZA once for the organization. Go to **Organization settings** >
   **Connectors** > **Add** > **Custom** > **Web**. Name it AYBIZA, enter the address, press
   **Continue**, then **Add**.
2. Each member connects it. Go to **Customize** > **Connectors**, find AYBIZA, press **Connect**,
   and approve on the AYBIZA page.
3. An owner can set each AYBIZA tool to **Always allow**, **Always ask** or **Blocked** on the
   connector's **Tools** tab.

**ChatGPT**

1. An admin or owner adds AYBIZA. Go to **Plugins**, press the plus button, then **Add custom MCP
   server**. Name it AYBIZA, enter the address, set up its sign-in, tick **I understand and want
   to continue**, and press **Create as a plugin**.
2. Each member signs in to AYBIZA the first time ChatGPT uses it.

**Codex**

```
codex mcp add aybiza --url https://app.aybiza.com/mcp/connector
codex mcp login aybiza
```

**What you can ask.** For example:

- `Show my open deals and who owns each one.`
- `Show my open tasks and who each one is for.`
- `Add a note to Dana Reyes: she wants a quote by Friday. Then create a task for me to send it.`

A list, a record, a call or a chart comes back as the same card your workspace shows. Email
addresses and phone numbers are placeholders unless an owner or admin gives one connection the full
ones on the sign-in page. Plans, upgrades and payments stay in your workspace.

**Change or remove a connection.** Ask AY in your workspace to list your connected applications.
Open one to take away a permission, or to disconnect it.

**Help and privacy.** Write to support@aybiza.com. The privacy policy is at
<https://aybiza.com/privacy>.

## What this repository holds

Plain text only: the skill's instructions, the plugin's description, and the address of the AYBIZA
MCP server (`.mcp.json`, `gemini-extension.json`, and `server.json` for the MCP Registry). No code runs on install, and no key
or secret is stored here. You sign in, or you create your own key in your AYBIZA workspace and keep
it in your own client.

## Security

To report a security issue, email security@aybiza.com.
