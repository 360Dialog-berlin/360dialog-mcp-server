<img src="images/360dialog-icon.png" alt="360Dialog logo" width="96">

# 360Dialog MCP

Learn how to manage your 360Dialog account using an AI agent

Connect your AI agent to 360Dialog's [Model Context Protocol (MCP)](https://modelcontextprotocol.io/docs/getting-started/intro) server and manage WhatsApp infrastructure with ease.

## Introduction

360Dialog MCP is a hosted server that gives AI agents secure, fine-grained access to your 360Dialog account. It is designed to work with popular AI assistants like Claude, Claude Code, Cursor, Codex, VS Code, and more.

### Benefits

* **Ease of access —** Effortlessly manage assets using natural language
* **Faster troubleshooting —** See a number's status, quality rating, messaging limit, verification and policy violations in one answer
* **AI-powered flows —** Offload existing manual account management flows to AI agents
* **Fine-grained access control —** Select which scopes to allow during connection
* **UI/JSON previews —** View template previews, analytics charts, and example Messaging API JSON

### Capabilities

* **Sign up and onboard numbers —** Get a sign-up link, check whether a number is eligible, connect it and track it until it's live
* **Manage your company details —** View and update the company details on your 360Dialog account
* **Manage channels —** List your numbers and flag issues that block sending, like quality rating, messaging limits or policy violations.
* **Inspect and edit channel profiles —** View and update profiles, display names, business usernames and catalog settings
* **Block and unblock users —** See who is blocked from messaging your number, and block or unblock WhatsApp users
* **Manage WhatsApp templates —** Create, preview, list and delete templates, and get sample send JSON
* **Configure webhooks —** Read, set and test webhook URLs per channel
* **Track usage —** View messages sent, delivered and billed, and call volume and cost, per number
* **Query balance and invoices —** View balances, transactions, invoices, subscriptions and auto top-up settings, see what a top-up would cost, and get links to add a card or pay an invoice
* **Manage API keys —** Generate API keys for your numbers and see which numbers already have one
* **Share numbers with your partner —** Let your partner manage API keys for selected numbers
* **Manage security settings —** Manage your IP allowlist and view your webhook signing secret
* **Manage users —** List users, invite new ones, change roles and remove access
* **Manage numbers —** Move data to a local storage region, change billing currency, and cancel or reactivate numbers
* **Move to a new partner —** Check whether your numbers can move to another partner, request the move and track its status
* **Set up** [**Meta Business Agent**](https://docs.360dialog.com/docs/mba/meta-business-agent) **—** Check eligibility, onboard, configure, test and review the agent on your numbers
* [**Work in your inbox**](https://docs.360dialog.com/docs/inbox/overview) **—** Search, read, manage and reply to conversations
* **Search documentation —** Look up the public client documentation
* **Follow guided workflows —** Load curated skills and guides
* **Check platform status —** See whether 360Dialog or WhatsApp has an outage, and subscribe to status updates
* **Test on the sandbox —** Register a phone number for test messages and webhook events

## Quickstart

### Connect to MCP

360Dialog MCP is a streamable HTTP server. Any AI tool that has an MCP client, supports the streamable HTTP protocol, and remote MCP servers can connect to it by adding the server's URL:

```
https://mcp.360dialog.com/mcp
```

**VS Code (GitHub Copilot)** users can add this to `.vscode/mcp.json`, or to their user configuration with **MCP: Open User Configuration** from the Command Palette:

```json
{
  "servers": {
    "360dialog": {
      "type": "http",
      "url": "https://mcp.360dialog.com/mcp"
    }
  }
}
```

**GitHub Copilot CLI** users can run `/mcp add` in a session, or add this to `~/.copilot/mcp-config.json`:

```json
{
  "mcpServers": {
    "360dialog": {
      "type": "http",
      "url": "https://mcp.360dialog.com/mcp",
      "tools": ["*"]
    }
  }
}
```

**Claude Code** users can run this command to connect to the MCP server:

```shell
claude mcp add --transport http 360dialog https://mcp.360dialog.com/mcp
```

**Codex** users can run this command to connect to the MCP server:

```shell
codex mcp add 360dialog --url https://mcp.360dialog.com/mcp
```

You may need to restart the AI tool afterwards for the changes to take effect.

### Start Authentication

After adding the MCP server and restarting your MCP client, you will either:

1. Be taken to the 360Dialog MCP consent page, or
2. Be asked by your AI tool to authenticate with the MCP server.

Some tools work without logging in: documentation search and skills. If you only use those, your agent will ask you to log in the first time you call a tool that needs an account.

Steps to start or re-attempt authentication with the MCP server vary.

For **VS Code,** start the server from `mcp.json` or with **MCP: List Servers**, and follow the sign-in prompt.

For **Claude Code,** use the `/mcp` command to list your MCP servers. Select **`360dialog`** from the list, and select **`Authenticate`**.

For **Codex,** use the following command to log in:

```shell
codex mcp login 360dialog
```

### Authorize Scopes

Before the log in screen, you will be asked to review the access request and pick scopes you want to grant.

<img src="images/consent-page.png" alt="360Dialog consent page showing the client name and redirect URL" width="375">

Inspect the redirect URL and ensure it is a link you trust. If it is an untrusted link (e.g. unknown non-localhost URL), click **Decline.** Otherwise, select which scopes you would like to grant:

<img src="images/scope-selection.png" alt="Scope selection on the consent page" width="375">

Denying scopes will hide corresponding tools from the AI agent. If `write:channels` is denied, the AI agent will not be shown the `set_display_name` tool.

After selecting/deselecting scopes, click **Accept.**

<img src="images/approve-access.png" alt="Buttons to decline or accept the access request" width="375">

### Log In

Log into your account via email and password, or with Google, Facebook, or Microsoft:

<img src="images/log-in.png" alt="360Dialog login page" width="375">

If you have access to multiple accounts under the same login, you may be prompted to select an organization. Select the organization you would like to manage to continue.

### Test the MCP

Use this example prompt in Claude, Cursor, or your own agent once the server is connected to ensure the connection works:

```
List my channels in 360Dialog, and tell me whether the webhook is configured for the first channel.
```

Typical tool flow will be:

1. `get_self` — Get identity and account context
2. `list_channels` — Discover available channels
3. `get_webhook` — Read live webhook configuration

If the tools do not work, attempt to reconnect to the 360Dialog MCP.

You may now start integrating AI agents into your WhatsApp Business Account management flows.
