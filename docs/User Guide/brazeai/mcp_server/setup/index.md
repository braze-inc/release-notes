# Setting up the Braze MCP server

> Learn how to connect to the Braze remote MCP server, authenticate with OAuth, and start using Braze tools from your MCP client. For more information, see [Braze MCP server].

**Important:**


The locally hosted Braze MCP server (beta) is deprecated and doesn't receive additional updates.




## Prerequisites

Before you start, make sure you have the following:

| Prerequisite | Description |
|--------------|-------------|
| Supported MCP client | Any client that supports remote MCP servers with OAuth can work. Braze has verified clients such as Claude, ChatGPT, Cursor, OpenAI Codex, Claude Code, and Visual Studio Code. |
| Approved MCP client or redirect URI | A company admin must approve your client in **Settings** > **Admin Settings** > **External Connections** > **MCP Clients**. An admin can browse verified MCP clients and approve them by name. For other clients, an admin must approve the client's redirect URI. For more information, see [Manage MCP clients](https://www.braze.com/docs/user_guide/administer/global/admin_settings/oauth_admin#manage-mcp-clients). |
| Braze dashboard account | You sign in with your normal Braze credentials, including SSO or SAML if your company uses it. There is no separate MCP login. |
| Server endpoint selection | Choose `https://mcp.braze.com/mcp` (US) or `https://mcp.braze.eu/mcp` (EU). Either endpoint can reach any Braze cluster. |
| Paid Braze account | The Braze MCP server isn't available for free trial accounts. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Prerequisites" }

**Note:**


Your agent's access mirrors your dashboard permissions. If your dashboard access is scoped to a team rather than a full workspace, some tools may not work.



## Managing access (for admins)

Connecting to the Braze MCP server requires two separate controls. Turning on only one of them isn't enough.

| Control | Who configures it | What it does |
| --- | --- | --- |
| **MCP OAuth access** | Company admin in **Settings** > **Admin Settings** > **External Connections** | Company-wide switch. When this is off (the default), no one in the company can complete MCP OAuth—even users who have "Use MCP Server". |
| "Use MCP Server" permission | Granted per workspace in **Settings** > **User Management** | Lets a limited user authorize an approved MCP client for that workspace. Company admins and workspace admins already have this access. |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="MCP access controls" }

**Note:**


Before users can connect, a company admin must turn on **MCP OAuth access** in **Settings** > **Admin Settings** > **External Connections**. For more information, see [Manage OAuth settings](https://www.braze.com/docs/user_guide/administer/global/admin_settings/oauth_admin).



These controls are separate from the company-level "View MCP Servers", "Edit MCP Servers", and "Archive MCP Servers" permissions, which manage [external MCP servers](https://www.braze.com/docs/user_guide/brazeai/operator/capabilities/mcp_servers) for BrazeAI Operator—not the remote Braze MCP server.

### Grant access

For limited users, grant the "Use MCP Server" permission in each workspace they should access through an MCP client. By default, limited users don't have this permission.

Company admins and workspace admins already have full feature access, so Braze doesn't show "Use MCP Server" as a separate checkbox for them. If you're a company admin and don't see the permission checkbox, MCP access is still available—confirm that **MCP OAuth access** is on and that your MCP client is approved.

Users with the "Edit Dashboard Users" permission can assign "Use MCP Server" to other limited users. You can't assign workspace-level permissions to a company admin, because company admin already includes every workspace feature.

### Revoke access

To revoke access for a limited user, remove the "Use MCP Server" permission from that user. Removing dashboard permissions from a user also removes those capabilities from any connected agent on the next request.

If you think a token has been leaked or misused, a company admin can revoke every MCP OAuth token for the company at once in **Settings** > **Admin Settings** > **External Connections**. Every connected client loses access and all users must reconnect. For more information, see [Revoke MCP OAuth tokens](https://www.braze.com/docs/user_guide/administer/global/admin_settings/oauth_admin#revoke-mcp-oauth-tokens).

### Audit usage

When a user successfully connects through OAuth, an event is logged to the [security event report](https://www.braze.com/docs/user_guide/administer/global/admin_settings/security_settings#security-event-report).

## Connect your client

### Step 1: Confirm permissions and workspace access

1. Confirm a company admin has turned on **MCP OAuth access**.
2. Confirm you have the "Use MCP Server" permission for each workspace you need, or that you're a company or workspace admin (admin already includes this access). If you're a company admin and don't see the permission checkbox, that's expected.
3. Ask your company admin to confirm that your MCP client is approved in [MCP Clients](https://www.braze.com/docs/user_guide/administer/global/admin_settings/oauth_admin#manage-mcp-clients)—either as a verified MCP client or through an approved custom redirect URI. If it isn't, you can't finish signing in to Braze in [Step 3](#step-3-sign-in-to-braze-through-oauth).

### Step 2: Add Braze as a remote MCP connector

In your MCP client, add a new remote server or custom connector and enter your Braze MCP URL. For example, in Claude you can go to **Settings** > **Connectors** > **Add custom connector** and paste the URL.

No client ID, client secret, or API key is required. Your client registers itself with Braze automatically. Registration doesn't approve the client for your company, so an admin still needs to approve the verified client or its redirect URI as described in [Step 1](#step-1-confirm-permissions-and-workspace-access).

Braze MCP endpoint options:

- `https://mcp.braze.com/mcp` (US)
- `https://mcp.braze.eu/mcp` (EU)

**Tip:**


EU customers should use the EU endpoint. Non-EU customers can use either endpoint.



Client setup guides:

- [Claude](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)
- [Claude Code](https://code.claude.com/docs/en/mcp-quickstart)
- [ChatGPT](https://developers.openai.com/api/docs/guides/developer-mode)
- [Cursor](https://cursor.com/docs/mcp#using-mcpjson)
- [GitHub Copilot](https://www.braze.com/docs/user_guide/brazeai/mcp_server/setup/github_copilot)
- [OpenAI Codex](https://developers.openai.com/codex/mcp)
- [Visual Studio Code](https://code.visualstudio.com/docs/agent-customization/mcp-servers)

### Step 3: Sign in to Braze through OAuth

The first time your agent calls a Braze tool, your client opens a browser window and sends you to Braze to sign in.

1. Sign in to Braze as you normally would, including SSO if required.
2. If your login can access more than one company on the same cluster, select the company you want to use.
3. On the consent screen, review the access the application is requesting.
4. Select the acknowledgment checkbox to agree to the Braze Privacy Policy, then select **Continue** to return to your MCP client.

![The Braze consent screen showing that Claude Desktop is requesting access to Braze account information and broad access to Braze data, with a Privacy Policy acknowledgment checkbox and Cancel and Continue buttons.](https://www.braze.com/docs/assets/img/mcp_server/oauth_consent_screen.png?06afdd1ff17e94b004e3585288c793d1){: width="639" height="1024" style="max-width:65%;"}

Your session uses short-lived access tokens that refresh automatically. You may occasionally need to sign in again.

### Step 4: Tell your agent which workspace to use

If your account can access more than one workspace, specify the workspace in your prompt. For example:

- `I'd like to look at campaign analytics for the past week in the Production workspace.`
- `Can you compare this week's analytics between my prod-1 workspace and my prod-2 workspace?`

If you do not specify a workspace, your agent may ask you to clarify.

### Step 5: Send a test prompt

After setup, send a quick validation prompt such as:

- `List the Braze tools available in this workspace.`
- `Show my recent Canvases from the Production workspace.`

For more examples, see [Using the Braze MCP server].

## Example: Connect with Claude

Connecting a client takes only a few steps. The following walkthrough uses Claude, but the flow is similar for other compatible clients.

Before you start, make sure a company admin has approved Claude in [MCP Clients](https://www.braze.com/docs/user_guide/administer/global/admin_settings/oauth_admin#manage-mcp-clients), as described in [Step 1](#step-1-confirm-permissions-and-workspace-access).

1. In Claude, go to **Settings** > **Connectors** > **Add custom connector**.
2. Enter a name, such as `Braze`, then paste your Braze MCP URL: `https://mcp.braze.com/mcp` for US or `https://mcp.braze.eu/mcp` for EU. You don't need a client ID, client secret, or API key.
3. Select **Add** to save the connector. Claude registers itself with Braze automatically, but this doesn't approve Claude for your company.
4. Select **Connect** to start authentication. Claude opens a browser window and sends you to Braze to sign in.
5. Sign in to Braze with your usual credentials, including SSO if your company uses it. If your login can access more than one company on the same cluster, select the company you want to use.
6. On the consent screen, review the requested access, select the acknowledgment checkbox, then select **Continue**. Claude returns to your chat, and your agent can now use Braze tools.

To confirm the connection, send a test prompt such as `Show my recent Canvases from the Production workspace`.

## Migrating from the local beta server

You can run the local beta server and the remote-hosted server side by side during migration. You may need to explicitly tell your agent which one to use.

The remote-hosted server includes new tools that do not exist in the local beta server. If you built skills for the local server, you may need to update those skills to reference new tool names and behavior.

After you confirm your workflows and skills are working on the remote server, disable the local-hosted server.

## Troubleshooting

Use this table for common connection and permission errors. For more detail, see the troubleshooting sections that follow.

| Symptom or error | Likely cause | What to do |
| --- | --- | --- |
| Consent fails with `OAUTH_MCP_SERVER_DISABLED`, or a message that remote MCP access isn't turned on | **MCP OAuth access** is off for the company | Ask a company admin to turn on **MCP OAuth access** in [OAuth settings](https://www.braze.com/docs/user_guide/administer/global/admin_settings/oauth_admin). |
| Consent fails with `OAUTH_MCP_PERMISSION_DENIED`, or a message that you need "Use MCP Server" | Your user doesn't have "Use MCP Server" in any workspace | Ask an admin to grant "Use MCP Server" for each workspace you need, or confirm you're a company or workspace admin (admin already includes this access). |
| Consent fails with `OAUTH_INSUFFICIENT_PERMISSIONS` | None of the requested OAuth scopes can be approved for your user | Confirm **MCP OAuth access** is on, you have "Use MCP Server" (or admin access), and retry. If it still fails, contact your company admin. |
| "This app needs approval", `OAUTH_MCP_REDIRECT_URI_NOT_ALLOWED`, or "An unexpected error occurred" on consent | The MCP client or its redirect URI isn't approved | Ask a company admin to approve the verified client or redirect URI in [MCP Clients](https://www.braze.com/docs/user_guide/administer/global/admin_settings/oauth_admin#troubleshoot-blocked-connections). |
| Client shows a missing bearer token, `401`, or keeps asking you to sign in | The client has no valid access token yet, or the token was revoked | Complete the OAuth sign-in again. If a company admin revoked MCP OAuth tokens, every user must reconnect. |
| Browser keeps returning to the Braze sign-in or consent page (redirect loop) | Incomplete login, a blocked client, or a stale authorize session | Finish SSO or password login in the same browser, confirm the client is approved, disconnect the connector in your MCP client, then connect again. |
| Read tools work, but write tools return `403` | Your dashboard user lacks the underlying feature permission, or the token doesn't include write scope | Grant yourself the matching dashboard permission (for example, "Edit Campaigns"), reconnect if needed, and retry. Agents can't exceed your dashboard access. |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="MCP connection troubleshooting" }

### Authentication to MCP fails

1. Confirm your company admin has turned on **MCP OAuth access** in [OAuth settings](https://www.braze.com/docs/user_guide/administer/global/admin_settings/oauth_admin).
2. Confirm your user has the "Use MCP Server" permission, or that you're a company or workspace admin.
3. Confirm your MCP client is approved. If you see "This app needs approval" or a generic error such as "An unexpected error occurred" on the consent step, ask your company admin to approve the verified client or its redirect URI in [MCP Clients](https://www.braze.com/docs/user_guide/administer/global/admin_settings/oauth_admin#troubleshoot-blocked-connections).
4. Retry sign-in and authorization.

### A working connection stops authenticating

If your client was connected and now fails to authenticate, your company admin may have revoked your company's MCP OAuth tokens. Sign in to Braze through your client again to create a new connection. If sign-in still fails, confirm that **MCP OAuth access** is on and that you still have the "Use MCP Server" permission or admin access.

### Tools don't appear in your client

If your agent can't list the Braze tools, wait a few minutes and try again. These issues are often temporary and resolve on their own.

### Agent cannot access expected tools

1. Confirm your dashboard user has the required permissions. Your agent can only use tools that match your own dashboard access. Write tools also require the matching edit or create permission for that feature.
2. Confirm you selected the expected workspace in your prompt.
3. Ask your agent to call `get_workspaces` and verify the available workspace IDs.

### Agent uses the wrong workspace

If your account can access more than one workspace, name the workspace in your prompt using the exact name shown in the Braze dashboard. If you don't specify a workspace, your agent may ask you to clarify or use an unexpected one.

**Important:**


Before your agent starts work, always confirm which workspace it is using. In some cases, an agent may select a different workspace than the one you intended.



### Switching to a different company

One OAuth connection is tied to a single company, set when you first authorize. To work in a different company on the same cluster, disconnect the Braze connector in your client, re-authorize, and select the other company during sign-in.

## Legal disclaimer
<!-- Braze Legal must approve any changes to this content. -->
<!-- Note: Keep these comments under this H2 heading to avoid breaking how headings on certain pages are rendered. -->

### How instructions and responses are handled

The Braze MCP server receives instructions from your Third-Party Provider MCP client, such as Claude, ChatGPT, Copilot, Gemini CLI, Codex, or Cursor, exactly as that provider's underlying AI model formulates them. When you type a request in natural language, the AI model interprets your request and translates it into one or more specific tool calls to Braze. Braze receives and executes the tool call as sent. Braze does not see your original natural-language prompt and cannot verify that the generated tool call fully or accurately reflects your intended request.

When Braze returns data or a result, that response is sent back to your Third-Party Provider MCP client, which then interprets, formats, and presents it to you. Braze does not control how the AI model presents, summarizes, or describes returned information.

Braze is not liable for instructions generated by, or responses conveyed through, any Third-Party Provider MCP client. Braze recommends not using "auto-mode" if your Third-Party Provider MCP client offers it for automatic action implementation. Review AI-generated summaries against source data in your Braze dashboard and review any AI-proposed action before implementing it through your Third-Party Provider MCP client.


