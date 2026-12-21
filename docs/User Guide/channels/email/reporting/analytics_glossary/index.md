> This glossary defines metrics on the **Analytics** tab for email campaigns and Canvases. Braze doesn't offer a hosted "view this email in a browser" page—see [Can I add a "view this email in a browser" link to my emails?](https://www.braze.com/docs/user_guide/channels/email/faq#can-i-add-a-view-this-email-in-a-browser-link-to-my-emails) for a workaround. For other troubleshooting that spans multiple metrics, see [Email FAQ](https://www.braze.com/docs/user_guide/channels/email/faq).

<style>
  .calculation-line {
    color: #76848C;
    font-size: 14px;
  }
</style>

<div id='api_skmxoledvbpm' class='api_div' data-search-keywords='count'>
<h3 id="variation">Variation</h3>

<div class="api_tags" data-tags="Count" data-tags-lower="count"></div>

<!-- Pull channels like Banners that don't have a Dispatch ID-->

<!-- Unique Impressions & Unique Recipients have a dedicated section in campaign_analytics.md -->

<p><span class="calculation-line">Calculation: Count</span></p>

</div>

<div id='api_kjuifkipjuia' class='api_div' data-search-keywords='count'>
<h3 id="emailable">Emailable</h3>

<div class="api_tags" data-tags="Count" data-tags-lower="count"></div>

<!-- Pull channels like Banners that don't have a Dispatch ID-->

<!-- Unique Impressions & Unique Recipients have a dedicated section in campaign_analytics.md -->

<p><span class="calculation-line">Calculation: Count</span></p>

</div>

<div id='api_qbzhwfcsxeyp' class='api_div' data-search-keywords='percentage'>
<h3 id="audience-">Audience %</h3>

<div class="api_tags" data-tags="Percentage" data-tags-lower="percentage"></div>

<!-- Pull channels like Banners that don't have a Dispatch ID-->

<!-- Unique Impressions & Unique Recipients have a dedicated section in campaign_analytics.md -->

<p><span class="calculation-line">Calculation: (Number of Recipients in Variant) / (Unique Recipients)</span></p>

</div>

<div id='api_dawrgnnlyktx' class='api_div' data-search-keywords='count'>
<h3 id="unique-recipients">Unique Recipients</h3>

<div class="api_tags" data-tags="Count" data-tags-lower="count"></div>

<!-- Pull channels like Banners that don't have a Dispatch ID-->

<!-- Unique Impressions & Unique Recipients have a dedicated section in campaign_analytics.md -->

<p>This number is received from Braze.</p>

<p><span class="calculation-line">Calculation: Count</span></p>

</div>

<div id='api_qotwbcgusswq' class='api_div' data-search-keywords='count'>
<h3 id="sends">Sends</h3>

<div class="api_tags" data-tags="Count" data-tags-lower="count"></div>

<!-- Pull channels like Banners that don't have a Dispatch ID-->

<!-- Unique Impressions & Unique Recipients have a dedicated section in campaign_analytics.md -->

<p>This metric is provided by Braze.</p>

<p><span class="calculation-line">Calculation: Count</span></p>

</div>

<div id='api_fayhtgyudkoc' class='api_div' data-search-keywords='count'>
<h3 id="messages-sent">Messages Sent</h3>

<div class="api_tags" data-tags="Count" data-tags-lower="count"></div>

<!-- Pull channels like Banners that don't have a Dispatch ID-->

<!-- Unique Impressions & Unique Recipients have a dedicated section in campaign_analytics.md -->

<p>This metric is provided by Braze.</p>

<p><span class="calculation-line">Calculation: Count</span></p>

</div>

<div id='api_geduxncrbvgr' class='api_div' data-search-keywords='count'>
<h3 id="deliveries">Deliveries</h3>

<div class="api_tags" data-tags="Count" data-tags-lower="count"></div>

<!-- Pull channels like Banners that don't have a Dispatch ID-->

<!-- Unique Impressions & Unique Recipients have a dedicated section in campaign_analytics.md -->

<p>For emails, <em>Deliveries</em> is the total number of messages (<em>Sends</em>) that the receiving mail server accepted.</p>

<p><span class="calculation-line">Calculation: (Sends) - (Bounces) </span></p>

<p><strong>Note:</strong></p>

<p>For user-level <strong>received</strong> state and related logic (such as frequency capping), Braze generally marks a user when the send is processed and handed off for delivery—not when the email service provider (ESP) confirms final delivery to the inbox. That avoids timing gaps between ESP confirmation and in-product rules. It may differ from ESP- or third-party delivery reports.</p>

<p><strong>Important:</strong></p>

<p><em>Deliveries</em> and <em>Bounces</em> in campaign and Canvas analytics do not account for every send while messages are still pending ESP retry, or when a send soft bounces and never delivers. <em>Deliveries</em> can rise during the retry window as deferred messages succeed. <em>Sends</em> for a one-time send stay fixed after the send completes. For how that gap works and how to investigate pending recipients, see <a href="#why-deliveries-can-be-much-lower-than-sends">Why <em>Deliveries</em> can be much lower than <em>Sends</em></a>.</p>

</div>

<div id='api_vleqcznpibtz' class='api_div' data-search-keywords='percentage'>
<h3 id="deliveries-">Deliveries %</h3>

<div class="api_tags" data-tags="Percentage" data-tags-lower="percentage"></div>

<!-- Pull channels like Banners that don't have a Dispatch ID-->

<!-- Unique Impressions & Unique Recipients have a dedicated section in campaign_analytics.md -->

<p><span class="calculation-line">Calculation: (Sends - Bounces) / (Sends) </span></p>

</div>

<div id='api_cluclzyjjulw' class='api_div' data-search-keywords='count, percentage'>
<h3 id="bounces">Bounces</h3>

<div class="api_tags" data-tags="Count, Percentage" data-tags-lower="count, percentage"></div>

<!-- Pull channels like Banners that don't have a Dispatch ID-->

<!-- Unique Impressions & Unique Recipients have a dedicated section in campaign_analytics.md -->

<p>For email, <em>Bounce %</em> or <em>Bounce Rate</em> is the percentage of messages that were unsuccessfully sent or designated as “returned” or “not received” from send services used or not received by the intended emailable users.</p>

<p>An email bounce for customers using SendGrid consists of hard bounces, spam (<code class="language-plaintext highlighter-rouge">spam_report_drops</code>), and emails sent to invalid addresses (<code class="language-plaintext highlighter-rouge">invalid_emails</code>).</p>

<p><strong>Note:</strong></p>

<p>In <a href="/docs/user_guide/data/distribution/braze_currents">Braze Currents</a>, temporary ESP deferrals are often represented as soft bounces. Deliverability tools (for example, native SendGrid reporting or Looker models) may use deferrals for the same situation. Deferrals are usually temporary, and mail is often delivered after retries. After extended retries (up to 72 hours for SendGrid and SparkPost, or up to 14 hours for Amazon SES), a message may be treated as undeliverable depending on your ESP. Currents email events are append-only—a logged soft bounce is not removed later if the message eventually delivers.</p>

<span class="calculation-line">
    Calculation:
    <ul>
        <li><b><i>Bounces</i>:</b> Count</li>
        <li><b><i>Bounce %</i> or <i>Bounce Rate %</i>:</b> (Bounces) / (Sends)</li>
    </ul>
</span>

</div>

<div id='api_eanrblloqhre' class='api_div' data-search-keywords='count'>
<h3 id="hard-bounce">Hard Bounce</h3>

<div class="api_tags" data-tags="Count" data-tags-lower="count"></div>

<!-- Pull channels like Banners that don't have a Dispatch ID-->

<!-- Unique Impressions & Unique Recipients have a dedicated section in campaign_analytics.md -->

<p>When an email hard bounces or is marked as spam, Braze marks the email address as invalid but does not update the user’s <a href="/docs/user_guide/channels/email/subscriptions">subscription status</a>. Braze stops any future sends to that email address. To remove an email address from your hard bounce list, use the <a href="/docs/api/endpoints/email/post_remove_hard_bounces">Remove hard bounced emails endpoint</a>.</p>

<p><span class="calculation-line">Calculation: Count </span></p>

</div>

<div id='api_nzcmovvtjews' class='api_div' data-search-keywords='count'>
<h3 id="soft-bounce">Soft Bounce</h3>

<div class="api_tags" data-tags="Count" data-tags-lower="count"></div>

<!-- Pull channels like Banners that don't have a Dispatch ID-->

<!-- Unique Impressions & Unique Recipients have a dedicated section in campaign_analytics.md -->

<p>When an email soft bounces or is deferred, your ESP retries delivery. SendGrid and SparkPost retry for up to 72 hours; Amazon SES retries for up to 14 hours. The number of retry attempts varies by receiving mailbox provider.</p>

<p><em>Soft Bounces</em> and <em>Deferrals</em> are not separate columns in campaign or Canvas analytics. After the retry window, if the message never delivers, Braze logs one soft bounce event per attempted campaign send (for Currents and related tools). Before February 25, 2025, retries could produce multiple soft bounce events for one campaign send.</p>

<p>To investigate soft bounces and the gap between <em>Sends</em> and <em>Deliveries</em>:</p>

<ul>
  <li>Review bounce and deferral reasons in the <a href="/docs/user_guide/administer/global/workspace_settings/logs_and_alerts/message_activity_log">Message Activity Log</a></li>
  <li>Exclude recently soft-bounced addresses with the <a href="/docs/user_guide/audience/segments/segmentation_filters#soft-bounced">Soft Bounced segment filter</a></li>
  <li>Use Currents or Snowflake deferral and soft bounce events for user-level analysis</li>
</ul>

<p>Approximate in-flight or unresolved soft bounces with:</p>

<p><span class="calculation-line"><em>Sends</em> − (<em>Deliveries</em> + <em>Hard Bounces</em>) ≈ soft bounces still pending or never delivered</span></p>

<p>For a fuller walkthrough, see <a href="#why-deliveries-can-be-much-lower-than-sends">Why <em>Deliveries</em> can be much lower than <em>Sends</em></a> and <a href="/docs/user_guide/channels/email/reporting#deliveries-and-bounces">Email reporting</a>.</p>

<p><span class="calculation-line">Calculation: Count </span></p>

</div>

<div id='api_vniegsdsitnn' class='api_div' data-search-keywords='count, percentage'>
<h3 id="spam">Spam</h3>

<div class="api_tags" data-tags="Count, Percentage" data-tags-lower="count, percentage"></div>

<!-- Pull channels like Banners that don't have a Dispatch ID-->

<!-- Unique Impressions & Unique Recipients have a dedicated section in campaign_analytics.md -->

<span class="calculation-line">
    Calculation:
    <ul>
        <li><b><i>Spam</i>:</b> Count</li>
        <li><b><i>Spam %</i> or <i>Spam Rate %</i>:</b> (Marked as Spam) / (Sends)</li>
    </ul>
</span>

</div>

<div id='api_ozqmckhqistj' class='api_div' data-search-keywords='count, percentage'>
<h3 id="unique-opens">Unique Opens</h3>

<div class="api_tags" data-tags="Count, Percentage" data-tags-lower="count, percentage"></div>

<!-- Pull channels like Banners that don't have a Dispatch ID-->

<!-- Unique Impressions & Unique Recipients have a dedicated section in campaign_analytics.md -->

<p>For email, this is tracked over a seven-day period. This means a single user who opens the same email again after seven days counts as a new unique open. As a result, dashboard unique open counts may be higher than a simple <code class="language-plaintext highlighter-rouge">DISTINCT user_id</code> query on Currents data. To match dashboard counts from Currents, filter for events where <code class="language-plaintext highlighter-rouge">is_unique</code> is <code class="language-plaintext highlighter-rouge">true</code>.</p>

<span class="calculation-line">
    Calculation:
    <ul>
        <li><b><i>Unique Opens</i>:</b> Count</li>
        <li><b><i>Unique Opens %</i> or <i>Unique Open Rate</i>:</b> (Unique Opens) / (Deliveries)</li>
    </ul>
</span>

</div>

<div id='api_zqbbhbhqvmna' class='api_div' data-search-keywords='count, percentage'>
<h3 id="unique-clicks">Unique Clicks</h3>

<div class="api_tags" data-tags="Count, Percentage" data-tags-lower="count, percentage"></div>

<!-- Pull channels like Banners that don't have a Dispatch ID-->

<!-- Unique Impressions & Unique Recipients have a dedicated section in campaign_analytics.md -->

<p>This is tracked over a seven-day period for email and measured per <a href="/docs/user_guide/messaging/messaging_fundamentals/dispatch_id">dispatch_id</a> (a single send attempt). This includes clicks on Braze-provided unsubscribe links. Tracked custom unsubscribe URLs also count toward <em>Unique Clicks</em> when a user selects the link. After seven days, another unique click counts for the same user if they click again. Dashboard email engagement metrics, including <em>Unique Clicks</em>, are calculated in Braze and are not reconciled from ESP aggregate reports. To match dashboard counts from Currents, filter for events where <code class="language-plaintext highlighter-rouge">is_unique</code> is <code class="language-plaintext highlighter-rouge">true</code>.</p>

<span class="calculation-line">
    Calculation:
    <ul>
        <li><b><i>Unique Clicks</i>:</b> Count</li>
        <li><b><i>Unique Clicks %</i> or <i>Click Rate</i>:</b> (Unique Clicks) / (Deliveries)</li>
    </ul>
</span>

<h4 id="unexpected-links-on-the-email-heatmap">Unexpected links on the email heatmap</h4>

<p>When the <a href="/docs/user_guide/channels/email/reporting">email heatmap</a> shows links you do not expect, inspect the message HTML for <a href="/docs/user_guide/channels/email/drag_and_drop/dnd_editor_blocks">content blocks</a> or spacing between words that create tracked URLs. Use the <strong>Link Table by Total Clicks</strong> on the heatmap view to identify URLs that do not match visible copy.</p>

<p>Braze does not expand Liquid tags in the message preview, so the heatmap renderer cannot match the clicked link in the preview. This is expected behavior. The heatmap renderer attempts to match clicked URLs with those in the message. When the URL is significantly different, such as when the entire URL is passed in as an event property, the heatmap cannot identify it.</p>

</div>

<div id='api_rfapicchuybn' class='api_div' data-search-keywords='count, percentage total clicks is the total number of times users clicked links in the delivered email, including multiple clicks by the same user. this includes clicks on braze unsubscribe links and tracked custom unsubscribe urls.'>
<h3 id="total-clicks">Total Clicks</h3>

<div class="api_tags" data-tags="Count, Percentage" data-tags-lower="count, percentage"></div>

<p><i>Total Clicks</i> is the total number of times users clicked links in the delivered email, including multiple clicks by the same user. This includes clicks on Braze unsubscribe links and tracked custom unsubscribe URLs.</p>

<p>When <em>Total Clicks</em> is much higher than <em>Unique Clicks</em>, security tools or mailbox providers scan links without users opening the message. Compare <em>Unique Clicks</em> when you evaluate engagement internally.</p>

</div>

<div id='api_nlmyziexxyzd' class='api_div' data-search-keywords='count, percentage unsubscribes reflect the standard unsubscribe link for braze. custom unsubscribe pages won’t increment this metric unless you update users using the api. subscription group timeseries still reflects api-driven changes.'>
<h3 id="unsubscribers-or-unsub">Unsubscribers or Unsub</h3>

<div class="api_tags" data-tags="Count, Percentage" data-tags-lower="count, percentage"></div>

<p><em>Unsubscribes</em> reflect the standard unsubscribe link for Braze. Custom unsubscribe pages won’t increment this metric unless you update users using the API. <strong>Subscription Group Timeseries</strong> still reflects API-driven changes.</p>

<!-- Pull channels like Banners that don't have a Dispatch ID-->

<!-- Unique Impressions & Unique Recipients have a dedicated section in campaign_analytics.md -->

<span class="calculation-line">
    Calculation:
    <ul>
        <li><b><i>Unsubscribers</i> or <i>Unsub</i>:</b> Count</li>
        <li><b><i>Unsubscribers %</i> or <i>Unsub Rate</i>:</b> (Unsubscribes) / (Deliveries)</li>
    </ul>
</span>

<h4 id="why-unsubscribes-and-unsubscribe-link-clicks-can-differ">Why <em>Unsubscribes</em> and unsubscribe-link clicks can differ</h4>

<p>On the <strong>Analytics</strong> page for an email campaign or Canvas, compare the <em>Unsubscribes</em> count to clicks on the Braze unsubscribe URL in the per-link breakdown when you expand <strong>Total Clicks</strong> or <strong>Unique Clicks</strong>. The two often match but can differ:</p>

<ul>
  <li><strong>More <em>Unsubscribes</em> than clicks on the body unsubscribe URL:</strong> <a href="/docs/user_guide/administer/global/workspace_settings/email_preferences#list-unsubscribe">List-unsubscribe</a> is an additional unsubscribe path in the email header (not the link in your message body). When a user unsubscribes that way, it counts toward <em>Unsubscribes</em> but does not count as a click on the tracked unsubscribe URL in the body.</li>
  <li><strong>More clicks on the body unsubscribe URL than <em>Unsubscribes</em>:</strong> A user may select that link more than once. If they unsubscribe, resubscribe, and unsubscribe again, email analytics can record multiple clicks (for example, two) in the click breakdown.</li>
</ul>

<p>For more information, see <a href="/docs/user_guide/channels/email/faq#why-am-i-seeing-a-different-number-of-unsubscribes-than-clicks-on-my-unsubscribe-link">Why am I seeing a different number of unsubscribes than clicks on my unsubscribe link?</a>.</p>

</div>

<div id='api_wqitqxmbecam' class='api_div' data-search-keywords='count'>
<h3 id="revenue">Revenue</h3>

<div class="api_tags" data-tags="Count" data-tags-lower="count"></div>

<!-- Pull channels like Banners that don't have a Dispatch ID-->

<!-- Unique Impressions & Unique Recipients have a dedicated section in campaign_analytics.md -->

<p><span class="calculation-line">Calculation: Count </span></p>

</div>

<div id='api_njhpqzusffzx' class='api_div' data-search-keywords='count, percentage'>
<h3 id="primary-conversions-a-or-primary-conversion-event">Primary Conversions (A) or Primary Conversion Event</h3>

<div class="api_tags" data-tags="Count, Percentage" data-tags-lower="count, percentage"></div>

<!-- Pull channels like Banners that don't have a Dispatch ID-->

<!-- Unique Impressions & Unique Recipients have a dedicated section in campaign_analytics.md -->

<p>For email, push, and webhooks, we start tracking conversions after the initial send.</p>

<span class="calculation-line">
    Calculation:
    <ul>
        <li><b><i>Primary Conversions (A)</i> or <i>Primary Conversion Event</i>:</b> Count</li>
        <li><b><i>Primary Conversions (A) %</i> or <i>Primary Conversion Event Rate</i>:</b> (Primary Conversions) / (Unique Recipients)</li>
    </ul>
</span>

</div>

<div id='api_hqgbrrbmqahy' class='api_div' data-search-keywords='count'>
<h3 id="confidence">Confidence</h3>

<div class="api_tags" data-tags="Count" data-tags-lower="count"></div>

<!-- Pull channels like Banners that don't have a Dispatch ID-->

<!-- Unique Impressions & Unique Recipients have a dedicated section in campaign_analytics.md -->

</div>

<div id='api_ufblrjltqytk' class='api_div' data-search-keywords=''>
<h3 id="machine-opens">Machine Opens</h3>

<!-- Pull channels like Banners that don't have a Dispatch ID-->

<!-- Unique Impressions & Unique Recipients have a dedicated section in campaign_analytics.md -->

<p>This metric is tracked starting November 11, 2021 for SendGrid and December 2, 2021 for SparkPost.</p>

<p>On a campaign <strong>Analytics</strong> performance table, <em>Machine Opens</em> is not a top-level column. Expand <strong>Total Opens</strong> (or <strong>AMP Opens</strong>) for a variation to see the <em>Machine Opens</em> and <em>Other Opens</em> breakdown. You can also select <em>Machine Opens</em> in <a href="/docs/user_guide/analytics/reports/report_builder">Report Builder</a> and on the Email channel analytics dashboard. Currents email open events include a machine-open flag when the ESP provides one.</p>

<p><em>Unique Opens</em> includes machine opens. The unique open rate tooltip in the dashboard states that unique open rate includes machine opens (<em>Unique Opens</em> ÷ <em>Deliveries</em>).</p>

<p><span class="calculation-line">Calculation: Count </span></p>

</div>

<div id='api_egfkljwrygxe' class='api_div' data-search-keywords='count'>
<h3 id="other-opens">Other Opens</h3>

<div class="api_tags" data-tags="Count" data-tags-lower="count"></div>

<!-- Pull channels like Banners that don't have a Dispatch ID-->

<!-- Unique Impressions & Unique Recipients have a dedicated section in campaign_analytics.md -->

<p>Note that a user can also open an email (such as the open counts toward <i>Other Opens</i>) before a <i>Machine Opens</i> count is logged. If a user opens an email once (or more) after a machine open event from a non-Apple Mail inbox, then the amount of times that the user opens the email is calculated toward <i>Other Opens</i> and only once toward <i>Unique Opens</i>.</p>

<p><span class="calculation-line">Calculation: Count </span></p>

</div>

<div id='api_tlwmdmbjjdyz' class='api_div' data-search-keywords='count, percentage'>
<h3 id="estimated-real-opens">Estimated Real Opens</h3>

<div class="api_tags" data-tags="Count, Percentage" data-tags-lower="count, percentage"></div>

<!-- Pull channels like Banners that don't have a Dispatch ID-->

<!-- Unique Impressions & Unique Recipients have a dedicated section in campaign_analytics.md -->

<p>In the dashboard this appears as <strong>Est. Real Open Rate</strong>. It is not <em>Unique Opens</em> minus <em>Machine Opens</em>. ESP machine-open labels can mark real human opens as machine opens, so excluding machine opens underestimates real engagement. Braze uses click data from the campaign in a proprietary model to estimate what the unique open rate would be if machine opens (including Apple Mail Privacy Protection) did not exist. The dashboard describes this estimate as more accurate than excluding <em>Machine Opens</em> alone.</p>

<p>Braze recalculates the estimate as new open and click data arrives. After an evaluation, Braze may reevaluate once after at least 72 hours even if send volume is unchanged; further reevaluations need increased send volume. The value typically stabilizes a few days after send.</p>

<p><em>Est. Real Open Rate</em> is available for email campaigns that meet volume and click thresholds. Braze initially evaluates up to 10,000 delivered emails per variation, and each variation also needs enough qualifying clicks from recipients with <em>Machine Opens</em> and recipients without <em>Machine Opens</em>. If those conditions are not met, the column shows <code class="language-plaintext highlighter-rouge">--</code>. This metric is not available for Canvas analytics and is not reported in Currents events. It is only retroactively calculated for active campaigns launched before November 14, 2023. For more detail, see <a href="/docs/user_guide/channels/email/reporting#estimated-real-open-rate">Estimated real open rate</a>.</p>

</div>

<div id='api_rneurafmowdj' class='api_div' data-search-keywords='percentage'>
<h3 id="click-to-open-rate">Click-to-Open Rate</h3>

<div class="api_tags" data-tags="Percentage" data-tags-lower="percentage"></div>

<!-- Pull channels like Banners that don't have a Dispatch ID-->

<!-- Unique Impressions & Unique Recipients have a dedicated section in campaign_analytics.md -->

<p><span class="calculation-line">Calculation: (Unique Clicks) / (Unique Opens) (for Email)</span></p>

<h4 id="message-open-likelihood-scores-segmentation">Message Open Likelihood scores (segmentation)</h4>

<p>The <a href="/docs/user_guide/audience/segments/segmentation_filters#message-open-likelihood"><code class="language-plaintext highlighter-rouge">Message Open Likelihood</code></a> segment filter scores how likely a user is to open email on a scale of 0–100%. Users without enough send or open history for the channel appear as blank. For email, machine opens are excluded from the calculation, which uses recent message history on that channel (see <a href="/docs/user_guide/brazeai/intelligence_suite/intelligent_channel#individual-channels">Message Open Likelihood filter for individual channels</a>).</p>

</div>

## Email reporting troubleshooting and FAQs

### Why *Deliveries* can be much lower than *Sends*

When *Deliveries* is much lower than *Sends* and *Bounces* (or hard bounces) don't close the gap, messages are often still pending ESP retry, or they soft bounced and never delivered.

| What you see | What it usually means |
| --- | --- |
| Gap between *Sends* and (*Deliveries* + *Hard Bounces*) during the first hours or days after send | Soft bounces or deferrals still being retried. *Deliveries* can rise as retries succeed. |
| Gap remains after the retry window (up to 72 hours for SendGrid and SparkPost; up to 14 hours for Amazon SES) | Those sends soft bounced and were never delivered. Campaign analytics do not count them as *Deliveries* or *Bounces*, so *Deliveries %*, *Bounce %*, and *Spam Rate %* may not sum to 100% of *Sends*. |
| Low *Deliveries* after retries finish, especially on large sends | Mailbox providers may defer, throttle, or soft bounce mail when volume spikes relative to your sender reputation. Check the Message Activity Log for messages such as `Email was deferred due to the following reason(s): [IPs were throttled by recipient server]`. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Why Deliveries can be much lower than Sends" }

How to find pending or undelivered recipients:

1. Use the [Message Activity Log](https://www.braze.com/docs/user_guide/administer/global/workspace_settings/logs_and_alerts/message_activity_log) to review soft bounce and deferral reasons for the campaign or Canvas step.
2. Use the [Soft Bounced segment filter](https://www.braze.com/docs/user_guide/audience/segments/segmentation_filters#soft-bounced) to find users who recently soft bounced.
3. Export or query Currents soft bounce and deferral events for user-level detail. Currents email events are append-only—a logged soft bounce is not removed later if the message eventually delivers.

Approximate unresolved soft bounces with *Sends* − (*Deliveries* + *Hard Bounces*). Wait until the ESP retry window finishes before judging final delivery performance. For pacing large sends, see [delivery speed rate limiting](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/rate_limiting#delivery-speed-rate-limiting). For more scenarios, see [Email reporting](https://www.braze.com/docs/user_guide/channels/email/reporting#deliveries-and-bounces).

**Note:**


*Deferrals* differ from *Soft Bounces*. A deferral is a temporary rejection while the ESP is still retrying. If no email is successfully delivered during the retry period, Braze sends one soft bounce event per attempted campaign send. *Deferrals* are available in Currents and Braze Snowflake features (such as Query Builder), not as a campaign or Canvas analytics column.



### Unsubscribe links and Unique Clicks

When a recipient clicks an unsubscribe link, Braze counts it as a click because the action uses a URL. This applies to Braze-provided unsubscribe links and custom unsubscribe links in your message body. Those clicks contribute to *Unique Clicks* and *Total Clicks* alongside other link clicks. For metric definitions, see [Unique Clicks](#unique-clicks) and [Why am I seeing a different number of unsubscribes than clicks on my unsubscribe link?](https://www.braze.com/docs/user_guide/channels/email/faq#why-am-i-seeing-a-different-number-of-unsubscribes-than-clicks-on-my-unsubscribe-link).

### View in browser

Braze does not automatically generate a web-hosted version of your email. To add a "view in browser" link, host the email content on an external landing page or a [Braze landing page](https://www.braze.com/docs/user_guide/messaging/landing_pages), then link to it using the email editor **Link** tool. For more information, see [Can I add a "view this email in a browser" link to my emails?](https://www.braze.com/docs/user_guide/channels/email/faq#can-i-add-a-view-this-email-in-a-browser-link-to-my-emails).

### Custom unsubscribe page updates

Changes to your [custom unsubscribe page](https://www.braze.com/docs/user_guide/administer/global/workspace_settings/email_preferences) appear within a few minutes. Live sends use a short-lived cache of the page that's refreshed when you save changes.

### Over-quota and full mailbox bounces

An over-quota or mailbox-full bounce means the recipient's mailbox cannot accept new mail. You may see these addresses among new sign-ups with invalid or risky addresses, or among long-inactive profiles whose inboxes filled while they were dormant.

Review bounce rates by segment and source, remove or sunset addresses that repeatedly hard-bounce, and use confirmed or double opt-in for new subscribers. For list hygiene practices, see [Deliverability pitfalls and spam traps](https://www.braze.com/docs/user_guide/channels/email/email_setup/deliverability_pitfalls_and_spam_traps) and [Email reporting](https://www.braze.com/docs/user_guide/channels/email/reporting#email-troubleshooting).

### 550 5.7.1 unsolicited mail

A `550 5.7.1` response such as "Our system has detected that this message is likely unsolicited mail" often comes from strict mailbox providers (for example, Gmail) when reputation or engagement signals look poor. Common contributors include spam complaints, low engagement, purchased or rented lists, and sudden volume spikes.

Focus on consent-based list growth, sunset inactive subscribers, and monitor complaint and bounce rates. For more information, see [Deliverability pitfalls and spam traps](https://www.braze.com/docs/user_guide/channels/email/email_setup/deliverability_pitfalls_and_spam_traps).

### Good email deliverability rates

**Delivery** is whether the receiving server accepts your message; you can measure it with metrics such as *Deliveries* and bounce rate. **Deliverability** (inbox placement) depends on provider filtering and isn't shown as a single Braze metric.

As a general guide, aim for delivery near 99% with hard bounces under about 1%, and watch opens and clicks for engagement trends. Exact targets vary by industry and sending pattern. For practices that support reputation, see [Improve email deliverability](https://www.braze.com/docs/user_guide/channels/email/best_practices/improve_deliverability) and [Deliverability pitfalls and spam traps](https://www.braze.com/docs/user_guide/channels/email/email_setup/deliverability_pitfalls_and_spam_traps).

### "Campaign is already in delay window, so not enqueueing another"

In message activity or diagnostic logs for [action-based campaigns](https://www.braze.com/docs/user_guide/messaging/campaigns/schedule_your_campaign/triggered_delivery), this processing outcome means Braze blocked a duplicate send while an earlier trigger for the same user is still within the campaign's delivery window. A debounce lock prevents multiple enqueues for the same trigger burst.

You can see this outcome even when the campaign shows **Send immediately** if any of the following apply:

- The campaign uses an [exception event](https://www.braze.com/docs/user_guide/messaging/canvas/create_a_canvas/exit_criteria#exception-events) or a send-time delay that affects timing.
- Users have a [re-eligibility](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/re_eligibility) period, so they can't receive the message again until that window passes.
- Another campaign or Canvas message step with higher priority consumed the send slot when triggers overlap.

If a user should have received the message but did not, check earlier outcomes for the same trigger (for example, email bounce or not enabled for the channel). Another message in the same workflow may have prevented this send.

### How does Braze calculate unique clicks for email?

Braze counts *Unique Clicks* over a seven-day window per recipient per [`dispatch_id`](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/dispatch_id). For the full definition, formulas, unsubscribe-link behavior, and Currents alignment, see [Unique Clicks](#unique-clicks).

