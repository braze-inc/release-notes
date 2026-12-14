# December 10, 2026 release

## Data & Reporting

### eCommerce recommended events (basic and nested properties)



Filter eCommerce recommended events by their [event properties](https://www.braze.com/docs/user_guide/data/activation/events/recommended_events/ecommerce_events#triggering), both basic (for example, order total) and nested (for example, `products[0].metadata.category`), in triggers, action paths, conversion events, exit criteria, and more.

### Recently viewed products



[Recently Viewed Products](https://www.braze.com/docs/user_guide/data/activation/events/recommended_events/ecommerce_events#recently-viewed-products) stores the last 10 product variants from `ecommerce.product_viewed` events on the user profile (when the workspace has a catalog). Use them in messaging with the [`recently_viewed_products`](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/liquid/supported_personalization_tags/#recently-viewed-products-tag) Liquid tag or a [dynamic product block](https://www.braze.com/docs/user_guide/messaging/design_and_edit/product_blocks/#products-from) set to **Recently viewed**.

### Email notifications for scheduled merges



[Scheduled merges](https://www.braze.com/docs/user_guide/audience/manage_audience/merge_duplicate_users#scheduled-merging) no longer email admins when they find no duplicate users. Admins now get an email only when a scheduled merge merges profiles, and every run, including runs with no profiles merged, still appears in the **Merge users** table on the **Manage Audience** page. Merges and previews you start from the dashboard still email you, even when no duplicates are found. Merge emails now also include the workspace name, so you can tell which workspace a run was for.

### Import status for Data Objects bulk imports



The **Import status** tab on the [Accounts](https://www.braze.com/docs/user_guide/data/activation/accounts) page shows how Braze processed each record sent through the [Data Objects bulk endpoints](https://www.braze.com/docs/api/endpoints/data_objects) or [Cloud Data Ingestion](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/sync_data_objects). Each row shows the record's import ID, chunk ID, object ID, record type, operation, status, and any error message, and you can select **View** to see and copy the original payload. Filter by status to find records that succeeded, failed with an error (such as attributes that don't match the type's schema or a related object that doesn't exist), were skipped as stale because Braze already has newer data, or are still awaiting processing. Use error messages to fix and resend failed records without contacting Support. The tab requires the "View PII" permission.

### Cloud Data Ingestion: IAM role authentication for Amazon Redshift



Cloud Data Ingestion supports authenticating with an [AWS Identity and Access Management (IAM) role](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/sources/amazon_redshift#set-up-authentication) for Amazon Redshift sources. Braze assumes the role in your AWS account and requests short-lived database credentials, so there's no password to rotate or share with Braze. When you create a Redshift source, select **IAM role** as the authentication method and enter its configuration. This requires a one-time trust policy setup in your AWS account.

### Cloud Data Ingestion: Alerts for CDI Segment Extensions



[CDI Segment Extensions](https://www.braze.com/docs/user_guide/audience/segments/segment_extension/cdi_segments) now require at least one contact email. If a scheduled refresh fails because of a configuration error, such as SQL that's no longer valid or an expired credential, Braze emails the contacts with the error details and stops refreshing the extension, which shows a **Refresh Disabled** status. You can use group aliases or Slack channel email addresses. Existing CDI Segment Extensions use the creator's email as the contact email.

## BrazeAI<sup>TM</sup>

### Agent Console enhancements



You can do the following in the [Agent Console](https://www.braze.com/docs/user_guide/brazeai/agents):

- Track free invocations with the **Free invocation allotment** meter on the **Agents** page. Your contract shares the allotment across all companies and workspaces. When it runs out, invocations use [credits](https://www.braze.com/docs/user_guide/brazeai/agents/reference#monitor-credit-usage) until it resets.
- Get more reliable outputs from Canvas Step Agents. If a response is missing a field, has the wrong type, or isn't valid JSON, Braze treats it as an error and runs the step's [fallback](https://www.braze.com/docs/user_guide/brazeai/agents/deploying_agents#fallback-behavior).

### Agentic Standards for more Canvas steps



Canvas Standards can now check [Decision Split, User Update, Experiment Paths, and Context steps](https://www.braze.com/docs/user_guide/brazeai/agents/agentic_standards), each with a built-in ruleset. Add a ruleset to a Canvas Standard to catch issues such as blank profile updates, paths set to 0%, and variables used before they're defined. Existing Standards don't change until you add a ruleset.

### Decisioning Studio Go email stats split by customer group



On the **Performance** report for a [Decisioning Studio Go](https://www.braze.com/docs/user_guide/brazeai/decisioning_studio_go/measuring) agent, set **Split by** to **Customer group** to compare AI-Driven and Random control email stats side by side. The Email Performance table shows **AI-Driven**, **Random**, and **Total** rows, and the **Audience %** column shows each group's share of recipients. You no longer need Currents to compare the two groups.

## Orchestration

### SCIM provisioning for IdP groups



[SCIM group role mapping](https://www.braze.com/docs/user_guide/administer/global/user_management/scim_group_role_mapping) syncs groups from Okta and Microsoft Entra ID to Braze custom roles, so dashboard permissions stay aligned with identity provider group membership.

### Entry and exit rules in Export Canvas details



The [Export Canvas details](https://www.braze.com/docs/api/endpoints/export/canvas/get_canvas_details) endpoint now returns a Canvas's entry and exit rules in `entry_rules` and `exit_rules`. Each includes an `audience` field for segments and filters and an `events` field for triggers, using the [connected audience object](https://www.braze.com/docs/api/objects_filters/connected_audience) format. The response also includes the dashboard `url` for the Canvas and the email of the last user who edited it in `last_edited_by`.

## Channels & Touchpoints

### WhatsApp carousel messages—API sending



Send WhatsApp carousel messages through the Braze API using the [carousel card object](https://www.braze.com/docs/api/objects_filters/messaging/whats_app_object#carousel-card-object) for templates and [carousel response messages](https://www.braze.com/docs/api/objects_filters/messaging/whats_app_object#carousel_response_message).

### Liquid tags for subscription group unsubscribes and WhatsApp username



Use the <code>&#123;% subscription_group_unsubscribe_url &lt;subscription_group_id&gt; %&#125;</code> [Liquid tag](https://www.braze.com/docs/user_guide/channels/email/subscriptions#subscription-group-unsubscribe-links) for one-click email subscription group unsubscribes without changing global subscription state. You can also use `{{whats_app.${inbound_username}}}` to retrieve a contact's username from [inbound WhatsApp messages](https://www.braze.com/docs/user_guide/channels/whatsapp/message_processing/messaging_users/#inbound-username).

### Preview a Banner placement as a user



[Preview a placement as a user](https://www.braze.com/docs/user_guide/channels/banners/create_a_banner#preview-a-placement-as-a-user) shows which Banner a specific user receives on a placement right now, including their variant and why the other Banners on that placement didn't win. Search by external user ID, or by email or phone number with the "View PII" permission, then select the **Requesting app**. The preview is read-only.

### Shopify Banners



[Banners for Shopify standard integrations](https://www.braze.com/docs/partners/ecommerce/shopify/shopify_standard_integration#banners) show personalized content on your Shopify storefront, such as promotions, announcements, and targeted offers.

### Shopify SMS double opt-in



Use [SMS double opt-in](https://www.braze.com/docs/partners/ecommerce/shopify/shopify_overview#sms-double-opt-in) to send a branded confirmation text through Braze instead of Shopify's confirmation email.

### Shopify segments



Manage [Shopify segment syncs](https://www.braze.com/docs/partners/ecommerce/shopify/shopify_segments_sync) from the Shopify integration page, including bulk syncs, status tracking, and pause or resume controls.

### Multi-channel preference management on landing pages



The [**Manage Subscriptions** block](https://www.braze.com/docs/user_guide/messaging/landing_pages/manage_subscriptions) on landing pages now supports email, SMS, and WhatsApp subscription groups, so users can manage preferences across channels from one branded page.

### Custom domain migration for SMS and RCS



If an SMS or RCS link-shortening custom domain still uses a CNAME record, [migrate it to A and AAAA records](https://www.braze.com/docs/user_guide/channels/sms_mms_and_rcs/message_features_and_optimization/custom_domains/migrate_cname) with the dashboard wizard so short links no longer depend on a shared Braze origin domain. Existing CNAME domains keep working until you migrate.

### SMS intelligent opt-out



[Opt-out detection](https://www.braze.com/docs/user_guide/channels/sms_mms_and_rcs/message_features_and_optimization/keyword_processing/fuzzy_opt_out) on SMS and RCS subscription groups now includes **Intelligent opt-out**, which uses AI to detect opt-out intent in inbound replies that don't match a keyword (for example, "please take me off your list").

## Partnerships

### EdgeKit - Message Orchestration - Templates

[EdgeKit](https://www.braze.com/docs/partners/message_orchestration/templates/edgekit) is a platform for news and media organizations. With EdgeKit Email & Push Editions, editors build each edition of a newsletter from their CMS content in EdgeKit, and Braze delivers it by email and push. EdgeKit writes each user's profile fields to Braze and keeps newsletter sign-ups in sync with Braze subscription groups.

### Litecard - Additional Channels - Mobile Wallet

[Litecard](https://www.braze.com/docs/partners/additional_channels_and_extensions/additional_channels/mobile_wallet/litecard) helps you create and manage Apple Wallet, Google Wallet, and Samsung Wallet passes—such as loyalty cards, membership cards, and coupons. The Braze and Litecard integration writes pass links and status to Braze profiles, sends pass lifecycle events to Braze, and lets you create or update passes from Canvas webhook steps, including wallet push notifications.

### Referral Factory - Message Personalization - Referrals

[Referral Factory](https://www.braze.com/docs/partners/message_personalization/referrals/referral_factory) is a referral marketing platform that syncs referrers, referred friends, referral links, and referral events to Braze so you can trigger messaging and qualify rewards from Canvas.

### Snowflake Cortex AI - AI Model Provider



[Snowflake Cortex AI](https://www.braze.com/docs/partners/ai_model_providers/snowflake_cortex) provides serverless access to large language models (LLMs), including Claude and GPT, inside your Snowflake account. The Braze and Snowflake Cortex AI integration lets you connect Cortex-hosted models to Braze for use with custom AI agents.

### Storyblok - Message Orchestration

[Storyblok](https://www.storyblok.com/) is a headless content management system with a visual editor. It models, manages, and delivers structured content through a REST Content Delivery API that returns JSON, so the same content can power any front end or downstream tool. This guide covers two ways to bring Storyblok content into Braze: Connected Content (pull at send time) and Content Blocks sync (push at publish time). The two approaches can also be combined.

## SDK

The following SDK updates have been released. For more details, see [SDK Changelogs](https://www.braze.com/docs/developer_guide/changelogs).

### SDK breaking updates

The following major SDK releases include breaking changes:

- [Swift SDK 20.0.0](https://github.com/braze-inc/braze-swift-sdk/blob/main/CHANGELOG.md#2000) removes the deprecated `BrazeKitCompat` and `BrazeUICompat` libraries (use `BrazeKit` and `BrazeUI`), stops publishing new releases to CocoaPods, and no longer includes `SDWebImage`—add a GIF library yourself and provide a `GIFViewProvider` to keep GIF support in `BrazeUI`. `changeUser(userId:)` rejects user IDs longer than 987 bytes, the SDK always uses a randomly generated UUID as the device ID, and many deprecated APIs are removed.
- [Unity SDK 12.0.0](https://github.com/braze-inc/braze-unity-sdk/releases/tag/12.0.0) updates the native iOS bridge from Braze Swift SDK 14.1.0 to 18.0.0 and the native Android bridge from Braze Android SDK 42.2.0 to 43.0.0.

### Summary of recent SDK features and fixes

- [Swift SDK 20.0.0](https://github.com/braze-inc/braze-swift-sdk/blob/main/CHANGELOG.md#2000) adds tvOS support for modal and modal image in-app messages in `BrazeUI`, and uses one OSLog category per feature for SDK logs. `subscribeToEvents` for Content Cards, Banners, and Feature Flags waits for the saved server configuration before reporting whether the feature is disabled.
- [Android SDK 45.1.0](https://github.com/braze-inc/braze-android-sdk/blob/master/CHANGELOG.md#4510) fixes delayed push notifications after a failed image download, Full in-app message image layout after resume, geofence re-registration after some device reboots, templated in-app message fallback timing, HTML in-app message safe-area CSS pixel values, and noisy connection-error logging when the app moves to the background. `changeUser()` now rejects user IDs longer than 987 bytes (down from 997).
- [Android SDK 45.1.1](https://github.com/braze-inc/braze-android-sdk/blob/master/CHANGELOG.md#4511) fixes missed push registration (and later sends recorded as uninstalls) when an app's own `FirebaseMessagingService` did not forward the Firebase Installation ID from `onRegistered`.
- [Web SDK 7.2.0](https://github.com/braze-inc/braze-web-sdk/blob/master/CHANGELOG.md#720) fixes in-app messages with a session-start trigger displaying after a mid-session refresh, unnecessary Content Card syncs, webpack 5 production load failures, [Web Targeting](https://www.braze.com/docs/developer_guide/banners/web_targeting) Banner insertion into invalid DOM locations, and clearing cached banners when banners are disabled. Adds optional `catalog_name` on `ecommerce.product_viewed` events logged through `logEcommerceEvent`.
- [Unity SDK 12.0.0](https://github.com/braze-inc/braze-unity-sdk/releases/tag/12.0.0) adds support for custom user attributes with a double value via `AppboyBinding.SetCustomUserAttribute(string key, double value)`.
