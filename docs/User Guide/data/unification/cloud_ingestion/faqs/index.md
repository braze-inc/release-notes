# Frequently asked questions

> This page contains answers to some frequently asked questions for Cloud Data Ingestion.

## How often can a CDI sync run?

Recurring syncs can run as often as every 5 minutes or as rarely as once per month. By default, the shortest interval you can set in the dashboard is 15 minutes, which helps manage your warehouse compute costs and request volume. To sync as often as every 5 minutes, contact Braze Support or your customer success manager. To sync as soon as your data changes, call the [Trigger a sync](https://www.braze.com/docs/api/endpoints/cdi/post_job_sync) endpoint. For more information, see [How it works](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion#how-it-works).

File storage syncs (Amazon S3, Google Cloud Storage, and Azure Blob Storage) don't use a recurring schedule. They ingest new files when your storage provider notifies Braze. For more information, see [How do Amazon S3 and other file storage syncs work?](#how-do-amazon-s3-and-other-file-storage-syncs-work).

## Can I set up multiple CDI sources or integrations?

Yes. There is no limit on how many CDI integrations you can create in a workspace. Each sync can use a different source, data type, table or folder, and schedule (for warehouse syncs).

When you create additional syncs, you can reuse existing credentials if you're connecting to the same warehouse or cloud account. For warehouse sources such as Snowflake and Redshift, source pages describe credential reuse when you add another sync.

For file storage, these uniqueness rules apply:

- Each sync needs its own notification target: an Amazon SQS URL, a Google Pub/Sub subscription, or an Azure queue. The dashboard blocks creating another sync that reuses the same notification target on an equivalent source.
- An S3 bucket can be shared across syncs when each sync has its own SQS queue. The optional folder path doesn't make two syncs unique if they share the same SQS URL.
- If two workspaces have integrations pointing to the same cloud storage bucket or folder, notification preference updates can fail with an "Incorrect Integration Object" error. For more information, see [Why am I seeing an "Incorrect Integration Object" error?](#why-am-i-seeing-an-incorrect-integration-object-error).

For product limits such as rows per run and payload size, see [Product limitations](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion#product-limitations).

## How do deletes work in CDI?

CDI supports three delete patterns, depending on the data type:

| What you want to remove | How to do it |
| --- | --- |
| User profiles | Create a sync with **Data Type** set to **Delete Users**. Each row identifies one user to delete. |
| Catalog items | Include a `DELETED` column in a catalog sync and set it to `true` for items to remove. |
| Data object records or relationships | Include a `DELETED` column and set it to `true` for the record or relationship to remove. Deleting a record or relationship doesn't delete related users. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="CDI delete patterns" }

For **Delete Users** syncs:

- Supported identifiers are `EXTERNAL_ID`, `BRAZE_ID`, or the combination of `ALIAS_NAME` and `ALIAS_LABEL`. Email and phone aren't supported for CDI user deletes. To delete by email or phone, use the [`/users/delete` endpoint](https://www.braze.com/docs/api/endpoints/user_data/post_user_delete).
- Don't include a `PAYLOAD` column. If a payload column is present, the sync fails.
- Deletion is permanent and can't be undone.

For setup details, see [Delete users with Cloud Data Ingestion](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/delete_users), [Sync and delete catalog data](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/sync_catalogs_data), and [Sync data objects](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/sync_data_objects#delete-records-and-relationships).

## How do Amazon S3 and other file storage syncs work?

Amazon S3, Google Cloud Storage, and Azure Blob Storage integrations are event-driven (reactive), not scheduled.

For Amazon S3:

1. You upload a new file to the configured bucket or folder.
2. S3 publishes an event notification to an SQS queue.
3. Braze consumes the SQS message and ingests the file.

GCS and Azure Blob Storage follow the same pattern with Pub/Sub subscriptions and Azure queues, respectively.

Keep these behaviors in mind:

- Braze processes only files added after the sync is created. Existing files used for **Preview and validate** aren't ingested unless you re-upload them.
- The [Trigger a sync](https://www.braze.com/docs/api/endpoints/cdi/post_job_sync) endpoint isn't supported for file storage partner types. Upload a new file (or re-upload) to start ingestion.
- `UPDATED_AT` doesn't control which files are ingested. For monitoring guidance, see [How do `UPDATED_AT` and `last_timestamp_synced` work for file storage syncs?](#updated-at-file-storage).

For S3 setup, including the SQS queue and event notification, see [Cloud Data Ingestion for Amazon S3](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/sources/amazon_s3).

## How do data points and billing work for CDI?

For customers on data points-based billing, user data synced through CDI (attributes, custom events, and purchases) is billed the same way as updates through the [`/users/track` endpoint](https://www.braze.com/docs/api/endpoints/user_data/post_user_track). Each synced attribute, event, or purchase follows the same data point rules as other ingestion methods.

These CDI capabilities don't log data points:

- Catalog syncs count toward catalog usage (total stored catalog data), not data points.
- Connected Sources don't log data points.

To reduce unnecessary data point use, sync only new or updated attributes, and avoid re-syncing rows that share duplicate `UPDATED_AT` timestamps. For more information, see [Data point usage](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion#data-point-usage), [Data points](https://www.braze.com/docs/user_guide/data/infrastructure/data_points), and [Cloud Data Ingestion best practices](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/best_practices).

**Important:**


By default, Cloud Data Ingestion counts toward the available rate limit, so if you're sending data using another method, the rate limit is combined between the Braze API and Cloud Data Ingestion.



## Why was I emailed: "Error in CDI Sync"?

This type of email usually means there's an issue with your CDI setup. Here are some common issues and how to fix them:

### CDI can't access the data warehouse or table using your credentials

This could mean the credentials in CDI are incorrect or are misconfigured on the data warehouse. For more information, refer to the setup steps on your [source page](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/sources).

### The table cannot be found

Try updating your integration with the correct database configuration or create matching resources on the data warehouse, such as `database/table`.

### The catalog cannot be found

The catalog set up in the integration doesn't exist in the Braze catalog. A catalog can be removed after the integration was set up. To resolve the issue, either update the integration to use a different catalog or create a new catalog that matches the catalog name in the integration.

## What are the "Database" and "Schema" fields for a Microsoft Fabric source?

Microsoft Fabric is a CDI data warehouse source, not a schema type. The **Database** and **Schema** fields tell Braze where in your Fabric warehouse to find your source table or view. For what to enter in each field, see [Fabric fields in Braze](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/sources/microsoft_fabric#fabric-fields).

## Why was I emailed: "Row errors in your CDI sync"?

This type of email means that some of your data could not be processed during the sync. To find out the specific error, you can review the logs in Braze by going to **CDI** > **Sync Log**.

## How do I fix "Time must be string in ISO8601 Format" in CDI setup?

This error means the event `time` value in your CDI payload is not in a supported datetime format.

For event and purchase payloads, format `time` as:

- An ISO 8601 string, or
- `yyyy-MM-dd'T'HH:mm:ss:SSSZ`

For data warehouse sources, if `time` is omitted, Braze uses `UPDATED_AT` as the event time.

For full payload requirements, refer to [Table setup for Cloud Data Ingestion](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/table_setup).

## How do I fix errors for Test Connection and support emails?

Test Connection runs on your data warehouse, so increasing warehouse capacity may improve its speed. Using a serverless SQL instance minimizes warm-up time and improves query throughput, but may result in slightly higher integration costs.

For error messages specific to your source, see the troubleshooting section on that source's page:

| Source | Troubleshooting |
| --- | --- |
| Snowflake | [Troubleshooting Snowflake](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/sources/snowflake#troubleshooting) |
| Amazon Redshift | [Troubleshooting Redshift](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/sources/amazon_redshift#troubleshooting) |
| Google BigQuery | [Troubleshooting BigQuery](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/sources/google_bigquery#troubleshooting) |
| Databricks | [Troubleshooting Databricks](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/sources/databricks#troubleshooting) |
| Microsoft Fabric | [Troubleshooting Microsoft Fabric](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/sources/microsoft_fabric#troubleshooting) |
| Amazon S3 | [Troubleshooting Amazon S3](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/sources/amazon_s3#troubleshooting) |
| Google Cloud Storage | [Troubleshooting Google Cloud Storage](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/sources/google_cloud_storage#troubleshooting) |
| Azure Blob Storage | [Troubleshooting Azure Blob Storage](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/sources/azure_blob_storage#troubleshooting) |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Troubleshooting by source" }

## How do I update my email alert preferences for CDI integrations?

Each integration has its own notification preference. Go to the CDI page and select the integration name you want to update. In the **Notification preferences** section you can update how you receive alerts regarding the selected integration.

## Why am I seeing an "Incorrect Integration Object" error?

This error occurs when you try to update notification preferences for a CDI integration, and two or more workspaces have integrations pointing to the same cloud storage bucket or folder. Each cloud storage location can only be used by one integration at a time.

To resolve this:

1. Identify which other workspace has a CDI integration using the same storage location.
2. Remove or reconfigure the conflicting integration in the other workspace.
3. After removing the conflict, you can update notification preferences.

The error should no longer appear, and you should be able to update your notification preferences successfully. If you're still experiencing issues, [open a support ticket](https://www.braze.com/docs/user_guide/administer/personal/braze_support).

## What happens if a future UPDATED_AT gets synced with an integration?

CDI uses `UPDATED_AT` to decide what data is new. After a future `UPDATED_AT` is synced, any data prior to that future date and time will not be processed. To fix this:

1. Correct `UPDATED_AT`.
2. Remove any old data that's already synced with Braze
3. Create a new integration to process that table again.

## Why doesn't "Rows Synced" match the number in my warehouse?

CDI uses `UPDATED_AT` to decide which records to pick up during a sync. Check out [this illustration](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion#how-it-works) to see how it works. At the beginning of a sync run, CDI queries your warehouse to get all records with `UPDATED_AT` later than the previously processed `UPDATED_AT` value. Records at the exact boundary timestamp may also be re-synced if new rows share that timestamp. Any record picked up at the time when the query executes is synced into Braze. Here are common cases when a record might not be synced:

- You're adding records to the table with an `UPDATED_AT` value that has already been processed.
- You're updating record values after they have been processed by a sync, but leaving `UPDATED_AT` unchanged. 
- You're adding or updating records while a sync is in progress. Depending on when the CDI query executes, there could be race conditions that lead to records not being picked up.

**Tip:**


To avoid these behaviors in the future, we recommend using monotonically increasing `UPDATED_AT` values and not updating the table during your scheduled sync run. 



## How do `UPDATED_AT` and `last_timestamp_synced` work for file storage syncs? {#updated-at-file-storage}

They don't determine what a file storage sync ingests. Syncs from Amazon S3, Google Cloud Storage, and Azure Blob Storage are event-driven: Braze ingests a file when your storage provider notifies Braze that a new file was added. File storage files don't use an `UPDATED_AT` column, and CDI processes only files that were added after the sync was created.

Keep the following in mind when you monitor a file storage sync:

- To see which files a run ingested, open the run from the **Sync Log** and select **View file names**. For file storage syncs, the run details show file names instead of an `UPDATED_AT` value.
- The [`last_timestamp_synced`](https://www.braze.com/docs/api/endpoints/cdi/get_job_sync_status) API field and the **Last "UPDATED_AT"** column in the **Sync Log** show the same value. For file storage syncs, don't use this value to tell which files Braze has processed.

For more information, see [Amazon S3](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/sources/amazon_s3#troubleshooting) and [Sync logs and observability](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/sync_logs).

## Do I need mostly distinct `UPDATED_AT` values for large CDI imports?

Yes. For high-volume runs (for example, more than approximately 10 million rows), make sure your source data has mostly distinct `UPDATED_AT` values. If too many rows share the same timestamp, CDI is more likely to re-select rows at boundary timestamps in later runs. This can increase duplicate syncs and data point consumption.

For more information about CDI boundary behavior, see [Avoid resyncing rows with duplicate timestamps](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/best_practices#avoid-resyncing-rows-with-duplicate-timestamps).

### Where do I run these SQL checks?

Run the checks directly in your data warehouse SQL editor, against the same table or view used by your CDI integration:

- Snowflake: **Projects** > **Worksheets** (for more information, see [Snowflake Worksheets](https://docs.snowflake.com/en/user-guide/ui-snowsight-worksheets-gs))
- Redshift: Query Editor v2 (for more information, see [Using Amazon Redshift Query Editor v2](https://docs.aws.amazon.com/redshift/latest/mgmt/query-editor-v2.html))
- BigQuery: BigQuery Studio SQL workspace (for more information, see [BigQuery Studio introduction](https://cloud.google.com/bigquery/docs/bigquery-studio-introduction))
- Databricks: SQL editor (SQL warehouse) (for more information, see [Databricks SQL editor](https://docs.databricks.com/en/sql/user/sql-editor/))
- Fabric: SQL query editor

Use this process before enabling or scaling a large sync:

1. Identify the exact CDI source table or view and the sync window you want to validate.
2. Open your warehouse SQL editor and select the same database and schema used by CDI, then use a role with read access to the source table or view.
3. Run the distinct timestamp count query to measure how many distinct `UPDATED_AT` values exist in that window.
4. Run the query that groups by `UPDATED_AT` and counts rows to find timestamps with unusually high row counts.
5. If many rows share identical timestamps, adjust your ingestion process so consecutive batches use progressively newer `UPDATED_AT` values, or increase timestamp precision so rows are more distributed.
6. Re-run both queries until concentration is reduced, then launch or scale your sync.
7. After launch, monitor **CDI** > **Sync Log** for unexpected re-sync volume at boundary timestamps.

Use checks like these in your warehouse:

```sql
SELECT
  COUNT(*) AS total_rows,
  COUNT(DISTINCT UPDATED_AT) AS distinct_timestamps,
  ROUND(COUNT(*) * 1.0 / NULLIF(COUNT(DISTINCT UPDATED_AT), 0), 2) AS avg_rows_per_timestamp
FROM YOUR_CDI_SOURCE_TABLE
WHERE UPDATED_AT >= CAST('2026-04-01 00:00:00' AS TIMESTAMP)
  AND UPDATED_AT < CAST('2026-04-02 00:00:00' AS TIMESTAMP);
```

```sql
SELECT
  UPDATED_AT,
  COUNT(*) AS rows_at_timestamp
FROM YOUR_CDI_SOURCE_TABLE
WHERE UPDATED_AT >= CAST('2026-04-01 00:00:00' AS TIMESTAMP)
  AND UPDATED_AT < CAST('2026-04-02 00:00:00' AS TIMESTAMP)
GROUP BY UPDATED_AT
ORDER BY rows_at_timestamp DESC
LIMIT 20;
```

If your warehouse doesn't support `LIMIT` (for example, Fabric), use an equivalent syntax such as `TOP`.

## Why can a CDI sync with a small number of rows still take several minutes?

A CDI sync includes a fixed startup period before row processing begins. Because this startup time is similar across sync sizes, a small sync can still take several minutes and may appear slower in rows per minute. Total sync time still depends on your source query complexity, data shape, and available capacity in your data warehouse. For more information, see [Cloud Data Ingestion sources](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/sources).

## During a sync, is the order preserved if multiple records share the same ID?

The processing order is not 100% predictable. For example, if there are multiple rows with the same `EXTERNAL_ID` in the table during a sync, we cannot guarantee which value will end up in the final profile. If you're updating the same `EXTERNAL_ID` with different attributes in the payload column, all changes are reflected when the sync is completed.

## Why are new users not being created from my CDI sync?

If your CDI integration has the **Update existing users only** option enabled, only users who already exist in Braze are updated, and new users are not created. This means that if a row in your sync table references an `EXTERNAL_ID` that doesn't match any existing Braze user, that row is skipped.

To create new users through CDI, turn off the **Update existing users only** toggle in your integration settings. Go to **Data Settings** > **Cloud Data Ingestion** and select an integration.

## Can I fetch row-level sync logs through the API?

No. The [List job sync status](https://www.braze.com/docs/api/endpoints/cdi/get_job_sync_status) endpoint returns run-level status only (status, timestamps, and row counts). It does not return row-level payloads or error reasons.

To inspect individual rows, open the **Run ID** in [Sync Log](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/sync_logs), or use **Export rows** on the run details page.

## Does CDI show who triggered a sync?

No. Sync Log and the List job sync status endpoint do not record whether a run started from the schedule, **Sync Now**, or the [Trigger a sync](https://www.braze.com/docs/api/endpoints/cdi/post_job_sync) endpoint.

## Do CDI syncs pause automatically after failed runs?

Run status in Sync Log (**Error**, **Partial Success**) describes a single run. Sync status on the syncs table (**Active**, **Paused**) controls whether new runs are scheduled. Check both when you troubleshoot.

Some configuration problems pause a sync. For visual mapper syncs, if a mapped column is removed from your source, the sync run fails and the sync is paused. For more information, see [Handling schema changes](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/visual_mapper#handling-schema-changes).

To get alerts for zero-row successful runs or for row-level failures above a threshold, configure notifications when you create or edit the sync. For more information, see [Notifications](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/sync_logs#notifications).

## Why does preview data differ from what a sync run processes?

**Preview and validate** is a read-only check of your data definition. It is not the same query window as a production sync run.

- For the visual mapper, preview shows the first 10 rows of the columns you mapped. For more information, see [Preview and validate](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/visual_mapper#step-4-preview-and-validate).
- For the SQL editor, preview shows up to 100 rows and validates required columns. For more information, see [Preview and validate your query](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/sql_editor#step-4-preview-and-validate-your-query).
- Production warehouse syncs select rows using `UPDATED_AT` (and related boundary behavior), so rows you see in preview can be skipped, re-synced, or not yet eligible depending on timestamps. For more information, see [Why doesn't "Rows Synced" match the number in my warehouse?](#why-doesnt-rows-synced-match-the-number-in-my-warehouse).

If preview succeeds but catalog syncs fail, confirm the catalog still exists in Braze and matches the name in your integration. For more information, see [The catalog cannot be found](#the-catalog-cannot-be-found).

If preview succeeds but runs fail after a column rename or removal, review schema-change behavior for the visual mapper in [Handling schema changes](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/visual_mapper#handling-schema-changes), and confirm required column names match [Table setup for Cloud Data Ingestion](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/table_setup).

## What are the security measures for CDI?

### Our measures

Braze has the following measures in place for CDI:

- All credentials are encrypted within our database, and only certain employees have authenticated access to them.
- We use encrypted connections to get data to customer warehouses.
- We make requests to the Braze API endpoints using the same API keys and TLS connections that we recommend our customers use.
- We regularly update our libraries and get any security patches.

### Your measures

We recommend you and your team set up the following security measures on your side: 

- Restrict credential access to the minimum required for CDI to operate. This is because we need to be able to run select (and count) on the specific tables and views.
- Restrict the IPs that can access the tables to the officially published Braze IPs. Each [source page](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/sources) lists the IPs to allow for that source.
