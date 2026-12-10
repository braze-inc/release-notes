# OAuth and MCP access in a workspace

> Company-wide OAuth policy is configured in [Admin settings](https://www.braze.com/docs/user_guide/administer/global/admin_settings/oauth_admin). In a workspace, you grant individual users permission to use the MCP server.

## What's company-wide versus per-workspace

| Control | Company-wide | Per workspace |
| --- | --- | --- |
| **MCP OAuth access** | Yes. This toggle is in **Settings** > **Admin Settings** > **External Connections** under **Global access controls**. | No. Workspace admins can't override the company setting. |
| **MCP Clients** page | Yes. Approving or removing a verified client applies to every workspace. | No. |
| Approved redirect URIs | Yes. Approved and blocked URIs apply to every workspace. | No. |
| **Revoke MCP OAuth tokens** | Yes. Revocation invalidates every MCP OAuth token in every workspace. | No. Workspace admins can't revoke tokens for one workspace. |
| "Use MCP Server" permission | No. | Yes. Grant this permission for each workspace a limited user should access through the MCP server. Company admins and workspace admins already have this access, so the permission may not appear as a separate checkbox for them. |
| Dashboard permissions mirrored by MCP | No. | Yes. The MCP client can use only the Braze features the user can already access in that workspace, including write actions. |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="Company-wide versus per-workspace OAuth controls" }

## If MCP OAuth access is off for the company

When **MCP OAuth access** is off, Braze denies MCP OAuth for every workspace. You can't turn MCP OAuth access on or off for one workspace, and you can't maintain a separate MCP client or redirect URI allowlist per workspace. Users with the "Use MCP Server" permission still can't connect, and no workspace-level setting can turn MCP OAuth access back on.

Users who try to connect may see a message that remote MCP access hasn't been turned on for the company. A company admin can turn on **MCP OAuth access** in **Settings** > **Admin Settings** > **External Connections**.

Redirect URI records remain on the company **External Connections** page so you can keep or update the allowlist while MCP OAuth access is off.

For information about company-level MCP OAuth access, the **MCP Clients** tab, redirect URIs, token revocation, and who can change those settings, see [Manage OAuth settings](https://www.braze.com/docs/user_guide/administer/global/admin_settings/oauth_admin).
