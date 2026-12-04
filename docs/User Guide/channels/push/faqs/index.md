# Frequently asked questions

> This article provides answers to some frequently asked questions about the push channel.

## Why are push notifications sometimes delayed?

Delivery usually follows three stages: Braze **processing** (segmentation, scheduling, and handoff to the provider), transport from Braze to **APNs or FCM**, and delivery from the provider to the **device**. Delays can occur at any stage. Braze does not have visibility into provider or device queues; use [verbose logging](https://www.braze.com/docs/developer_guide/sdk_integration/reading_verbose_logs) on the client when you need to narrow down device-side timing.

## What happens when multiple users log into a single device?

When a user logs out of a device or website, they will remain reachable by push until another user logs in. At that point, the push token is reassigned to the new user. This is because each device can only have one active push subscription per app or website.

When a push token is reassigned, the change is reflected in the user profile's **Push Changelog**. On the user profile, go to the **Engagement** tab.

![The "Push Changelog" in the "Contact Settings" section.](https://www.braze.com/docs/assets/img/push_changelog_faq.png?bf69a43c5360fa0dbfe4f37f0cc7069d){: style="max-width:50%;"}

## When I send a test push, does it go to all of my devices?

Yes. The test push is sent to every push-enabled device associated with the selected user profile. If you have multiple phones or tablets logged in with the same user, each device with a valid push token receives the notification.

To send the test push to only one device, you can remove push tokens for the other devices from the user profile before testing. Alternatively, if you're sending with the [`/messages/send` endpoint](https://www.braze.com/docs/api/endpoints/messaging/send_messages/post_send_messages), set `send_to_most_recent_device_only` to `true` in the `apple_push` or `android_push` object so that only the most recently active device receives the push.

## What are the character limits for push notification titles and bodies?

Braze doesn't enforce a separate character limit for the title or body. The limit that Braze enforces is the size, in bytes, of the entire push payload, which is 4,096 bytes for most platforms. The approximate content budget is lower. Devices also truncate long titles and bodies when they display a push.

For the limit for each platform and recommended lengths, see [Title and body limits](https://www.braze.com/docs/user_guide/channels/push/create_a_push_message/message_and_image_formats#title-and-body-limits).

## What does “Error sending push because the payload was invalid” mean?

This message indicates that APNs rejected the push request due to an invalid payload (for example, an empty payload or a payload that’s too large).

For details and next steps, see [Common push error messages](https://www.braze.com/docs/user_guide/channels/push/push_error_codes).

## Why do only some subscribed users receive a push?

`Subscribed` and `Opted-In` are user-level preferences. A default visible push also requires a valid foreground push token for the app and platform you're sending to. Users who are subscribed (or opted in) but only have a `Background:` token, or who have no token on the profile, aren't eligible for that send.

Other common reasons a subset of an audience is skipped include segment filters, frequency capping, control group assignment, and sending a push type that doesn't match the device (for example, an iOS push to an Android token). Rate limits can delay or stop further sends after the limit is reached rather than permanently exclude users. Start with [Who receives push?](https://www.braze.com/docs/user_guide/channels/push/push_setup/push_subscription_states#who-receives-push), then work through [Troubleshooting](https://www.braze.com/docs/user_guide/channels/push/troubleshooting).

## Why doesn't an opted-in user have a push token?

Push subscription state and push tokens are independent. A profile can show **Opted In** with no token when the user never registered a token with Braze, the token expired or bounced, the user uninstalled, or the token was reassigned to someone else who used the same device.

If you suspect a reassignment:

1. Go to the **Push Changelog** in the **Engagement** tab of the affected user's profile.
2. Look for a message that says the push token was moved to another user.
3. Copy the push token and paste it into the user search bar. 
4. If the push token still exists, you'll be directed to the user who most recently logged in on the device.

If you want the push token reassigned to the original user:

1. Have the original user log into the profile with the missing push token.
2. Trigger a new push send. This moves the token back to the account if they still have push enabled on the device level.

## Why does "Open web URL inside mobile app" always open the app when I'm testing a draft campaign?

When a campaign is still in **Draft** status, and you send a test push, tapping the notification always opens the app first, regardless of whether the **Open web URL inside mobile app** option is selected or cleared. When the campaign is **Live**, the on-click behavior works as configured.

If you selected **Open web URL** without the **Inside App** option, the link opens directly in the device's default browser. If you selected **Open web URL inside mobile app**, the link opens in an in-app web view.

## What is the difference between "Send to Production" and "Send to Development" for iOS push certificates?

When adding an Apple Push Certificate in Braze, the **Send to Production** and **Send to Development** options determine which APNs (Apple Push Notification service) gateway Braze uses to deliver push notifications:

- **Send to Development:** Select this if the app was built in development mode in Xcode and signed with a development provisioning profile. Push notifications are routed through Apple's development (sandbox) gateway.
- **Send to Production:** Select this if the app is distributed through Apple's TestFlight, App Store, or enterprise distribution. Push notifications are routed through Apple's production gateway.

If the wrong option is selected, push notifications silently fail because the push token type does not match the gateway. Typically, apps distributed through TestFlight or the App Store should use **Send to Production**.

**Note:**


Braze assumes imported push tokens are valid foreground push tokens for your app and environment.

When you import iOS tokens, Braze doesn't store an Apple Push Notification service (APNs) gateway (`development` or `production`) for them. Braze sends to these tokens through your app's configured gateway. If a token was generated for the other environment, APNs rejects it with `BadDeviceToken`, and the send bounces.

Braze stores a gateway for the token only if the SDK later registers the same token and reports a gateway.




## What is the difference between the "Foreground Push Enabled" and "Background or Foreground Push Enabled" filters?

These segmentation filters check for different conditions:

| Filter | What it checks | Use case |
|--------|---------------|----------|
| `Foreground Push Enabled` | The user has a valid foreground push token for any app in the workspace. Intended to exclude users whose push subscription is `Unsubscribed`. `Opted-In` isn't required. | Target users who can receive visible push notifications. |
| `Foreground Push Enabled for App` | The user has a foreground-capable token for a specific app. This filter does not check push subscription state. | Prefer this for app-specific token accuracy. Pair with `Push Subscription Status` when you also need subscription rules. |
| `Background or Foreground Push Enabled` | The user has any push token (foreground or background) for your apps. Intended to exclude users whose push subscription is `Unsubscribed`. Includes users who disabled visible push but still have a background token. | Used for [uninstall tracking](https://www.braze.com/docs/user_guide/analytics/tracking/uninstall_tracking), [silent push notifications](https://www.braze.com/docs/developer_guide/push_notifications/silent), and geofencing. |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="What is the difference between the Foreground Push Enabled and Background or Foreground Push Enabled filters?" }

A user can match `Background or Foreground Push Enabled` without matching `Foreground Push Enabled`. This happens when the user has disabled visible push notifications in their device settings but the app still holds a background push token.

`Foreground Push Enabled` and `Background or Foreground Push Enabled` are intended to exclude unsubscribed users, but they can disagree with the **Push Tokens** list or subscription state in uncommon cases. Prefer `Foreground Push Enabled for App`, and add `Push Subscription Status` when you need subscription rules. For the full eligibility model, see [Who receives push?](https://www.braze.com/docs/user_guide/channels/push/push_setup/push_subscription_states#who-receives-push).

## How does Braze determine when a push message is sent successfully?

A message is logged as sent as soon as the message is received by the push service provider. This does not necessarily mean the user has received or viewed the message.

For iOS, the push service provider is Apple Push Notification Service (APNs), and for Android, it is typically Firebase Cloud Messaging (FCM). The push service provider immediately responds with success or failure. A failure could include a bounce or a retry for network failure.

If a success message is returned, the send is logged by Braze, then the push service attempts to deliver to the device. If the device cannot immediately be reached, the service retries up to its expiration option set in Braze (**TTL** for Android, **Expiry** for iOS). If the message times out, the push service discards the push, but it is not considered a bounce.

- For action-based delivery push campaigns, the message send is logged as soon as the user has performed the action that triggers the campaign.
- For scheduled campaigns, the send time is the time the message was enqueued and passed to the push service provider.
- For both delivery types, the message is marked as "sent" in Braze and in the user profile under **Campaigns Received**, even though the user may not have seen or received the push yet.

The "deliveries" metric for push in the dashboard is calculated on page load as the number of sends minus bounces.