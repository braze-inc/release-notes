# About Audience Sync

> The Braze Audience Sync feature helps you extend the reach of your campaigns to many of the top social and advertising technologies. Through [Braze Canvas](https://www.braze.com/docs/user_guide/messaging/canvas/), brands can dynamically and securely sync first-party user data into the advertising ecosystem to drive marketing and operational efficiencies.

## Feature availability

All Braze customers immediately have access to Audience Sync to Google and Facebook, but customers on Action Credits can access all Audience Sync partners. To unlock additional Audience Sync destinations for customers not on Action Credits, purchase Audience Sync Pro. Contact your Braze account manager for more details.

**Tip:**


For guidance on configuring Audience Sync Canvases to minimize unnecessary Action Credit consumption, see [Audience Sync best practices and Action Credit consumption](https://www.braze.com/docs/partners/canvas_audience_sync/best_practices).



## Use cases

- Targeting high-value users using owned and paid channels to drive incremental purchases or engagement.
- Creating lookalike audiences of your high-value users to optimize new user acquisition costs and conversions.
- Retargeting users with ads who are less responsive to other marketing channels.
- Creating suppression audiences to prevent users from receiving advertisements when they’re already loyal consumers of your brand.

## Overview

<style>
table td {
    word-break: break-word;
}
</style>

| Destination | Time for destination to match audience members | Rate limit | Lookalike or actalike | Tips |
| --- | --- | --- | --- | --- |
| [Criteo](https://www.braze.com/docs/partners/canvas_audience_sync/criteo_audience_sync/) | Up to 24 hours | 250 requests per minute, with an auto-retry of up to ~13 hours | Yes | {::nomarkdown}<ul><li>Criteo supports up to 1,000 ad audiences.</li><li>The minimum audience size is 500, and the recommend is over 20,000.</li></ul>{:/} |
| [Facebook or Instagram](https://www.braze.com/docs/partners/canvas_audience_sync/facebook_audience_sync/) | Up to 24 hours | 190,000 ad accounts per hour | Yes | {::nomarkdown}<ul><li>Facebook supports up to 500 ad audiences.</li><li>Facebook requires audiences to be at least 1,000 users.</li></ul>{:/} |
| [Google Ads or YouTube](https://www.braze.com/docs/partners/canvas_audience_sync/google_audience_sync/) | Between 6 to 12 hours | Auto-retry based on Google feedback, up to ~13 hours | No | {::nomarkdown}<ul><li><b>Customer match:</b> Use either mobile ad, or email address or phone number.</li><li>Google Audiences require at least 5,000 users to start serving ads.</li><li>The audience size will show as zero until there are at least 1,000 users.</li></ul>{:/} |
| [Google DV360](https://www.braze.com/docs/partners/canvas_audience_sync/dv360_audience_sync/) | Between 6 to 12 hours | Auto-retry based on Google feedback, up to ~13 hours | No | {::nomarkdown}<ul><li>Always uses Google's Data Manager API (no legacy Ads API path) and Customer Match.</li><li>Requires a separate OAuth connection from Google Ads, with both Send audience data and Read advertiser list permissions.</li><li>Select DV360 advertisers (not Google Ads accounts). You cannot combine contact info and mobile advertiser IDs in one sync.</li></ul>{:/} |
| [LinkedIn](https://www.braze.com/docs/partners/canvas_audience_sync/linkedin_audience_sync/) | Up to 48 hours | Braze batches up to 2,000 users per request with an auto-retry of up to ~13 hours. | AI predictive audiences | {::nomarkdown}<ul><li>The minimum audience size is 300 members with location targeting taken into consideration.</li><li>LinkedIn shows match rate in the Braze dashboard.</li></ul>{:/} |
| [Microsoft Ads](https://www.braze.com/docs/partners/canvas_audience_sync/microsoft_audience_sync/) | About 48 hours for match size | Braze batches up to 1,000 hashed emails per request with an auto-retry of up to ~13 hours. | No | {::nomarkdown}<ul><li>Email matching only. Braze formats and hashes emails with SHA-256 before sending.</li><li>Select a Microsoft Advertising customer, then a customer list.</li><li>Customer lists generally need at least 300 matched users before you can target them.</li></ul>{:/} |
| [Pinterest](https://www.braze.com/docs/partners/canvas_audience_sync/pinterest_audience_sync/) | Between 24 and 48 hours | Pinterest processes 7 queries per second and 1,900 users per request | Yes | Pinterest audiences require at least 100 users. |
| [Snapchat](https://www.braze.com/docs/partners/canvas_audience_sync/snapchat_audience_sync/) | N/A | Snapchat processes 10 queries per second and 100,000 users per request | Yes | Snapchat supports up to 1,000 ad audiences. |
| [The Trade Desk](https://www.braze.com/docs/partners/canvas_audience_sync/trade_desk_audience_sync/) | Up to 24 hours | N/A | Yes | {::nomarkdown}<ul><li>There is no minimum audience size for CRM audiences in The Trade Desk.</li><li>There is no limit for how many audiences The Trade Desk supports.</li><li>If you sync to an audience with a region set to the EU, phone number is not supported.</li></ul>{:/} |
| [TikTok](https://www.braze.com/docs/partners/canvas_audience_sync/tiktok_audience_sync/) | Between 24 and 48 hours | TikTok processes 50 queries per second and 10,000 users per request | Yes | {::nomarkdown}<ul><li>TikTok supports up to 400 ad audiences.</li><li>TikTok audiences require at least 1,000 users to start serving ads.</li></ul>{:/} |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 .reset-td-br-5 aria-label="Overview" }
<sup>When the rate limit is reached, Braze retries syncs for 13 hours.</sup>

## How it works

To use Audience Sync to Google or Facebook, connect your ad account by searching for the partner on the **Technology Partners** page.

![Facebook technology partner.](https://www.braze.com/docs/assets/img/audience_sync/facebook_partner.png?389da8c88f6d8ec81f3b3d540b53a6af){: style="max-width:35%;"} ![Google Ads technology partner.](https://www.braze.com/docs/assets/img/audience_sync/google_ads_partner.png?191e7b1c29312f9be28e7ab44f346fbf){: style="max-width:35%;"}

After connecting your ad account, you can create a Canvas with an Audience Sync step.

![Canvas component menu to add the Audience Sync step to the user journey.](https://www.braze.com/docs/assets/img/audience_sync/audience_sync7.png?1f98d0b78353dcb3a37f68c10540e7a4){: style="max-width:75%;"}

Next, select the partner to sync audiences.

![Option to select your audience sync partner in the Audience Sync step.](https://www.braze.com/docs/assets/img/audience_sync/audience_sync4.png?51c2acce2b4ffaec0f219184b0ba1851){: style="max-width:85%;"}

For each partner, you’ll need to configure the following as part of your Audience Sync step: 

- Ad account
- Audience 
- Action to either add or remove users 
- Fields to match 

Keep in mind that Braze syncs users as soon as they enter the Audience Sync step within your Canvas. 

For each Audience Sync destination, the partner may have different requirements for which fields Braze can send. Refer to the specific partner documentation for more details. 

### Audience Sync Pro

To use an Audience Sync Pro partner including Criteo, LinkedIn, Pinterest, Snapchat, The Trade Desk, or TikTok, you can select your partners based on your Audience Sync Pro purchase allotments in the **Audience Sync Pro** section on the **Technology Partners** page.

![Audience Sync Pro with no partners selected yet.](https://www.braze.com/docs/assets/img/audience_sync/audience_sync_pro1.png?8c566b03061fdcde746e301206097908){: style="max-width:75%;"}

First, select the partners you intend to use. Each purchase of Audience Sync Pro provides you 3 allotted Audience Sync Pro destinations, which are available within each of your workspaces within your dashboard.

![Option to select up to three partners to connect to Braze.](https://www.braze.com/docs/assets/img/audience_sync/audience_sync_pro2.png?9241321ce291c56e2abbb2e5367084bc){: style="max-width:65%;"}

After selecting your Audience Sync Pro destinations, connect your selected partner ad account by clicking the partner tile.

![An example of Snapchat and TikTok selected as partners for Audience Sync.](https://www.braze.com/docs/assets/img/audience_sync/audience_sync_pro3a.png?45949f7c559263a2db2304187d5803b3){: style="max-width:70%;"}

![Snapchat Audience Sync settings with the message: "You successfully connected 1 Snapchat account".](https://www.braze.com/docs/assets/img/audience_sync/audience_sync_pro4.png?ac116b5087f5efbf41547f4f1972ca9e){: style="max-width:70%;"}

Lastly, create your Audience Sync step in Canvas using this Audience Sync Pro destination.

### Batching and latency

When users enter an Audience Sync step in Canvas, Braze enqueues them into a batching system that aggregates user updates before dispatching to the partner API. A batch is sent when one of the following occurs:

- **The batch reaches its size limit.** This varies by partner:
  - Default supports up to 2,000 users
  - Google Ads supports up to 10,000 users
  - Facebook and TikTok support up to 2,000 users
  - Microsoft Ads supports up to 1,000 users
  - The Trade Desk supports up to 50,000 users
- **The batch latency timer expires.** The default is one hour, but this is configurable per partner. For example, The Trade Desk uses 10 minutes.

High-volume Canvases may dispatch sooner because batches fill faster. Lower-volume Canvases wait until the latency timer expires. Braze doesn't guarantee a fixed dispatch time; the timing depends on batch size and the configured latency window.

Braze records dispatch activity in internal logs for monitoring and troubleshooting, but these timestamps are not exposed as queryable fields. After Braze dispatches a batch to the partner API, the partner processes the audience update according to their own Service Level Agreements—typically 6–48 hours. 

Braze doesn't receive confirmation from partners that individual users have been matched or synced. Partner responses are HTTP acknowledgments of receipt, not match confirmations. To verify that an audience has been populated, check the partner's ad platform (such as Google Ads Audience Manager or Meta Business Manager).

### Syncing in recurring Canvases

Braze does not automatically refresh audiences between Canvas runs. An audience is updated only when users actively pass through an Audience Sync step during a Canvas run.

On each run, Braze processes only the users who enter the Audience Sync step in that run. Users who already belong to the audience but don't pass through the step again are unaffected. For example, a weekly recurring Canvas adds only the users who enter during that week's run—it does not re-sync the entire audience.

When a user passes through an Audience Sync step again, Braze sends them to the partner again, even if they're already in the audience. If you're on Action Credits, each of these syncs counts toward your credit usage. To avoid repeat syncs, see [Audience Sync best practices and Action Credit consumption](https://www.braze.com/docs/partners/canvas_audience_sync/best_practices).

To remove users from an audience (for example, users who have unsubscribed or no longer meet your targeting criteria), configure a separate Audience Sync step with the **Remove from Audience** action. You can place this step earlier in the Canvas journey to route ineligible users into a removal step before they reach the add step.

### Audience Sync error emails

If the error is related to the overall partner integration (such as an authorization issue), an email is sent to the user who connected the integration.

If the error is related to issues with the Audience Sync component (such as "Audience Does Not Exist") in Canvas, an email is sent to the user who set up the Canvas.

To send these emails to additional recipients, go to **Settings** > **Notification Preferences** > **Audience Sync Errors** and add them. Recipients you add are notified of partner integration errors and Audience Sync component errors, in addition to the user associated with the error. If that user no longer exists and no recipients are configured, the emails go to your company administrators.

## Data privacy considerations

**Important:**


This documentation is not intended to provide, nor may it be relied upon as providing legal advice. The use of Audience Sync is subject to specific legal requirements. To ensure that you are using it in compliance with all applicable laws, you should seek the advice of your legal counsel.



When building audiences for Ad Tracking, you may wish to include or exclude certain users based on their preferences, and to comply with privacy laws, such as the “Do Not Sell or Share” right under the [CCPA](https://oag.ca.gov/privacy/ccpa). Marketers should implement the relevant filters for users’ eligibility within their Canvas entry criteria. The following options can help.

If you have collected the [iOS IDFA through the Braze SDK](https://www.braze.com/docs/developer_guide/platforms/legacy_sdks/ios/initial_sdk_setup/other_sdk_customizations), you will be able to use the "Ads Tracking Enabled" filter. Select the value as `true` to only send users into Audience Sync destinations where they have opted in.

![A Canvas with an entry audience of "Ad Tracking Enabled is true".](https://www.braze.com/docs/assets/img/audience_sync/audience_sync2.png?d96daf1769ae8ae721a0e999e49b582d)

If you are collecting `opt-ins`, `opt-outs`, `Do Not Sell Or Share`, or any other relevant custom attributes, you should include these within your Canvas entry criteria as a filter:

![A Canvas with an entry audience of "opted_in_marketing equals true".](https://www.braze.com/docs/assets/img/audience_sync/audience_sync.png?084dd4776c8b7df90a7060634454202e)

To learn more on how to comply with these Data Protection laws within the Braze platform, see [Data Protection Technical Assistance](https://www.braze.com/docs/dp-technical-assistance/).

## Managing consent for ad targeting

As the advertiser, it is your responsibility to manage consent for ad tracking or targeting of your users.

To send ads to your users, you must comply with all applicable laws and regulations, and the ad platform's policies and requirements. Only use Braze to target and sync users where you have obtained their consent. 

To keep your audience lists in these ad platforms up-to-date and remove users who have revoked their consent, set up a Canvas to remove users from these existing audience lists using an Audience Sync step.


