# Rate limiting

> Rate limiting controls how many messages Braze sends and how fast. You can also set guardrails with [frequency capping](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/frequency_capping), [quiet hours](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/quiet_hours), and [Message Prioritization](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/message_prioritization).

When you use rate limiting together with [frequency capping](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/frequency_capping#use-rate-limiting-and-frequency-capping-together), Braze applies the rate limit first, then frequency capping.

## About rate limiting {#about-rate-limiting}

Rate limiting controls marketing pressure by regulating the amount of outgoing traffic from your platform. You can use two types of rate limiting for your campaigns:

1. [User-centric rate limiting:](#user-centric-rate-limiting) Focuses on providing the best experience for the user.
2. [Delivery speed rate limiting:](#delivery-speed-rate-limiting) Takes into consideration the bandwidth of your servers.

Braze does not support a per-second rate limit. Braze tries to distribute message sends evenly throughout the minute, but it cannot guarantee this. For example, if a campaign has a rate limit of 5,000 messages per minute, Braze tries to distribute the 5,000 messages evenly through the minute (about 84 messages per second), but the per-second rate might vary.

## User-centric rate limiting {#user-centric-rate-limiting}

As you create more segments, their memberships often overlap. If you send campaigns to those segments, avoid messaging your users too often. If a user receives too many messages in a short period, they might feel overwhelmed and turn off push notifications or uninstall your app.

### Relevant segment filters {#relevant-segment-filters}

Braze provides the following filters to help you limit the rate at which your users receive messages:

- Last Engaged With Message
- Last Received Any Message
- Last Received Push
- Last Received Email
- Last Received SMS

### Implementing filters {#implementing-filters}

Suppose you create a segment named "Retargeting Filter Showcase" with a filter "Last used app more than 7 days ago" to target users. This is a standard re-engagement segment.

If you have other, more targeted segments that recently sent notifications, you might not want generic campaigns to target the users in this segment as well. If you append the "Last Received Push" filter to this segment, users who received another notification in the past 24 hours leave the segment for the next 24 hours. If they still meet the other criteria of the segment 24 hours later and haven't received any more notifications, they rejoin the segment.

![A segment named "Retargeting Filter Showcase" with the filter group "Last used app more than 7 days ago".](https://www.braze.com/docs/assets/img_archive/rate_limit_daily.png?d1479f76209c72b67018d413d88572e8){: style="max-width:80%;"} 

If you append this filter to all segments targeted by campaigns, your users receive a maximum of one push every 24 hours. You can then prioritize your messaging by making sure that your most important messages are delivered before less important messages.

### Limiting send volume {#setting-a-maximum-user-cap}

In the **Target Audiences** step of your campaign composer, select **Limit send volume** and enter a value for **Maximum sends**. This limit is separate from your campaign filters.

![Audience Summary with a selected checkbox for limiting the number of people who receive the campaign.](https://www.braze.com/docs/assets/img_archive/total_limit.png?a3c421dd7b3b820575e2efced037a1a1){: style="max-width:50%;"} 

**Limit send volume** caps how many users can receive the campaign. Within one scheduled send, each user counts once, even if they get the campaign on more than one channel. With **Every time campaign is scheduled**, the limit resets for each scheduled send. With **Lifetime of the campaign**, earlier sends count toward the limit, but they're counted by messages sent on the busiest channel, not by unique users.

Users in the campaign control group are part of the capped audience and count toward **Maximum sends**. Braze does not send them the message.

Users who are frequency capped on every channel don't count toward **Maximum sends**.

When the eligible audience exceeds **Maximum sends**, Braze selects a subset of eligible users effectively at random. Braze does not prioritize users by recency, engagement, or other profile attributes, so each eligible user has an approximately equal chance of being selected.

**Note:**


This limit counts the users Braze selects for the send. Aborted messages count toward this limit, so Braze may send fewer messages than the number you set. For example, if you set **Maximum sends** to 10,000 and Liquid logic or other conditions abort 2,000 messages, Braze sends 8,000 messages.



#### Send volume limits for multichannel campaigns {#send-volume-limits-for-multichannel-campaigns}

For multichannel campaigns, Braze first selects one audience up to your **Maximum sends** value. Braze then evaluates each user in that capped audience for each channel in the campaign.

As a result, the capped audience size stays the same, but sends per channel can differ based on channel eligibility. For example, if you set **Maximum sends** to 500,000 and a user is only eligible for push and Content Cards, that user receives those channels but not email.

If you split those channels into separate campaigns that each target the same segment and each has its own **Maximum sends** value, each campaign evaluates and caps users independently. Braze does not guarantee that each campaign selects the exact same subset of users.

If you need follow-up campaigns to target users who were sent an earlier campaign, create a segment using the **Received Campaign** filter, then use that segment for the follow-up campaigns.

#### Send volume limits with optimizations {#send-volume-limits-with-optimizations}

For a single-send campaign using **Optimize with BrazeAI™**, the campaign consists of two sends: the initial experiment and the optimized send.

To set up this limit, select **Limit send volume**, then select **Lifetime of the campaign**, and enter a value for **Maximum sends**. Braze splits your **Maximum sends** value by the percentages shown in the **A/B Testing** panel.

If you select **Every time campaign is scheduled**, the experiment and the optimized send each have their own limit. This is typically not desirable.

### Setting a maximum impression cap on campaigns {#setting-a-maximum-impression-cap-on-campaigns}

For in-app messages, you can control marketing pressure by setting the maximum number of impressions your user base sees. After your user base reaches that number, Braze doesn't send more messages. This cap is not exact. Users in the control group don't count toward this cap.

Braze sends in-app message rules to an app at session start. Braze can send a message before impressions reach the cap. If the user triggers that message after impressions reach the cap, the device still displays it.

For example, suppose a game has an in-app message that triggers when a user beats a level, and you cap it at 100 impressions. There have been 99 impressions so far. Alice and Bob both open the game, and Braze tells their devices that they are eligible to receive the message when they beat a level. Alice beats a level first and gets the message. Bob beats the level next, but because his device hasn't communicated with Braze servers since his session started, his device is unaware that the message has met its cap, and he also receives the message. However, when an impression cap has been hit, the next time any device requests the list of eligible in-app messages, the system does not send that message and removes the message from that device.

## Rate limiting and A/B testing {#rate-limiting-and-ab-testing}

When using rate limiting with an A/B test, the rate limit isn't applied to the control group in the same way as the test group, which is a potential source of time bias. To avoid this bias, use appropriate conversion windows.

## Delivery speed rate limiting {#delivery-speed-rate-limiting}

If you anticipate large campaigns driving a spike in user activity and overloading your servers, you can specify a per-minute rate limit for sending messages. Braze sends no more than your rate limit within a minute.

To set a delivery speed rate limit, go to the **Target Audiences** step for campaigns or **Send Settings** for Canvases. Select **Limit the rate at which this Campaign will send** (campaigns) or **Limit the rate at which users will receive messages in this Canvas** (Canvases), then enter a value in **Number of messages per minute**. The presets range from 10 to 1,000,000 messages per minute, and the default is 500,000. To set a custom value, select **Other**, then enter a value from 1,000 to 1,000,000 in increments of 500.

Campaigns without a rate limit can exceed these delivery limits. Braze helps you avoid sends that take too long:

- If the estimated send time exceeds about 20 hours, the dashboard shows a warning.
- If the estimated send time exceeds about 40 hours, Braze blocks the launch.
- If a send runs for 24 hours, Braze emails an alert to the campaign creator.
- If a low rate limit delays a message for 72 hours or more, Braze aborts that message.

**Tip:**


Set a [workspace messaging rate limit](https://www.braze.com/docs/user_guide/administer/global/workspace_settings/messaging_rate_limits) to enforce a rate limit across an entire workspace.



### Example {#example}

If you send 75,000 messages with a 10,000-per-minute rate limit, the delivery spreads over eight minutes. Your campaign delivers no more than 10,000 messages in each of the first seven minutes, and 5,000 in the last minute.

### Number of sends {#number-of-sends}

Rate-limited messages might not be sent evenly over each minute. In the example of a 10,000-per-minute rate limit, Braze makes sure that no more than 10,000 messages are sent per minute. A higher percentage of the 10,000 messages might be sent within the first half minute than within the last half minute.

The rate limit is applied at the start of the message send attempt. When there are fluctuations in the time it takes for the send to complete, the number of completed sends might slightly exceed the rate limit for a few minutes. Over time, the number of sends per minute averages out to no more than the rate limit.

**Important:**


Avoid delaying time-sensitive messages with this form of rate limiting when the segment is large compared to the rate. For example, if the segment contains 30 million users and you set the rate limit to 10,000 per minute, a large portion of your user base won't receive the message until the following day.



### Multichannel campaigns and Canvases {#multichannel-campaigns-and-canvases}

For a multichannel campaign or Canvas, use the **Rate limit type** radio group to choose either a shared rate limit or a channel-based limit. The options are **Set shared rate limit for all messages sent from this campaign** (or **from this Canvas**) and **Set separate rate limit for each channel**.

When a multichannel campaign or Canvas uses a shared rate limit, the total number of messages sent per minute from the campaign or Canvas doesn't exceed the rate limit. For example, if your Canvas has a rate limit of 500,000 per minute and contains email and SMS message steps, Braze sends a total of 500,000 messages per minute across email and SMS.

![The option to limit the rate at which the campaign sends, selected with 500,000 messages per minute.](https://www.braze.com/docs/assets/img_archive/multichannel_campaigns_rate_limit.png?d3a3ece5065401b60644d586b7eca3e6){: style="max-width:50%;"} 

When a multichannel campaign or Canvas uses channel-based rate limiting, the rate limit applies to each of your selected channels. For example, you can set your campaign or Canvas to send a maximum of 5,000 webhooks and 2,500 SMS messages per minute across the campaign or Canvas.

![Separate rate limits for the webhook and SMS, MMS, and RCS channels with 5,000 and 2,500 messages per minute respectively.](https://www.braze.com/docs/assets/img_archive/channel_rate_limits.png?5cd7bc2b254be886a012755462d79646){: style="max-width:70%;"}

#### Push notifications {#push-notifications}

For campaigns or Canvases with push platforms (like Android, iOS, Web Push, or Kindle), you can select **Push notifications** to enforce a rate limit that is shared between all push platforms in your campaign or Canvas.

![The channel dropdown with options for push platforms and push notifications.](https://www.braze.com/docs/assets/img_archive/push_notifications_rate_limit.png?e873c7be4b0f118c2d4464d37a82eee3){: style="max-width:30%;"} 

If you select a limit for push notifications, you can't set individual push channel rate limits. Likewise, if you select limits for individual push channels, you can't set shared push notification limits.

**Important:**


Braze updated the rate-limiting interface to provide more transparency and control on how rate limits apply to multichannel campaigns and Canvases.

- Existing campaigns and Canvases: All existing campaigns and Canvases have been migrated to this interface. Their delivery behavior remains the same. The dashboard displays whether the campaign uses shared or per-channel logic.

- New campaigns and Canvases: For all new campaigns and Canvases, the **Rate limit type** radio group lets you choose your preferred rate limit logic. Select the rate-limiting behavior that aligns with your intended behavior when you set or update a campaign or Canvas rate limit.



#### Rate limiting considerations {#rate-limiting-considerations}

Keep these points in mind when you configure rate limits:

- SMS sends are subject to a rate limit of 50,000 per subscription group. Some SMS providers might enforce other limits.
- The following messages aren't throttled by or counted toward the rate limit:
    - Test sends
    - Seed Groups
    - Content Cards configured to create "at first impression" (The rate of app impressions controls this. For more information about the differences between Card Creation options, see [Card creation](https://www.braze.com/docs/user_guide/channels/content_cards/create_a_content_card/card_creation#differences).)
- Delivery speed rate limits aren't supported for the following:
    - SMS autoresponses
    - SLA-backed messages (such as [Transactional Email](https://www.braze.com/docs/user_guide/channels/transactional_email/create_a_transactional_email))
    - In-app messages
    - Feature flags
    - Banners

The rate limit control doesn't appear for in-app message campaigns.

### Rate limiting and Connected Content retries {#rate-limiting-and-connected-content-retries}

When the [Connected Content retry](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/connected_content/connected_content_retries) is turned on, Braze retries call failures while respecting the rate limit you set for each resend. Consider a campaign that sends 75,000 messages with a 10,000-per-minute rate limit. Suppose that in the first minute, the call fails or is slow, and only 4,000 messages send.

The remaining 6,000 messages are sent within the rate limit, which can add a minute to the total time it takes to send your message.

| Minute | No Failure | 6,000 Failure in Minute 1 |
|--------|------------|---------------------------|
| 1      | 10,000     | 4,000                     |
| 2      | 10,000     | 10,000                    |
| 3      | 10,000     | 10,000                    |
| 4      | 10,000     | 10,000                    |
| 5      | 10,000     | 10,000                    |
| 6      | 10,000     | 10,000                    |
| 7      | 10,000     | 10,000                    |
| 8      | 5,000      | 10,000                    |
| 9      | 0          | 6,000                     |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="Rate limiting and Connected Content retries" }

Connected Content requests aren't rate-limited independently. They follow the webhook rate limit. For example, if each webhook makes one Connected Content call to a unique endpoint, you can expect 5,000 webhooks and 5,000 Connected Content calls per minute. Caching can reduce the number of Connected Content calls. Retries can increase them, so check that the Connected Content endpoint can handle some fluctuation.

**Note:**


Rate limits are speed limits and do not define an exact send speed. Generally, messages are spread out evenly within any given minute, and in the vast majority of cases, they are sent at or very close to the configured limit. This is not always the case. For example, when messages are very large (such as emails with many Content Blocks, Connected Content tags, or Catalog item tags), or when there are many Liquid aborts (aborted messages still consume a slot and can reduce effective send rates).

In practice, the sustained send rate (completed messages per minute) may be lower than the configured rate limit due to retries, network variability, downstream endpoint latency, and per-minute smoothing. If you consistently see significantly lower throughput than expected, check Connected Content response times, error rates (such as `429`), and retry behavior.



## Frequently asked questions

### If I change a send throttle on an active Canvas, does it affect users already in the Canvas? {#if-i-change-a-send-throttle-on-an-active-canvas-does-it-affect-users-already-in-the-canvas}

Yes, when you increase or decrease a Canvas rate limit, the updated limit takes effect for new messages within approximately 30 seconds of the change due to caching.

### Why does the dashboard show a rate limit error for my campaign? {#why-does-the-dashboard-show-a-rate-limit-error-for-my-campaign}

This usually means the campaign's [delivery speed rate limit](#delivery-speed-rate-limiting) is set too low for the audience size, so completing the send would take longer than the allowed window and Braze surfaces a warning. Increase the delivery speed rate limit, reduce the audience, or use **Limit send volume** so each scheduled occurrence finishes within the allowed send window. You can also set a [workspace messaging rate limit](https://www.braze.com/docs/user_guide/administer/global/workspace_settings/messaging_rate_limits) to enforce a cap across campaigns.

**Limit send volume** controls how many users are eligible for a send, not how many messages Braze sends per minute. Only a delivery speed rate limit sets per-minute throughput.

If you're already at the maximum delivery speed rate limit available for your company, contact your customer success manager to request an increase.

### Why am I seeing email bounces or deferrals? {#why-am-i-seeing-email-bounces-or-deferrals}

Email bounce and deferral messages use many different codes and provider-specific text. Don't treat a particular code as a sign of a rate limiting problem, as the cause depends on your sending context and mailbox-provider feedback.

If messages are temporarily deferred, sending less might help in the short term. Use a [delivery speed rate limit](#delivery-speed-rate-limiting), **Limit send volume**, or both.

For a long-term solution, work with a deliverability expert to review your bounce and deferral data.
