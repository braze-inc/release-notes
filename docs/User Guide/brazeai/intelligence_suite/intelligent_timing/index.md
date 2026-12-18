# [![Braze Learning course](https://www.braze.com/docs/assets/img/bl_icon3.png?5f6465f63e399dec15d7020b6f4d2452)](https://learning.braze.com/intelligent-timing){: style="float:right;width:120px;border:0;" class="noimgborder"}Intelligent Timing

> Use Intelligent Timing to deliver your message to each user when Braze determines a user's optimal send time, which is when a user is most likely to engage (open or click). This makes it easier for you to check that you are messaging your users at their preferred time and can lead to higher engagement.

## About Intelligent Timing

Braze calculates the optimal send time based on a statistical analysis of your users' past interactions with your app and their interactions with each messaging channel. The following interaction data is used: 

- Session times
- Push Direct Opens
- Push Influenced Opens
- Email Clicks
- Email Opens (excluding [Machine Opens](https://www.braze.com/docs/user_guide/analytics/metrics_glossary#machine-opens))
- SMS Clicks (only if [link shortening](https://www.braze.com/docs/user_guide/channels/sms_mms_and_rcs/message_features_and_optimization/link_shortening) and advanced tracking are enabled)

For example, Sam might open your emails in the morning regularly, but she opens your app and interacts with notifications in the evening. That means Sam would receive an email campaign with Intelligent Timing in the morning, while she would receive campaigns with push notifications in the evening, when she's more likely to engage.

If a user doesn't have any relevant engagement data for Braze to calculate the optimal send time, you can specify a fallback time.

## Examples

- Send recurring campaigns that aren't time sensitive
- Automate campaigns with users from multiple time zones
- When messaging your most engaged users (those with the most engagement data)

## Using Intelligent Timing

This section describes how to configure Intelligent Timing for your campaigns and Canvases.



### Step 1: Add Intelligent Timing

1. Create a campaign and compose your message.
2. Select the **Scheduled Delivery** as your delivery type.
3. Under **Time-Based Scheduling Options**, select **Intelligent Timing**.
4. Set the entry frequency. For one-time sends, select **Once** and select a send date. For recurring sends, select **Daily**, **Weekly**, or **Monthly** and configure the recurrence options. See [Considerations](#considerations) for more guidance.
5. Optionally, configure [Quiet Hours](#quiet-hours).
6. Specify a [fallback time](#campaign-fallback). This is when the message is sent if a user's profile doesn't have any relevant events to calculate an optimal time.

![Campaign scheduling screen showing Intelligent Timing with fallback time and quiet hours settings](https://www.braze.com/docs/assets/img/intelligent_timing/campaign_scheduling.png?a2c851b51abca64366e12363f5b0853a)

#### Quiet hours {#quiet-hours}

Use quiet hours to prevent messages from being sent during specific hours. This is helpful when you want to avoid sending messages during early morning hours or overnight, while still allowing Intelligent Timing to determine the best delivery window.

**Note:**


Quiet hours has replaced the **Only send within specific hours** setting. Instead of choosing when messages can be sent, you now choose when they shouldn’t be sent. For example, to send messages between 4 pm and 6 pm, set quiet hours from 6 pm to 4 pm the next day.



1. Select **Enable Quiet Hours**.
2. Select the start and end time when **not** to send messages.

![Quiet hours toggle turned on with start and end time set to block message delivery overnight](https://www.braze.com/docs/assets/img/intelligent_timing/quiet_hours.png?6b700a60f8173e86e13f197c95b06b93)

When quiet hours are turned on, Braze won't send messages during the quiet period—even if that time matches a user's optimal send time. Intelligent Timing only picks send times outside quiet hours, in this order:

1. Braze ranks each user's engagement times from strongest to weakest and uses the first one that falls outside quiet hours.
2. If none of the user's times fall outside quiet hours, Braze uses your [fallback time](#campaign-fallback), as long as it also falls outside quiet hours.
3. If neither applies, the message sends shortly after quiet hours end.

To leave room for processing delays, Intelligent Timing treats quiet hours as starting 35 minutes early and ending about 5 minutes late. No message is scheduled in the last 35 minutes before quiet hours start. The abort fallback option is not available when Intelligent Timing is on. If processing delays still push a message into quiet hours, it isn't sent.

For example, if quiet hours are set from 10 pm to 6 am, Intelligent Timing doesn't schedule messages between 9:25 pm and about 6:05 am. A user whose strongest engagement time is 5:30 am receives the message at their next-best time outside that window. If they have none, they receive it at the fallback time or, failing that, shortly after 6 am.

**Important:**


If you use quiet hours to leave only a short send window open, such as for a time-sensitive offer, keep the window well over 35 minutes long. The last 35 minutes of the window aren't used. In a window of 35 minutes or less, Braze schedules messages for the start of the window, but if queuing delays push messages into quiet hours, they are dropped. For messages that must go out within a short window, consider a scheduled send in users' local time instead.



For more information, see [Quiet hours](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/quiet_hours).

#### Preview delivery times

To see an estimate of how many users will receive the message in each hour of the day, use the preview chart (campaigns only).

1. Add segments or filters in the Target Audiences step.
2. In the section **Preview Delivery Times for** (which appears in both the Target Audiences and Schedule Delivery steps), select your channel.
3. Click **Refresh Data**.

![Delivery preview chart for Android Push showing peak engagement time between 12 to 2 PM, and the most popular app time being 2 PM.](https://www.braze.com/docs/assets/img/intel-timing-preview.png?51ee4d83ec571b41eedfd0d6a026112e)

### Step 2: Choose a send date

Next, select a send date for your campaign. Keep the following in mind when scheduling campaigns with Intelligent Timing:

#### Launch campaign 25 hours in advance

Launch your campaign at least 25 hours before the send date begins. For example, for a Friday send date, launch by 11 pm on Wednesday. Use the time zone set in your workspace for these dates and times. This lead time is needed because Braze starts the send date in the world's earliest time zone and delivers to each user at their optimal time on the send date in their own time zone. Delivery continues until the send date has ended in every time zone, about 48 hours after it begins in the first. If you launch later, some users' optimal times may already be in the past in their time zone.

**Important:**


If a campaign is launched and a user's optimal time is less than an hour in the past, the message goes out immediately. If the optimal time is more than an hour in the past, the message is not sent at all.



#### 3-day window for segment filters

If you're targeting an audience that has performed an action in a certain period of time, allow for at least a 3-day window in your segment filters. For example, instead of `First used app more than 1 day ago` and `First used app less than 3 days ago`, use 1 day and 4 days.

![Filters for the target audience where the campaign targets users who first used app between 1 and 4 days ago.](https://www.braze.com/docs/assets/img/intelligent_timing/first_used_app.png?8b858d1546e734aa0a65f8a0810ae437)

For scheduled campaigns, Braze runs the first segmentation check in Samoa time (UTC+13), which can be many hours before a user's optimal send time. That check is at midnight on the scheduled day. If quiet hours are on, Braze runs the check at the earliest time a message can send in Samoa time. For example, if quiet hours are 12 pm to 8 am, the check is at 8 am Samoa time. A window shorter than 3 days can exclude users at that first check. At the optimal send time, date-based filters use the original dispatch time as their reference.

For more information, see [When does Braze check the eligibility criteria for segment and audience filters?](#when-does-braze-check-the-eligibility-criteria-for-segment-and-audience-filters).

#### Schedule the optimized send at least 2 days after the A/B test

If you use [Optimize with BrazeAI™](https://www.braze.com/docs/user_guide/brazeai/intelligence_suite/variant_selection) for a single-send campaign, Intelligent Timing may affect the duration and timing of your campaign.

When using Intelligent Timing, set the experiment duration so the optimized send begins at least two days after the A/B test starts. For example, if your test starts on April 16 at 4:00 PM, configure the optimized send to begin no sooner than April 18 at 4:00 PM. This gives Braze enough time to evaluate user behavior and send messages at the optimal time.

### Step 3: Configure quiet hours (optional)

Optionally, you can choose to limit the delivery window. This may be useful if your campaign pertains to a specific event, sale, or promotion, but is generally not recommended when using Intelligent Timing. For more information, refer to [Considerations](#considerations).

Quiet hours act as a no-send window. Intelligent Timing still determines each user's optimal send time, but if that time falls within quiet hours, Braze picks the user's next-best time outside quiet hours instead. For details, including the 35-minute margin before quiet hours start, see [Quiet hours](#quiet-hours).

To configure quiet hours:

1. When configuring Intelligent Timing, select **Enable Quiet Hours**.
2. Enter the start and end time of the quiet hours window.

### Step 4: Choose a fallback time {#campaign-fallback}

Choose a fallback time to use if a user's profile doesn't have any relevant events to calculate an optimal delivery time.

![Scheduling a campaign with Intelligent Timing](https://www.braze.com/docs/assets/img/intelligent_timing_1.png?1a691dbab013f9a02aabdc71d1ddc9f0)

You can choose one of the following options:

- **Most popular:** This is the most popular time your app is used among all users.
- **Custom:** This is a custom fallback of your choice. The message is delivered based on each individual user's local time zone.



The most popular app time is the hour with the most session starts in your workspace (in users' local time) on the most recent completed day that falls on the same day of the week as the send date. This time is displayed in red on the preview chart.

In the unlikely event that your app doesn't have enough session data to calculate when the app is most used (a completely new app with no data), the message sends at 5 pm in the user's local time zone. If the user's local time is unknown, it sends at 5 pm in your company time zone.

It's important to be aware of the limitations of using Intelligent Timing early in a user's lifecycle when limited data is available. It can still be valuable, as even users with few recorded sessions can offer insights into their behavior. However, Braze can more effectively calculate the optimal send time later in a user's lifecycle.





Use the custom fallback time to choose a different time to send the message. Similar to the most popular app time, the message sends at the fallback time in the user's local time zone. If the user's local time zone is unknown, it sends in your company time zone.

For campaigns with a custom fallback time specified, if you launch the campaign within 24 hours of the send date, users whose optimal times have already passed receive the campaign at the custom fallback time. If the custom fallback time has already passed in their time zone, the message sends immediately.




### Step 5: Preview delivery times

To see an estimate of how many users receive the message in each hour of the day, use the preview chart:

1. Add segments or filters in the **Target Audiences** step.
2. In the section **Preview Delivery Times for** (which appears in both the **Target Audiences** and **Schedule Delivery** steps), select your channel.
3. Select **Refresh Data**.

The preview chart shows each hour of the day using your local time. The labels aren’t set to one global time zone.

![Example preview of delivery times for Android Push.](https://www.braze.com/docs/assets/img/intel-timing-preview.png?51ee4d83ec571b41eedfd0d6a026112e)

Whenever you change any settings about Intelligent Timing or your campaign audience, refresh the data again to view an updated chart.

The chart shows users who had relevant events to calculate an optimal time in blue and users who will use the fallback time in red. Use the calculation filters to adjust the preview view for a more granular look at either user group.




### Step 1: Add Intelligent Timing

In your Canvas, add a [Message step](https://www.braze.com/docs/user_guide/messaging/canvas/canvas_components/message_step), then go to **Delivery Settings** and select **Using Intelligent Timing**.

Messages will be sent to users who entered the step that day at their optimal local time. However, if their optimal time has already passed that day, it'll be delivered at the optimal time during the following day instead. Message steps that target multiple channels may send or attempt to send messages at different times for different channels. When the first message in a Message step attempts to send, all users are auto-advanced.

### Step 2: Choose a fallback time

Choose a fallback time for the message to send to users in your audience who don't have any relevant engagement data for Braze to calculate an optimal send time. You can choose one of the following options:

- **Most popular:** This is the most popular time your app is used among all users.
- **Custom:** This is a custom fallback of your choice. The message is delivered based on each individual user's local time zone.



The most popular app time is the hour with the most session starts in your workspace (in users' local time) on the most recent completed day that falls on the same day of the week as the send date. This time is displayed in red on the preview chart.

In the unlikely event that your app doesn't have enough session data to calculate when the app is most used (a completely new app with no data), the message sends at 5 pm in the user's local time zone. If the user's local time is unknown, it sends at 5 pm in your company time zone.

It's important to be aware of the limitations of using Intelligent Timing early in a user's lifecycle when limited data is available. It can still be valuable, as even users with few recorded sessions can offer insights into their behavior. However, Braze can more effectively calculate the optimal send time later in a user's lifecycle.





Use the custom fallback time to choose a different time to send the message. Similar to the most popular app time, the message sends at the fallback time in the user's local time zone. If the user's local time zone is unknown, it sends in your company time zone.

For campaigns with a custom fallback time specified, if you launch the campaign within 24 hours of the send date, users whose optimal times have already passed receive the campaign at the custom fallback time. If the custom fallback time has already passed in their time zone, the message sends immediately.




### Step 4: Add a Delay step

Unlike with campaigns, you don't need to launch your Canvas 25 hours before the send date because Intelligent Timing is set on the step level, not the Canvas level.

Instead, add a [Delay step](https://www.braze.com/docs/user_guide/messaging/canvas/canvas_components/delay_step) of at least two calendar days between the user entering the Canvas and when they receive the Intelligent Timing step.

#### Calendar vs. 24-hour days

When using Intelligent Timing after a Delay step, the delivery date may vary depending on how you calculate your delay. This only applies when your delay is set to **After a duration**, as there is a difference between how "days" and "calendar days" are calculated.

- **Days:** 1 day is 24 hours, calculated from the time the user enters the Delay step.
- **Calendar days:** 1 day is the period from when the user enters the Delay step to midnight in their time zone. This means 1 calendar day could be as short as a few minutes.

When using Intelligent Timing, we recommend using calendar days for delays rather than 24-hour days. This is because with calendar days, the message will be sent on the last day of the delay, at the optimal time. With a 24-hour day, there's a chance the user's optimal time is before they enter the step, which means an extra day will be added to their delay.

For example, say Luka's optimal time is 2:00 pm. He enters the Delay step at 2:01 pm on March 1, and the delay is set to 2 days.

- Day 1 ends on March 2 at 2:01 pm
- Day 2 ends on March 3 at 2:01 pm

However, Intelligent Timing is set to deliver at 2 pm, which has already passed. So Luka won't receive the message until the following day: March 4 at 2:00 pm.

![Graphic depicting the difference between days and calendar days, where if a user's optimal time is 2 pm, but they enter the delay step at 2:01 pm, and the delay is set to 2 days. Days delivers the message 3 days later because the user entered the step after their optimal time, whereas calendar days delivers the message 2 days later, on the last day of the delay.](https://www.braze.com/docs/assets/img/intelligent_timing_daysvcalendardays.png?6b20bd5929b46ed01ca4e34f06045b81){: style="border:none;"}



## Considerations

- In-app messages and webhooks are delivered immediately and not given optimal times.
- Intelligent Timing is not available for API-triggered campaigns.
- Intelligent Timing should not be used in the following scenarios:
    - **Rate limiting:** If both rate limiting and Intelligent Timing are used, there is no guarantee about when the message will be delivered. Daily recurring campaigns with Intelligent Timing do not accurately support a total message send cap.
    - **IP warming campaigns:** Some Intelligent Timing behaviors can cause difficulties in hitting daily volumes that are needed when you are first warming up your IP. This is because Intelligent Timing evaluates segments twice—once when the campaign or Canvas is first created, and again before sending to users to verify that they should still be in that segment. This can cause segments to shift and change, often leading to some users falling out of the segment on the second evaluation. These users don't get replaced, impacting how close to the maximum user cap you can achieve.

## Troubleshooting

### Preview chart showing few users with optimal times

If there aren't any relevant events for a user (for example, new users with little to no engagement), Braze uses the configured fallback setting—either your custom fallback time or the most popular time to use the app among all users.

### Impact of time zone on Intelligent Timing delivery

Intelligent Timing uses each user's local time zone and calendar days to determine optimal delivery. Because of this, users in time zones ahead of or behind your campaign's reference time zone may receive messages on a different calendar day than you might expect. 

For example, if a campaign is scheduled for March 15 and a user's optimal time is calculated for that date, a user in a time zone ahead of the campaign's reference point may receive the message late on March 14 in the reference time zone, while a user in a time zone behind the reference point may receive it on March 16.

If users don't receive messages as expected, check that the time zone field in their profile is populated correctly. If the time zone field is empty, the user may receive messages that align with the company's time zone instead of their local time.

### Sending past the scheduled date

Your Intelligent Timing campaign might send past the scheduled date if you use [Optimize with BrazeAI™](https://www.braze.com/docs/user_guide/brazeai/intelligence_suite/variant_selection). For a single-send campaign, Braze sends the best-performing variant to the remaining audience after the initial test, which increases the campaign duration.

If you use Intelligent Timing, leave enough time for the A/B test to finish and schedule the optimized send for two days after the initial test.

## Frequently Asked Questions (FAQ) {#faq}

### General

#### What does Intelligent Timing predict?

Intelligent Timing focuses on predicting when a user is most likely to open or click your messages to ensure your messages reach users at optimal engagement times.

#### Is Intelligent Timing calculated separately for each day of the week?

No, Intelligent Timing isn’t tied to specific days. Instead, it personalizes send times based on each user’s unique engagement patterns and the channel you’re using, such as email or push notifications. This ensures your messages reach users when they’re most receptive.

### Calculations

#### What data is used to calculate the optimal time for each user?

To calculate the optimal time, Intelligent Timing:

1. Analyzes the interaction data for each user recorded by the Braze SDK. This includes:
  - Session times
  - Push direct opens
  - Push influenced opens
  - Email clicks
  - Email opens (excluding machine opens)
2. Groups these events by time, identifying the optimal send time for each user.

#### Are Machine Opens included when calculating optimal time?

No, [Machine Opens](https://www.braze.com/docs/user_guide/analytics/metrics_glossary#machine-opens) are excluded from calculations for optimal time. This means that send times are based solely on genuine user engagement, providing more accurate timing for your campaigns.

#### How precise is the optimal time?

Intelligent Timing schedules messages during each user’s “most engaged hour” based on their session starts and message open events. Within that hour, the message timing is rounded to the nearest five minutes. For example, if a user’s optimal time is calculated as 4:58 PM, the message will be scheduled for 5:00 PM. There may be slight delays in delivery due to system activity during busy periods.

#### What are the fallback calculations if there are no relevant events?

If there are no relevant events for a user, Intelligent Timing uses the configured fallback setting in your message settings—either a custom fallback time or the most popular time to use the app among all users. 

### Campaigns

#### How far in advance should I launch an Intelligent Timing campaign to successfully deliver it to all users in all time zones?

Braze starts the send date in the world's earliest time zone, and a single calendar day spans about 48 hours across the globe. If you launch after the send date has already begun in the earliest time zones, someone in Australia whose optimal time is 12:01 am may already be more than an hour past it, and it's "too late" to send to them. To reach users in every time zone, launch at least 25 hours before the send date begins, in your workspace's time zone, and expect delivery to continue for about 48 hours.

#### Why is my Intelligent Timing campaign showing little to no sends?

If there aren't any relevant engagement events for a user (for example, new users with little to no clicks or opens), Intelligent Timing uses the configured fallback setting—either your custom fallback time or the most popular time to use the app among all users.

#### Why is my Intelligent Timing campaign sending past the scheduled date?

Your Intelligent Timing campaign might send past the scheduled date when **Optimize with BrazeAI™** is on. For a single-send campaign, Braze sends the best-performing variant to the remaining audience after the A/B test ends, which increases the campaign duration.

Leave enough time for the A/B test to finish and schedule the optimized send for two days after the initial test.

### Functionality

#### When does Braze check the eligibility criteria for segment and audience filters?

For scheduled campaigns that use Intelligent Timing or local time zone delivery, Braze evaluates segmentation at the original dispatch time to decide which users enter the campaign. The original dispatch time is Samoa time (UTC+13).

For Intelligent Timing, that check is at midnight in Samoa time on the scheduled day. If quiet hours are on, Braze runs the check at the earliest time a message can send in Samoa time. For example, if quiet hours are 12 pm to 8 am, the check is at 8 am Samoa time. For scheduled local time zone campaigns, Braze enters users when the scheduled send time is reached in Samoa time (UTC+13).

At the actual local or optimal send time, Braze re-evaluates segmentation before the message sends. Date-based filters use the original dispatch time as their reference. A filter such as `First used app less than 1 day ago` is measured from that dispatch time, including when the send happens later in the user's time zone.

If the campaign uses [Message Prioritization](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/message_prioritization) and Braze retries the send, date-based filters still use the original dispatch time as their reference.

For local time zone examples, see [When does Braze evaluate users for local time zone delivery?](https://www.braze.com/docs/user_guide/messaging/campaigns/faq#when-does-braze-evaluate-users-for-local-time-zone-delivery).

Be careful when filtering based on other campaign sends to avoid targeting ineligible segments. For example, if you were to send out two campaigns on the same day for different times, and add a filter that only allows users to receive the second campaign if they’ve received the first, users won’t receive the second campaign. This is because no one was eligible when the campaign was first created, and segments were formed.

#### Can I use quiet hours in my Intelligent Timing campaign?

Quiet hours can be used on a campaign that uses Intelligent Timing. The Intelligent Timing algorithm avoids quiet hours so that it still sends the message to all eligible users. Turn off quiet hours unless there are policy, compliance, or other legal implications to when messages can and can't be sent.

When quiet hours are on, that also changes when Braze runs the first segmentation check. See [When does Braze check the eligibility criteria for segment and audience filters?](#when-does-braze-check-the-eligibility-criteria-for-segment-and-audience-filters).

#### What happens if the optimal time for a user is within the quiet hours? 

If the determined optimal time falls within quiet hours, Braze uses the user's next-best engagement time outside quiet hours. If there isn't one, it uses the fallback time if that falls outside quiet hours, and otherwise sends shortly after quiet hours end. Intelligent Timing also leaves a 35-minute margin before quiet hours start. For details, see [Quiet hours](#quiet-hours).

#### Can I use Intelligent Timing and rate-limiting?

Rate limiting can be used on a campaign that uses Intelligent Timing. However, the nature of rate limiting means that some users may receive their message at a less-than-optimal time, particularly if a large number of users relative to the rate limit size are scheduled at the fallback time because they have no relevant events. 

We recommend using rate limiting on an Intelligent Timing campaign only when there are technical requirements that must be met using rate limiting.

#### Can I use Intelligent Timing while IP warming?

Braze doesn’t recommend using Intelligent Timing when users are first IP warming, as some of its behaviors can cause difficulties hitting daily volumes. This is caused by Intelligent Timing evaluating campaign segments twice. Once when the campaign is first built, and a second time before sending to users to verify they should still be in that segment.

This can cause segments to shift and change, often leading to some users falling out of the segment on the second evaluation. These users don’t get replaced, impacting how close to the maximum user cap you can achieve.

#### How is the most popular app time determined?

The most popular app time is the hour with the most session starts in your workspace (in users' local time) on the most recent completed day that falls on the same day of the week as the send date. This metric can be found in the dashboard when previewing times for a campaign, shown in red.

#### Does Intelligent Timing account for daylight saving time?

Yes. On days when a user's time zone changes clocks, Intelligent Timing sends at the chosen local time using the correct offset for that moment of the day.

#### Does Intelligent Timing account for machine opens?

Yes, machine opens are filtered out by Intelligent Timing, so they do not influence its output.

#### How can I make sure Intelligent Timing works as well as possible?

Intelligent Timing uses each user’s individual history of message engagement at whatever times they received messages. Before using Intelligent Timing, make sure that you have sent users messages at different times of the day. That way, you can “sample” when might be the best time for each user. Inadequately sampling different times of day may result in Intelligent Timing picking a suboptimal time of send for a user.

#### How do I enable Intelligent Timing on a Canvas step?

In Canvas, add or open a [Message step](https://www.braze.com/docs/user_guide/messaging/canvas/canvas_components/message_step/), go to **Delivery Settings**, and select **Using Intelligent Timing**. Per Canvas setup guidance in this article, include a [Delay step](https://www.braze.com/docs/user_guide/messaging/canvas/canvas_components/delay_step/) of at least two calendar days between Canvas entry and that message so Intelligent Timing has suitable engagement history to evaluate.
