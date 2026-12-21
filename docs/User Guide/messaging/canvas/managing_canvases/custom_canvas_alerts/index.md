# Custom Canvas alerts {#custom-canvas-alerts}

> Custom Canvas alerts let you know when something in a Canvas isn't going as planned, so you can catch a stalled journey or an unexpected drop-off before it affects your customers.

Set a volume or percentage threshold for user entries or messages sent, and Braze notifies you by email or webhook if that threshold is crossed. You can create up to two alerts for the same Canvas—for example, one alert for user entries and another for messages sent.

For default alerts across every Canvas in a workspace, see [Workspace alerts](https://www.braze.com/docs/user_guide/administer/global/workspace_settings/logs_and_alerts/workspace_alerts).

Not sure where to start? [Operator](https://www.braze.com/docs/user_guide/brazeai/operator/capabilities) can walk you through how to set up a custom Canvas alert.

## Step 1: Create an alert

Alerts are set at the Canvas level, and you can configure them for both active and draft Canvases. To open the **Manage Alerts** page for a Canvas, either:

- Go to **Messaging** > **Canvas**, and select **Manage alerts** from the context menu for an individual Canvas
- For active Canvases, open **Canvas Analytics** and select **Manage alerts**.

From the **Manage Alerts** page, select **Configure alert** to create a new alert.

## Step 2: Name your alert and select a Canvas

Give your alert a name and confirm the Canvas it applies to.

![The Configure Alert panel showing the alert name and Canvas name fields, an empty rule group, and a summary sidebar for alert rules, schedule, and notifications.](https://www.braze.com/docs/assets/img/canvas_threshold_alerts/configure_alert.png?f884ad2b3b1f89ab1aca5311b68d1fd2)

## Step 3: Set alert rules

Alert rules define the threshold that triggers a notification. You can build rules using two metrics:

- **User entries:** Number of users who enter the Canvas and start its first step during the check window. Users assigned to a control group aren't counted.
- **Messages sent:** Number of messages that Braze successfully sends from Canvas Message steps during the check window. A webhook step counts when your endpoint returns a `2xx` response. Steps that don't send a message, such as Delay or Audience Split steps, don't count. This metric counts sends only and doesn't include delivery, opens, or clicks.

For each rule, choose a comparison (less than, greater than, less than or equal to, greater than or equal to, or equal to), a unit, and a threshold.

- **Volume:** Compares the absolute count in the current check window. For example, "*User entries* less than 3,000" flags a Canvas that's normally reaching thousands of users but has suddenly stalled—a sign of an upstream audience or entry issue worth investigating.
- **Percentage:** Compares the current count to a baseline for this Canvas. The baseline is the average of the same time window over the previous 7 days. For example, if the alert checks every 3 hours, a 2–5 pm check compares against the average of the previous seven 2–5 pm windows. A rule for "*Messages sent* less than 50%" flags a drop to under half of that usual volume.

Thresholds are whole numbers. For percentage rules with **less than** or **less than or equal to**, enter a value from 1 to 100. For **greater than**, **greater than or equal to**, or **equal to**, the percentage can be 0 or higher, including values above 100, so you can alert on a spike relative to the baseline.

You can group multiple rules together—including mixing volume and percentage rules—and combine rule groups with AND or OR logic to build more specific alert conditions.

## Step 4: Set the alert schedule

Define how often your alert rules are checked. You can set the check frequency anywhere from 3 to 12 hours (in 1-hour increments), or every 24 hours. After it's activated, an alert continues checking on this schedule for as long as the alert and its associated Canvas is active.

Checks run on a fixed UTC schedule, shortly after each check period starts. For example, Braze checks 24-hour alerts shortly after midnight UTC. Check frequencies of 3, 4, 6, 8, 12, or 24 hours run at the same UTC times each day. Other frequencies, such as 5 or 7 hours, run at different UTC times from one day to the next. You can't choose the time of day that a check runs.

If the Canvas has already been active for a full check period, the first check can run right after you activate the alert. If it hasn't, Braze waits until one full check period has passed.

## Step 5: Set up notifications

Choose who should be notified when an alert rule is met, and how they're notified:

- **Email:** Add one or more recipient email addresses
- **Webhook:** Enter the webhook URL to notify, and optionally add custom request headers required by your webhook destination
- **Slack:** Enter your Slack incoming webhook URL to post notifications to a Slack channel. For more information on integrating Canvas alerts with Slack, refer to Slack's documentation for [Sending messages using incoming webhooks](https://docs.slack.dev/messaging/sending-messages-using-incoming-webhooks/).

You can enable one, two, or all three notification methods for a single alert.

Webhook alerts are useful for routing notifications to external platforms. Each webhook notification sends a JSON payload with the alert name, evaluation window, and the conditions that triggered the alert. Each condition includes a `threshold_unit` of `volume` or `percentage`. Percentage conditions also include `percentage_metric_value` (the observed count as a whole-number percentage of the baseline). `metric_value` is always the absolute count.

### Example webhook payload

The following is an example of the JSON payload sent in a POST request to your webhook endpoint when an alert is triggered. The first condition is a volume rule. The second is a percentage rule: 51,235 messages sent, which is 57% of the 7-day same-window baseline, against a threshold of greater than 55%.

```json
{
  "alert": {
    "name": "Canvas Alert - August 6, 2026",
    "target_type": "CANVAS"
  },
  "evaluation_window_start": "2026-08-06T10:28:01Z",
  "evaluation_window_end": "2026-08-06T13:28:01Z",
  "conditions": [
    {
      "subject": "user_entries",
      "operator": "lt",
      "threshold_value": 500,
      "metric_value": 0.0,
      "group_index": 0,
      "threshold_unit": "volume"
    },
    {
      "subject": "messages_sent",
      "operator": "gt",
      "threshold_value": 55,
      "metric_value": 51235.0,
      "group_index": 0,
      "threshold_unit": "percentage",
      "percentage_metric_value": 57
    }
  ]
}
```

## Step 6: Save your alert

Review your alert rules, schedule, and notification settings in the summary panel, then select **Save alert**.

## Step 7: Activate the alert

Saving an alert doesn't activate it. To turn it on, go to the **Manage Alerts** page and use the **Status** toggle for your alert. An alert stays active until you deactivate it or until its associated Canvas is no longer active. The **Alerts Configured** column on the **Canvas** page shows a bell icon for any Canvas with at least one saved alert.

## How Braze evaluates alerts

Each time a check runs, Braze counts the metric for your Canvas, compares the count to your rules, and sends a notification if the rules are met.

### Check window

Each check evaluates the most recent window that matches your check frequency, ending when the check runs. For example, a 3-hour alert that checks shortly after 15:00 UTC evaluates about 12:00 to 15:00 UTC. A 24-hour alert evaluates the previous 24 hours.

The window is relative to the check time and doesn't follow a calendar day or the schedule that your Canvas uses to send messages.

### Percentage baseline

For percentage rules, Braze compares the current window to the average of the same window over the previous 7 days, as described in [Step 3: Set alert rules](#step-3-set-alert-rules). Only windows that start after the Canvas began count toward the baseline. For API-triggered Canvases, Braze uses the time you last saved the Canvas as the start time, so saving the Canvas restarts the wait for percentage rules.

### Notification behavior

Braze sends a notification at every check where your rules are met. Braze doesn't apply a cooldown period or send a recovery message, so a condition that persists triggers a notification at each check. If an alert combines several rules, Braze sends one notification for that check through each notification method you enabled.

### When Braze doesn't send a notification

Braze doesn't send a notification in the following cases:

- The alert is deactivated.
- The Canvas is stopped or archived.
- The Canvas hasn't been active for one full check period.
- A percentage rule has fewer than seven complete prior windows, or the baseline average is zero.
- No rule group meets its conditions.

### Canvases that don't send daily

Custom alerts don't use your Canvas send schedule, and you can't set an alert to check at a specific time of day. This affects Canvases that send less often than daily:

For volume rules, Braze checks the count in every window, regardless if the Canvas was scheduled to send. A rule such as *Messages sent* less than 1 on a 24-hour check triggers at each check without a send. As a result, a weekly or monthly Canvas triggers on most days.

For percentage rules, the baseline covers only the previous 7 days. For a Canvas that sends less often than every 7 days, the baseline is zero on most days. As a result, Braze doesn't send a notification. For up to 7 days after a send, the baseline includes that send. As a result, a day without sends can read as a drop.

Because of this, custom Canvas alerts can't reliably detect a missed send for a Canvas that sends less often than daily.

## Considerations

- **Alert limit:** You can create up to two custom alerts per Canvas. Deactivated alerts count toward this limit, so delete an alert to make room for a new one.
- **Workspace alerts:** [Workspace alerts](https://www.braze.com/docs/user_guide/administer/global/workspace_settings/logs_and_alerts/workspace_alerts) don't count toward the limit. Braze doesn't enforce a separate limit on the number of custom alerts for a workspace or business unit.
- **Notification limits:** Each alert supports up to 50 email recipients and up to five webhook headers.
- **Draft Canvases:** You can set up a custom alert for a Canvas that's still in draft, but the alert won't start checking against your rules until the Canvas launches.
- **Percentage baseline:** Percentage rules need seven complete prior same-window days after the Canvas launches. Until those windows exist, or when the baseline average is zero (no activity in those prior windows), percentage rules don't trigger a notification.

## Frequently asked questions


### What's the difference between volume and percentage rules? {#whats-the-difference-between-volume-and-percentage-rules}

[Volume rules](#step-3-set-alert-rules) compare the absolute count of user entries or messages sent in the current check window. [Percentage rules](#step-3-set-alert-rules) compare that count to the average of the same window over the previous 7 days.

### How do I turn off or delete an alert? {#how-do-i-turn-off-or-delete-an-alert}

Use the **Status** toggle on the **Manage Alerts** page to [deactivate an alert](#step-7-activate-the-alert). Deactivated alerts still count toward the [limit of two per Canvas](#considerations), so delete an alert to make room for a new one.

### Does Messages sent include webhook steps? {#does-messages-sent-include-webhook-steps}

Yes. A webhook step counts toward *Messages sent* when your [endpoint returns a 2xx response](#step-3-set-alert-rules).

### How does the percentage baseline work for Canvases that don't run daily? {#percentage-baseline-non-daily-canvases}

The baseline is the [average of the same window over the previous 7 days](#step-3-set-alert-rules). For Canvases that send less often than every 7 days, [the baseline is usually zero](#canvases-that-dont-send-daily), and percentage rules don't trigger.

### Why do I keep getting the same alert? {#why-do-i-keep-getting-the-same-alert}

Braze [sends a notification at every check](#notification-behavior) where your rules are met and doesn't send a recovery message.

### Can I send alerts to Slack? {#can-i-send-alerts-to-slack}

Yes. Enter your [Slack incoming webhook URL](#step-5-set-up-notifications) in the notification settings.

### Do custom alerts count toward webhook usage? {#do-custom-alerts-count-toward-webhook-usage}

No. Custom Canvas alerts don't count toward webhook rate limits or usage metrics.
