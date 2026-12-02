# Re-eligibility for campaigns and Canvas

> When you schedule a recurring or triggered campaign or Canvas, you have the option of allowing users to become re-eligible for it. Re-eligibility means users can enter the campaign or Canvas multiple times based on the trigger.

## How it works

By default, Braze sends a message to a user only once, even if they re-qualify multiple times as re-eligibility needs to be turned on separately. After it's turned on, qualified members can receive messages again after they've received the first instance of the campaign or Canvas. You can state the timeline on which users become re-eligible.

## Turning on re-eligibility



To turn on re-eligibility for a campaign, select the **Allow users to become re-eligible to receive campaign** checkbox in the **Delivery Controls** section. The maximum time for re-eligibility for a campaign is 720 days.

For triggered campaigns with re-eligibility turned on, users who [did not actually receive the campaign message](https://www.braze.com/docs/user_guide/messaging/campaigns/schedule_your_campaign/triggered_delivery#why-did-a-user-not-receive-my-triggered-campaign) (despite completing the trigger event) automatically qualify for the message the next time they complete the trigger event. This is because re-eligibility is based on message receipt and not campaign entry. By making users re-eligible for a triggered campaign, you allow them to actually receive (and not simply trigger) the message more than once.

**Note:**


"Receipt" includes attribution through shared channel identifiers: when a message is delivered, opened, or clicked, Braze updates data for all profiles that share the same email or phone number, so a user who was never directly sent the message can be marked as having received it and may not become re-eligible.



Additionally, if you're trying to send a message immediately with a re-eligibility of zero minutes, we always attempt to schedule it right away, regardless of how a user has received previous versions of the campaign or Canvas.

### Re-eligibility with API-triggered campaigns

The number of times a user receives an API-triggered campaign can be limited using re-eligibility settings. This means the user receives the campaign only once or once in a given window, regardless of how many times the API trigger is fired.

For example, let’s say you’re using an API-triggered campaign to send the user a campaign about an item they recently viewed. In this case, you can limit the campaign to send up to one message per day, regardless of how many items they viewed, while firing the API trigger for each item. On the other hand, if your API-triggered campaign is transactional, make sure that the user receives the campaign every time they do the transaction by setting the delay to zero minutes.




To turn on re-eligibility for a Canvas, select **Allow users to re-enter this Canvas** in the **Entry Controls** section. You can choose between allowing users to re-enter after the maximum duration of the Canvas or after a specified window.

Canvas entry and the re-eligibility window apply to each user profile. When several profiles share an email address, each profile can enter the Canvas, and that entry starts its own window. **Entry Controls** has no option that combines those profiles into one entry.

For how Braze deduplicates shared email addresses at send time, see [What happens when an email is sent out, and multiple profiles have the same email address?](https://www.braze.com/docs/user_guide/channels/email/faq#what-happens-when-an-email-is-sent-out-and-multiple-profiles-have-the-same-email-address).

Re-eligibility for Canvas variants is tied to Canvas entry rather than message receipt. Users who enter a Canvas and don't receive any messages can't re-enter the Canvas unless re-eligibility is turned on.

Note that a user doesn't need to exit a Canvas first before re-entering if re-eligibility is set to zero seconds, meaning a user can enter the same Canvas again. As another example, if the Canvas duration is set to 7 days and the re-eligibility period is set to 3 days, a user can re-enter the Canvas before completing their first journey through it.

You can add additional filters to prevent users from receiving the same step or message multiple times. However, when a user re-enters a Canvas for the second time, the steps previously received during their first time in the Canvas aren't visible to the user. This means the user may still receive the same message again. To prevent this, you can configure the Canvas to prevent re-entry or set the re-eligibility for the maximum duration of the Canvas.

You can also use a [User Update step](https://www.braze.com/docs/user_guide/messaging/canvas/canvas_components/user_update) for the user receiving the step to log this as a custom attribute, which can be used to filter out users who have received the step during their Canvas journey.

### Example

For example, suppose a user without an email address enters a daily recurring Canvas that contains one step in the user journey. This step only contains an email message, so the user does not get the engagement. This user can't enter the Canvas again unless the Canvas has re-eligibility turned on. 

If you have an active recurring or triggered Canvas without re-eligibility, and you'd like users to re-enter the Canvas until they receive a message from it, you can consider allowing users to be re-eligible for entry by adding a filter to the entry criteria that excludes customers who've received a message from the Canvas.

If re-eligibility for a Canvas is set to shorter than the duration of the Canvas, it's possible for users to enter the Canvas more than once, which can lead to misleading behavior for Canvases that use in-app messages with particularly long delays. Since multiple Canvas in-app messages could be triggered by the same session start, the user could potentially have the experience of receiving the same message repeatedly if a specific component renders faster than others.



## Re-eligibility delay calculations

Re-eligibility for campaigns and Canvases is calculated in seconds, not calendar days. A day counts as 24 hours (86,400 seconds), and a month counts as exactly 2,592,000 seconds (approximately 30 days). For campaigns, the window starts when the user receives the message. For Canvases, the window starts when the profile enters the Canvas.

### Example

Consider the following scenario:

* A campaign is set to send monthly on the 15th with re-eligibility set to 30 days.
* There are fewer than 30 days between February 15 and March 15. 

This means users who received the campaign on February 15 are not eligible for the campaign to be sent on March 15. (A user can be marked as having "received" the campaign due to shared channel identifiers—for example, if they share an email or phone number with someone who received, opened, or clicked the message.) If the campaign is set to send daily at 8 am with re-eligibility of 1 day, and there's a latency in sending the message, users who received the campaign at 8:30 am are not re-eligible yet on the following day at 8 am.

### Example: a Canvas every 28 days

Suppose a Canvas uses scheduled entry every 28 days at 8 am. **Allow users to re-enter this Canvas** is selected, and the **Re-eligibility timeframe** is a **Specified Window** of 28 days. Braze counts those 28 days as 2,419,200 seconds from the profile's entry time.

A profile enters at 8:10 am. At 8 am 28 days later, the profile is still inside that window, so Braze skips the profile for that occurrence. The profile can enter on a later occurrence after 2,419,200 seconds have passed.

## Re-eligibility for Content Cards

When re-eligibility is enabled for Content Card campaigns or Canvas steps, a user can receive another card while an earlier card from the same campaign is still in their feed, which can look like duplicate cards. To reduce duplicates, turn off re-eligibility, or lengthen the re-eligibility window so the first card [expires from the feed](https://www.braze.com/docs/user_guide/channels/content_cards/create_a_content_card#the-30-day-expiration-and-re-eligibility) before the user qualifies for another send.

Unlike other channels (such as push and email) where re-eligibility is calculated from the message delivery timestamp, Content Card re-eligibility is calculated based on the impression timestamp, which is when the user actually views the card. This means if there's a time lag between when a card is delivered and when the user opens their session to view it, they may not become re-eligible as expected. 

For example, if a daily Content Card campaign has a 24-hour re-eligibility window and a user views a card several hours after it's delivered, they may not receive the next day's card because 24 hours haven't passed since the impression. To account for this, consider shortening your re-eligibility window slightly for recurring Content Card campaigns.

## Re-eligibility for Banners

When re-eligibility is enabled for Banner campaigns, users who dismiss a Banner can become eligible again after a configurable cooldown window that starts at dismissal. If re-eligibility isn't turned on, dismissed users remain ineligible. To configure re-eligibility, see [Configure re-eligibility](https://www.braze.com/docs/user_guide/channels/banners/create_a_banner#re-eligibility). Note that Canvas Banner steps use Canvas re-entry settings instead.

## Multivariate testing

For multivariate testing, Braze determines variant re-eligibility for all campaigns, triggered in-app messages, and Canvases using the following rules:

- When variant percentages are not changed, each user always enters the same variant of a campaign, triggered in-app message, or Canvas entry every time they are re-eligible.
- If the variant percentages change, users may be redistributed to other variants.
- Control groups remain consistent if the variant percentage is unchanged. Users who previously received messages never enter the control group on a later send, and users in the control group never receive a message.
