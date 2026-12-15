# Calculated attributes

> Calculated attributes let you create profile attributes from raw event data using a no-code formula builder. Instead of asking developers to define and maintain these attributes, you can create them directly in Braze if the required events are already tracked.





**Important:**


 is currently in early access. Contact your Braze account manager if you're interested in participating in the early access.





A calculated attribute is a custom attribute generated from a formula. The formula is built from three parts:

| Part | Description |
| --- | --- |
| Aggregation | Sum, average, maximum, minimum, count, distinct count, first, last, or most common |
| Event and property | From supported event sources |
| Time frame | When the event occurred, as a relative lookback or a fixed date range of up to 2 years (730 days) |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Calculated attribute formula parts" }

After you activate the calculated attribute, Braze writes it to the user profile and you can use it for segmentation.

## Early access capabilities

In early access, you can:

- Create a calculated attribute from scratch using an aggregation, a purchase or eCommerce event, and a time period
- Save and activate the attribute so Braze can calculate values and store them on user profiles
- Refresh values once per day
- Segment using the calculated attribute
- Deactivate calculated attributes you no longer want to use

Each workspace can have up to 25 active calculated attributes at a time. Drafts and deactivated attributes don't count toward this limit. If you reach the limit, deactivate one before activating another.

**Note:**


Custom events are not yet available as an event source during early access. When they are, lookback windows longer than 30 days will require [2-year history](https://www.braze.com/docs/user_guide/audience/segments/custom_event_extended_history) for that custom event.



## Supported inputs and data types {#supported-inputs-and-data-types}

Calculated attributes aggregate event data only. They don't read custom attributes, nested custom attributes, or arrays of objects stored on the user profile.

| Input | Supported in early access? | Notes |
| --- | --- | --- |
| Purchase events | Yes | Include optional event properties and nested event properties |
| eCommerce recommended events | Yes | Use the property naming structure for those events |
| Custom events | No | Not available as a criterion in the early access formula builder |
| Custom attributes and profile arrays | No | Calculated attributes don't sum or otherwise aggregate values stored as profile attributes |
| Event property arrays | Yes | Address nested values with paths that use `[]` for each array level (for example, `[].sku`). **First** and **Last** can't aggregate a property inside an array |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="Supported inputs and data types" }

Result values can be a string, number, datetime, or boolean, depending on the aggregation and property you choose.

### Profile arrays and nested custom attributes {#profile-arrays-and-nested-custom-attributes}

If you need to work with numeric fields inside an [array of objects](https://www.braze.com/docs/user_guide/data/activation/attributes/array_of_objects) on the profile (for example, summing line-item amounts stored as a custom attribute), use one of these approaches instead of a calculated attribute:

- **Segmentation:** Target users with [nested custom attribute](https://www.braze.com/docs/user_guide/audience/segments/segment_with_nested_custom_attributes) filters when any array element matches your criteria.
- **Messaging:** Loop through the array with Liquid for personalization. Liquid can display values from the array in a message; it doesn't create a stored, segmentable calculated attribute.
- **Precomputed values:** Calculate the sum in your own system, then send the result to Braze as a custom attribute for segmentation.
- **Warehouse logic:** Use [SQL Segment Extensions](https://www.braze.com/docs/user_guide/audience/segments/segment_extension/sql_segments/) when the aggregation lives in your connected Snowflake data.

## Where calculated attributes appear {#where-calculated-attributes-appear}

After activation and processing, Braze stores each calculated attribute value on the user profile for segmentation. Calculated attributes aren't listed in the **Custom attributes** section of an individual [user profile](https://www.braze.com/docs/user_guide/audience/manage_audience/user_profiles) in the dashboard.

To check a value for one user while you build or edit a calculated attribute:

1. Open an existing calculated attribute.
2. Select **User lookup**.
3. Search by external user ID or Braze ID.

**User lookup** recomputes the formula for that user so you can validate the definition. Empty results mean the user has no matching events for the attribute.

You can use an active, processed calculated attribute in segments after Braze finishes writing values. Daily refreshes keep those profile values up to date while the attribute remains active.

## Use cases

Use calculated attributes to continuously compute a meaningful value for each user from recent behavior—especially when a pattern over time is a better indicator than a single event.

| Use case | Example formula | Business value |
| --- | --- | --- |
| Total amount of money spent | **Aggregation:** Sum<br>**Event:** eCommerce order placed, with a property for total value | Identify high-value customers or recent spenders |
| Average order value | **Aggregation:** Average<br>**Event:** eCommerce order placed, with a property for total value | Spot customers whose typical order size is rising or falling |
| Number of orders placed | **Aggregation:** Count<br>**Event:** eCommerce order placed | Find frequent buyers for loyalty or retention messaging |
| Most recent purchase date | **Aggregation:** Last<br>**Event:** Purchase | Target users based on how recently they bought |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="Calculated attributes use cases" }

## Set up calculated attributes

1. Go to **Data Settings** > **Calculated Attributes**, and then select **Create calculated attribute**.
2. Choose the aggregation you want to use for your formula. See [Supported aggregations](#supported-aggregations) for the available options.
3. Select a criterion (your event).
4. Optionally, add an event property and nested event property.
   - For nested event properties, specify the data type (for example, string or number).
   - If using eCommerce recommended events, use the exact property naming structure for those events. See [eCommerce recommended events](https://www.braze.com/docs/user_guide/data/activation/events/recommended_events/ecommerce_events).
5. Set the time range for the calculation. Choose a relative lookback (for example, the last 30 days) or a fixed date range. Either option can span up to 2 years (730 days).
6. Save the calculated attribute as a draft, or activate it to begin processing and daily refreshes.

**Note:**


A calculated attribute must be activated before it can be used in a segment. After activation, the output is written to each eligible user's profile as an attribute value. That value can then be used in segmentation.



## Supported aggregations {#supported-aggregations}

Choose the aggregation based on the kind of customer insight you want to capture:

| Aggregation | Description |
| --- | --- |
| Average | Typical value over the time frame, such as average order value |
| Sum | Total value over the time frame, such as total amount spent |
| Maximum | Highest value over the time frame, such as a high score |
| Minimum | Lowest value over the time frame |
| Count | How many times an event occurred |
| Distinct count | How many unique values occurred for a property |
| First | Earliest value in the time frame |
| Last | Most recent value in the time frame |
| Most common | Most frequent value, such as a preferred category |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Supported aggregations" }

## Statuses

A calculated attribute can show one of the following statuses:

| Status | Description |
| --- | --- |
| Active | The attribute is enabled and participating in refreshes. |
| Inactive | The attribute isn't currently active. This includes drafts you haven't activated yet and attributes you've deactivated. Braze doesn't run daily refreshes for inactive attributes. |
| Processing | Braze is running the calculation, and user values haven't finished updating. |
| Processing failed | The latest processing attempt didn't succeed, and the calculated attribute values didn't refresh. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Calculated attribute statuses" }

Only **Active** attributes refresh on an ongoing basis and count toward your workspace limit of 25 active calculated attributes. Activate an attribute when you're ready for Braze to keep its profile values up to date, and deactivate it when you no longer want those refreshes.

## Frequently asked questions

### Are calculated attributes visible on individual user profiles?

Values are stored on the profile for segmentation after activation and processing, but they don't appear under **Custom attributes** on the user profile page. Use **User lookup** on the calculated attribute page to check a value for a specific user. For details, see [Where calculated attributes appear](#where-calculated-attributes-appear).

### Can a calculated attribute sum a numeric field across a profile array?

No. Calculated attributes aggregate purchase and eCommerce event data (and nested event properties), not custom attributes or arrays of objects on the profile. For alternatives, see [Profile arrays and nested custom attributes](#profile-arrays-and-nested-custom-attributes).

### Which event properties can I use?

You can filter and aggregate on event properties for purchase and eCommerce events, including nested properties. For properties inside an array, use a path that starts with `[]` for each array level. **First** and **Last** aren't available for properties inside an array.
