# Cloud Data Ingestion table setup

> Use this page to choose how Cloud Data Ingestion (CDI) reads your data, and to set up a source table with a `PAYLOAD` column if you use that method.

## Choose a data definition option

When you create a sync from a data warehouse source, you choose how Braze reads your data on the **Data definition** step. The options shown depend on the sync type.

| Option | How it works | Available for |
| --- | --- | --- |
| **Visual** | Enter a table or view and map its columns to Braze fields in the dashboard, without writing SQL. For details, see [Visual mapper](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/visual_mapper). | User attribute, custom event, Canvas trigger, purchase event, and catalog syncs on data warehouse sources. |
| **SQL** | Write a query against your source. The columns your query returns become Braze fields. For details, see [SQL editor](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/sql_editor). | All sync types on data warehouse sources. |
| `PAYLOAD` column | Create a table or view in your source with Braze-accepted identifier, `UPDATED_AT`, and `PAYLOAD` columns, where `PAYLOAD` holds a JSON object in a Braze REST API format, such as `/users/track` for user attribute syncs. Then create a CDI sync and enter the table name on the **Data definition** step. For user attribute, custom event, Canvas trigger, purchase event, and catalog syncs, select **Visual**; Braze detects the `PAYLOAD` column and imports it without column mapping. For other sync types, select **Table**. For requirements, see the following sections. | All sync types on data warehouse sources. |
| File storage | File storage sources have no table or view, so you don't enter a table name and `UPDATED_AT` isn't required or supported. Instead, you upload JSON, CSV, or Parquet files to your bucket or container. For the columns each data type requires, see the **Required file formats** section on your source page: [Amazon S3](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/sources/amazon_s3#required-file-formats), [Google Cloud Storage](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/sources/google_cloud_storage#required-file-formats), or [Azure Blob Storage](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/sources/azure_blob_storage#required-file-formats). | All sync types on file storage sources. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Data definition options" }

## Data organization guidance

Each CDI sync updates one data type at a time—such as user attributes, custom events, purchase events, or catalog items. When you set up your source tables or views, organize your data based on how you plan to sync it:

- One table per data type: Creating separate tables or views for each data type (for example, `user_attributes`, `custom_events`, `purchases`) gives you clear separation and makes it easier to manage different sync schedules and data definitions.
- Shared source table: If you use Visual or SQL mapper modes, multiple syncs can pull from the same source table. For example, an attributes sync and an events sync can query the same table, but you still create separate syncs in the Braze dashboard—one for attributes and one for events. Each sync maps or queries only the columns it needs.

Choose the approach that fits your data pipeline and the number of use cases you manage. Both patterns work as your use cases scale.

## Understand table setup compared to payload formatting

For CDI user data syncs that use a `PAYLOAD` column, configure both:

| Layer | What it controls |
| --- | --- |
| Source table setup | Required columns, user identifiers, and `UPDATED_AT` sync behavior |
| Payload formatting | JSON fields in `PAYLOAD`, including object shape for attributes, events, and purchases |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Understand table setup compared to payload formatting" }

Braze reads rows from your source table first, then validates the `PAYLOAD` field based on the selected data type.

## Set up your source table

For data warehouse user data syncs that use a `PAYLOAD` column, your source table or view should include:

- `UPDATED_AT`
- `PAYLOAD`
- One or more supported user identifier columns:
  - `EXTERNAL_ID`
  - `ALIAS_NAME` and `ALIAS_LABEL`
  - `BRAZE_ID`
  - `EMAIL`
  - `PHONE`

Each row should include one identifier type at a time, even if your table contains multiple identifier columns.

### `UPDATED_AT` requirements

- Store `UPDATED_AT` values in UTC to avoid daylight savings time issues.
- Braze syncs rows where `UPDATED_AT` is later than the last synced value.
- Rows at the exact boundary timestamp may be re-synced if new rows share that timestamp.

For guidance on duplicate timestamps and incremental updates, see [Cloud Data Ingestion best practices](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/best_practices#avoid-resyncing-rows-with-duplicate-timestamps).

**Note:**


File storage sources use different setup requirements and do not support `UPDATED_AT`. For details, see the **Required file formats** section on your source page: [Amazon S3](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/sources/amazon_s3#required-file-formats), [Google Cloud Storage](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/sources/google_cloud_storage#required-file-formats), or [Azure Blob Storage](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/sources/azure_blob_storage#required-file-formats).



## Set up the `PAYLOAD` column

The `PAYLOAD` value follows the same object formats used by the Braze `/users/track` endpoint for the selected data type.

| Data type | Formatting reference |
| --- | --- |
| `attributes` | [User attributes object](https://www.braze.com/docs/api/objects_filters/user_attributes_object) |
| `events` | [Events object](https://www.braze.com/docs/api/objects_filters/event_object) |
| `purchases` | [Purchases object](https://www.braze.com/docs/api/objects_filters/purchase_object) |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Set up the PAYLOAD column" }

For nested attributes, include dates using the format in [Capturing dates as object properties](https://www.braze.com/docs/user_guide/data/activation/attributes/nested_custom_attribute_support#capturing-dates-as-object-properties).

### Payload examples



You may include nested custom attributes in the payload column for a custom attributes sync.

```json
{
      "most_played_song": {
        "song_name": "Solea",
        "artist_name": "Miles Davis",
        "album_name": "Sketches of Spain",
        "genre": "Jazz",
        "play_analytics": {
            "count": 1000,
            "top_10_listeners": true
        }
      }
}
```



To sync events, an event name is required. Format the `time` field as an ISO 8601 string or in `yyyy-MM-dd'T'HH:mm:ss:SSSZ` format. For data warehouse sources, if the `time` field is not present, Braze uses the `UPDATED_AT` column value as the event time. Other fields, including `app_id` and `properties`, are optional.

You can sync one event per row.

```json
{
    "app_id" : "your-app-id",
    "name" : "rented_movie",
    "time" : "2013-07-16T19:20:45+01:00",
    "properties": {
        "movie": "The Sad Egg",
        "director": "Alex Smith"
    }
}
```



To sync purchase events, `product_id`, `currency`, and `price` are required. Format the optional `time` field as an ISO 8601 string or in `yyyy-MM-dd'T'HH:mm:ss:SSSZ` format. For data warehouse sources, if the `time` field is not present, Braze uses the `UPDATED_AT` column value as the event time. Other fields, including `app_id`, `quantity`, and `properties`, are optional.

You can sync one purchase event per row.

```json
{
    "app_id" : "11ae5b4b-2445-4440-a04f-bf537764c9ad",
    "product_id" : "Completed Order",
    "currency" : "USD",
    "price" : 219.98,
    "time" : "2013-07-16T19:20:30+01:00",
    "properties" : {
        "products" : [ { "name": "Monitor", "category": "Gaming", "product_amount": 19.99 },
        { "name": "Gaming Keyboard", "category": "Gaming ", "product_amount": 199.99 }
        ]
    }
}
```



To sync subscription group statuses, include one or more `subscription_group_id` and `subscription_state` pairs in each row.
```json
{
    "subscription_groups" : [
        {
            "subscription_group_id": "subscription_group_identifier_1",
            "subscription_state": "unsubscribed"
        },
        {
            "subscription_group_id": "subscription_group_identifier_2",
            "subscription_state": "subscribed"
        },
        {
            "subscription_group_id": "subscription_group_identifier_3",
            "subscription_state": "subscribed"
        }
      ]
}
```



## Related CDI setup docs

<ul class="guide_tiles"><li><a href="/docs/user_guide/data/unification/cloud_ingestion/sources"><div class="guide_tile guide_tile_has_description"><span class="guide_tile_text"><span class="guide_tile_title">Cloud Data Ingestion sources</span><span class="guide_tile_description">Source-specific DDL examples and file-based setup.</span></span></div></a></li><li><a href="/docs/user_guide/data/unification/cloud_ingestion/best_practices"><div class="guide_tile guide_tile_has_description"><span class="guide_tile_text"><span class="guide_tile_title">Cloud Data Ingestion best practices</span><span class="guide_tile_description">Sync behavior and optimization guidance.</span></span></div></a></li></ul>
