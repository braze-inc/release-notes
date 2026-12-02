# About push subscription states

## Push subscription states {#push-sub-states}

A "Push Subscription State" in Braze identifies a **user's** global preference for their desire to receive push notifications. Because the subscription state is user-based, it is not specific to any individual app. Subscription states become helpful flags when deciding which users to target for push notifications.

**Note:**


A user's push subscription state applies to their entire user profile, which includes all of the user's devices. 



The following subscription state options exist: `Subscribed`, `Opted-In`, and `Unsubscribed`.

By default, for your user to receive your messages through push, their push subscription state must be either `Subscribed` or `Opted-In`, and they must have foreground push enabled. You can override this setting if needed when composing a message.

|Opt-in State|Description|
|---|---|
|`Subscribed`| Default push subscription state when a user profile is created in Braze. |
|`Opted-In`| A user has explicitly expressed a preference to receive push notifications. Braze automatically moves a user's opt-in state to `Opted-In` if the user accepts an OS-level push prompt.<br><br>This does not apply to Android 12 or earlier users.|
|`Unsubscribed`| A user explicitly unsubscribed from push through your application or other methods your brand provides. By default, Braze push campaigns target only users that are `Subscribed` or `Opted-in` for push.|
{: .reset-td-br-1 .reset-td-br-2 aria-label="Push subscription states #push-sub-states" }

**Important:**


Braze does not automatically change a user's push subscription state to `Unsubscribed`. Remember that if a user's push subscription state is `Unsubscribed`, then the user's `Foreground Push Enabled` filter in segmentation is `false`.



### Who receives push? {#who-receives-push}

Push subscription state, OS-level notification permission, and push tokens answer different questions. Braze sends a visible (foreground) push only when all of the following are true for the user and target app:

| Requirement | What it means | Where you see it |
| --- | --- | --- |
| Push subscription is `Subscribed` or `Opted-In` | User-level preference in Braze. `Opted-In` is not required unless your campaign or Canvas is set to send to opted-in users only. | **Engagement** tab → **Contact Settings** → push subscription menu (`Subscribed`, `Opted In`, or `Unsubscribed`) |
| Valid push token for the app and platform | Braze knows which device and app instance to address. Without a token, Braze cannot send. | **Contact Settings** → **Push Tokens** |
| Foreground push enabled on that token | The device authorizes user-visible notifications for the app (OS or browser permission is on, not background-only). | Token label prefixed with `Foreground:` or `Provisionally Authorized:` (iOS). A `Background:` prefix means silent or background push only. |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="Who receives push #who-receives-push" }

Use this decision table when a send reaches only some users who look "subscribed," or when a profile shows `Opted In` with no token:

| Subscription state | Foreground token on profile? | Eligible for a default visible push send? | Typical reason |
| --- | --- | --- | --- |
| `Subscribed` or `Opted-In` | Yes (`Foreground:` or provisionally authorized) | Yes | Meets default send eligibility |
| `Subscribed` or `Opted-In` | Only `Background:` | No (visible push) | OS or browser notifications are off; silent or background push may still be possible |
| `Subscribed` or `Opted-In` | No token listed | No | Never registered, token bounced or expired, user uninstalled, or token moved to another profile on the same device |
| `Unsubscribed` | Any | No (by default) | User-level unsubscribe blocks default campaign and Canvas push sends |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 aria-label="Push eligibility decision table" }

**Note:**


Silent or background push still requires a push token for the app and a subscription state that isn't `Unsubscribed` (unless you override subscription targeting). It does not require foreground authorization on the token. For how foreground and background tokens differ, see [Foreground vs. background push](https://www.braze.com/docs/user_guide/channels/push/push_setup/push_token_lifecycle#foreground-vs-background).



#### Why Opted In doesn't guarantee a token

Push subscription state and push tokens update independently:

- Subscription state is a user-level Braze preference. Accepting an OS push prompt can move the state to `Opted-In` (when automatic opt-in is enabled), but that does not by itself keep a token on the profile forever.
- Tokens are device- and app-specific. They can move to another user who logs in on the same device, be removed after a bounce or uninstall, or never register if the SDK hasn't sent a token to Braze yet.

So a profile can show **Opted In** with an empty **Push Tokens** list. Those users aren't reachable for push until Braze records a valid token again. For token moves, check the **Push Changelog**. See also [Why doesn't an opted-in user have a push token?](https://www.braze.com/docs/user_guide/channels/push/faqs#why-doesnt-an-opted-in-user-have-a-push-token).

#### Profile vs. `Foreground Push Enabled` filter {#profile-vs-foreground-push-filter}

These surfaces describe related ideas, but they aren't identical:

| Surface | What it reflects |
| --- | --- |
| **Push Tokens** on the user profile | Live tokens on that profile, labeled `Foreground:`, `Background:`, `Provisionally Authorized:`, or `iOS Live Activity:` per app. |
| `Foreground Push Enabled` segment filter | Users with foreground push enabled for **any** app in the workspace. Intended to exclude users whose push subscription is `Unsubscribed`. |
| `Foreground Push Enabled for App` filter | Whether the user has a foreground-capable token for a specific app. This filter does not check push subscription state. Prefer this filter for app-specific token accuracy. |
| `Background or Foreground Push Enabled` filter | Users with any push token (foreground or background) for your apps. Intended to exclude users whose push subscription is `Unsubscribed`. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Profile vs Foreground Push Enabled filter" }

**Tip:**


For the most accurate app-level targeting, use `Foreground Push Enabled for App`. If you also need subscription rules, add a `Push Subscription Status` filter. `Foreground Push Enabled` and `Background or Foreground Push Enabled` are intended to exclude unsubscribed users, but those filters can disagree with the live token list or subscription state in uncommon cases.



If a profile shows a `Foreground:` token but the user doesn't match `Foreground Push Enabled`, or the reverse, refresh the profile and re-check. Filter values can stay out of sync with the token list or subscription state—for example, an unsubscribed user can still show a foreground token on the profile while the filter excludes them. Another session doesn't always clear the mismatch. For targeting that must match a specific app's tokens, prefer `Foreground Push Enabled for App` paired with `Push Subscription Status` when you need subscription rules.

For filter definitions, see [Segmentation filters](https://www.braze.com/docs/user_guide/audience/segments/segmentation_filters).

### Push registration and reachable users

Push subscription state reflects a user's preference, but whether they count as **reachable** for push in the dashboard also depends on [push registration](https://www.braze.com/docs/user_guide/channels/push/push_setup/push_token_lifecycle)—that is, a valid foreground push token on their profile. For how Braze calculates channel-level counts, see [Measure segment size](https://www.braze.com/docs/user_guide/audience/segments/measuring_segment_size).

- **Push campaigns and Canvases:** Users who aren't push registered aren't included in **Reachable users** for Android Push or iOS Push in audience statistics, even when their push subscription state is `Subscribed` or `Opted-In`.
- **Other channels:** The same users can still count as reachable for other channels they qualify for (for example, email or in-app messages).
- **Segments:** Segment membership follows your filters. Users without push registration remain in the segment unless a filter excludes them (for example, **Foreground Push Enabled**). Total segment membership can be higher than the sum of users shown in push-specific **Reachable users** rows.

A user profile can show push subscription state `Subscribed` while no push token is assigned. Those users still don't count toward **Reachable users** for Android Push or iOS Push until Braze records a valid token.

### Updating push subscription states {#update-push-subscription-state}

Review the following ways to update a user's push subscription state:

#### Automatic opt-in (default)

By default, Braze sets a user's push subscription state to `Opted-In` when they first authorize push notifications for your app. Braze also does this when a user re-enables push permissions in their system settings after previously disabling them.



To disable this default behavior, add the following property to your Android Studio project's `braze.xml` file:

```xml
<bool name="com_braze_optin_when_push_authorized">false</bool>
```



On iOS, a new install typically shows push subscription state **`Subscribed`** until the user allows notifications. After the user selects **Allow** on the OS prompt, Braze sets the state to **`Opted-In`** when automatic opt-in is enabled. If the user selects **Don't Allow** and later turns push on in iOS Settings, the state updates after the user logs a session—not at the moment they change Settings.

Starting with [Braze Swift SDK version 7.5.0](https://github.com/braze-inc/braze-swift-sdk/releases/tag/7.5.0), you can disable or further customize this behavior by adding the `optInWhenPushAuthorized` configuration to your Xcode project's `AppDelegate.swift` file:

```swift
configuration.optInWhenPushAuthorized = false // disables the default behavior

let braze = Braze(configuration: configuration)
AppDelegate.braze = braze
```



#### SDK integration

You can update a user's subscription state with the Braze SDK using the `setPushNotificationSubscriptionType` method on [Web](https://js.appboycdn.com/web-sdk/latest/doc/classes/braze.user.html#setpushnotificationsubscriptiontype), [Android](https://braze-inc.github.io/braze-android-sdk/kdoc/braze-android-sdk/com.braze/-braze-user/set-push-notification-subscription-type.html), or [iOS](https://braze-inc.github.io/braze-swift-sdk/documentation/brazekit/braze/user-swift.class/set(pushnotificationsubscriptionstate:)). For example, you can use this method to create a settings page in your app where users can manually enable or disable push notifications.

#### REST API

You can update a user's subscription state with the Braze REST API using the [`/users/track` endpoint](https://www.braze.com/docs/api/endpoints/user_data/post_user_track) to update their [`push_subscribe`](https://www.braze.com/docs/api/objects_filters/user_attributes_object) attribute.

### Differences between push enablement and push subscription status

Push enablement refers to whether a user has granted OS- or browser-level permission to receive notifications on a specific device. Push subscription state is a Braze-level setting that represents a user's global preference for receiving push across their profile.

When automatic opt-in is enabled (the default), Braze updates a user's push subscription state to `Opted-In` when they authorize push notifications for your app or re-enable permissions in their system settings (for example, on iOS, Android 13+, and supported web browsers). Otherwise, the user's push subscription state remains `Subscribed` until you explicitly change it using an SDK method or REST API call.

Braze does not automatically change a user's push subscription state to `Unsubscribed` when they opt out of notifications at the OS, browser, or app level. To update a user's push subscription state, you must update it in Braze. For example, if a user disables push from an in-app preference center, update the push subscription state to `Unsubscribed` in Braze. Braze does not update user profiles based on your preference center. To align subscription states with a user's in-app preferences, call the appropriate methods using the SDK (iOS or Android) or REST API. For more, refer to [Updating push subscription states](https://www.braze.com/docs/user_guide/channels/push/push_setup/push_subscription_states#update-push-subscription-state).

### Imported push tokens (iOS)

When you [import iOS push tokens](https://www.braze.com/docs/api/objects_filters/user_attributes_object#push-token-import) with `push_token_import`, the user's push subscription state is typically **`Subscribed`** until they log a session in your Braze-integrated app. After the first session, Braze may update the state to **`Opted-In`** if [automatic opt-in](#automatic-opt-in-default) applies (for example, when the user authorizes push on iOS and `optInWhenPushAuthorized` is enabled).

Review **Contact Settings** on the user's profile after import and again after the user's first in-app session to confirm the expected state.

### Checking push subscription state

![User profile for John Doe with their push subscription state set to Subscribed.](https://www.braze.com/docs/assets/img/push_example.png?35176b34da21057d058dc0b0f0e3d9f7){: style="float:right;max-width:35%;margin-left:15px;"}

You can check a user's push subscription state with Braze in any of the following ways:

* **User profile:** You can access individual user profiles through the Braze dashboard on the **[User Search](https://www.braze.com/docs/user_guide/audience/manage_audience/user_profiles)** page. After finding a user's profile (via email address, phone number, or external user ID), you can select the **Engagement** tab to view and manually adjust a user's subscription state.
* **REST API export:** You can export individual user profiles in JSON format using the export [Users by segment](https://www.braze.com/docs/api/endpoints/export/user_data/post_users_segment) or [Users by identifier](https://www.braze.com/docs/api/endpoints/export/user_data/post_users_identifier) endpoints. Braze returns a push tokens object that contains push enablement information per device.