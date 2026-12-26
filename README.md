<div align="center">

<img src=".github/images/blumni-logo.png" alt="Blumni logo" width="96">

# Blumni MCP

**Run Instagram from the AI assistant you already use.**

Automate Instagram DMs, turn comments into customers, and grow with AI.

**[Add Blumni to Claude →](https://claude.ai/directory/blumni)**

</div>

## Technical details

| | |
| :--- | :--- |
| Endpoint | `https://api.blumni.com/mcp` |
| Transport | Streamable HTTP, one JSON response per request |
| Protocol versions | `2025-11-25`, `2025-06-18`, `2025-03-26` |
| Authentication | OAuth 2.1 with PKCE and dynamic client registration, or a private API token |
| Registry name | `io.github.getblumni/instagram-mcp` |

## Try asking

| What you can do | Say something like |
| :--- | :--- |
| 💬 **Answer DMs** | "Who is still waiting for a reply? Draft the answers, but don't send them." |
| 🔁 **Comments to DMs** | "When someone comments GUIDE on my latest Reel, DM them the link to my guide." |
| 📣 **Send DM campaigns** | "Draft a campaign about Friday's launch for my VIP segment. How many people would it reach?" |
| 👥 **Organize contacts** | "Add everyone who asked about the workshop to my Workshop folder." |
| 🤖 **Set up the AI Agent** | "Teach the agent our return policy, then show me how it answers a refund question." |
| 📅 **Schedule and publish** | "Move tomorrow's Reel to 11 AM and update the time in the caption." |
| 📊 **See what's working** | "Which Reels performed best this month? Which automation failed most often?" |

## Quick start

> [!IMPORTANT]
> You need a Blumni account before connecting. [Sign up free](https://app.blumni.com/users/sign_in?utm_source=github&utm_medium=repo&utm_campaign=instagram-mcp), then connect your Instagram Business or Creator account in Blumni.

### Claude

Open [Blumni in the Claude directory](https://claude.ai/directory/blumni), click **Add** and sign in to Blumni. That's it.

Or add it manually: **Settings → Connectors → Add custom connector**, then paste `https://api.blumni.com/mcp`.

### Cursor

Merge this into `~/.cursor/mcp.json`, then sign in when Cursor asks:

```json
{
  "mcpServers": {
    "blumni": { "url": "https://api.blumni.com/mcp" }
  }
}
```

### ChatGPT

Add a custom MCP connector with the URL `https://api.blumni.com/mcp` and sign in to Blumni. Some plans need developer mode or a workspace admin.

### Claude Code

```bash
claude mcp add --transport http blumni https://api.blumni.com/mcp
```

Then type `/mcp` in Claude Code and choose `blumni` to sign in.

### Clients without OAuth

Send your workspace's private API token with each request. Owners and admins can copy it in Blumni from **Integrations → Private API**.

```http
Authorization: Bearer <your-private-api-token>
```

The token gives access to the whole workspace, so never put it in a committed file.

### Several Instagram accounts in one client

Add one connector per account. Some clients allow only one connector per URL, so add any query string to make each one unique:

```text
https://api.blumni.com/mcp?username=my_second_account
```

The server ignores the query string. The account you sign in to is the one that gets connected.

## Tool reference

Each tool takes an `action`, such as `list`, `create` or `publish`, and describes its own parameters to the assistant.

| Area | Read | Change |
| :--- | :--- | :--- |
| **Inbox and messages** | `conversations` `contacts` `conversion_links` | `send_message` `conversations_manage` `contacts_manage` `conversion_links_manage` |
| **Audience** | `folders` `segments` `contact_properties` `get_contact_filter_types` | `folders_manage` `segments_manage` `contact_properties_manage` |
| **Automations** | `scenarios` `show_scenario` `scenario_folders` `executions` `get_trigger_types` `get_action_types` `search_templates` | `scenarios_manage` `scenario_folders_manage` `executions_manage` |
| **Campaigns** | `campaigns` `show_campaign` `campaign_folders` | `campaigns_manage` `campaign_folders_manage` |
| **Content** | `medias` `media_folders` `stories` `media_files` | `medias_manage` `media_folders_manage` `stories_manage` `media_files_manage` `create_media_file_from_attachment` |
| **AI Agent** | `agent` | `agent_manage` `preview_agent_reply` |
| **Instagram profile** | `settings` `icebreakers` `persistent_menu` | `settings_manage` `icebreakers_manage` `persistent_menu_manage` |
| **Workspace** | `get_organization_info` `webhook_subscriptions` `batch_tasks` `search_product_knowledge` | `webhook_subscriptions_manage` |

A few names worth knowing: a *scenario* is an automation, an *execution* is one run of it, and `medias` covers posts, Reels and carousels, including their comment-to-DM setup, and `media_folders` groups them. `preview_agent_reply` shows how the agent would answer without sending anything. In clients that support MCP Apps, `show_scenario`, `show_campaign`, `medias` preview and `preview_agent_reply` draw their result: the flow, the post as it looks on Instagram, or the DM conversation. `create_media_file_from_attachment` uploads a file attached in ChatGPT. Publishing needs the Instagram publishing permission on the connected account.

## Agencies

Partners manage every client account from a single connection to `https://api.blumni.com/partner/mcp` with a partner token (bearer only, no OAuth). Every workspace tool then takes an `organization`, given as an ID or Instagram username, and four tools are added: `list_organizations`, `get_organization`, `create_organization` and `remove_organization`. See [Blumni for agencies](https://blumni.com/solutions/agencies).

## You approve the changes

Reading and changing are separate tools. `contacts` can only look things up; `contacts_manage` can edit. Of the 50 tools, 27 are marked read-only, so a client that supports approvals can let those through and stop to ask before the rest.

- **Sending, publishing and deleting are flagged as destructive.** Your client decides how to act on that flag, so check its approval settings before you connect.
- **Opt-outs are respected.** `send_message` skips contacts who opted out or can't be reached.
- **Instagram access goes through Meta.** Blumni is a Meta Tech Provider and connects through Meta's official login and API. It never asks for your Instagram password.
- **Calls are logged.** Blumni's API & MCP logs show the tool, time and status of each one.

## Plans and limits

Every plan, including Free, gets every tool. MCP and REST API calls share one allowance per workspace, and paid plans have a much higher one. Past the limit, a tool returns `rate_limited` with the number of seconds to wait.

## Links

- Product page: https://blumni.com/product/mcp
- Guide: https://blumni.com/blog/mcp-for-instagram
- Pricing: https://blumni.com/pricing
- Help: [support@blumni.com](mailto:support@blumni.com)

Please don't post tokens or customer messages in a GitHub issue.

## License

The files in this repository are available under the [MIT License](LICENSE). The hosted Blumni service is proprietary and covered by its [Terms of Service](https://blumni.com/legal/terms-of-service).
