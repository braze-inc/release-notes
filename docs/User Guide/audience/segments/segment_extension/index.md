# Segment Extensions

> Segment Extensions allow you to build very precise segments over an extended period of a user's history. For example, using Segment Extensions you can target users who have purchased a particular product in the last sixteen months or have spent a certain amount of money with your service. Refine this audience by using event properties to make targeting even more granular.

Braze segmentation allows you to target users based on custom event or purchase behavior. Segment Extensions enhances this capacity, letting you draw on historic data saved on the user profile. Using Segment Extensions, you can identify and reach users who have completed any custom event or purchase event any number of times in the past two years (730 days). 

## Why use Segment Extensions?

Braze segments give you powerful targeting tools to create dynamic groups of users. For most use cases, this is enough to reach your audience effectively. Segment Extensions are designed for advanced use cases where you need to analyze behaviors from up to two years ago or apply complex logic—without compromising data retention or system performance. You can use [SQL](https://www.braze.com/docs/user_guide/audience/segments/segment_extension/sql_segments) queries (SQL Segment Extensions) or data from your own [data warehouse](https://www.braze.com/docs/user_guide/audience/segments/segment_extension/cdi_segments) to refine your audience further.

For example, Braze default segmentation finds users that fit specific criteria you define, such as identifying a user who recently purchased one of your products. Segment Extensions let you go deeper—like identifying users who bought a particular color of a specific product at least twice between 18 to 24 months ago. Segment Extensions are an enhancement, not a requirement. If you need more advanced filters or a longer lookback window, they're a great tool to help while keeping your data usage optimized.

**Note:**


There is a default allotment of 50 active Segment Extensions per workspace at a particular time. If you need to increase this limit, contact your Braze customer success manager to discuss your use case.



## Creating a Segment Extension

To create a Segment Extension, you create a filter to refine a segment of your users based on custom event properties. When creating a Segment Extension, you choose whether the segment is static or dynamically refreshed at a set interval.

### Step 1: Navigate to Segment Extensions

Go to **Audience** > **Segment Extensions**.

From the Segment Extensions table, select  **Create New Extension**, then select your Segment Extension creation experience:

- **Simple extension:** Create a Segment Extension focused on a single event by using a guided form.
Best for when you don't want to use SQL.
- **Start with a template:** Create a SQL segment with a customizable template using Snowflake data.
- **Incremental refresh:** Write a Snowflake SQL segment that automatically refreshes the last 2 days of data or manually refresh as needed. Best for balancing accuracy and cost-efficiency.
- **Full refresh:** Write a SQL segment with Snowflake data or any [CDI connected source](https://www.braze.com/docs/cdi_segment_extensions) that recalculates the entire audience upon manual refresh. Best for when you need a complete, up-to-date view of your audience.

![Table with different Segment Extension creation experiences to select from.](https://www.braze.com/docs/assets/img/segment/segment_extension_modal.png?389f8fd34f15bb22810ef986bbc258c0){: style="max-width:50%"}

If you select an experience that uses SQL, refer to [SQL Segment Extensions](https://www.braze.com/docs/user_guide/audience/segments/segment_extension/sql_segments) for further information. If you select **Simple extension**, continue to step 2.

#### SQL credit usage

| Segment Extension type | Braze SQL credits |
| --- | --- |
| SQL Segment Extensions (incremental and full refresh) | Consume Braze SQL credits. |
| Catalog Segments | Consume Braze SQL credits. |
| [CDI Segments](https://www.braze.com/docs/user_guide/audience/segments/segment_extension/cdi_segments) | Don't consume Braze SQL credits. These query your data warehouse directly, so you incur costs in your data warehouse provider's billing. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="SQL credit usage by Segment Extension type"}

### Step 2: Name your Segment Extension

Name your Segment Extension by describing the type of users you intend to filter for. This helps others find and apply the extension accurately.

![Segment Extension named "Online Shoppers Extension - 90 Days".](https://www.braze.com/docs/assets/img/segment/segment_extension2.png?7f91e65de601cb1f5f61f48c277e0966)

### Step 3: Choose your criteria

#### Select your event criteria

Select between purchase, message engagement, eCommerce recommended event, or custom event criteria for targeting. After you've selected the desired event type criteria, choose which purchased item, message interaction, eCommerce recommended event, or custom event you'd like to target for your user list. Then choose how many times (more than, less than, or equal to) the user must have completed the event, and the time period.

For recent message interaction data only, see [Calculated filters](https://www.braze.com/docs/user_guide/audience/segments/calculated_filters#message-channel-interactions).

#### Time period {#time-period}

The time period is the window Braze uses to calculate which users qualify. For Segment Extensions, you can go back up to the past 730 days (2 years). When choosing your time period, you can specify a relative date range to select the past X number of days, a start date, an end date, or an exact date range (date A to date B).

For windows longer than 730 days, use relative date filters in a standard [segment](https://www.braze.com/docs/user_guide/audience/segments/creating_a_segment/#time-based-filter-lookback-windows) (for example, **Last Custom Event** or **First Purchase**). [Calculated filters](https://www.braze.com/docs/user_guide/audience/segments/calculated_filters) share the same 730-day maximum as Segment Extensions, so they don't extend past that window either. Relative date filters can look back up to 100 years, but they don't support X-in-Y counts or event-property matching beyond the standard 30-day window.

![Segmentation criteria for users who performed a custom event more than 2 times in the date range of March 1st, 2025 through March 31st, 2025.](https://www.braze.com/docs/assets/img/segment/segment_extension1.png?b476a6cc8ad0600ed27851358a2dcba7)

#### eCommerce recommended events

If you are creating a Segment Extension using an eCommerce recommended event, first select **eCommerce Recommended Event** as your criterion, then select an event from the dropdown.

![An eCommerce recommended event criterion with a dropdown of available recommended events.](https://www.braze.com/docs/assets/img/segment/ecommerce_recommended_event_criterion.png?bfbe0efd116077b992ae9d93fecce379)

#### Event property segmentation

To increase targeting precision, select the **Add Property Filters** checkbox. This enables you to filter based on the specific properties of your purchase or custom event. We support event property segmentation based on string, numeric, boolean, and time objects.

##### Property data types

For string properties, you can enter multiple values at once. In the following example, this filter looks for users with a dog breed equal to any of six specific dog breeds. A simple extension accepts at most 10 property filters.

![Segmenting based on string properties.](https://www.braze.com/docs/assets/img/segment/property5.png?5f6073f62c0f34c7164252cf752ddda5)

##### eCommerce recommended event properties

When you add an event property for an eCommerce recommended event, the property dropdown automatically populates with the properties available for that event.

Segment Extensions only support event properties in the documented allowlist for each eCommerce recommended event. Custom top-level properties you send through the API or SDK aren't valid for extension property filters—even if those properties appear in your event data. Using a non-allowlisted top-level property prevents the extension from saving or unarchiving.

If you need to filter on non-standard properties, nest them under `metadata` when you log the event (for example, `metadata.color` instead of `color`). For supported properties, see [Event schemas](https://www.braze.com/docs/user_guide/data/activation/events/recommended_events#event-schemas) and [Types of eCommerce recommended events](https://www.braze.com/docs/user_guide/data/activation/events/recommended_events/ecommerce_events).

![Segment Extension details with a dropdown of available properties.](https://www.braze.com/docs/assets/img/segment/ecommerce_recommended_event_properties.png?ecccea5128ef36a889bb0c96cbdd0fb5)

##### Nested event properties

We also support segmentation based on [nested event properties](https://www.braze.com/docs/user_guide/data/activation/events/custom_events/nested_objects). In the comparison dropdown, select the comparison that matches your nested property’s data type. You can use the same nested event property syntax to add nested properties for any eCommerce recommended events that contain nested properties. 

For information on the different nested properties available, see [Types of eCommerce recommended events](https://www.braze.com/docs/user_guide/data/activation/events/recommended_events/ecommerce_events). To generate the necessary schema for your Segment Extension's property name, follow the steps in [Nested objects in custom events](https://www.braze.com/docs/user_guide/data/activation/events/custom_events/nested_objects).

![Segmenting based on nested event properties.](https://www.braze.com/docs/assets/img/segment/nested_segment_extensions.png?69b3db4f970eaaa679d47f4eff4ca6b9)

##### Lookback window and data points

Segment Extensions rely on long term storage of event properties and don't have a time-stamped property storage limit. You can look back on event properties tracked within the past two years. Using event properties within Segment Extensions does not impact data point usage.

### Step 4: Designate refresh settings (optional)











### Step 5: Save your Segment Extension

After you select **Save**, your Segment Extension begins processing. The length of time it takes to generate your Segment Extension depends on how many users you have, how many custom events or purchase events you're capturing, and how many days you're looking back in history.

While your Segment Extension is processing, you see a small animation next to the name of the Segment Extension and **Processing** in the **Status** column on the Segment Extension list. Note that you can't edit a Segment Extension while it is processing.

!["Segment Extensions" page with two active extensions.](https://www.braze.com/docs/assets/img/segment/segment_extension5.png?c4a554c833cf2ed8cd8528305211c52a)

#### When membership updates {#when-membership-updates}

Saving or refreshing an extension starts processing. Until processing finishes, segments, campaigns, and Canvases keep using the extension membership from before that refresh.

- A user who first meets the criteria after processing starts isn't guaranteed to be in the extension when that refresh finishes.
- A user who was in the extension and no longer meets the criteria stays in the extension until processing finishes and Braze applies the update.

**Last Processed** shows when the most recent refresh completed.

#### Segment Extension statuses

On the **Segment Extensions** page, each extension shows a **Status** and a **Last Processed** timestamp. After you save or refresh an extension, use these columns to confirm whether processing finished successfully.

| Status | Description |
|---|---|
| Active | The extension finished processing successfully and is available for segmentation. **Last Processed** shows when the most recent refresh completed. |
| Draft | The extension is saved but has not been activated yet. |
| Archived | The extension is archived and unavailable for segmentation. |
| Refresh disabled | Recurring audience updates are disabled. |
| Processing | Braze is processing a save or refresh. The **Status** column shows **Processing**, a small animation appears next to the extension name, and you can't edit the extension until processing completes. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Segment Extension statuses" }

When processing doesn't complete successfully, an error icon appears next to the extension name even though the **Status** column may still show **Active**. Hover over the icon to see the failure reason. If you get a failure but believe the extension should have finished processing, try refreshing the extension first—the status may be stale.

### Step 6: Use your extension in a segment

After you have created a Segment Extension, you can use it as a filter when creating a segment or defining an audience for a campaign or Canvas. Start by choosing **Braze Segment Extension** from the filter list under the **User Attributes** section.

!["Filters" section with a filter dropdown showing "Braze Segment Extensions".](https://www.braze.com/docs/assets/img/segment/segment_extension7.png?5eeee68389e1e9accb3a1b02422fe0a7)

From the Braze Segment Extension filter list, choose the Segment Extension you wish to include or exclude in this segment.

![A "Braze Segment Extensions" filter that includes a segment "1 email click in the last 56 days".](https://www.braze.com/docs/assets/img/segment/segment_extension6.png?a8a25425f455b4bc6da3a5500cc46f77)

To view the Segment Extension criteria, select **View Extension Details** to show the details in a new window.

![Extension for "1 email click in the last 56 days".](https://www.braze.com/docs/assets/img/segment/segment_extension8.png?82e460b2752c4f223fb392710c1c6206){: style="max-width:70%;"}

Now you can proceed as usual with [creating your segment](https://www.braze.com/docs/user_guide/audience/segments/creating_a_segment).

## Frequently asked questions

### Can I create a Segment Extension that uses multiple custom events?

Yes. You can add multiple events or reference multiple Snowflake tables when using [SQL Segment Extensions](https://www.braze.com/docs/user_guide/audience/segments/segment_extension/sql_segments). 

When using **Simple extension** Segment Extensions, you can select one custom event, one purchase event, or one channel interaction. However, you can combine multiple Segment Extensions with an AND or OR when creating the default segment.

### Can I archive Segment Extensions if they exist in an active campaign?

No. Before you can archive a Segment Extension, you need to remove it from all active messaging.

### Can I delete a Segment Extension?

No. Select **Archive** from the row menu or the extension page. **Unarchive** returns it to the list. Archiving removes the extension from the active allotment and frees a slot. If the workspace is already at that allotment, unarchiving asks you to archive another extension first.

### Can I use arrays in Segment Extensions?

Yes. To use arrays, append brackets (`[]`) to your property name. If your property is `location_code`,  you would enter `location_code[]`. 

Braze uses `[]` to traverse arrays and check if any item in the traversed array matches the event property. For example, you could create a Segment Extension of users who match at least one value of an array property.

### How does Braze calculate the time period for a relative time period of "last __ days"?

The time period is the window Braze uses to calculate which users qualify. For incremental SQL, set **Time range** to **Relative**, **Start date**, **End date**, or **Date range**. **Relative** uses the **Days** field, from 1 to 730. See [Schema fields](https://www.braze.com/docs/user_guide/audience/segments/segment_extension/sql_segments#incremental-schema-fields).

When Segment Extensions calculates the relative time period ("last X days"), the start time is set to midnight UTC. For example, for a Segment Extension that refreshes at 2024-09-16 21:00 UTC and specifies 10 days, the start time is set to 2024-09-06 00:00 UTC, not 2024-09-06 21:00 UTC.

However, you can specify the time zones by using SQL segments to identify users who performed the custom event 10 days ago based on midnight in company time, or users who performed the event 10 days ago based on the current time.

### How do I schedule a refresh?

Select **Enable refresh**, then in **Refresh Interval Settings** select a **Refresh frequency** and a **Start time**. For **Weekly**, select the days under **Select days**. See [Selecting your refresh settings](#selecting-your-refresh-settings).

### Why won't my incremental SQL save?

Braze saves incremental SQL only when the query follows the [incremental save requirements](https://www.braze.com/docs/user_guide/audience/segments/segment_extension/sql_segments#incremental-sql-save-requirements), including `$date()`, `user_id`, a `COUNT()` aggregation in that column order, and a `$start_date` filter.

