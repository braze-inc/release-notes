# Campaign and Canvas statuses

> Learn about statuses for campaigns and Canvases and how you can use them in the dashboard.

## Filtering by status

To filter your campaigns or Canvases by status, select **All Statuses**, then choose a status.

![The 'All Statuses' dropdown in the Braze dashboard.](https://www.braze.com/docs/assets/img/messaging_fundamentals/filter-by-status.png?fee3bf8ce589eaf87bb6639a76c134cf){: style="max-width:70%;"}

**Note:**


**Scheduled** is not a campaign or Canvas status. One-time, recurring, action-based, and API-triggered options describe the entry or send schedule, not the lifecycle status in this filter.



## Changing the status

To change the status of a campaign or Canvas, select the <i class="fas fa-ellipsis-vertical"></i> menu, then choose a status.

![A list of Canvases in the Braze dashboard, with the menu open for one of the Canvases.](https://www.braze.com/docs/assets/img/messaging_fundamentals/change-status.png?91bcf7baed3b46fafad93254e1663f4d)

## Available statuses

These are the available statuses for campaigns and Canvases:

| Status | Description |
| --- | --- |
| Active | Active campaigns and Canvases are live and can enter users or send messages (subject to their schedule and audience). By default, you'll see active campaigns and Canvases on the respective pages. |
| Draft | Drafts of campaigns and Canvases are saved but not launched. To continue editing and begin sending, go to **Messaging** and select **Canvas** or **Campaigns**. |
| Idle | Braze assigns the idle status to a campaign or Canvas that is still active. A campaign becomes idle when its scheduled send or end date has passed, or when 11 months have passed since its last send, control-group enrollment, and edit. A Canvas also waits out its maximum duration. The campaign or Canvas stays active until Braze auto-stops it. Filter by **Idle** to see the scheduled auto-stop date. For each delivery type, see [Idle campaigns and Canvases](https://www.braze.com/docs/user_guide/messaging/governance/statuses/idle_messages). |
| Stopped | Stopped campaigns and Canvases are not live. You can still edit them, then **Resume** to return them to active. In the dashboard, stopping is the pause action: **Stop** / **Stop Campaign** / **Stop Canvas** sets this status, and **Resume** clears it. There is no separate **Paused** status. |
| Archived | Archived campaigns and Canvases no longer send. They're removed from the statistic graphs on the [**Home**](https://www.braze.com/docs/user_guide/analytics/dashboards/home) and [**Revenue**](https://www.braze.com/docs/user_guide/analytics/reports/revenue_report) pages. You can still view results. Unarchive before you edit, then **Resume** if you need sending to continue. See [Archive](https://www.braze.com/docs/user_guide/messaging/governance/archiving). |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Available statuses" }

## What each status means for messaging {#status-consequences}

Use this table as a status reference for entries, triggers, in-flight users, and already-sent content. For channel-specific exceptions (email ESP lag, in-app message cache, Content Card removal), see [Stopped behavior](#stopped-behavior).

| Status | New entries and triggers | In-flight users and queued sends | Already-sent messages |
| --- | --- | --- | --- |
| Active | Eligible users can enter or trigger according to the schedule and audience. | Users continue through the journey; queued and rate-limited sends continue. | Prior sends stay as delivered. Engagement events (for example, opens and clicks) continue to be tracked. |
| Idle | Same as active until Braze auto-stops the message. Updating an idle campaign that hasn't sent (or a Canvas that hasn't entered users) resets the idle countdown. | Same as active. | Same as active. |
| Stopped | New users don't enter. New action-based or API triggers don't start new sends or Canvas entries while stopped. | Campaign: scheduled or queued sends are canceled when Braze next processes them and detects the stop; missed sends aren't re-sent after you select **Resume**.<br><br>Canvas: users already in a step aren't exited immediately; delays keep counting down. If a delay or scheduled advance passes while stopped, the user exits. If you resume before that time, they continue.<br><br>See [Stopped behavior](#stopped-behavior). | Prior sends remain. Content Cards already in feeds aren't removed by stop alone unless you choose to remove them when stopping. In-app messages already cached on a device can still display until the next trigger sync. |
| Archived | No new entries or triggers. | Same delivery stop as stopped; the message is also hidden from day-to-day lists and isn't editable until you unarchive it. | Prior sends and reporting remain available. Home and Revenue overview graphs exclude archived messaging. |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 aria-label="Status consequences for messaging" }

**Important:**


**Paused** and **Stopped** refer to the same lifecycle state. Dashboard copy and some campaign docs may say "pause" when describing **Stop** and **Resume**. Filter and search treat that state as stopped.



### Stopped behavior {#stopped-behavior}
<a id="stopped-canvas-behavior"></a>

#### Campaigns

When you stop a campaign:

- Messages scheduled to be sent are canceled (including when Braze next runs a rate-limited or Intelligent Timing slot and detects the stop).
- A/B tests where the initial test has already been sent are permanently canceled.
- Events for messages that have already been sent (for example, opens and clicks) are still tracked.
- Selecting **Resume** continues go-forward sending. Missed messages from the stopped period aren't re-sent or re-scheduled.

For rate-limited sends, Intelligent Timing, quiet hours, and in-app message cache behavior, see [Stopping your campaign](https://www.braze.com/docs/user_guide/messaging/campaigns/manage_campaigns/change_your_campaign_after_launch#stopping-your-campaign).

#### Canvases

When a Canvas is stopped:

- **Scheduled messages:** Scheduled messages aren't sent, regardless of a user's place in the Canvas. This also includes users who were queued because of rate limiting.
- **New entries:** Users are prevented from entering the Canvas.
- **Email sends:** Email sends may not stop immediately, because your email service provider (ESP) may continue processing existing requests.
- **Delay steps:** Users in a [Delay step](https://www.braze.com/docs/user_guide/messaging/canvas/canvas_components/delay_step) remain there, but exit the Canvas if the delay ends while the Canvas is still stopped.
- **Draft changes:** Draft changes to the Canvas are discarded when the Canvas is stopped. Auto-stop also deletes post-launch drafts.

##### When you resume a Canvas

To resume the Canvas, go to the **Summary** step of the Canvas builder and select **Resume Canvas**. When you resume:

- **Users in Delay steps:** The delay keeps counting down while the Canvas is stopped. If a user's delay ends while stopped, they exit. If you resume before it ends, they advance at their original time.
- **Users waiting for messages:** Scheduled messages that were pending when the Canvas was stopped are sent as scheduled when you resume—as long as the scheduled time hasn't already passed.
- **Users who exited:** Users who exited during the stopped period (for example, after a Delay ended) don't re-enter when you resume.
- **Missed entry windows:** If the Canvas uses local time zone entry and was stopped during a scheduled entry window, those users don't enter retroactively when you resume. Entry evaluation continues going forward.

For examples, see [Stopping Canvases](https://www.braze.com/docs/user_guide/messaging/canvas/managing_canvases/change_your_canvas_after_launch#stopping-canvases) and [What happens when you stop a Canvas?](https://www.braze.com/docs/user_guide/messaging/canvas/faqs#what-happens-when-you-stop-a-canvas).

#### Content Cards and in-app messages

- **Content Cards:** Stopping alone doesn't remove cards already in feeds. When you stop a campaign or Canvas that sent Content Cards, choose whether to **Remove card from feed** (or **Remove card after the next sync** for campaigns) or leave the card in the feed. You can also remove cards later with a configured [removal event](https://www.braze.com/docs/user_guide/messaging/canvas/create_a_canvas/canvas_by_channel/content-cards_in_canvas). See [Updating sent cards](https://www.braze.com/docs/user_guide/channels/content_cards/create_a_content_card#updating-launched-cards).
- **In-app messages:** Devices may keep a cached payload until the next session syncs triggers. Prefer **Stop** promptly, and consider **Re-evaluate campaign eligibility before displaying** for campaigns. See [In-app message campaigns](https://www.braze.com/docs/user_guide/messaging/campaigns/manage_campaigns/change_your_campaign_after_launch#in-app-message-campaigns).

### Idle behavior

Idle status helps you sort messaging that is still active but hasn't sent or entered users recently. Braze auto-stops idle campaigns and Canvases on a daily schedule after their stop criteria are met. Feature flag campaigns, feature flag experiments, and Canvases with feature flag steps don't become idle or auto-stop.

For criteria, keep-active steps, Content Card stop timing, and FAQs (including what happens when you update an idle message), see [Idle campaigns and Canvases](https://www.braze.com/docs/user_guide/messaging/governance/statuses/idle_messages).

### Archived behavior

Archiving stops delivery, hides the message from day-to-day lists, and keeps the campaign or Canvas for reporting and workspace history. You can't delete campaigns or Canvases from the dashboard.

- Archive from the row menu on the **Campaigns** or **Canvas** page, or select multiple rows and use the bulk archive action when it is available for that selection.
- For Canvases, bulk archive applies to draft, active, or stopped Canvases. Unarchive does not resume sending on its own.
- After you unarchive, status returns to an editable active state without immediately sending. Select **Resume** when you're ready to send again.

For steps and FAQs, see [Archive campaigns and Canvases](https://www.braze.com/docs/user_guide/messaging/governance/archiving).

### Who stopped a campaign or Canvas?

The dashboard doesn't store a free-text "reason stopped" field for manual stops (including API-triggered campaigns you stop yourself). You can still review:

- **Campaign changelog:** On **Campaign Details**, select **Changes Since Last Viewed** to see who changed the campaign and when (including schedule and other edits). Manual stops are attributed to the user who stopped the message.
- **Stopped banner:** Stopped campaigns and Canvases can show when the message was last stopped and who last edited it, plus messaging interaction data retention messaging when applicable.
- **Auto-stop:** Idle auto-stops can appear in the changelog with a system reason (for example, inactivity or end date). Administrators and the creator can also receive email. See [Who receives email notifications about stopped campaigns and Canvases?](https://www.braze.com/docs/user_guide/messaging/governance/statuses/idle_messages#who-receives-email-notifications-about-stopped-campaigns-and-canvases)

## Common scenarios

### Mistake in Canvas message content

You launch a Canvas but notice a typo in one of the messages. Stop the Canvas, edit the message in draft mode, then resume. Users who haven't received the message yet get the corrected version. Users who already received it won't receive it again.

### Targeting issue

You realize the Canvas is targeting the wrong segment. Stop the Canvas immediately to prevent more users from entering. Any users currently in Delay steps exit when their delay period ends. You can then create a new Canvas with the correct targeting.

### Idle one-time campaign that should send now

An idle one-time campaign is still active until Braze auto-stops it. Update the schedule (for example, to send immediately) before the auto-stop date so the countdown resets and the campaign can send. If Braze has already stopped it, **Resume** (and update the schedule if needed) before it can send again.

## Best practices

### Monitor your messages by status

You can monitor your messages by status to review performance details. For example, if you have a series of active campaigns, evaluate engagement metrics and adjust as needed. If you have stopped Canvases, decide whether to resume them or archive them.

**Tip:**


Looking for more ways to stay organized? Add [teams](https://www.braze.com/docs/user_guide/administer/global/user_management/teams) and [tags](https://www.braze.com/docs/user_guide/messaging/governance/tags) to provide more context at-a-glance.



### Audit your active messages

By auditing your active campaigns and Canvases, you can assess relevance and performance, and stop, archive, or update outdated messaging.
