# The Braze MCP server

> Learn about the Braze MCP server, a secure remote connection that lets AI tools like Claude and Cursor access non-PII Braze data to answer questions, analyze trends, provide insights, and create content.

## What is Model Context Protocol (MCP)?

​​Model Context Protocol, or MCP, is a standard that lets AI agents connect to and work with data from another platform. It has two main parts:

- **MCP client:** The application where the AI agent runs, such as Cursor or Claude.
- **MCP server:** A service provided by another platform, like Braze, that defines which tools the AI can use and what data it can access.

## About the Braze MCP server

After [setting up the Braze MCP server], you can connect AI tools like agents, assistants, and chatbots directly to Braze, allowing them to read aggregated data such as Canvas and Campaign analytics, custom attributes, segments, and more. The Braze MCP server is great for:

- Building AI-powered tools that need Braze context.
- CRM engineers creating multi-step agent workflows.
- Technical marketers experimenting with natural language queries.

The Braze MCP server includes both read and write tools. These tools do not return data from Braze user profiles. Your agents inherit your Braze dashboard user permissions. For the full list of available tools, see [Available API functions].

**Warning:**


Tools that expose user-level PII are not available.



Use the MCP server to ask questions about campaign and Canvas performance, explore your segments and custom attributes, generate reports, manage campaigns, segments, and tags, read brand guidelines, and create content such as email templates, Content Blocks, and media library assets through natural language.

The Braze MCP server lets AI tools work with Braze. To let BrazeAI Operator use tools from other products, such as Jira or Notion, see [External MCP servers](https://www.braze.com/docs/user_guide/brazeai/operator/capabilities/mcp_servers).

## Is the beta MCP server deprecated?

Yes. The locally hosted MCP server released in August 2025 is deprecated and will not receive additional updates. You can continue using it, but Braze recommends migrating to the remote-hosted version.

### How is the remote server different?

The previous Braze MCP server ran locally on your machine. You needed to install a package, manage a config file, and create a Braze API key with the right permissions. The remote MCP server removes that local setup.

Connect from a compatible MCP client in under a minute. Authentication uses OAuth. Access is tied to your Braze dashboard user account, not a shared API key, so what an agent can see and do mirrors your dashboard permissions. If a dashboard user loses access in Braze, the client loses access too.

The key differences are:

- **Setup:** Paste a Braze URL instead of installing a package and editing config files.
- **Auth:** Sign in with your Braze account instead of creating an API key.
- **Permissions:** Access is based on your dashboard user account instead of API key permissions.
- **Workspace targeting:** Workspace context is passed per request instead of being fixed in local config.

## Frequently asked questions {#faq}

### Which MCP clients can I use?

An MCP client is the AI tool you connect to the Braze MCP server, such as Claude, ChatGPT, or Cursor. Any MCP client that follows the MCP standard for remote servers works with the Braze MCP server. The client must authenticate with OAuth and register itself, through Dynamic Client Registration or a Client ID Metadata Document, so you don't enter a client ID or client secret. Before you can sign in, a company admin must approve the client in [MCP Clients](https://www.braze.com/docs/user_guide/administer/global/admin_settings/oauth_admin#manage-mcp-clients) as a Braze-verified client or approve its custom redirect URI.

Braze has already verified Claude, ChatGPT, Cursor, OpenAI Codex, Claude Code, and Visual Studio Code.

### What Braze data can my MCP client access?

MCP clients can access tools that do not return user-level PII.

### Can my MCP client change Braze data?

Yes, if your dashboard user has those permissions. Write tools need the matching dashboard permission for that feature—for example, creating a campaign through an MCP client requires "Edit Campaigns". If a write tool returns `403`, check your dashboard permissions for that feature, not only "Use MCP Server".

### Who has to enable the Braze MCP server?

A company admin must turn on **MCP OAuth access** under **Settings** > **Admin Settings** > **External Connections**. That company-wide switch is off by default. Limited users also need the workspace-level "Use MCP Server" permission. Company admins and workspace admins already have that access, so the permission checkbox may not appear on their user record. For the full enablement flow, see [Setting up the Braze MCP server].

### Do I still need a Braze API key?

Not for MCP. API keys still work for the REST API and are not being deprecated.

### Which regions are supported?

All Braze clusters are supported. Two endpoints are available today:

- `https://mcp.braze.com/mcp` (US)
- `https://mcp.braze.eu/mcp` (EU)

Either endpoint can reach any Braze cluster.

### Can I use the Braze remote MCP server with a client that Braze hasn't tested?

Yes, if your client can register itself through Dynamic Client Registration or a Client ID Metadata Document. A company admin must approve the client's redirect URI in [MCP Clients](https://www.braze.com/docs/user_guide/administer/global/admin_settings/oauth_admin#manage-custom-redirect-uris) before you can sign in. 

### Does the remote server support multiple workspaces?

Yes. Specify the workspace per conversation or per request. One connection covers all workspaces you are authorized to access in the company you selected during OAuth. To use a different company, disconnect and reconnect, then select that company during sign-in.

### Can my agent access user-level PII?

No. Tools that expose PII are not available.

### Do campaign edits made through the MCP server appear in edit history?

Yes. Campaign edits made through MCP tools are attributed to your signed-in dashboard user and appear in campaign edit history.

Canvas-specific MCP tools are currently read-only (`get_canvas_list`, `get_canvas_details`, `get_canvas_data_series`, and `get_canvas_data_summary`).

### What happens when my permissions change?

Agent access changes with the dashboard user. Permission changes apply on the next request. Deactivated dashboard users lose MCP access.

### Why do I not see the Braze connector in my client's directory?

Directory listings may not be available in every MCP client yet. You can always connect manually using the Braze MCP URL.

### Can I use the Braze MCP server during a free trial?

No. The Braze MCP server isn't available for free trial accounts.

## Legal disclaimer
<!-- Braze Legal must approve any changes to this content. -->
<!-- Note: Keep these comments under this H2 heading to avoid breaking how headings on certain pages are rendered. -->

### How instructions and responses are handled

The Braze MCP server receives instructions from your Third-Party Provider MCP client, such as Claude, ChatGPT, Copilot, Gemini CLI, Codex, or Cursor, exactly as that provider's underlying AI model formulates them. When you type a request in natural language, the AI model interprets your request and translates it into one or more specific tool calls to Braze. Braze receives and executes the tool call as sent. Braze does not see your original natural-language prompt and cannot verify that the generated tool call fully or accurately reflects your intended request.

When Braze returns data or a result, that response is sent back to your Third-Party Provider MCP client, which then interprets, formats, and presents it to you. Braze does not control how the AI model presents, summarizes, or describes returned information.

Braze is not liable for instructions generated by, or responses conveyed through, any Third-Party Provider MCP client. Braze recommends not using "auto-mode" if your Third-Party Provider MCP client offers it for automatic action implementation. Review AI-generated summaries against source data in your Braze dashboard and review any AI-proposed action before implementing it through your Third-Party Provider MCP client.


