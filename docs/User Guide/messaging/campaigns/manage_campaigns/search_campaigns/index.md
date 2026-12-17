# Search for campaigns

> As you build more campaigns in your workspace, you can adjust the filters and columns in the campaign list to sort and organize these campaigns. Using a combination of these search methods can help to narrow down your results, especially as your list of campaigns grows.

There are several ways you can search for campaigns on the campaign list page by selecting:

- Status
- Tags
- Filters
- Columns

You can use the search bar to enter keywords and phrases that are related to your campaign name. To do an exact search, use quotation marks ("") to surround your search phrase. For example, to search specifically for webhook test campaigns, enter `"webhook test"` in the search bar.

![The campaign list page with three campaigns listed. The page is organized to show active campaigns. The columns are Name, Status, Stop date, Campaign type, and Sent to organize the view.](https://www.braze.com/docs/assets/img/campaign_list_example.png?c37551c06d970911d58b9406d1cb4804)

## Select a status {#selecting-a-status}

By default, the campaign list will show your active and idle campaigns. You can select the dropdown to view campaigns by their status (active, draft, archived, stopped, and idle).

For example, if you want to audit your campaign drafts, select **Status** > **Draft** to focus your campaign list.

### Search by tags {#searching-by-tags}

Searching your campaigns by [tags](https://www.braze.com/docs/user_guide/administer/global/workspace_settings/tags) can further narrow down your results. For example, if you're trying to find all the campaigns you built for targeting new customers, frequent buyers, lapsed customers, you could search these campaigns by their shared tag **Targeting by customer type**.

### Adjust filters {#adjusting-filters}

Use the filters to group results by the following campaign details:

- Campaign type
- Created by
- Last edited by
- Entry schedule
- Target segment
- Teams
- Campaigns with expired interaction data

You can also use **Search by** to filter on **Date created** or **Date last edited**. This is especially useful when you're searching for campaigns used during a promotional period.

### Organize columns {#organizing-columns}

When you select **Columns**, you can adjust the information on the campaign list page to display relevant campaign details by selecting the respective checkboxes. For example, if you want to set up the campaign list to show only action-based webhook campaigns by your marketing team, you could select **Campaign type**, **Entry schedule**, and **Teams** as your columns.

Some columns are hidden by default. To show who created each campaign in the list, select **Columns** and enable **Created by**.

## Find a campaign's creator and creation date {#campaign-creator-and-creation-date}

Use these places in Braze to see who created a campaign and when it was created:

| Where | What you can see |
| --- | --- |
| Campaign list filters | Filter by **Created by**, or use **Search by** with **Date created** or **Date last edited**. |
| Campaign list **Created by** column | Show the creator name in the list. Select **Columns** and enable **Created by** (hidden by default). |
| Campaign analytics page | Open the campaign's analytics page. The creation date and creator appear in the header area. |
| [Export campaign details](https://www.braze.com/docs/api/endpoints/export/campaigns/get_campaign_details) API | Returns a `created_at` timestamp for the campaign. This endpoint doesn't return the creator. |
| [Security Event Report](https://www.braze.com/docs/user_guide/administer/global/admin_settings/security_settings#security-event-report) | Includes "Added Campaign" events you can use as an audit trail of when a campaign was added. |
{: .reset-td-br-1 .reset-td-br-2 role="presentation" }

**Note:**


[Report Builder](https://www.braze.com/docs/user_guide/analytics/reports/report_builder) doesn't include creator or creation date as metrics, filters, or drilldowns. To review campaigns by creator, use the campaign list **Created by** filter and column instead.


