# Export Canvas data

> User data can be exported to a CSV. This page covers how to export data for your entire Canvas or a specific Canvas component.

## Prerequisites

To export Canvas user data as a CSV, you need the "Export User Data" [permission](https://www.braze.com/docs/user_guide/administer/global/user_management/permissions) for your workspace.




## Exporting data for a Canvas

To export data for a Canvas, do the following:

1. Go to **Messaging** > **Canvas** and select your Canvas.
2. Select the **User Data** dropdown in the **Canvas Details** section. 
3. Select one of the following export options:
  - **CSV Export User Data** or
  - **CSV Export Email Address**.

You can also export user data for all the entrants of a Canvas as a CSV file.

## Export users who entered or re-entered a Canvas

When [re-eligibility](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/re_eligibility) is enabled, users can enter the same Canvas more than once. The **CSV Export User Data** option on the Canvas details page exports users who entered the Canvas, but it doesn't include how many times each user entered or each entry timestamp.

To analyze when users entered or re-entered a Canvas, use one of the following options:

- **Most recent entry per user:** Export a segment with the [`canvases_received`](https://www.braze.com/docs/api/endpoints/export/user_data/post_users_segment) field using the [`/users/export/segment`](https://www.braze.com/docs/api/endpoints/export/user_data/post_users_segment) endpoint. For each Canvas, the export includes a `last_entered` timestamp for that user. The `canvases_received` field contains data from the last 90 days.
- **Every entry, including re-entries:** Use [Canvas Entry events](https://www.braze.com/docs/user_guide/data/distribution/braze_currents/event_glossary/message_engagement_events#canvas-entry-events) in Braze Currents or Snowflake Data Sharing. Each `users.canvas.Entry` event represents one Canvas entry and includes a `time` timestamp. Count events per user to determine how many times they entered.
- **Build a user list in the dashboard:** Create a segment with an **Entered Canvas Variation** filter, then export the segment to CSV. See [Canvas troubleshooting](https://www.braze.com/docs/user_guide/messaging/canvas/troubleshooting#user-didnt-enter-the-canvas).

**Note:**


If you don't have Currents integrated and need every historical entry timestamp, contact your Braze customer success manager.



For a specific Canvas step in the original workflow, use **CSV Export User Data** on the step's details page.

## Canvas recipients

The exported file includes the same user data fields that are included when you [export user data for a segment](https://www.braze.com/docs/user_guide/analytics/dashboards/home). In addition to those fields, the exported file contains the following Canvas-specific data for each user:

- Name of the Canvas variant the user entered
- API ID of the Canvas variant the user entered
- Whether the user is in a Canvas control group

## Exporting data for a component (original workflow only)

Canvas results can be exported on an individual component basis for the original Canvas workflow. To do this, select the specific component, then select the **User Data** dropdown in the **Canvas Step Details** page. 

![User Data dropdown on the Canvas Details page.](https://www.braze.com/docs/assets/img/canvas_csv_export.png?c9678876c69a953a389b8126ac9c371b)

**Tip:**


For help with CSV and API exports, visit our [export troubleshooting](https://www.braze.com/docs/user_guide/data/distribution/export_braze_data/export_troubleshooting) article.



