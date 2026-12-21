# Content Optimizer status alerts

> Content Optimizer status alerts send a daily summary of the [Content Optimizer steps](https://www.braze.com/docs/user_guide/messaging/canvas/canvas_components/content_optimizer_step) in your workspace that need action or are optimizing. You can see where each step stands without opening each Canvas to check its [step state](https://www.braze.com/docs/user_guide/messaging/canvas/canvas_components/content_optimizer_step#step-states).





**Important:**


 is currently in early access. Contact your Braze account manager if you're interested in participating in the early access.





## Prerequisites

To set up Content Optimizer status alerts, you need workspace admin access. For more information, see [alert permissions](https://www.braze.com/docs/user_guide/administer/global/workspace_settings/logs_and_alerts/workspace_alerts#prerequisites).

## Set up a Content Optimizer status alert

1. Go to **Settings** > **Workspace Alerts**.
2. Select **AI features**, then select **Content Optimizer status**.
3. Choose the [alert rules](#alert-rules) and notification settings.
4. Select **Save alert**.
5. Select the **Content Optimizer status** toggle to turn on the alert.

Before you save the alert for the first time, the toggle is already on for admins. Turn it off first if you don't want the alert on yet. Select **Save alert** to create the alert with the toggle's status. After the alert is saved, the toggle saves on its own, and you don't need to select **Save alert** to turn it on or off.

By default, Content Optimizer status alerts email the **Canvas owner** and **Step editors** recipient groups. For all recipient and notification options, see [Notifications](https://www.braze.com/docs/user_guide/administer/global/workspace_settings/logs_and_alerts/workspace_alerts#notifications).

## Alert rules

Content Optimizer status alerts don't use thresholds. Instead, choose which step states to include in the summary. You can choose one or both, but you must choose at least one for the alert to send.

| Alert rule | State | What it means | What to do |
| --- | --- | --- | --- |
| **Steps with no top performers after two weeks of learning** | Action Recommended | The step has been learning without converging on a winner. Until the step setup changes, it keeps splitting sends across its variants as it did while learning. | Change the step setup, such as audience size, the number of variants, or how different the variants are, so the step can start optimizing. For guidance, see [Actions to consider](https://www.braze.com/docs/user_guide/messaging/canvas/canvas_components/content_optimizer_step#actions-to-consider). |
| **Steps that found top performers and are shifting sends toward winning combinations** | Optimizing | The step has found its top-performing content and is sending most traffic to the winning combinations. | Review the winning combinations for insights you can apply to other messages. When you update the step, deactivate low-performing variants and add new ones based on your top performers. |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 aria-label="Content Optimizer status alert rules" }

Each summary is based on the current state of your steps:

- The summary includes every active Canvas that has a step in a state you selected when the summary is sent, no matter when the step entered that state.
- The summary lists Canvases, not individual steps, and links to each Canvas. A Canvas appears once for each selected state that it has steps in, so the same Canvas can appear under both states. Open a Canvas to review step-level analytics.
- Braze checks the alert daily and sends a summary while matching steps remain in a selected state.
- A Canvas keeps appearing in the daily summary until its steps leave the selected state, you change the alert rules, you disable the alert, or the Canvas is no longer active. A step leaves a state after, for example, you edit the step and the optimizer resets.

## Webhook payload {#content-optimizer-webhook-payload}

When you use a webhook for a Content Optimizer status alert, the request body is JSON. The following is an example when two Canvases match your alert rules.

```json
{
  "alert": "alert_content_optimization_status",
  "state": "triggered",
  "message": "Content Optimizer: 2 Canvases have steps to review",
  "canvas_count": 2,
  "omitted_canvas_count": 0,
  "workspace": {
    "name": "My Workspace",
    "url": "https://dashboard.braze.com/..."
  },
  "canvases": [
    {
      "canvas_name": "Onboarding journey",
      "canvas_url": "https://dashboard.braze.com/...",
      "phase": "action_recommended"
    },
    {
      "canvas_name": "Weekly promo",
      "canvas_url": "https://dashboard.braze.com/...",
      "phase": "optimizing"
    }
  ]
}
```

| Field | Type | Description |
| --- | --- | --- |
| `alert` | String | The name of the alert definition (`alert_content_optimization_status`). |
| `state` | String | The alert state when Braze sends the summary, such as `triggered`. |
| `message` | String | A short summary of how many Canvases matched. |
| `canvas_count` | Number | The number of distinct Canvases with at least one matching step. |
| `omitted_canvas_count` | Number | The number of distinct Canvases that aren't listed in `canvases` because of payload size limits. |
| `workspace.name` | String | The workspace name. |
| `workspace.url` | String | A link to the workspace in the dashboard. |
| `canvases` | Array | The listed Canvases, with one entry for each Canvas and state. Each entry includes `canvas_name`, `canvas_url`, and `phase` (`action_recommended` or `optimizing`). |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="Content Optimizer webhook payload fields" }

The payload lists up to 15 entries, and Braze shortens Canvas names to 80 characters.
