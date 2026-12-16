# Frequently asked questions

> These are answers to frequently asked questions about Banners in Braze. For more general information, see [About Banners]().

## When do Banner updates appear for users?

Banners are refreshed with their latest data whenever you call the refresh method&#8212;there's no need to resend or update your Banner campaign.

## Does the Banner editor include Hide on for desktop or mobile?

No. Unlike the email and landing page drag-and-drop editors, the Banner composer does not currently offer a **Hide on** control for rows or blocks. To show different layouts by viewport, use separate placements, [Web Targeting](https://www.braze.com/docs/user_guide/channels/banners/web_targeting), or custom HTML and CSS in the HTML editor or a **Custom code** block.

## How do Banner steps work in Canvas? {#canvas-banner-steps}

A Canvas [Message](https://www.braze.com/docs/user_guide/messaging/canvas/canvas_components/message_step) step that uses Banners opens an availability window when the user reaches that step. The Banner can appear on a later Banner refresh for the selected placement until that window ends.

| Topic | Behavior |
| --- | --- |
| When the Banner can appear | After the user reaches the Banner Message step, on the next Banner refresh for that placement in your app or website. |
| Placement requirement | The step must use a placement your integration already requests (or a web placement with Web Targeting). A missing placement refresh is a common reason a Canvas Banner never shows. |
| Expiration | Set a duration after the step becomes available, or a specific end date and time. The maximum availability window is 31 days. |
| Exit criteria | If the user exits the Canvas because of exit criteria, they are no longer eligible for that Canvas Banner, even if the availability window has not ended. |
| Stopped or draft Canvas | If the Canvas is stopped or still a draft, or the Message step is disabled, the Banner is not eligible to show. |
| Dismissal | If the user dismisses the Banner, Braze clears availability for that Canvas entry. Re-entry can make the user eligible again, subject to Canvas re-entry settings. |
| Priority | When multiple Banner campaigns or Canvas steps share a placement, [Banner priority]() decides which eligible Banner wins. |
| Testing | Preview as a user who has reached the step, then confirm your app or website refresh for that placement returns the Banner. Placement preview in the dashboard can explain why another Banner won or why none was eligible. For more information, see [Preview a placement as a user](https://www.braze.com/docs/user_guide/channels/banners/create_a_banner#preview-a-placement-as-a-user). |
{: .reset-td-br-1 .reset-td-br-2 aria-label="How do Banner steps work in Canvas?" }

Users advance past the Message step when Braze processes the step, the same as other Canvas messaging channels. The Banner content can keep showing on refresh until expiration, exit, stop, or dismissal&#8212;advancing to the next Canvas step does not by itself remove an unexpired Banner.

For setup steps, see [Create a Banner](https://www.braze.com/docs/user_guide/channels/banners/create_a_banner).

## Can I build a Banner carousel in the drag-and-drop editor?

No. The standard Banner composer does not include a carousel block. To rotate multiple offers, use separate Banner campaigns or Canvas steps with priority, multiple placements, or custom HTML in the HTML editor or a **Custom code** block.

## How many placements can I request in a session?

By default, you can request up to 20 placements in a single refresh request. For each one you request, Braze returns the highest-priority Banner a user is eligible for. If you request more than your limit, which is 20 by default, Braze processes only the first placements up to that limit and drops the rest. The refresh still succeeds, and the SDK logs a message about the dropped placements.

For more information, see [Placement requests]().

## How many Banner campaigns can be active simultaneously?

Each workspace can support up to 200 active Banner campaigns. If this limit is reached, you'll need to [archive or deactivate](https://www.braze.com/docs/user_guide/messaging/governance/statuses#changing-the-status) an existing campaign before creating a new one.

## For campaigns sharing a placement, which Banner is displayed first?

If a user qualifies for multiple Banner campaigns that share the same placement, the Banner with the highest priority is displayed. For more information, see [Banner priority]().

## Can I use Banners in my existing Content Card feed?

Banners are different from Content Cards, meaning you can’t use Banners and Content Cards in the same feed. To replace existing Content Card feeds with Banners, you’ll need to [create placements in your app or website](https://www.braze.com/docs/developer_guide/banners/placements).

## How are Banners different from in-app messages?

Banners and [in-app messages](https://www.braze.com/docs/user_guide/channels/in_app_messages) both reach users inside your app or website, but they use different delivery models. If you're comparing Banners to an existing in-app message setup, expect differences in triggers, refresh timing, and testing, not a one-to-one swap.

| Topic | Banners | In-app messages |
| --- | --- | --- |
| Where messages appear | Inline at [placements](https://www.braze.com/docs/developer_guide/banners/placements) you define in your app or site | Full-screen, modal, or slide-up overlays managed by the SDK |
| When content updates | When your app or site calls a Banner refresh (for example at session start or mid-session) | Templated messages evaluate Liquid when the in-app message is triggered (for example on a custom event or session start), after the payload is cached on the device |
| Action-based triggers | No [action-based delivery](https://www.braze.com/docs/user_guide/messaging/campaigns/schedule_your_campaign/triggered_delivery); use segments, priority, and refresh timing instead | Supports action-based and API-triggered delivery |
| Testing | Preview a user, then confirm the placement refresh in your app or site shows the expected Banner | Use **Test Send** or in-app preview flows for trigger-based display |
| Reporting | Banner views and clicks follow Banner analytics | In-app impressions and clicks follow in-app message analytics |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="How are Banners different from in-app messages?" }


## Can Banners include video?

The standard Banner builder supports images, text, and buttons. To include a video in a Banner, you can use a **Custom Code** block in the builder, or build the entire Banner with the HTML editor and embed a video player directly in your HTML.

## Can I trigger a banner based on user actions?

While Banners do not support [action-based delivery](https://www.braze.com/docs/user_guide/messaging/campaigns/schedule_your_campaign/triggered_delivery), you can target users based on their past actions using segmentation and priority.

For example, to show a special Banner only to users who have completed a `purchase` event:
1. **Targeting:** In your campaign, target a segment of users who have performed the custom event `purchase` at least once.
2. **Priority:** If you have a general Banner for all users and this specific Banner for purchasers targeting the same placement, set the specific Banner's priority to **High** and the general Banner to **Medium** or **Low**.

When the user starts a new session or refreshes Banners after performing the action, Braze evaluates their eligibility. If they match the "Purchase" segment, the high-priority Banner is displayed.


## Can I send or trigger Banners with the REST API? {#rest-api}

Not through Banner campaigns or the `/messages` endpoints. Braze delivers a Banner when the Braze SDK requests content for a placement, so Banners can't be sent or scheduled through the following REST API endpoints:

- **[`/campaigns/trigger/send`](https://www.braze.com/docs/api/endpoints/messaging/send_messages/post_send_triggered_campaigns) and the `/campaigns/trigger/schedule` endpoints:** Banner campaigns can't use [API-triggered delivery](https://www.braze.com/docs/user_guide/messaging/campaigns/schedule_your_campaign/api_triggered_delivery), so a request with a Banner `campaign_id` returns a `400` error.
- **[`/messages/send`](https://www.braze.com/docs/api/endpoints/messaging/send_messages/post_send_messages) and the `/messages/schedule` endpoints:** These endpoints send message content that you define in the request. There's no Banner messaging object, because Braze renders each Banner from its campaign or Canvas step at the time the SDK requests it.

To make users eligible for a Banner through the REST API, use a Canvas with [API-triggered entry](https://www.braze.com/docs/user_guide/messaging/canvas/create_a_canvas#step-12-determine-your-canvas-entry-schedule) and a Banner Message step. Add users with the [`/canvas/trigger/send`](https://www.braze.com/docs/api/endpoints/messaging/send_messages/post_send_triggered_canvases) or [`/canvas/trigger/schedule/create`](https://www.braze.com/docs/api/endpoints/messaging/schedule_messages/post_schedule_triggered_canvases) endpoint. When a user reaches the Banner step, the Banner becomes available to them and appears the next time your app or website refreshes Banners.

## Can users dismiss a Banner?

Yes. You can allow users to manually dismiss a Banner. See [Configure dismissal behavior](https://www.braze.com/docs/user_guide/channels/banners/create_a_banner#dismiss-behavior) for details on how to configure dismissal in both the builder and the HTML editor.

Users can manually dismiss Banners only if dismissal behavior is enabled. If dismissal isn't enabled, you can control Banner visibility by managing user segment eligibility. When a user no longer meets the targeting criteria for a Banner campaign, they do not see it again on their next session.

When a user dismisses a Banner, they're ineligible for that campaign by default. To let dismissed users see the Banner again, [configure re-eligibility](https://www.braze.com/docs/user_guide/channels/banners/create_a_banner#re-eligibility) in the campaign's **Delivery Controls** step. Canvas Banner steps use Canvas re-entry settings to control re-eligibility instead.

For example, if you display a promotional Banner until a user makes a purchase, logging an event such as `purchase_completed` can remove that user from the targeted segment, effectively hiding the Banner in subsequent sessions.

## How are control group users logged in Currents and Data Sharing?

Banner control groups work differently from Content Cards and in-app messages. Control users are not logged to `USERS_CAMPAIGNS_ENROLLINCONTROL_SHARED` (or the Currents `users.campaigns.EnrollInControl` event). Instead, control exposure is logged to `USERS_MESSAGES_BANNER_IMPRESSION_SHARED` (Currents `users.messages.banner.Impression`) after your app records an impression, including when your integration calls [`insertBanner`](https://www.braze.com/docs/developer_guide/banners/placements) for a control Banner and hides the container.

To identify control users in export data, filter on `message_variation_name` (`Control Group`) or the control variation's `message_variation_api_id`.

For more information, see [How are control group users logged in Currents for Content Cards, in-app messages, and Banners?](https://www.braze.com/docs/user_guide/data/distribution/braze_currents/faq#how-are-control-group-users-logged-in-currents-for-content-cards-in-app-messages-and-banners) and [`USERS_MESSAGES_BANNER_IMPRESSION_SHARED`](https://www.braze.com/docs/user_guide/audience/segments/segment_extension/sql_segments/sql_segments_tables#USERS_MESSAGES_BANNER_IMPRESSION_SHARED).

## Can I export Banners campaign analytics using the Braze API?

Yes. You can use the [`/campaigns/data_series` endpoint](https://www.braze.com/docs/api/endpoints/export/campaigns/get_campaign_analytics) to get data on how many Banner campaigns were viewed, clicked, or converted.

## When are users segmented?

Users are segmented at the beginning of the session. If a campaign's targeted segments depend on custom attributes, custom events, or other targeting attributes, they must be present on the user at the beginning of the session.

## How can I compose Banners to ensure the lowest latency?

The simpler the messaging in your Banner, the faster it renders. It’s best to test your Banner campaign against the expected latency for your use case. For example, be sure to test Liquid attributes like `catalog_items`.

If you use [Connected Content](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/connected_content) (in early access), be aware that each call counts against a default rendering budget of approximately two seconds, shared across all placements in a single refresh. If a call fails or times out, the Connected Content result is treated as null. If the tag uses `:retry`, a failed call returns no Banner for that placement instead. If rendering runs past the budget, that placement and every placement after it in the refresh return no Banner. Banners don't retry. To minimize latency:

- Keep your endpoints fast and [cache responses](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/connected_content/caching_responses) whenever possible.
- Limit the number of unique Connected Content URLs across placements that render together.
- Avoid chaining calls where one Connected Content response determines the URL for the next.
- Use Liquid guard statements or the [`default` filter](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/liquid/setting_default_values) to handle null results and avoid blank Banners.

## Are all Liquid tags supported?

No. However, most Liquid tags are supported for Banner messages, except for `catalog_items` that are re-rendered using the [`:rerender` tag](https://www.braze.com/docs/user_guide/data/activation/catalogs/use#using-liquid).

## Can I capture click events?

Yes. How click events are captured depends on how your Banner is rendered:

- **Builder — standard components:** If your Banner uses standard editor components (images, buttons, text), clicks are tracked automatically when using the SDK's insertion methods.
- **Builder — Custom Code blocks:** If you want to track clicks for elements within a Custom Code editor block, you must call `brazeBridge.logClick()` from within your custom HTML. This applies even when using the SDK methods to insert and render the Banner.
- **HTML editor:** Click tracking is not automatic. You must call `brazeBridge.logClick()` for every clickable element you want to track. For the full reference, see [Custom code and JavaScript bridge for Banners](https://www.braze.com/docs/user_guide/channels/banners/custom_code#javascript-bridge).
- **Custom UI (headless):** If you're building a fully custom UI using the Banner's custom properties instead of rendering the Banner HTML, call `logClick()` on the Banner object from your application code.

For more information, see [Logging clicks](https://www.braze.com/docs/developer_guide/banners/placements#logging-clicks).
