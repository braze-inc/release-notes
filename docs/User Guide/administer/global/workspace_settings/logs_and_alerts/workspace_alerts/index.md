# Workspace alerts

> Workspace alerts notify you about changes across your workspace, so you don't have to check each Canvas yourself. Set default Canvas alerts to get notified when user entries or message sends fall outside what you expect or when a Canvas is archived. You can also get a daily summary of Content Optimizer steps that need action or are optimizing.

## Alert types

Workspace alerts are available for Canvas and Content Optimizer steps:

- [Workspace Canvas alerts](https://www.braze.com/docs/user_guide/administer/global/workspace_settings/logs_and_alerts/workspace_alerts/workspace_canvas_alerts) cover user entries, message sends, and archived Canvases. For Canvas-specific rules, see [custom Canvas alerts](https://www.braze.com/docs/user_guide/messaging/canvas/managing_canvases/custom_canvas_alerts).
- [Content Optimizer status alerts](https://www.braze.com/docs/user_guide/administer/global/workspace_settings/logs_and_alerts/workspace_alerts/content_optimizer_alerts) send a daily summary of Content Optimizer steps that need action or are optimizing.

## Where to find workspace alerts

Go to **Settings** > **Workspace Alerts**. Alerts are grouped into categories:

| Category | Alerts |
| --- | --- |
| **Messaging** | **User Entries**, **Message Sends**, and **Canvas Archived** |
| **AI features** | **Content Optimizer status** |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Workspace alert categories" }

To monitor your API request volumes instead, see [API usage alerts](https://www.braze.com/docs/user_guide/administer/global/workspace_settings/logs_and_alerts/api_usage_alerts).

## Prerequisites

To enable or edit workspace alerts, you need the following permissions:

| Permission | Access |
| --- | --- |
| "Workspace Admin" | Enable, disable, and edit workspace alerts. |
| "View Canvases" | View workspace alerts. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Workspace alerts permissions" }

For more information, see [Permissions](https://www.braze.com/docs/user_guide/administer/global/user_management/permissions).

## Notifications

Choose how recipients are notified when a workspace alert is met. You can enable one, two, or all three methods for a single alert:

- **Email:** Select recipient groups, add individual email addresses, or both.
    - Canvas alerts offer the **All admins** and **All object editors** groups.
    - Content Optimizer status alerts offer the **All admins**, **Canvas owner**, and **Step editors** groups. Content Optimizer status alerts email **Canvas owner** and **Step editors** by default.
- **Webhook:** Enter the webhook URL, and optionally add custom request headers required by your destination.
- **Slack:** Enter your Slack incoming webhook URL to post notifications to a Slack channel. For more information on integrating Canvas alerts with Slack, see Slack's documentation for [Sending messages using incoming webhooks](https://docs.slack.dev/messaging/sending-messages-using-incoming-webhooks/).

Workspace Canvas alert webhooks don't count toward webhook rate limits or usage metrics. For the request body that Content Optimizer alert webhooks receive, see [Content Optimizer status alerts](https://www.braze.com/docs/user_guide/administer/global/workspace_settings/logs_and_alerts/workspace_alerts/content_optimizer_alerts#content-optimizer-webhook-payload).
