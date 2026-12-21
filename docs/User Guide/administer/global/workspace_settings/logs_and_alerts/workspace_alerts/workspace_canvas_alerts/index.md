# Workspace Canvas alerts

> Workspace Canvas alerts are separate from [custom Canvas alerts](https://www.braze.com/docs/user_guide/messaging/canvas/managing_canvases/custom_canvas_alerts), which you can create for a single Canvas (up to two per Canvas). Use workspace Canvas alerts as the default safety net across your workspace. Use custom Canvas alerts when a specific Canvas needs its own thresholds, check frequency, or recipients.





**Important:**


 is currently in early access. Contact your Braze account manager if you're interested in participating in the early access.





## Prerequisites

To set up workspace Canvas alerts, you need workspace admin access. For more information, see [alert permissions](https://www.braze.com/docs/user_guide/administer/global/workspace_settings/logs_and_alerts/workspace_alerts#prerequisites).

## How Canvas alerts work

When you enable a Canvas alert, it applies to every active Canvas in the workspace, and to new Canvases created while the alert stays enabled, unless you opt out a Canvas. Draft Canvases aren't included until they launch.

You can monitor:

- **User Entries:** Percentage change in users entering a Canvas, compared with a 7-day same-slot rolling average
- **Message Sends:** Percentage change in messages sent from a Canvas, compared with a 7-day same-slot rolling average
- **Canvas Archived:** When any Canvas in the workspace is archived

For user entries and message sends, Braze checks each Canvas on a 24-hour schedule by default. When one or more Canvases cross your thresholds, Braze sends a notification that includes the Canvases that breached the rules.

## Set up a Canvas alert

1. Go to **Settings** > **Workspace Alerts**.
2. Select **Messaging**, then select **User Entries**, **Message Sends**, or **Canvas Archived**.
3. Review or edit the alert rules and notification settings.
4. Select **Save alert**.
5. Turn the alert on, as described in the following paragraph.

Turn the alert on from the **Messaging** page after you save, and confirm when prompted. Saving an alert doesn't enable it.

## Alert rules

### User Entries and Message Sends

These alerts compare the current volume for each Canvas to a baseline. The baseline is a 7-day rolling average for the same evaluation window. By default, each alert uses:

- Less than 50% of the baseline (drop)
- Greater than 100% of the baseline (spike)

The two conditions are combined with `OR`, so either a drop or a spike can trigger the alert. You can edit the percentage thresholds.

### Canvas Archived

This alert notifies you when the status of any Canvas in the workspace changes to archived. It doesn't use volume thresholds or a rolling average.

## Opt out for a single Canvas

Opting out applies to Canvas alerts only. Content Optimizer status alerts don't use the per-Canvas opt-out.

To change which workspace Canvas alerts apply to one Canvas:

1. Open the Canvas and go to **Canvas Analytics**.
2. In the **Alerts** section, select the workspace alerts summary (or **View workspace alerts**).
3. Turn off **Use workspace alerts for this Canvas**, or clear the individual workspace alerts that shouldn't apply.
4. Select **Save preferences**.

Custom Canvas alerts for that Canvas aren't affected by workspace alert opt-outs.

For notification channels, see [Notifications](https://www.braze.com/docs/user_guide/administer/global/workspace_settings/logs_and_alerts/workspace_alerts#notifications). For daily Content Optimizer summaries, see [Content Optimizer alerts](https://www.braze.com/docs/user_guide/administer/global/workspace_settings/logs_and_alerts/workspace_alerts/content_optimizer_alerts).
