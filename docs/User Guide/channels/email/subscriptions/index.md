# Email subscriptions

> Learn about global email subscription states, footers and unsubscribe pages, preference centers, and campaign targeting. For subscription groups across all channels, see [Subscription groups](https://www.braze.com/docs/user_guide/audience/subscription_preferences/subscription_groups).

This document is for informational purposes only. It is not intended to provide, nor may it be relied upon as providing legal advice in any capacity. Sending marketing and transactional emails may be subject to specific legal requirements. To ensure that you are doing so in compliance with all applicable laws, rules, and regulations specific to your company, you should seek the advice of your legal counsel and/or regulatory compliance team.

## Subscription states {#subscription-states}

Braze uses global subscription states to control which users receive email. For definitions of `opted-in`, `subscribed`, and `unsubscribed`, how global status differs from subscription groups, and how subscription status works on other channels, see [Subscription status](https://www.braze.com/docs/user_guide/audience/subscription_preferences/subscription_status#email).

### Unsubscribed email addresses

Braze automatically unsubscribes any user who manually unsubscribes through a [custom footer](https://www.braze.com/docs/user_guide/channels/email/customize/custom_email_footer). If the user updates their email address and **Resubscribe users when they update their email** is turned on in **Sending Configuration**, normal sending resumes.

If a user marks one or more of your emails as spam, Braze sends only transactional emails to that user. Transactional emails refer to the **Send to all users including unsubscribed users** option in **Target Audience**.

#### Unsubscribe link requests

Braze unsubscribes the recipient when the unsubscribe URL is requested, before the confirmation page is shown.

Opening a [preference center](https://www.braze.com/docs/user_guide/audience/subscription_preferences/preference_center) does not change subscription status. The subscription status changes when the recipient submits a subscription change on the form.

A preference center does not replace an unsubscribe link that stays in the message. A request to that link still unsubscribes the recipient. Adding a preference center does not change the [list-unsubscribe header](https://www.braze.com/docs/user_guide/administer/global/workspace_settings/email_preferences#list-unsubscribe). One-click list-unsubscribe still follows that header setting.

For automatic unsubscribes associated with email security software, see [Why are my users being auto-unsubscribed by email security software?](https://www.braze.com/docs/user_guide/channels/email/faq#why-are-my-users-being-auto-unsubscribed-by-email-security-software).

**Tip:**


Refer to our [IP warming](https://www.braze.com/docs/user_guide/channels/email/email_setup/ip_warming) best practices for guidance on how to re-engage your users effectively.



### Bounces and invalid emails



























































































































































<!-- Pull channels like Banners that don't have a Dispatch ID-->






<!-- Unique Impressions & Unique Recipients have a dedicated section in campaign_analytics.md -->












 

























































































































































<!-- Pull channels like Banners that don't have a Dispatch ID-->






<!-- Unique Impressions & Unique Recipients have a dedicated section in campaign_analytics.md -->












 

When an email address hard bounces, Braze doesn't automatically set the user's subscription state to "unsubscribed". If an address hard bounces (invalid or doesn't exist), Braze marks it invalid and doesn't attempt further sends. If the user changes their email address, Braze resumes sending. Braze retries soft bounces for 72 hours.

### Updating email subscription states

There are four ways to update a user's email subscription state:

#### SDK integration

Use the Braze SDK to update a user's subscription state.

#### REST API

Use the [`/users/track` endpoint](https://www.braze.com/docs/api/endpoints/user_data/post_user_track) to update the [`email_subscribe` attribute](https://www.braze.com/docs/api/objects_filters/user_attributes_object#braze-user-profile-fields) for a user. For example, to set a user's email subscription state to unsubscribed when they use a custom unsubscribe link, include `email_subscribe: "unsubscribed"` in the user attributes in your request.

#### User profile

1. Find the user through **Search Users**. 
2. Under **Engagement**, select **Unsubscribed**, **Subscribed**, or **Opted In** to change the user's subscription status. 

The user profile also displays a timestamp for when the user's subscription was last changed. A timestamp is recorded when the state is **Opted-in** or **Unsubscribed**, but not when the state is **Subscribed** — for example, a newly created profile that has never explicitly opted in or out has no subscription timestamp.

#### Preference center

Include [Preference center](#email-preference-center) Liquid at the bottom of your emails to let users opt in or out. Braze manages subscription state updates from the preference center.

### Checking email subscription state

![User profile for John Doe with their email subscription state set to Subscribed.](https://www.braze.com/docs/assets/img/push_example.png?35176b34da21057d058dc0b0f0e3d9f7){: style="float:right;max-width:35%;margin-left:15px;"}

Use any of the following methods to check a user's email subscription state:

1. **REST API export:** Use the [Export users by segment](https://www.braze.com/docs/api/endpoints/export/user_data/post_users_segment) or [Export users by identifier](https://www.braze.com/docs/api/endpoints/export/user_data/post_users_identifier) endpoints to export individual user profiles in JSON format.
2. **User profile:** Find the user's profile on the [Search Users](https://www.braze.com/docs/user_guide/audience/manage_audience/user_profiles) page, then select the **Engagement** tab to view and manually update a user's subscription state.

When a user updates their email address to one that already exists in the workspace, they inherit that address's subscription state. If **Resubscribe users when they update their email** is turned on in **Sending Configuration**, Braze resubscribes a previously unsubscribed user only when the new address is not already on the unsubscribe list. For details, see [Resubscribe users when their email changes](https://www.braze.com/docs/user_guide/administer/global/workspace_settings/email_preferences#resubscribe-users-when-their-email-changes).

To troubleshoot subscription state changes, check the Currents [Global Subscription State Change](https://www.braze.com/docs/user_guide/data/distribution/braze_currents/event_glossary/message_engagement_events#global-subscription-state-change-events) event (`users.behaviors.subscription.GlobalStateChange`), which includes the history and source of subscription state changes.

The following sources can trigger an email subscription state change:

| Source | Description |
| ------ | ----------- |
| SDK | User attribute update sent through a Braze SDK |
| REST API | User attribute update sent through the [`/users/track`](https://www.braze.com/docs/api/endpoints/user_data/post_user_track) endpoint |
| Dashboard | Subscription state changed manually on the user profile page |
| CSV Import | Subscription state set during a user CSV import |
| Preference Center | User updated their preference from a Braze-hosted preference center |
| Subscription Page | User selected an unsubscribe link in an email and landed on the Braze subscription page |
| List-Unsubscribe | User unsubscribed through the email client's native list-unsubscribe header |
| Canvas User Update Step | Subscription state updated by a [User Update step](https://www.braze.com/docs/user_guide/messaging/canvas/canvas_components/user_update) in a Canvas |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Email subscription state update sources" }

When a user's global email subscription state changes, Braze propagates that state to other profiles that share the same email address, up to 100 profiles per change. Braze does not guarantee propagation when more than 100 profiles share the same email address. If users who share an email show different subscription states, contact Braze Support.

## Subscription groups

Email subscription groups let users opt in or out of specific email categories (such as newsletters or promotions) without changing their global email subscription state. Groups you create are available to add to your [preference center](https://www.braze.com/docs/user_guide/audience/subscription_preferences/preference_center).

For more information about creating groups, segmenting, archiving, and channel-specific behavior, see [Subscription groups](https://www.braze.com/docs/user_guide/audience/subscription_preferences/subscription_groups#email-subscription-groups).

## Email preference center

The email preference center lets you manage which users receive subscription group newsletters. Find it in the dashboard under **Subscription Groups**. Each subscription group you create is added to the preference center list. 

To learn more about how to add or customize a preference center, refer to [Preference center](https://www.braze.com/docs/user_guide/audience/subscription_preferences/preference_center).

## Changing email subscriptions {#changing-email-subscriptions}

In most cases, users manage their email subscription through links included in the emails they receive. Insert a legally compliant footer with an unsubscribe link at the bottom of every email. When users select the unsubscribe URL, Braze unsubscribes them and shows a landing page confirming the change. 

Use the `${set_user_to_unsubscribed_url}` Liquid tag in email campaigns and Canvases. You can also use it as the URL of a button or link on a [landing page](https://www.braze.com/docs/user_guide/messaging/landing_pages/personalize_landing_pages#email-subscription-links). You cannot use this tag in other messaging channels.

When sending test messages, `${set_user_to_unsubscribed_url}` renders as a full URL only if the recipient email address has an associated user profile with an external ID in the workspace. If the recipient has no user profile or external ID, the tag renders as `<a href="#">Unsubscribe</a>` instead. 

To test the full unsubscribe link, send to an existing user with a profile in your workspace.

### Subscription group unsubscribe links {#subscription-group-unsubscribe-links}

To let recipients unsubscribe from a single [email subscription group](https://www.braze.com/docs/user_guide/audience/subscription_preferences/subscription_groups#email-subscription-groups) without changing their global email subscription state, use the `{% subscription_group_unsubscribe_url <subscription_group_id> %}` Liquid tag in email campaigns and Canvases, or as the URL of a button or link on a [landing page](https://www.braze.com/docs/user_guide/messaging/landing_pages/personalize_landing_pages#email-subscription-links).

Replace `<subscription_group_id>` with the subscription group's API identifier and don't wrap the ID in quotes. You can insert the tag from the composer personalization panel under **Email Properties** or type it manually.

When a recipient selects the link, Braze unsubscribes them from that subscription group only. Test sends and message previews render `#` instead of a live URL.

| Scenario | Rendered link |
| -------- | ------------- |
| Active email subscription group on a live send | Per-recipient subscription group unsubscribe URL |
| Missing or invalid subscription group ID | Global unsubscribe URL (`${set_user_to_unsubscribed_url}`) |
| Archived email subscription group | Global unsubscribe URL |
| Archived non-email subscription group | `#` |
| Test send, preview, or preference center page | `#` |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Subscription group unsubscribe link behavior" }

When a user selects **Unsubscribe from all of the listed types of emails** in the preference center, Braze sets their global email subscription status to `unsubscribed` and unsubscribes them from all groups.

Recipient-side email unsubscribes—unsubscribe links, list-unsubscribe, preference center submissions, and ESP-reported unsubscribes—appear in the Snowflake `USERS_MESSAGES_EMAIL_UNSUBSCRIBE` table. Unsubscribes made through the REST API are not included in that table; those emit [`users.behaviors.subscriptiongroup.StateChange`](https://www.braze.com/docs/user_guide/data/distribution/braze_currents/event_glossary/message_engagement_events/#subscription-group-state-change-events) or [`users.behaviors.subscription.GlobalStateChange`](https://www.braze.com/docs/user_guide/data/distribution/braze_currents/event_glossary/message_engagement_events/#global-subscription-state-change-events) events instead. For the table schema, see [USERS_MESSAGES_EMAIL_UNSUBSCRIBE_SHARED](https://www.braze.com/docs/user_guide/audience/segments/segment_extension/sql_segments/sql_segments_tables#USERS_MESSAGES_EMAIL_UNSUBSCRIBE_SHARED).

### Creating custom footers {#custom-footer}

If you don't want to use the default footer, create a workspace-wide custom email footer and template it into every email using `{{${email_footer}}}`.

This lets you avoid creating a new footer for every email template or email campaign. For steps, see [Custom email footer](https://www.braze.com/docs/user_guide/channels/email/customize/custom_email_footer).

#### Managing subscription states for Chinese IP addresses

If you anticipate Chinese IP addresses, don't rely solely on an unsubscribe link to maintain `unsubscribed` lists. Provide alternate unsubscribe paths such as a support ticket or customer representative email. 

### Creating a custom unsubscribe page

When users select an unsubscribe URL in an email, they open a default landing page that confirms the subscription change.

To use a custom landing page instead:

1. Go to **Email Preferences** > **Subscription Pages and Footers**.
2. Add the HTML for your custom page.

Include a resubscribe link (for example `{{${set_user_to_subscribed_url}}}`) so users can undo an accidental unsubscribe. Like `${set_user_to_unsubscribed_url}`, you can use this tag in email campaigns, Canvases, and [landing page](https://www.braze.com/docs/user_guide/messaging/landing_pages/personalize_landing_pages#email-subscription-links) button or link URLs.

You can also send users to your site and update status with the Braze REST API (for example link with `?user_id={{${user_id}}}` and then call [`/email/status`](https://www.braze.com/docs/api/endpoints/email/post_email_subscription_status).

**Note:**


If you use the dashboard footer instead of only an HTML content block, the template must still contain `{{${set_user_to_unsubscribed_url}}}` to save. To use a different unsubscribe URL temporarily, you can comment out the default tag. An example is: `<!-- {{${set_user_to_unsubscribed_url}}} -->`.



![Custom unsubscribe page with a preview "Sorry to see you go!".](https://www.braze.com/docs/assets/img/custom_unsubscribe.png?f01f1d9097aca39bbfc571b2976a3f4d)

### Creating a custom opt-in page

Use a custom opt-in page to let users acknowledge and control notification preferences before subscription. This additional communication can help email campaigns stay out of spam folders.

1. Go to **Settings** > **Email Preferences**.
2. Select **Subscription Pages and Footers**.
3. Customize the styling in the **Custom opt-in page** section to see how that indicates to your users that they've been subscribed.

Users reach this page through the `{{${set_user_to_opted_in_url}}}` tag. Like other email subscription Liquid tags, you can use this tag in email campaigns, Canvases, and [landing page](https://www.braze.com/docs/user_guide/messaging/landing_pages/personalize_landing_pages#email-subscription-links) button or link URLs.

**Tip:**


Use a double opt-in process to improve outreach. Braze sends an additional confirmation email where a user confirms notification preferences via a link. After confirmation, the user is opted in.



![Custom opt-in email with a message "Glad to see you still want to hear from us".](https://www.braze.com/docs/assets/img/custom_optin.png?86d25218e9ae12ff521cd42b94c12d0e)

## Subscriptions and campaign targeting {#subscriptions-and-campaign-targeting}

By default, Braze targets campaigns with push or email messages at users who are subscribed or opted in. Change this in **Target Audience** by selecting the dropdown next to **Send to these users:**.

Braze supports three targeting states:

- Users who are subscribed or opted-in (default).
- Only users who are opted-in.
- All users, including those who have unsubscribed.

**Important:**


It's your responsibility to comply with any applicable [spam laws](https://www.braze.com/docs/user_guide/administer/global/privacy/spam_regulations) when using these targeting settings.



## Segmenting by user subscriptions {#segmenting-by-user-subscriptions}

Use the "Email Subscription Status" and "Push Subscription Status" filters to segment users by subscription status.

Use this to target users who have neither opted in nor out and encourage an explicit opt in. Create a segment with the filter "Email/Push Subscription Status is Subscribed" and send campaigns to users who are subscribed but not opted in.

![Email Subscription Status used as a segment filter.](https://www.braze.com/docs/assets/img_archive/not_optin.png?c7d31fdae851bad464d6d7c1c6390c8f)

