# Create a push message

> Push notifications are wonderful for time-sensitive calls to action, as well as re-engaging users who haven't come into the app in a while. Successful push campaigns drive the user directly to content and demonstrate the value of your app. For examples of push notifications, see [Braze customer case studies](https://www.braze.com/customers).

## Step 1: Choose where to build your message {#create-new-campaign-push}

**Tip:**


Not sure whether to use a campaign or a Canvas? Campaigns are better for single, targeted messaging campaigns, while Canvases are better for multi-step user journeys.





1. Go to **Messaging** > **Campaigns**, then select **Create campaign**.
2. For campaigns targeting multiple channels, select **Multichannel**. Otherwise, select **Push notification**.
3. Name your campaign something clear and meaningful.
4. Add [Teams](https://www.braze.com/docs/user_guide/administer/global/user_management/teams) and [Tags](https://www.braze.com/docs/user_guide/administer/global/workspace_settings/tags) as needed. 

**Tip:**

 
Tags make your campaigns easier to find and build reports out of. For example, when using the [Report Builder](https://www.braze.com/docs/user_guide/analytics/reports/report_builder), you can filter by particular tags.



{: start="5"}
5. Add and name as many variants as you need for your campaign. You can choose different platforms, message types, and layouts for each of your added variants. For more on this topic, refer to [Multivariate and A/B testing](https://www.braze.com/docs/user_guide/messaging/ab_testing).

**Tip:**


If all of the messages in your campaign are going to be similar or have the same content, compose your message before adding additional variants. You can then choose **Copy from Variant** from the **Add Variant** dropdown.





1. [Create your Canvas](https://www.braze.com/docs/user_guide/messaging/canvas/create_a_canvas) using the Canvas composer.
2. After you've set up your Canvas, add a step in the Canvas builder. Name your step something clear and meaningful.
3. Choose a [step schedule](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/delivery_and_entry_types) and specify a delay as needed.
4. Filter your audience for this step as necessary. You can further refine the recipients of this step by specifying segments and adding additional filters. Audience options will be checked after the delay at the time messages are sent.
5. Choose your [advancement behavior](https://www.braze.com/docs/user_guide/messaging/canvas/managing_canvases/cloning_canvases).
6. Choose any other messaging channels which you would like to pair with your message.





## Step 2: Select push platforms

Next, choose which platform and mobile device combination should receive the push. Use this selection to limit the delivery of a push notification to a specific set of apps.

There are a few different ways to do this depending on your previous selections:

| Previous selection | Options |
| --- | --- | 
| Push notification campaign | Select one or more platforms and devices. If you choose to target multiple devices and platforms your editing experience is optimized for crafting one message for all selected platforms. See [Multiple platform push](https://www.braze.com/docs/user_guide/channels/push/create_a_push_message/multiple_platform_push) to understand what's different in this editing experience. |
| Multichannel campaign | Select **Add Messaging Channel** to add additional push platforms. Because platform selections are specific to each variant, you can try testing message engagement per platform.
| Canvas | In your Message step, select **+ Add more** to add additional push platforms. Similar to multichannel campaigns, platform selections are specific to each variant. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Step 2: Select push platforms" }

## Step 3: Select notification type (iOS and Android)

If you're creating a multiple platform push campaign and you select Web and/or Kindle the notification type is automatically set to **Standard push** and cannot be changed. 

![Notification Type with Standard Push selected as an example.](https://www.braze.com/docs/assets/img_archive/push_2.png?3beb19158de1b8628cbd45a712378f47){: style="float:right;max-width:40%;margin-left:15px;"}

Otherwise, for iOS and Android, select your notification type:

- Standard push
- [Push stories](https://www.braze.com/docs/user_guide/channels/push/create_a_push_message/push_stories) (supported on Android + iOS)
- Inline image (Android only)

If you want to include images in your push campaign, refer to the following guides on creating a rich notification for [iOS](https://www.braze.com/docs/user_guide/channels/push/platform_specific_resources/ios/rich_notifications) or [Android](https://www.braze.com/docs/user_guide/channels/push/platform_specific_resources/android/rich_notifications).

## Step 4: Compose your push message

Now it's time to write your push message! The **Compose** tab allows you to edit all aspects of your message's content and behavior.

![Compose tab of creating a push notification.](https://www.braze.com/docs/assets/img_archive/push_multiple_platform_message_composer.png?d37c66da8eef016623b67c6e2632d41f)

The content of the **Compose** tab varies based on your chosen notification type in the previous step, but may include any of the following options:

### Notification channel or group (iOS and Android)

For more information on platform-specific notification options, see [iOS Notification Options](https://www.braze.com/docs/user_guide/channels/push/platform_specific_resources/ios/notification_options) or [Android Notification Options](https://www.braze.com/docs/user_guide/channels/push/platform_specific_resources/android/notification_options).

### Language

Add copy in multiple languages using the **Add Languages** button. We recommend selecting your languages before writing your content so you can fill in your text where it belongs in the Liquid. For our full list of available languages you can use, refer to [Languages supported](https://www.braze.com/docs/developer_guide/localization?tab=android).

If you're adding copy in a language that is written right-to-left, note that the final appearance of right-to-left messages depends largely on how service providers render them. For best practices on crafting right-to-left messages that display as accurately as possible, refer to [Creating right-to-left messages](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/localization/right_to_left_messages).

### Title and body



Start typing in the message box and watch a preview appear in the preview box beside it. Push messages must be formatted in plain text. 

Add a headline using the **Title** field. To make your push personalized and targeted, you can include [Liquid](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/liquid).




Start typing in the message box and watch a preview appear in the preview box beside it. Push messages must be formatted in plain text. 

To make your push personalized and targeted, you can include [Liquid](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/liquid).

**Important:**


You **cannot** send an Android push message without a title&#8212;however, you can enter a single space instead. Keep in mind, if your message only contains a single space, it will be sent as a silent push notification. For more information, refer to [Silent push notifications](https://www.braze.com/docs/developer_guide/push_notifications/silent?sdktab=android).





Braze doesn't enforce a separate character limit for the title or body. The limit is the size of the entire push payload. For the limits for each platform and recommended lengths, see [Title and body limits](https://www.braze.com/docs/user_guide/channels/push/create_a_push_message/message_and_image_formats#title-and-body-limits).

#### Newlines for iOS push titles

iOS push notification titles display as a single line on the device. If your Liquid output includes newline characters, users may only see text before the first line break. To keep the title on one line, apply the [`strip_newlines`](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/liquid/filters#string-filters) filter to your final output. For example:


```liquid
{% capture title_output %}YOUR LIQUID HERE{% endcapture %}
{{ title_output | strip_newlines }}
```


For more information on how iOS truncates push text, refer to [Create rich push notifications for iOS](https://www.braze.com/docs/user_guide/channels/push/platform_specific_resources/ios/rich_notifications#variables-in-text-truncation).

**Tip:**


Need help creating awesome copy? Try using the [AI copywriting assistant](https://www.braze.com/docs/user_guide/brazeai/operator/capabilities#generate-copy). Input a product name or description and the AI will generate human-like marketing copy for use in your messaging.

![Launch AI Copywriter button, located in the Body field of the push composer.](https://www.braze.com/docs/assets/img/ai_copywriter/ai_copywriter_push.png?f66cf0157909e66edfece14064213c59){: style="max-width:60%"}



### Image

Where supported, your app icon is automatically added as the image for your push notification. You also have the option to send rich notifications, which allow for more customization in your push notifications by adding additional content beyond copy.

For additional guidance on using images in your push notifications, refer to the following articles:

- [Create rich notifications for iOS](https://www.braze.com/docs/user_guide/channels/push/platform_specific_resources/ios/rich_notifications)
- [Create rich notifications for Android](https://www.braze.com/docs/user_guide/channels/push/platform_specific_resources/android/rich_notifications)







































### On-click behavior

Specify what happens when a user selects the body of a push notification with **On-Click Behavior**. For example, you can prompt customers to open your application, redirect customers to a specified Web URL, or even open a specific page of your application with a [deep link](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/actions_and_media_urls).

Braze doesn't include a deep link or UTM URL builder in the push composer. Enter the full URI directly, or build an `https://` URL with UTM parameters outside Braze and paste it under **Deeplink into application** when you want a native route. On iOS, universal links require `configuration.forwardUniversalLinks = true` in your Braze SDK configuration. For setup, see the [iOS deep linking guide](https://www.braze.com/docs/developer_guide/push_notifications/ios_deep_linking_guide).

For supported link types on mobile push (including `mailto:` and why OS settings aren't a built-in option), see [Link types by channel](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/actions_and_media_urls#link-types-by-channel). If a custom-scheme deep link doesn't open the app, see [Deep linking troubleshooting](https://www.braze.com/docs/developer_guide/push_notifications/deep_linking_troubleshooting#custom-scheme-deep-link-does-not-open-the-app).

Here, you can also set up button prompts within your push notification, such as:

- Accept/Decline
- Yes/No
- Confirm/Cancel
- More 

### Sending options

Under **Sending options** on the **Compose** tab, configure device targeting and, for Android, delivery priority.

#### Push destination

If a user has your app installed on multiple devices, Braze sends your push message to all devices with a valid push token by default. To limit delivery to a single device, select **Most recently used device** from the **Push destination** dropdown.

![Sending options section with Push destination set to Most recently used device.](https://www.braze.com/docs/assets/img_archive/push_recent_device.png?d60d3b2a3b6f7a3d9a53f95d9bc6548f){: style="max-width:70%;" }

For campaigns that include web push, the options are **All devices/browsers** and **Most recently used device/browser**.

#### Most recently used device

"Most recently used" is a technical status, not a behavioral one. Switching from **All devices** narrows your reach to the single device with the newest push token.

The most recently used device is determined by which device has the most recently updated push token, rather than which device had the most recent session.

- If a new device's push token is added to a user profile through the API, that device is immediately considered the most recently used, even if the user hasn't started a session on it yet.
- If a user's most recently used device isn't [push enabled](https://www.braze.com/docs/user_guide/channels/push/push_setup/push_subscription_states#foreground-push-enabled), the message doesn't send.

Selecting **Most recently used device** limits multiple sends within a platform. Multiple sends can still occur when a campaign targets different platforms, such as both iOS and Android. If a user has your app on both, they can receive a push for both platforms.

#### iOS device destinations

For iOS push, use **iOS device destinations** to further limit which devices receive the message:

| Option | Description |
| --- | --- |
| **All iOS devices** | Send to all eligible iOS devices (default). |
| **iPhones only** | Send only to iPhone and iPod devices. |
| **iPads only** | Send only to iPad devices. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="iOS device destinations" }

#### Android delivery priority

For Android push, use **Android delivery priority** to control how urgently Firebase Cloud Messaging (FCM) delivers the message:

| Priority | Description |
| --- | --- |
| **Normal** | Ideal for background syncs or updates. Delivery may be delayed to conserve battery. |
| **High** | Ideal for alerts or time-sensitive nudges. May help reach users faster, even when devices are idle or sleeping. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Android delivery priority" }

You can set a workspace default on the [Push Settings](https://www.braze.com/docs/user_guide/administer/global/workspace_settings/push_settings) page. The campaign-level setting overrides that default when needed.

For details on FCM priority, deprioritization, and battery impact, see [Firebase messaging delivery priority](https://www.braze.com/docs/user_guide/channels/push/platform_specific_resources/android/advanced_campaign_settings#fcm-priority).

#### Related Settings tab options

Device-side urgency and display behavior are configured on the **Settings** tab, separately from **Sending options**:

- iOS: [Interruption level](https://www.braze.com/docs/user_guide/channels/push/platform_specific_resources/ios/notification_options#interruption-level) controls whether the notification can break through Focus modes.
- Android: [Notification display priority](https://www.braze.com/docs/user_guide/channels/push/platform_specific_resources/android/advanced_campaign_settings#notification-display-priority) controls how the notification appears in the notification tray on pre-Android O devices. On Android O and later, display priority is set through the [notification channel](https://www.braze.com/docs/user_guide/channels/push/platform_specific_resources/android/notification_channels).

## Step 5: Preview and test your message (optional)

Testing is arguably one of the most critical steps. After you finish composing your perfect push message, test it before sending it out. Select the **Test** tab to choose from options on how to test your push message. In **Test Recipients**, you can select a content test group or individual users. You can also use **Preview message as user** to get a sense of how your message may view on mobile for a random user, existing user, custom user, or multi-language user.

For more information, see [Send test messages](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/sending_test_messages?tab=push).

## Step 6: Build the remainder of your campaign or Canvas




Build the remainder of your campaign; see the following sections for further details on how to best use our tools to build push notifications.

### Choose delivery schedule or trigger

Push messages can be delivered based on a scheduled time, an action, or based on an API trigger. For more, refer to [Scheduling your campaign](https://www.braze.com/docs/user_guide/messaging/campaigns/schedule_your_campaign).

For action-based delivery, you can also set the campaign's duration and [Quiet hours](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/quiet_hours).

This step is also where you can specify delivery controls, such as allowing users to become [re-eligible](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/re_eligibility#turning-on-re-eligibility) to receive the campaign, or enabling [frequency capping](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/frequency_capping#about-frequency-capping) rules.

### Choose users to target

Next, you must [target users](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/target_users) by choosing segments or filters to narrow your audience. You automatically receive a preview of what that approximate segment population looks like. Detailed audience statistics for the channels targeted by your campaign are available in the footer. To see what percentage of your user base is being targeted and the Lifetime Value for this segment, select **Show Additional Stats**.

**Important:**


Your message will only be sent to users who already match the conditions you set in the **Target Audience** step. After that, they still need to meet the trigger you define in the **Schedule Delivery** step. Think of the target audience as a waiting room—only people already inside can move forward when the next action happens. 



**Why does my Total Reachable Users metric not match the sum of all channels?**



When you view the Total Reachable Users for your filtered audience, you may notice that the sum of the individual columns is smaller than the Total Reachable Users. This gap is usually because there are a number of users who qualify for the segment or filters in the campaign, but are not reachable through push (for example, because they don't have valid or active [push tokens](https://www.braze.com/docs/user_guide/channels/push/push_setup/push_token_lifecycle#push-tokens)).




![Table of detailed audience statistics for Reachable Users.](https://www.braze.com/docs/assets/img_archive/multi_channel_footer.png?2b9386524cbc587df0506337fac379db)

Keep in mind that exact segment membership is always calculated before the message is sent.

You can also choose to only send your campaign to users who have a specific [subscription status](https://www.braze.com/docs/user_guide/channels/email/subscriptions), such as those who are subscribed and opted in to push.

Optionally, you can also limit delivery to a specified number of users within the segment, or allow users to receive the same message twice upon a recurrence of the campaign.

#### Multichannel campaigns with email and push

For multichannel campaigns targeting both email and push channels, you may want to limit your campaign so that only the users who are explicitly opted in will receive the message (excluding subscribed or unsubscribed users). For example, say you have three users of different opt-in statuses:

- **User A** is subscribed to email and is push enabled. This user doesn't receive the email but will receive the push.
- **User B** is opted-in to email but is not push enabled. This user will receive the email but doesn't receive the push.
- **User C** is opted-in to email and is push enabled. This user will receive both the email and the push.


To do so, under **Audience Summary**, select to send this campaign to "opted-in users only". This option will ensure that only opted-in users will receive your email, and Braze will only send your push to users who are push enabled by default.

**Important:**


With this configuration, don't include any filters in the **Target Audiences** step that limit the audience to a single channel (for example, `Foreground Push Enabled = True` or `Email Subscription = Opted-In`).



### Choose conversion events

Braze allows you to track how often users perform specific actions, [conversion events](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/conversion_events), after receiving a campaign. You have the option of allowing up to a 30-day window during which a conversion will be counted if the user takes the specified action.





If you haven't done so already, complete the remaining sections of your Canvas component. For details about building the rest of your Canvas, including multivariate testing and [Optimize with BrazeAI™](https://www.braze.com/docs/user_guide/messaging/canvas/create_a_canvas#optimize-canvas-variants-with-brazeai), see [Build your Canvas](https://www.braze.com/docs/user_guide/messaging/canvas/create_a_canvas#step-2-build-your-canvas).




## Step 7: Review and deploy {#review-and-deploy-push}

After you've finished building the last of your campaign or Canvas, review its details. For campaigns, the final page gives you a summary of the campaign you designed. Confirm all the relevant details, make sure you've tested your message, then send it and watch the data roll in!

Next, see [Push reporting](https://www.braze.com/docs/user_guide/channels/push/reporting) to learn how you can access the results of your push campaign. For push notifications, you'll be able to view statistics for the number of messages sent, delivered, bounced, opened, and directly opened.

### Troubleshooting

#### On-click behavior

If you're using the default on-click behavior for your SDK version and selecting a push notification with a web URL opens in the app instead of in a web browser, check the following integration guides to determine push notification handling:

- [Swift](https://www.braze.com/docs/developer_guide/push_notifications?sdktab=swift#swift_step-2-enable-push-capabilities)
- [Android](https://www.braze.com/docs/developer_guide/push_notifications#android_step-1-register-braze-firebase-messaging-service)

**Important:**


You must assign your delegate object using `center.delegate = self` synchronously before your app finishes launching, preferably in `application:didFinishLaunchingWithOptions:`. Otherwise, this can cause your app to miss incoming push notifications. Refer to [Apple's `UNUserNotificationCenterDelegate` documentation](https://developer.apple.com/documentation/usernotifications/unusernotificationcenterdelegate) to learn more.


