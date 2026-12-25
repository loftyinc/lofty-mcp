<p align="center">
  <img src="assets/lofty-icon.png" alt="Lofty" width="96">
</p>

<h1 align="center">Lofty MCP Server</h1>

<p align="center">
  <b>The official Model Context Protocol (MCP) server for <a href="https://lofty.com">Lofty</a>, the real estate CRM.</b><br>
  Connect ChatGPT, Claude, Cursor and other AI assistants to your leads, tasks, transactions, listings and website.
</p>

<p align="center">
  <a href="https://chatgpt.com/plugins/plugin_asdk_app_6aa1121df1b08191b5d69ef142b9ee42?q=Lofty"><b>Add to ChatGPT</b></a> ·
  <a href="https://claude.ai/directory/lofty"><b>Add to Claude</b></a> ·
  <a href="https://developer.lofty.com/mcp/overview"><b>Documentation</b></a> ·
  <a href="https://lofty.com"><b>Lofty.com</b></a>
</p>

---

The Lofty MCP server is hosted and maintained by Lofty. There is nothing to install or run yourself: point your AI client at the endpoint and sign in with your Lofty account.

| | |
|---|---|
| **Endpoint** | `https://mcp.lofty.com/mcp` |
| **Transport** | Streamable HTTP |
| **Authentication** | OAuth 2.0 with PKCE, or a Lofty API key |

This repository holds the setup guide and the server's registry metadata. The server's source code is not published here.

## What you can ask

- "Which new leads came in this week, and who hasn't been contacted yet?"
- "Summarize my recent calls, texts and emails with Sarah Johnson."
- "Create a follow-up call task for Sarah tomorrow at 2 pm."
- "Draft a text to confirm tomorrow's showing, and let me check it before you send it."
- "How many transactions do we have in each stage?"
- "Set up a property alert for this buyer: 3 bedrooms, under $500k."
- "Check the SEO of my Lofty website and suggest better page titles."

## Get started

You need a Lofty account. Don't have one? Connect the server and ask to start a free 14-day trial, or visit [lofty.com](https://lofty.com).

### ChatGPT

[Install the Lofty app](https://chatgpt.com/plugins/plugin_asdk_app_6aa1121df1b08191b5d69ef142b9ee42?q=Lofty), then sign in to Lofty when asked.

### Claude (web, desktop and mobile)

[Add the Lofty connector](https://claude.ai/directory/lofty), click **Connect**, and sign in to Lofty. On Team and Enterprise plans, an admin adds the connector first.

### Claude Code

There are three ways to connect. Pick one.

**Option 1: use your claude.ai connector (recommended).** If you sign in to Claude Code with a claude.ai account, [add the Lofty connector](https://claude.ai/directory/lofty) there once and Claude Code picks it up. Run `/mcp` and look for **claude.ai Lofty**. If it isn't listed, run `/status` to check that you are signed in with your claude.ai subscription rather than an Anthropic API key or a third-party provider such as Amazon Bedrock.

**Option 2: add the server and sign in with OAuth.** Use this if you run Claude Code with an Anthropic API key or a third-party provider:

```bash
claude mcp add --transport http \
  --client-id 1wzhz7fnrr8qo --callback-port 8765 \
  lofty https://mcp.lofty.com/mcp
```

Then run `/mcp` in a session, choose **lofty**, sign in to Lofty in the browser and click **Authorize**. Claude Code stores the sign-in and refreshes it for you.

- Keep the client ID and port exactly as shown. They are registered with Lofty, and a different port fails with a redirect mismatch.
- No client secret is needed.

**Option 3: use a Lofty API key.** Use this for CI and other places without a browser. Create the key in Lofty under **Settings → Integrations → API**, set it as `LOFTY_CUSTOMER_KEY`, then run:

```bash
claude mcp add --transport http lofty https://mcp.lofty.com/mcp \
  --header "Authorization: Bearer $LOFTY_CUSTOMER_KEY"
```

**Check that it works.** Run `claude mcp list`, then ask Claude Code something like "How many leads did I get this week?". It should call `search_leads`.

By default, `claude mcp add` sets the server up for the current project only. Add `--scope user` to use Lofty in all your projects. Don't combine option 1 with option 2 or 3: a server you add yourself at the same address hides the claude.ai connector.

### Cursor

The clients below use an API key, which you create in Lofty under **Settings → Integrations → API**. Treat it like a password: it acts as you, and it should never be committed to a repository.

Add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "lofty": {
      "url": "https://mcp.lofty.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_KEY" }
    }
  }
}
```

### VS Code

Add this to `.vscode/mcp.json`. VS Code asks for the key and keeps it in its secret store:

```json
{
  "inputs": [
    {
      "id": "lofty-key",
      "type": "promptString",
      "description": "Lofty API key",
      "password": true
    }
  ],
  "servers": {
    "lofty": {
      "type": "http",
      "url": "https://mcp.lofty.com/mcp",
      "headers": { "Authorization": "Bearer ${input:lofty-key}" }
    }
  }
}
```

### Codex CLI

Set `LOFTY_CUSTOMER_KEY` in your environment, then add this to `~/.codex/config.toml`:

```toml
[mcp_servers.lofty]
url = "https://mcp.lofty.com/mcp"
bearer_token_env_var = "LOFTY_CUSTOMER_KEY"
```

### Other clients

Any MCP client that supports Streamable HTTP works. See [Connect your client](https://developer.lofty.com/mcp/connect-client) and [Authentication](https://developer.lofty.com/mcp/authentication).

## Tools

Tools whose names start with `search_` only read data. See the [tool reference](https://developer.lofty.com/mcp/tool-overview) for details.

| Area | Read | Write |
|---|---|---|
| **Leads** | `search_leads`, `search_lead_activities` | `manage_leads`, `bulk_lead_action` |
| **Property alerts and market snapshots** | `search_leads` | `create_saved_search`, `update_saved_search`, `pause_saved_searches`, `resume_saved_searches`, `delete_saved_search` |
| **AI lead insights** | `search_lead_insights` | `generate_lead_insight` |
| **AI sales agent** | `search_sales_agent` | `manage_sales_agent` |
| **Messages** | `search_lead_activities` | `send_message` (to a lead), `notify_agent` (to a teammate) |
| **Tasks, calendar and showings** | `search_tasks` | `manage_tasks` |
| **Transactions** | `search_transactions` | `manage_transactions` |
| **Listings** | `search_listings` | |
| **Website content and blog** | `search_site_content`, `search_site_blog`, `search_feature_areas` | `manage_site_content`, `manage_site_blog`, `manage_feature_areas` |
| **Website building** | `search_site_build`, `search_site_templates` | `manage_site` |
| **Website SEO, traffic and leads** | `search_site_audit`, `search_site_analytics`, `search_site_leads` | `manage_page_seo` |
| **Team settings** | `search_team_config` | `manage_team_config` |
| **Webhooks** | `search_webhooks` | `manage_webhooks` |
| **Trial and feedback** | | `start_free_trial`, `send_feedback` |

Some tools depend on your Lofty package and your role.

## Permissions and safety

- **Your permissions apply.** The assistant acts as the Lofty user who connected it and cannot reach records that user cannot open in Lofty.
- **One scope covers reading and writing.** A connected assistant can change data as well as read it.
- **High-impact actions ask first.** Sending a message, moving leads to trash or publishing website changes returns a summary to approve before it runs. Some smaller changes, such as adding a note, run right away. See [Confirmation tiers](https://developer.lofty.com/mcp/guides/confirmation-tiers).
- **Check for the official server.** Lofty's server is `https://mcp.lofty.com/mcp`. Lofty does not maintain third-party servers with similar names, so review them carefully before giving them your API key.

## Related

- [Lofty plugin for Claude](https://github.com/loftyinc/lofty-plugin): this server plus skills for building, editing and improving your Lofty website
- [Lofty developer documentation](https://developer.lofty.com)
- [Troubleshooting](https://developer.lofty.com/mcp/guides/troubleshooting)

## Support

[Contact Lofty support](https://lofty.com/contact-us). Please don't post API keys or client information in GitHub issues.

[Privacy policy](https://lofty.com/privacy-terms?from=privacy) · [Terms of service](https://lofty.com/privacy-terms?from=terms)

## License

The contents of this repository are licensed under the [Apache License 2.0](LICENSE). Use of the Lofty service is governed by Lofty's terms of service.
