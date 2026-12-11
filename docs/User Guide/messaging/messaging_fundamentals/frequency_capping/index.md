# Frequency capping

> Frequency capping limits how often each user can receive campaign or Canvas sends. You can also set guardrails with [rate limiting](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/rate_limiting), [quiet hours](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/quiet_hours), and [Message Prioritization](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/message_prioritization).

## About frequency capping {#about-frequency-capping}

As your user base grows and your messaging scales to include lifecycle, triggered, transactional, and conversion campaigns, prevent your notifications from appearing "spammy" or disruptive. Frequency capping gives you greater control over your users' experience, so you can create the campaigns you want without overwhelming your audience.

## Use rate limiting and frequency capping together {#use-rate-limiting-and-frequency-capping-together}

When you enable both rate limiting and frequency capping on a campaign, Braze applies them in the following order:

1. Rate limit is applied first to select the initial pool of users who can receive messages.
2. Frequency cap is applied second to filter users from that pool.
3. Messages are sent to the remaining users.

**Important:**


If many users in your rate-limited pool are frequency capped, you may send fewer messages than your rate limit value. Braze does not backfill additional users from the rate limit once frequency capping removes users from the send pool.



### Example {#frequency-capping-and-rate-limiting-example}

With a rate limit of 500 users and frequency capping enabled, if 200 of those 500 rate-limited users are frequency capped, only 300 messages are sent, not 500.

### Recommendations

If you need to reach a specific number of users when using both features together, consider the following approaches:

- Increase your rate limit to account for users who are frequency capped. For example, if you want to reach 500 users but expect some to be frequency capped, set your rate limit higher, such as 1,000 users.
- Use rate limiting alone to control the volume of messages sent per campaign.
- Contact your customer success manager for help designing a messaging strategy that balances business needs and technical considerations.

## Feature overview {#freq-cap-feat-over}

Frequency capping is applied at the campaign or Canvas component send level and can be set up for each workspace from **Settings** > **Frequency Capping Rules**. In campaigns, the **Frequency Capping** section is under **Delivery Controls**. In Canvases, it's under **Send Settings**.

By default, frequency capping is turned on when you create new campaigns. In **Settings** > **Frequency Capping Rules**, you can choose the following:

- The messaging channel you want to cap: push, email, SMS, MMS, RCS, webhook, WhatsApp, LINE, KakaoTalk, or any of those channels. To cap across all channels, select **Any applicable channel**.
  - SMS, MMS, and RCS share one frequency-capping rule type (the dashboard labels it **SMS** or **SMS/MMS/RCS**, depending on whether MMS is enabled).
- How many times each user can receive a campaign or Canvas component sent from a channel within a certain time frame.
- How many times each user can receive a campaign or Canvas component sent by [tag](#frequency-capping-by-tag) within a certain time frame.
- How many times each user can receive a campaign or Canvas component in a Message Prioritization category within a certain time frame.

This time frame can be measured in minutes, days, or weeks (seven days), with a maximum duration of 30 days.

Each line of frequency caps is connected using the `AND` operator. You can add up to 15 rules per workspace, and each rule can allow up to 100 messages. You can include multiple caps for the same message types. For instance, you can cap users to no more than one push per day and no more than three pushes per week. Aborted messages don't count toward frequency capping.

If you use [Message Prioritization](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/message_prioritization), frequency capping is required for prioritized messages, so you can't turn it off for those messages.

![Frequency capping section with lists of campaigns and Canvases that rules apply to and do not apply to.](https://www.braze.com/docs/assets/img_archive/rate_limiting_overview_2.png?781b08f193bba592dbb1845fb4abc10b){: style="max-width:90%;"} 

### Behavior when users are frequency capped or a message is aborted on a Canvas step

Global frequency capping alone doesn't exit users from a Canvas. On [Message steps](https://www.braze.com/docs/user_guide/messaging/canvas/canvas_components/message_step), users still advance when a message isn't sent because of global frequency capping, in line with [how users advance](https://www.braze.com/docs/user_guide/messaging/canvas/canvas_components/message_step#how-users-advance) through the step. The same applies when a message is aborted (for example, by a Liquid abort condition): the user continues through the Canvas as if the message had been sent.

This is separate from **Delivery validations** on a Message step. If a user doesn't meet your delivery validation criteria at send time, they can exit the Canvas at that step.

## Delivery rules {#delivery-rules}

Some campaigns, like transactional messages, should always reach the user, even if the user has already reached their frequency cap. For example, a delivery app may want to send an email or push when an item is delivered, regardless of how many campaigns the user has received.

To override frequency capping rules for a campaign, turn off **Frequency Capping** when you schedule that campaign's delivery. Braze then asks whether the campaign should still count toward your frequency cap. Messages that count toward frequency capping are included in calculations for the Intelligent Channel filter.

Transactional campaigns always have frequency capping turned off.

When you send [API campaigns](https://www.braze.com/docs/api/endpoints/messaging), which are often transactional, you can set `override_frequency_capping` to `true` in the API request to ignore frequency capping rules. The legacy `override_messaging_limits` parameter is an alias for this parameter. In the dashboard, API campaigns show only the question about whether the campaign counts toward caps.

By default, new campaigns and Canvases that do not obey frequency caps also don't count toward them. This is configurable for each campaign and Canvas.

**Note:**


This behavior changes the default behavior when you turn off frequency capping for a campaign or Canvas. The changes are backward compatible and do not impact messages that are currently live.



![Delivery Controls section with Frequency Capping turned on.](https://www.braze.com/docs/assets/img_archive/frequencycappingupdate.png?43b1820a331b58fc92694e54f06b9c1f){: style="max-width:90%;"} 

### How sends count toward caps {#how-sends-count-toward-caps}

Frequency capping applies per dispatch: each time Braze sends a campaign or Canvas component to a user counts toward your caps, not each message variant or platform inside that send. For example, if users are capped at five push campaigns per week, they don't receive any push campaigns after the fifth dispatch until the cap resets.

#### When frequency capping is checked

Braze checks the cap when a campaign sends or a user reaches a Canvas Message step, before quiet hours. If the user is already at cap, Braze skips the send and does not hold it for quiet hours. Otherwise, quiet hours may hold or abort the message, and Braze checks the cap again at the delayed send.

Because caps use the user's local calendar, a hold that crosses midnight may change whether the user is still under the cap.

For example, quiet hours run from 11 pm to 8 am. A user enters an email campaign at 11 pm. If they have already hit a one-email-per-day cap, Braze skips the send at 11 pm and does not hold it. If they have not hit the cap, Braze holds the send until 8 am the next day, then checks the cap again at 8 am. Because frequency capping is calculated by calendar day, that 8 am send is evaluated against the new day's cap, not 11 pm.

#### Multichannel sends

When a single dispatch uses multiple channels, that dispatch counts at most once per frequency capping rule that applies. For example, if you create a multichannel campaign that sends email, iOS push, and Android push in one delivery and your workspace has rules for push and email, and a rule that applies to all channels, that delivery counts once toward the push rule, once toward the email rule, and once toward the all-channel rule. It doesn't count once per push platform or per message inside the send. If users are capped to one push and one email campaign per day and they receive this multichannel campaign, they aren't eligible for additional push or email campaigns for the rest of the day unless a campaign ignores frequency capping rules.

In-app messages, Content Cards, and Banners aren't counted toward caps on campaigns or Canvas components of any type, and frequency caps don't apply to them.

#### Push notifications with multiple devices

For push campaigns, frequency capping counts at the campaign or Canvas component level, not per individual device. If a user profile has multiple devices registered for push (for example, an iPhone and an iPad), a campaign-level frequency cap counts that as one send, regardless of how many devices receive the notification. This is similar to how a recurring campaign with a daily cadence counts as one send per day, even if it recurs multiple times throughout the week.

**Important:**


Global frequency capping uses the user's time zone. Rules of one day or longer are calculated by calendar day, not 24-hour periods. For example, if you set up a frequency capping rule of sending no more than one campaign a day, a user may receive a message at 11 pm in their local time zone, and they would be eligible to receive another message an hour later. Rules shorter than one day use a rolling window. A week rule covers today and the 6 previous calendar days. If a user doesn't have a time zone, Braze uses the workspace time zone.



### Use cases




Suppose you set a frequency capping rule so that your users receive no more than three push notification campaigns or Canvas steps per week from all campaigns or Canvas steps.

If a user is slated to receive three push notifications, two in-app messages, and one Content Card this week, the user receives all of those messages.




This scenario uses a frequency capping rule for users to receive no more than two push notification campaigns or Canvas steps per week from all campaigns or Canvas steps.

The following scenario occurs:

- A user triggers the same campaign `Campaign ABC` three times over the course of a week.
- This user triggers `Campaign ABC` once on Monday, once on Wednesday, and once on Thursday.

![Frequency Capping section with the rule of sending no more than 2 push notification campaigns/Canvas steps from all campaigns/Canvas steps to a user every 1 week.](https://www.braze.com/docs/assets/img/standard_rules_fnfn.png?aa59219fc1224044b18d1b834d97ecb0)

The expected behavior is:

- This user receives the campaign sends that triggered on Monday and Wednesday.
- This user doesn't receive the third campaign send on Thursday, because the user already received two push campaign sends that week.




## Frequency capping by tag

You can apply [frequency capping rules](#delivery-rules) to specific tags on your campaigns and Canvases, so you can base frequency capping on custom-named groups.

With frequency capping by tag, rules can be set on the main and nested tags, so Braze takes all tags into account. For example, if you use the main tag A as the frequency cap, Braze also includes information from the nested tags (for example, tags B and C) when it determines the limit.

**Note:**


For performance reasons, Braze considers up to 500 tagged messages per tag when it checks frequency cap rules by tag. The system sorts messages by recent activity. If more messages than that limit have recent activity, a user may receive multiple messages even if they're tagged with the same tag.



You can also combine regular frequency capping with frequency capping by tags. Consider the following rules:

1. No more than three push notification campaigns or Canvas components per week from all campaigns and Canvas steps. <br>**AND**
2. No more than two push notification campaigns or Canvas components per week with the tag `promotional`.

![Frequency Capping section with two rules limiting how many push notification campaigns/Canvases can be sent to a user every 1 week.](https://www.braze.com/docs/assets/img/tag_rule_fnfn.png?a9917993e2cb1935f9434a18c04c4a9b "rules")

As a result, your users receive no more than three campaign sends per week over all campaigns and Canvas steps, and no more than two push notification campaigns or Canvas components with the tag `promotional`.

**Important:**


Canvases are tagged at the Canvas level, as opposed to tagging by component. So, each Canvas component inherits all of the Canvas-level tags.



### Conflicting rules

When rules conflict, the most restrictive, applicable frequency capping rule is applied to your users. For example, suppose you have the following rules:

1. No more than one push notification campaign or Canvas component per week from all campaigns and Canvas components. <br>**AND**
2. No more than three push notification campaigns or Canvas components per week with the tag `promotional`.

![Frequency Capping section with conflicting rules to limit how many push notification campaigns/Canvas steps are sent to a user every 1 week.](https://www.braze.com/docs/assets/img/global_rules.png?05cfe7196177a251ff040f3e54dbb8d1 "global rules")

In this example, your user doesn't receive more than one push notification campaign or Canvas component with the tag "promotional" in a given week, because you specified that users shouldn't receive more than one push notification campaign or Canvas component from all campaigns and Canvas components. In other words, the most restrictive applicable frequency rule applies to a given user.

### Tag count

Frequency capping by tag rules is computed at the time a message is sent. This means that frequency capping by tag only counts tags that are currently on the campaigns or Canvases that a user received in the past. It does not count the tags that were on the campaigns or Canvases during the time they were sent, but have since been removed. It counts if a tag is later added to a message that a user received in the past, but before the newest tagged message is sent. Changes to a message's tags can take up to about 1 hour to take effect.

#### Use case

Consider the following campaigns and frequency capping by tag rule:

**Campaigns**:

- Campaign A is a push campaign tagged as `promotional`. It is slated to be sent at 9 am on Monday.
- Campaign B is a push campaign tagged as `promotional`. It is slated to be sent at 9 am on Wednesday.

**Frequency Capping by Tag Rule:**

- Your user should receive no more than one push notification campaign per week with the tag `promotional`.<br><br>

| Action | Result |
|---|---|
| The `promotional` tag is removed from Campaign A after your user received the message, but before Campaign B has sent. | Your user receives Campaign B. |
| The `promotional` tag is mistakenly removed from Campaign A after your user received the message. <br> The tag is added back to Campaign A on Tuesday, before Campaign B is sent. | Your user does not receive Campaign B. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Use case" }

### Sending at large scales {#sending-at-large-scales}

Frequency capping by tag rules might not be applied properly at large scales, such as more than 500 tagged messages per tag from campaigns or Canvas components.

For example, suppose your frequency capping by tag rule is:

> No more than two email campaigns or Canvas components with the tag `Promotional` to a user every week.

If you send a user more than 500 emails with the `Promotional` tag over the course of a week, with frequency capping turned on, more than two of those emails may be sent to the user.

Because 500 tagged messages per tag are more messages than most brands send to their users, this limitation is unlikely to affect you. To avoid it, you can set a cap for the maximum number of emails you'd like your users to receive over the course of a week.

For example, you might set up the following rule:

> No more than three email campaigns or Canvas components per week from all campaigns and Canvas steps.

This rule limits each user to no more than three emails per week from campaigns and Canvas components with frequency capping turned on.

## Frequently asked questions {#frequently-asked-questions}

### Does frequency capping cause users to exit a Canvas? {#does-frequency-capping-cause-users-to-exit-a-canvas}

No. On a [Message step](https://www.braze.com/docs/user_guide/messaging/canvas/canvas_components/message_step), global frequency capping skips that send and the user advances to the next step. The user stays in the Canvas. For how this differs from **Delivery validations**, see [Behavior when users are frequency capped or a message is aborted on a Canvas step](#behavior-when-users-are-frequency-capped-or-a-message-is-aborted-on-a-canvas-step).

### How can I identify users who were frequency capped in a Canvas? {#how-can-i-identify-users-who-were-frequency-capped-in-a-canvas}

Users who are frequency capped don't generate a send event for that step. To identify these users, you can use [Currents](https://www.braze.com/docs/user_guide/data/distribution/braze_currents) to track message frequency capped events. You can also track message aborted events where `abort_type` is `frequency_capped`. Alternatively, you can create a [Segment Extension](https://www.braze.com/docs/user_guide/audience/segments/segment_extension) to analyze users who entered the Canvas but didn't receive the expected message.

### Does global frequency capping apply to triggered in-app messages? {#does-global-frequency-capping-apply-to-triggered-in-app-messages}

No, global frequency capping only applies to push, email, SMS, MMS, RCS, webhook, WhatsApp, LINE, and KakaoTalk messages.

### Does global frequency capping apply to RCS? {#does-global-frequency-capping-apply-to-rcs}

Yes. There is no separate RCS frequency capping rule. RCS sends count toward the same workspace rule as SMS. That rule also applies to Message Prioritization. For how the dashboard labels that rule, see [Feature overview](#freq-cap-feat-over). For setup context, see [RCS setup](https://www.braze.com/docs/user_guide/channels/sms_mms_and_rcs/message_setup/rcs_setup#frequency-capping-and-message-prioritization).

### If several messages are eligible at the same time and only some fit under the cap, which messages send? {#if-several-messages-are-eligible-at-the-same-time-and-only-some-fit-under-the-cap-which-messages-send}

Braze sends up to the limit. When multiple sends compete in the same window, the messages that are processed first are the ones that count toward the cap. Remaining sends in that window are capped.

### Do failed webhooks count toward the global frequency cap? {#do-failed-webhooks-count-toward-the-global-frequency-cap}

No. A webhook counts toward the cap when Braze records a successful delivery. Unsuccessful webhook responses (for example, `4xx` or `5xx` status codes) don't count toward the cap.

### What does "Sent" mean for frequency capping?

In analytics and frequency capping, _Sent_ refers to when Braze dispatches the message (the send is recorded), not guaranteed final delivery to the device or inbox. Frequency capping and send counts use these recorded send events, which can differ from downstream "delivered" metrics.

### Can I see when a frequency capping rule was created or last updated? {#can-i-see-when-a-frequency-capping-rule-was-created-or-last-updated}

No. Frequency capping rules don't show create or last-updated timestamps in the dashboard. Changes to these rules also aren't included in the [Security Event report](https://www.braze.com/docs/user_guide/administer/global/admin_settings/security_settings#security-event-report).
