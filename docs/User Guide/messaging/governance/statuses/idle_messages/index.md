# Idle campaigns and Canvases

> A campaign becomes idle when its scheduled send or end date has passed, or when 11 months have passed since its last send, control-group enrollment, and edit. A Canvas with an end time becomes idle after that time plus its maximum duration. A Canvas without an end time becomes idle after 11 months plus its maximum duration with no entry and no edit. The campaign or Canvas stays active until Braze auto-stops it. Action-based in-app messages can become idle sooner.

Braze auto-stops idle campaigns and Canvases in a daily run after their stop dates. A one-time or end-dated campaign becomes idle when that date passes, and a Canvas also waits out its maximum duration. Braze auto-stops these after seven days. A message without an end date becomes idle after 11 months without activity, and Braze auto-stops it after one year. For a later conversion deadline or Content Card expiration, see [When campaigns become idle](#when-campaigns-become-idle).

## When campaigns become idle

Braze applies the idle status on a different schedule from auto-stop. Use this table to see when a campaign becomes idle and how you clear it.

| Delivery | When the campaign becomes idle | How you clear the idle status |
|---|---|---|
| Scheduled one-time send, or a scheduled campaign whose last send has passed | The last send time has passed, and the campaign isn't sending. A Content Card campaign becomes idle at that send time. Cards can stay live until they expire. Expiration delays auto-stop. | Schedule a future send |
| Scheduled campaign with no end date | 11 months have passed since the last send, control-group enrollment, and edit. | Send a message, enroll a user in the control group, or edit the campaign |
| Action-based campaign with an end date | The end date has passed. If the campaign delivers in users' local time, Braze includes that delivery window. An action-based in-app message can become idle after the workspace inactivity window with no send, control-group enrollment, or edit. That window is 30 days by default. Your workspace may use a different window. | Extend the end date. For an in-app message, send a message, enroll a user in the control group, or edit the campaign. |
| Action-based campaign with no end date | 11 months have passed since the last send, control-group enrollment, and edit. In-app messages use the workspace inactivity window instead. | Send a message, enroll a user in the control group, or edit the campaign |
| API-triggered campaign | 11 months have passed since the last send, control-group enrollment, and edit. | Send a message, enroll a user in the control group, or edit the campaign |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="When campaigns become idle" }

If you edit the campaign during the last 11 months, a campaign with no end date is not marked idle. Enrolling a user in the control group does the same, even if the last send was in a prior year. A future scheduled send keeps a scheduled campaign from receiving the idle status. An action-based campaign does not receive the idle status while its end date is still in the future, except an action-based in-app message. For that exception, see [In-app message campaigns](#in-app-message-campaigns).

A scheduled Content Card campaign becomes idle when its last send time passes. Cards can stay live until they expire, and expiration delays auto-stop. When a Canvas that sends Content Cards has an end time, it becomes idle after that end time plus its [maximum duration](https://www.braze.com/docs/user_guide/messaging/canvas/create_a_canvas#maximum-duration). That duration includes Content Card expiration. For the full Canvas rules, see [Idle Canvases](#idle-canvases).

## Idle campaigns

Braze stops idle campaigns that meet any of these criteria:

- A scheduled one-time send is past its send date by seven days
- A scheduled or action-based campaign with an end date is past its end date by seven days
- A campaign without an end date hasn't sent a message, enrolled a user in a control group, or been edited in one year

For campaigns without end dates, a send, control-group enrollment, or edit resets the one-year countdown. When Braze stops campaigns, it notifies company users in the dashboard and by email.

Braze stops campaigns at the later of the default stop date and one day after the last conversion deadline. Sends from a Winning or Personalized Variant are treated as scheduled sends, and Braze stops them seven days after that variant sends. Campaigns stop at 4 am UTC each day.

For when Braze auto-stops a Content Card campaign, see [How does stopping Content Cards work?](#how-does-stopping-content-cards-work).

Use this table to keep an idle campaign active. Idle status and auto-stop use different windows: a campaign without an end date becomes idle after 11 months without activity, and Braze auto-stops it after one year.

| Reason for idle status | Steps to make the campaign active |
|---|---|
| Scheduled one-time send is past the send date | Schedule a future send |
| Scheduled or action-based campaign has an end date that has passed | Extend the end date |
| Campaign without an end date hasn't sent a message, enrolled a user in a control group, or been edited in 11 months | Send a message or edit the campaign |
{: .reset-td-br-1 .reset-td-br-2 aria-label="How to keep an idle campaign active" }

Feature flag campaigns and feature flag experiments don't become idle and aren't auto-stopped.

### In-app message campaigns

Action-based in-app message campaigns become idle after the workspace inactivity window with no sends, control-group enrollment, or edits. That window is 30 days by default. Your workspace may use a different window. An idle in-app message campaign continues to deliver based on its configuration. Depending on your workspace, Braze may deliver it as a [templated in-app message](https://www.braze.com/docs/user_guide/channels/in_app_messages/faq#what-are-templated-in-app-messages).

A send, control-group enrollment, or edit returns the campaign to active status and resets the idle window. Auto-stop still follows the seven-day and one-year rules in [Idle campaigns](#idle-campaigns), not the in-app message idle window.

## Idle Canvases

Braze stops idle Canvases that meet any of these criteria:

- A scheduled one-time send is past its send date and [maximum duration](https://www.braze.com/docs/user_guide/messaging/canvas/create_a_canvas#maximum-duration) by more than seven days
- A scheduled or action-based Canvas with an end date is past its end date and maximum duration by more than seven days
- A Canvas without an end date hasn't entered users or been edited in more than 12 months plus its maximum duration

For Canvases without end dates, a user entry or edit resets the one-year countdown. When Braze stops Canvases, it notifies company users in the dashboard and by email.

The maximum duration of a Canvas is the longest possible time a user can take to complete that Canvas. This duration includes expirations for Content Cards and in-app messages. If your Canvas contains any rate-limited steps, Braze adds an extra seven days to the maximum duration to allow for potential rate limit queuing.

Braze stops Canvases once a day at 4 am UTC. A Canvas with an end date usually changes to the **Stopped** status within 24 to 48 hours after its stop date. A Canvas that delivers in users' local time, or a Canvas without an end date, usually changes status at the next 4 am UTC run after its stop date.

Use this table to keep an idle Canvas active. Idle status and auto-stop use different windows: a Canvas without an end date becomes idle after 11 months plus its maximum duration without activity, and Braze auto-stops it after 12 months plus its maximum duration.

| Reason for idle status | Steps to make the Canvas active |
|---|---|
| Scheduled one-time send is past the send date and maximum duration | Schedule a future send |
| Scheduled or action-based Canvas has an end date and maximum duration that have passed | Extend the end date |
| Canvas without an end date hasn't entered users or been edited in 11 months plus its maximum duration | Enter a user or edit the Canvas |
{: .reset-td-br-1 .reset-td-br-2 aria-label="How to keep an idle Canvas active" }

Canvases with feature flag steps don't become idle and aren't auto-stopped.

For messaging interaction data on stopped campaigns and Canvases, see [About messaging interaction data availability](https://www.braze.com/docs/messaging_interaction_data).

## Frequently asked questions

### Does idle affect delivery?

An idle campaign or Canvas stays active until Braze auto-stops it. For action-based in-app messages, see [In-app message campaigns](#in-app-message-campaigns).

### What campaigns or Canvases does this apply to?

This applies to campaigns and Canvases that already meet the criteria in this article, and to those that meet the criteria later.

### How do I know if a campaign or Canvas is idle?

To find idle campaigns and Canvases, go to the **Campaigns** or **Canvas** page and filter by **Idle**. The date Braze stops the campaign or Canvas is listed as a column in the list.

![The "Idle" filter on the Campaigns page.](https://www.braze.com/docs/assets/img/idle_filter.png?16656a0bb01da641f2865bff352b42e7){: style="max-width:80%;"}

### What happens if an idle campaign or Canvas is updated?

If you update a campaign that hasn't sent a message or a Canvas that hasn't entered users, the countdown resets.

### What happens to campaigns that haven't sent a message in one year (or Canvases that haven't entered users in one year), but have an end date in the future?

Braze stops these campaigns and Canvases based on their end date, using the seven-day buffer and daily 4 am UTC run described in this article. Canvases also include their maximum duration, so a Canvas can stop later than seven days after its end date.

### Can I prevent campaigns from auto-stopping?

No. Auto-stopping keeps only the necessary campaigns active, which reduces dashboard clutter and improves performance. If you need a list of all auto-stopped campaigns, [submit a support ticket](https://www.braze.com/docs/user_guide/administer/personal/braze_support).

### Who receives email notifications about stopped campaigns and Canvases?

By default, all users with administrator permissions are opted into email notifications about auto-stopped campaigns and Canvases. The creator of the campaign or Canvas is always notified when it is stopped. To manage recipients, go to **Settings** > **Admin Settings** > **Notification Preferences**, then add or remove recipients from **Campaign Automatically Stopped** and **Canvas Automatically Stopped**.

### How does stopping Content Cards work?

Braze auto-stops a Content Card campaign at the later of the buffer period (one-time send, end date, or no end date) and the card expiration deadline.

For example, if a Content Card expires on April 1, the send is one-time, and the conversion deadline is 10 days, Braze stops the campaign on April 12 (10 days after the conversion deadline, plus one day). If a Content Card expires on April 1, the campaign is API-triggered, and it hasn't sent a message since March 15, Braze stops the campaign on March 15 of the following year.

Braze stops a Canvas after its maximum duration has passed. That duration includes Content Card expiration.

### I have a feature flag experiment in my Canvas. After my feature flag is set, does the Canvas remain active?

Yes. Canvases with feature flag steps aren't auto-stopped and don't become idle. Feature flag campaigns and feature flag experiments follow the same exception.

### Why do idle campaigns appear when I filter the campaign list to active only?

Idle campaigns are considered active until they're stopped.

### Is a campaign idle if it's still sending push notifications?

No. A campaign that is currently sending is not marked idle. After sending finishes, Braze can assign the idle status while the campaign stays active. For the rules, see [When campaigns become idle](#when-campaigns-become-idle).
