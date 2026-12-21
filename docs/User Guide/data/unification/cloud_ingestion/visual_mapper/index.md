# Cloud Data Ingestion: Visual mapper

> This page covers how to use the visual mapper to sync a table or view from your data warehouse to Braze without writing SQL or restructuring your data.

The visual mapper is available for attribute, custom event, Canvas trigger, purchase event, and catalog syncs on all Cloud Data Ingestion data warehouse sources. For other sync types, see [Choose a data definition option](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/table_setup#choose-a-data-definition-option).

With the visual mapper, you can sync an existing table or view from your data warehouse without writing SQL or restructuring your data upstream. Instead of creating a Braze-specific table with `EXTERNAL_ID`, `UPDATED_AT`, and `PAYLOAD` columns, you map your existing table's columns to Braze fields directly in the dashboard.

## Prerequisites

Before you create a sync with the visual mapper, you'll need:

- An active Cloud Data Ingestion data warehouse source. If you haven't set one up, see [Cloud Data Ingestion sources](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/sources).
- The name of the table or view you want to sync, as it appears in your data warehouse.
- A column in your table that contains a supported user identifier, and a column with a timestamp Braze can use for change tracking.

**Note:**


Braze runs only read-only queries against your data and does not modify your underlying tables. Temporary objects may be created during query execution but are not persisted.



## Creating a sync with the visual mapper

### Step 1: Configure the sync

1. Go to **Data Settings** > **Cloud Data Ingestion** > **Syncs**, then select **Create data sync**.
2. Choose a name for your sync and select an active data source. Only active sources can be used.
3. For **Data destination**, select **Braze Data Platform**.
4. Select a **Data Type**.
5. Select **Next: Data definition**.

### Step 2: Load your source table

1. On the **Data definition** step, select **Visual**.
2. Enter the table or view name as it appears in your data warehouse.
3. Select **Load table**. Braze reads the schema of your table or view and lists every column with its detected data type so you can map it to a Braze field.

**Note:**


If your table has a `PAYLOAD` column, the mapper doesn't appear. Braze previews your `PAYLOAD` values and imports them without column mapping. For requirements, see [Set up the `PAYLOAD` column](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/table_setup#set-up-the-payload-column).



### Step 3: Review your mappings

The **Review mapping** section tracks the mappings your sync requires. You can't create your sync until each one is complete. Every sync type requires:

- **Identifier**. For user data syncs, map one column to `external_id`, `braze_id`, `email`, `phone`, or a user alias. Canvas trigger syncs accept `external_id` or a user alias only. For catalog syncs, map one column to `id`, the catalog item identifier. Identifier options appear under **Identifiers** in the destination field dropdown.
- **Change tracker**. Map one column to `updated_at`. Braze uses this timestamp for change tracking, where each sync run imports rows where `updated_at` is later than the last synced value.

What your remaining columns map to depends on the sync type:

| Sync type | Columns map to | Also required | Also available |
| --- | --- | --- | --- |
| User attributes | Default and custom attributes | None | Your workspace's existing attributes |
| Custom events | Event properties | An event name column, which you set before mapping | `time`, and the existing properties on the Braze custom event you select |
| Canvas triggers | Canvas context variables | A destination Canvas, which you select on the **Configurations** step | The existing context variables on that Canvas |
| Purchase events | Purchase properties | `product_id`, `currency`, and `price`, listed under **Required default fields** | `quantity`, `time`, and `app_id`, listed under **Default fields** |
| Catalogs | Catalog fields | None | `deleted`, listed under **Default fields**, and the catalog's existing fields |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 aria-label="Mapping destinations by sync type" }

If you don't map `time` on a purchase event or custom event sync, Braze uses the `updated_at` value as the event time.

For each remaining column, you can:

- **Keep the default mapping.** Each column maps to a Braze field of the same name. If the field doesn't exist yet, the mapper marks it as new and Braze creates it when the sync runs. **Mapping status** names what it creates: **New attribute**, **New event property**, **New context variable**, **New catalog field**, or **Purchase property**.
- **Map to an existing field.** Search the destination field dropdown to map a column to a field that already exists in Braze.
- **Map to a new field.** Type directly in the destination field dropdown to name a new field for Braze to create.
- **Exclude the column.** Clear the **Import** checkbox to leave a column out of the sync.

**Tip:**


Before creating a new attribute, search the destination dropdown for an existing one. For example, if your table has a `fav_color` column but your workspace already tracks `favorite_color`, consider mapping `fav_color` to `favorite_color` instead of creating another attribute.



**Note:**


Fields whose data type doesn't match your column's detected type show a **Type mismatch** warning. You can still proceed, but mismatched values may fail to sync as row errors. You can view row errors in a sync's run details.



#### Purchase event properties

Purchase event syncs don't look up the properties that already exist on a product. The mapper treats every other column as a purchase property, and the name you map becomes that property's name. Because `product_id` comes from each row, the property names you map apply to every product in the sync.

#### Catalog syncs

On the **Configurations** step, choose how the sync targets a catalog:

- **Use existing catalog** updates a catalog you've already created and follows its current schema.
- **Create new catalog** creates the catalog as part of the sync, and you set the data type for each field you import.

Either way, Braze creates any new catalog fields in your mappings when you save the sync, in both the create and edit flows. You don't need to add fields in the catalog dashboard first.

### Step 4: Preview and validate

Select **Preview and validate** to run a read-only check against your table or view. The preview shows the first 10 rows using your mapped field names, and only includes columns you're importing.

### Step 5: Finish creating the sync

1. On the **Notifications** step, enter at least one contact email for sync error notifications. You can optionally turn on **Row Error** alerts (sent when a percentage of rows fail to update) and **Sync success** notifications.
2. On the **Schedule** step, turn on **Recurring sync** to run the sync on a schedule, or leave it off for a one-time sync.
3. Review the **Summary** step. It lists your configuration, which attributes are new versus existing, and any columns excluded from the import due to data type issues or your selections.
4. Select **Create sync**. You can also select **Save as draft** at any step to finish later.

## Handling schema changes

The visual mapper checks the schema of your table or view on every sync run and responds based on the type of change:

| Change in your source table | Sync behavior |
|---|---|
| A new column is added | The sync continues but new columns are not synced automatically. To include one, edit the sync and map it. |
| A mapped column is removed | The sync run fails and the sync is paused. The schema change is shown in the sync's run details, and your notification contacts receive an email alert. |
| A mapped column is renamed | Treated as a removed column plus a new column. |
| A column's data type changes | Not detected as a schema change. Incompatible values are reported as row errors in the sync logs. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Handling schema changes" }

To resume a paused sync after a column is removed, select **Edit sync** and review your mappings. The removed column is flagged and no longer appears in the mapper. Saving your mappings confirms the sync should continue without that column. Alternatively, if the data moved to a different column, map the new column before saving.

## Frequently asked questions

### Can I edit my mappings after a sync is created?

Yes. Edit the sync and select **View and edit mapping**. The current schema of the source table loads, with your previous mappings from creating the sync saved. You can edit your mappings from there.

### Can I transform my data in the visual mapper?

No. The visual mapper syncs column values exactly as they appear in your source. It doesn't support transformations, conditional logic, or joins across tables. For those use cases, use the SQL option on the Data definition step to shape your data with a query instead. For more information, see [Cloud Data Ingestion: SQL Editor](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/sql_editor).

### Do my existing CDI syncs change?

No. Syncs using the existing table format with `EXTERNAL_ID`, `UPDATED_AT`, and `PAYLOAD` columns continue to work, and you can still create them.

### How is my Braze usage affected?

Each column you import and map writes as a Braze field update, and data point billing works the same as other CDI user data syncs. Excluding columns you don't need keeps your syncs efficient. For more information, see [Cloud Data Ingestion best practices](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/best_practices).
