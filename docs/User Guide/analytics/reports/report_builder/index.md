# Report Builder

> This page covers how to use Report Builder to create and view granular reports using Braze data, and how to add reports to dashboards.

The following video provides an overview of how to create and customize reports in Report Builder.

<iframe width="560" height="315" src="https://www.youtube.com/embed/" title="Video" frameborder="0" allow="autoplay; encrypted-media" allowfullscreen class="media_embed "></iframe>



## Prerequisites

To use Report Builder, you need these [permissions](https://www.braze.com/docs/user_guide/administer/global/user_management/permissions) at the workspace level:

| Permission | What it allows |
| --- | --- |
| "View Dashboard Reports" | Open Report Builder, view reports, and run reports |
| "Edit Dashboard Reports" | Create, edit, and clone reports |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Report Builder permissions" }

## Using a report template

1. Go to **Analytics** > **Report Builder (New)**.
2. Select the **More options** arrow next to the **Create New Report** button, and then select **Use a report template**.<br><br>!["Create New Report" button dropdown with options to create a custom report or use a template.](https://www.braze.com/docs/assets/img/report_builder_2/create_new_report.png?5ee2abd3a6b91363bcf1efbbf7ebe3f2){: style="max-width:40%;"}<br><br>
3. Select one of the report templates from the Braze template library.
    - Use the **Row items** and **Tags** dropdown to find relevant reports to your use cases.<br><br>!["Braze report templates" window with list of Braze templates to select from.](https://www.braze.com/docs/assets/img/report_builder_2/report_templates.png?1f43536b2501538f9fbbe02078677200){: style="max-width:90%;"}<br><br>
4. Follow step 3 and onward in [Creating a report](#creating-a-report) to further customize the report to fit your use case.

## Creating a report

1. Go to **Analytics** > **Report Builder (New)**.
2. Select **Create New Report**.
3. In the **Rows** dropdown, select what you'd like to report on:
    - Campaigns
    - Canvases
    - Campaigns and Canvases
    - Channels
    - Tags
    - [Countries (Shopify Markets)](#countries-shopify-markets)
    - Segments
      -    For how to use **Segments** in rows or as a drilldown, see [Segment reporting](https://www.braze.com/docs/user_guide/analytics/reports/report_builder/segment_reporting).  

   Your **Rows** selection impacts [the metrics that you can view](#metrics-availability). For example, you can view multivariate metrics only if you report on **Canvases**, or **Campaigns** with a **Variant** drilldown. You can't view those metrics when reporting on **Campaigns and Canvases**, even if those campaigns and Canvases have multivariate tests. 
   
![The "Rows and columns" section with fields to select the rows and groupings for your report.](https://www.braze.com/docs/assets/img/report_builder_2/rows_and_columns.png?a0b845ae75023002f259cf475f08fd34){: style="width:90%;"}

{: start="4"}
4. (Optional) Select **Add drilldown** to break down your data into more granular views:
    - Channels
    - Date
        - Use this to split your data into smaller time ranges. For example, if you're interested in how your campaigns performed by day, select the following configuration:
            - **Rows**: Campaigns
            - **Grouping:** Date
            - **Interval:** Days
    - Variants
    - Campaigns and Canvases
    - [Countries (Shopify Markets)](#countries-shopify-markets)
        - Available when **Rows** is **Campaigns**, **Canvases**, or **Campaigns and Canvases**.
    - Segment

**Tip:**


Try out different configurations of drilldown options to explore the [many ways you can break down your data](#metrics-availability). 



{: start="5"}
5. In the **Columns** section, select **Customize Metrics**.

![The "Customize Metrics" section with options to select multiple metrics.](https://www.braze.com/docs/assets/img/report_builder_2/customize_metrics.png?39e977fd2d553f4ca23b6c99765e39b7){: style="width:90%;"}

{: start="6"}
6. Browse metrics by category and select the corresponding checkbox to add a metric to your report.
    - Under **General**, select **Tags** to include the tags applied to each campaign or Canvas in your report rows.
    - Reorder the metrics and columns by dragging the dotted icon up or down. 
7. In **Report content**, configure the date range for which you’d like to include data in your report.
8. Then, depending on your selections in step 3, choose to manually or automatically add campaigns, Canvases, or both to your report.
    - **Add manually:** Choose each campaign or Canvas to include in the report by using the filters for **Last Sent** dates and tags or channels, or searching the campaign or Canvas name.<br><br>![The "Manually add campaigns and canvases" section with a list of campaigns to select.](https://www.braze.com/docs/assets/img/report_builder_2/manually_add.png?9ed99ae9f1068c415e6ea2900cef808c){: style="width:90%;"}<br><br>
    - **Add automatically:** Set rules for which campaigns or Canvases to include in the report. You're only required to select one field on this page.
        - Note that as additional campaigns or Canvases satisfy the conditions you set on this screen, they are automatically added to future runs of your report.
        - Banners isn't an option in the **Channel** dropdown, so you can't use channel rules to automatically add Banner campaigns or Canvases. You can still include Banner KPIs in your report metrics.<br><br>![The "Automatically add campaigns and canvases" section with fields to set rules for which campaigns and Canvases should be added to the report.](https://www.braze.com/docs/assets/img/report_builder_2/automatically_add.png?181a52d19a6ed3f988c67b008b6e7869){: style="width:90%;"}<br><br>
9. Run the report by selecting **Save & Run**.

**Note:**


The report may take up to a few minutes to run, depending on the date range and number of campaigns or Canvases you selected in the configuration stage.



## Supported channels

Report Builder includes metrics for these Braze messaging channels:

- Email
- Push (combined or by platform)
- In-app messages
- Content Cards
- SMS, MMS, and RCS
- WhatsApp
- Webhooks
- Banner
- Feature Flag Experiment

### SMS, MMS, and RCS considerations

For SMS, MMS, and RCS, you can report on RCS metrics alongside SMS—including sends, deliveries, rejections, clicks, and related rates.

| Detail | In Report Builder |
| --- | --- |
| Click metrics | Count short-link redirects for SMS, MMS, and RCS. For Card RCS messages, clicks also include card button and suggestion interactions, which aren't short-link click events. For more information, see [RCS Card message reporting](https://www.braze.com/docs/user_guide/channels/sms_mms_and_rcs/reporting#rcs-card-message-reporting). |
| SMS fallback | For how RCS and SMS fallback appear in reporting, see [RCS and SMS fallback metrics](https://www.braze.com/docs/user_guide/channels/sms_mms_and_rcs/reporting#rcs-and-sms-fallback-metrics). |
{: .reset-td-br-1 .reset-td-br-2 aria-label="SMS, MMS, and RCS metrics in Report Builder" }

LINE isn't available in Report Builder (as a channel filter, row, or metric set). For LINE performance, use [LINE reporting](https://www.braze.com/docs/user_guide/channels/line/reporting) on the campaign or Canvas analytics page.

## Metrics availability

Your selection for **Rows** and **Drilldown** affects which metrics you can select. Metrics that aren't available for your configuration appear disabled in **Customize Metrics** rather than returning blank values after you run the report.

**Tip:**


If you want to report on Canvas variants or steps, select **Canvases** for rows and either leave the field empty or select **Date** as the drilldown. After running the report, a **Canvas View** dropdown appears on the results page to view metrics for the Canvas only, or group metrics by variant, step, or message.

When editing your report, the preview table shows a maximum of 50 rows. Run the report to view all rows on the results page with pagination (100 rows per page) or export the full dataset as a CSV.

![The opened "Canvas View" dropdown.](https://www.braze.com/docs/assets/img/report_builder_2/canvas_view_dropdown.png?ac6ed27e6aa75a07b508c2e2063bab66){: style="width:40%;"}



| Metric | Description |
| --- | --- |
| Conversion metrics | Available for Campaigns, Canvases, Campaigns and Canvases. Unavailable with **Channels** drilldown. For segment-dimensioned reports, conversion counts and conversion event names are available only when a campaign or Canvas dimension appears with **Segments**—see [Segment reporting metrics](https://www.braze.com/docs/user_guide/analytics/reports/report_builder/segment_reporting#metrics-availability). |
| Conversion confidence and percent change from control | Available when you drill down by **Variant**, or when **Rows** is **Canvases** with no drilldown or a **Date** drilldown. These multivariate metrics stay disabled for other row and drilldown combinations, including segment-only reports. |
| Entries | Available for Campaigns, Canvases, Campaigns and Canvases, Tags. |
| Last Sent Date | Available for Campaigns, Canvases, Campaigns and Canvases. Only displays for scheduled campaigns—does not populate for action-based or API-triggered campaigns. |
| Tags | Available for Campaigns, Canvases, Campaigns and Canvases. Lists the tags applied to each campaign or Canvas. When a message has multiple tags, they appear as a semicolon-separated list. |
| Sends | Available for each relevant channel. |
| Messages Sent | Available for Campaigns, Canvases, Campaigns and Canvases, Tags. |
| Soft bounces and soft bounce rate | Available when **Segments** is in **Rows** or as a drilldown. |
| Click-to-open rate | Available as an email metric for supported row and drilldown combinations (including segment-dimensioned reports). If the value is zero, there may be no clicks or opens in the **Show data for** range. |
| Subject line | Available for email Campaigns with **Variant** drilldown, Canvases, and Canvases with **Variant** drilldown. |
| Total Revenue | Available for Campaigns, Canvases, Campaigns and Canvases, Tags. Unavailable with **Channels** drilldown. Unavailable when **Countries (Shopify Markets)** is the row or a drilldown. |
| Unique Impressions | Available for Campaigns, Canvases, Campaigns and Canvases, Tags. |
| Unique Recipients | Available for Campaigns, Canvases, Campaigns and Canvases, Tags. Unavailable with **Channels** drilldown. |
| Revenue (Shopify Markets) | Available when **Countries (Shopify Markets)** is the row or a drilldown. Country-level revenue from Shopify order events, shown in the order’s presentment currency. Matches **Total revenue** on the campaign or Canvas **Performance by country** table. |
| Purchases (Shopify Markets) | Available when **Countries (Shopify Markets)** is the row or a drilldown. Country-level purchases from Shopify order events. Matches **Total Purchases** on the campaign or Canvas **Performance by country** table. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Metrics availability" }

### Control groups and variants

To see control-group and variant performance in Report Builder, follow these steps:

1. Set **Rows** to **Campaigns** or **Canvases**.
2. Add a **Variant** drilldown (for Canvases, you can also leave drilldown empty or use **Date**, then use **Canvas View** on the results page).

Without that configuration, multivariate metrics such as conversion confidence and percent change from control stay disabled. For multi-channel campaigns, channel metrics still roll up at the campaign or Canvas level unless you add a **Channels** drilldown.

### Countries (Shopify Markets)

**Countries (Shopify Markets)** appears only in workspaces where [Shopify Markets](https://www.braze.com/docs/partners/ecommerce/shopify/shopify_markets) reporting is enabled, which powers the **Performance by country** table on campaign and Canvas analytics. Country is taken from the Shopify order when available. If the order has no country, Braze uses the user profile country. If neither is available, the row appears as **Default market**.

When **Countries (Shopify Markets)** is selected as the row or as a drilldown, only **Revenue (Shopify Markets)** and **Purchases (Shopify Markets)** are available. All other metrics are unavailable in the metric selector rather than returning blank values.

Country-level data comes from Shopify Markets order events:

- Each row shows a country and currency combination, matching the **Performance by country** table on campaign and Canvas analytics.
- Country-level revenue and purchase figures match that **Performance by country** table for the same campaign or Canvas. The unknown-country row is labeled **Default market** in Report Builder (the analytics table may show **Unknown**).
- Adding **Countries (Shopify Markets)** as a drilldown returns every country attributed to the selected campaign or Canvas.

When **Countries (Shopify Markets)** is the primary row, select at least one country (up to 25). Optionally drill down by **Date** or **Campaigns and Canvases**.

### Deleted message variants

Statistics for deleted message variants are not displayed when you break down your report by campaigns or Canvases. However, channel-level totals include all statistics regardless of whether the variant was deleted. For example, _Sends_ for email include all email sends, but if you break down those statistics by campaign, the numbers may be lower because sends for deleted message variants are filtered out.

In the same report, _Unique Recipients_ can be higher than _Unique Impressions_ when a message variant was deleted after send. Campaign-level _Unique Recipients_ can still include users who received the deleted variant, while _Unique Impressions_ omit stats from deleted variants in message-level aggregations.

## Date filters

Report setup uses two related date controls:

| Control | What it does |
| --- | --- |
| **Last sent** | Filters which campaigns or Canvases appear in the report. The message's last send must fall in this window. The window must be within the last 12 months. |
| **Show data for** | Sets the date range for metric values (sends, opens, clicks, revenue, and so on). Activity outside this range doesn't populate metrics, even if the campaign or Canvas is included by the **Last sent** filter. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Report Builder date filters" }

Dates use your company time zone in the dashboard. When you drill down by **Date** with a **Weeks** interval, weeks start on Sunday.

For how these controls can produce a row with zero sends, see [Report shows no sends for a campaign or Canvas](#report-shows-no-sends-for-a-campaign-or-canvas).

## Filters and unsupported options

When you build a report, these limits apply to how you filter campaigns and Canvases, group by audience, clone reports, and include channels:

- **Tags and channels:** When you add campaigns or Canvases manually or automatically, you can filter by tags or channels. Tag filters match campaigns and Canvases that have those tags applied.
- **Segments:** To filter or group by audience membership, use **Segments** in **Rows** or as a drilldown. Report Builder doesn't support filtering or grouping directly on a custom attribute—create or use a segment that includes that attribute, then report on the segment. For details, see [Segment reporting](https://www.braze.com/docs/user_guide/analytics/reports/report_builder/segment_reporting).
- **Creator and creation date:** Report Builder doesn't include who created a campaign or when it was created as metrics, filters, or drilldowns. To find that metadata, use the campaign list **Created by** filter and column, or open the campaign analytics page. For more information, see [Find a campaign's creator and creation date](https://www.braze.com/docs/user_guide/messaging/campaigns/manage_campaigns/search_campaigns#campaign-creator-and-creation-date).
- **Clone:** You can clone a report within the same workspace (**Copy of** the original name). You can't copy a Report Builder report from one workspace to another.
- **LINE and other unsupported channels:** LINE and some other channels aren't available in Report Builder. For the full list of supported channels, see [Supported channels](#supported-channels).

## Viewing a report

After running your report, you can view your results in table format on the report results page.

![A table of the report data for each campaign's metrics.](https://www.braze.com/docs/assets/img/report_builder_2/report_table.png?06010414c51ded431c6fdc1214da2c7c){: style="width:90%;"}

### Creating a report chart

At the bottom of the page you can create a chart of your data by selecting a **Chart type** and configuring the chart metrics. By default, you'll see the first metric. You can chart up to five metrics at once.

![A chart of the report data with options to configure the chart's x-axis, y-axis, chart type, and more.](https://www.braze.com/docs/assets/img/report_builder_2/visualize_table.png?99e5333ae555eca549084a68743c6ecf){: style="max-width:90%;"}

**Note:**


To create a line chart, select **Date** as a drilldown option when configuring the report. This displays trends over time.



#### Downloading a report chart

To download an image of the report chart, select the dotted icon then choose a download option.

![A menu with download options for different file formats.](https://www.braze.com/docs/assets/img/report_builder_2/download_options.png?fce614d2cbec992f957421d754fe179f){: style="max-width:70%;"}

## Sharing a report

Share a dashboard link to the report by selecting **Share** and one of these options:
- **Share a link:** Copy and share the link.
- **Send or schedule an email:** Send an email immediately or at a designated time that contains a download link that expires after one hour. Select recipients from the company users listed in the **Email Recipients** dropdown or enter any other email address. For scheduled delivery, choose a one-time send or a recurring **Send frequency** of daily, weekly, or monthly (weekly schedules require at least one day of the week). The schedule uses your company time zone.
- **Download CSV:** Download a CSV of the report.

**Note:**


The **Email Recipients** dropdown lists Braze company users only, and saves their email addresses across report schedules. External email addresses must be manually entered each time you create a new report schedule. If you frequently send reports to external recipients, such as a partner contact, consider adding them as a company user with appropriate permissions so their address appears in the dropdown.



!["Schedule an email" window with fields to choose how the report is formatted, who should receive it, and when it should send.](https://www.braze.com/docs/assets/img/report_builder_2/schedule_an_email.png?9b5ff267b21fccfa03de75c91e3904ea){: style="max-width:70%;"}

## Adding a report to a dashboard

1. Select the dotted icon at the top of the report table.
2. Select **Add to dashboard**.
3. Select whether you want to create a new dashboard or add to an existing dashboard.<br><br>![Window with options to select if you want to add the report to a new or existing dashboard.](https://www.braze.com/docs/assets/img/report_builder_2/add_to_dashboard.png?3c232fc0d40d1c600da9018bb71df7e3){: style="width:90%;"}<br><br>
4. Follow the steps in [Dashboard Builder](https://www.braze.com/docs/user_guide/analytics/dashboards/dashboard_builder) to learn more about building a dashboard.

## Team permissions {#team-permissions}

Report Builder reports don't support [team assignment](https://www.braze.com/docs/user_guide/administer/global/user_management/teams) like campaigns or Canvases. You can't limit a saved report to a specific team when you create it.

Users with team-level ["View Dashboard Reports"](https://www.braze.com/docs/user_guide/administer/global/user_management/permissions) permission (rather than workspace-level) can still use Report Builder, but report visibility is limited:

- These users only see reports where every selected campaign and Canvas is assigned to their teams.
- Reports with **Channels** or **Countries (Shopify Markets)** as rows are hidden.
- Reports that use automatic selection to add campaigns or Canvases are hidden, because Braze can't verify team access for messages that may be added when the report runs.

[Report Builder (legacy)](https://www.braze.com/docs/report_builder_legacy/) scopes which campaigns and Canvases you can add to a report by team, but saved reports are not filtered from the list the same way as in Report Builder (New). For permission setup, see [Setting user permissions](https://www.braze.com/docs/user_guide/administer/global/user_management/permissions) and [Teams](https://www.braze.com/docs/user_guide/administer/global/user_management/teams).

## Troubleshooting

### A metric is disabled or missing in Customize Metrics

Check your **Rows** and **Drilldown** settings. Metrics that don't apply to the current configuration appear disabled. Common cases include the following:

- Soft bounce metrics require **Segments** in rows or as a drilldown.
- Conversion confidence and percent change from control require a **Variant** drilldown (or a Canvas report with no drilldown or **Date**).
- Some metrics, such as unique recipients and total revenue, aren't available with a **Channels** drilldown.

### Report shows no sends for a campaign or Canvas

A campaign or Canvas appears in the report when its **Last sent** date falls in the **Last sent** window you configured. **Sends** and other metrics only populate for activity inside the **Show data for** date range. If the message didn't send during **Show data for**, the row can still list the campaign or Canvas with zero sends.

For example, suppose **Last sent** is January 1, 2025–April 14, 2025, so a campaign is included, but **Show data for** is December 1, 2024–January 14, 2025. If that campaign had no sends in December or January, it still appears in the table with no send metrics.

### Download link has expired

Report download links expire after one hour. If your link has expired, generate a new report and download it within the hour. There is no way to extend the expiry time.

If you have an [Amazon S3 bucket](https://www.braze.com/docs/partners/data_and_analytics/cloud_storage/amazon_s3) connected in **Partner Integrations**, you may be able to retrieve data from older reports by browsing your S3 bucket directly.
