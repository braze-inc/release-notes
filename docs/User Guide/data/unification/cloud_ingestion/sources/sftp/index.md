# Cloud Data Ingestion for SFTP

> This page covers how to sync data to Braze over SFTP using Cloud Data Ingestion (CDI): how the Braze-hosted SFTP endpoint works, how to connect the source and create a sync in Braze, and the file format for each data type.

**Important:**


Cloud Data Ingestion for SFTP is coming soon to early access. Contact your Braze account manager if you're interested in participating in the early access. Because this feature isn't in early access yet, the integration steps may change before release.



## How it works

With SFTP as a CDI source, Braze hosts the SFTP endpoint. You (or a system that produces your files) connect with an SFTP client and upload files to a folder Braze provides. You don't need to run your own SFTP server or any additional cloud storage.

SFTP integrations are event-driven rather than scheduled. When a new file is uploaded to the sync's folder, Braze ingests it using the same processing as other file storage sources, such as Amazon S3, Google Cloud Storage, and Azure Blob Storage.

The integration requires the following:

- An SSH key pair for authentication. You keep the private key and provide the public key to Braze.
- An SFTP client, or a system that can upload files over SFTP, with outbound access to the Braze SFTP endpoint.

### SFTP definitions

| Term | Definition |
| --- | --- |
| SFTP | SSH File Transfer Protocol, a protocol for transferring files over an encrypted SSH connection. |
| SSH key pair | A public key and a private key used together to authenticate without a password. The public key is shared with Braze; the private key stays with you. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="SFTP definitions" }

## Prerequisites

Before you create the source in Braze, generate an SSH key pair. Braze authenticates SFTP connections with SSH public keys only; password authentication isn't supported.

Keep the private key secure. If the private key is lost or compromised, you can replace the public key on the source in Braze.

## Set up Cloud Data Ingestion in Braze {#setting-up-cloud-data-ingestion-in-braze}

1. First, create a new source in the Braze dashboard. Go to **Data Settings** > **Cloud Data Ingestion** > **Sources**, select **Add data source**, and then select **SFTP**.
2. Enter a source name. The source name becomes the folder you upload files to and can't be changed later.
3. In the **SFTP connection details** section, enter a credential name. **SSH public key** is the only authentication method.
4. Configure your SFTP client with the **Braze host** and **Port** shown on this page.
5. Enter a username and paste your SSH public key. Braze prefixes the username with an identifier for your workspace; you choose the rest. Then select **Connect to source**.
6. Next, create a new sync. Go to **Data Settings** > **Cloud Data Ingestion** > **Syncs** and select **Create data sync**.
7. Enter a sync name, select your SFTP source, and select a data type. The sync name becomes the subfolder for this sync's files and can't be changed later.
8. Optionally, select **Start test** under **Test connection** to confirm your SFTP client can reach the sync's folder. Braze creates the folder, and files you upload from your client appear in the preview. After you start the test, you can't change the sync name, data source, or data type.
9. Add contact email addresses for notifications. Optionally, turn on notifications for user-level errors and sync successes.
10. Review the summary and create the sync.

To start syncing, connect with your SFTP client using the host, port, username, and your private key, then upload files to the sync's subfolder. Braze imports new files as they're uploaded.

## Required file formats {#required-file-formats}

Cloud Data Ingestion supports JSON, CSV, and Parquet files. The required columns depend on the data type. Braze doesn't enforce any additional filename requirements beyond what's enforced by your file storage provider. Filenames should be unique, and appending a timestamp helps ensure uniqueness.

**Note:**


Unlike with data warehouse sources, the `UPDATED_AT` column is neither required nor supported for file storage syncs.



For examples of all supported file types, see the sample files in [braze-examples](https://github.com/braze-inc/braze-examples/tree/main/cloud-data-ingestion/braze-examples/payloads/file_storage).

Select the tab for the data type you want to sync.




Each row requires exactly one user identifier and a `PAYLOAD` column. A source file may contain rows with different identifier types, but each individual row should only use one.

| Identifier | Description |
| --- | --- |
| `EXTERNAL_ID` | This identifies the user you want to update. This should match the `external_id` value used in Braze. |
| `ALIAS_NAME` and `ALIAS_LABEL` | These two columns create a user alias object. `alias_name` should be a unique identifier, and `alias_label` specifies the type of alias. Users may have multiple aliases with different labels, but only one `alias_name` per `alias_label`. |
| `BRAZE_ID` | The Braze user identifier. This is generated by the Braze SDK, and new users cannot be created using a Braze ID through Cloud Data Ingestion. To create new users, specify an external user ID or user alias. |
| `EMAIL` | The user's email address. If multiple profiles with the same email address exist, the most recently updated profile is prioritized for updates. If you include both email and phone, Braze uses the email as the primary identifier. |
| `PHONE` | The user's phone number. If multiple profiles with the same phone number exist, the most recently updated profile is prioritized for updates. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="File storage user identifiers" }

The `PAYLOAD` column contains a JSON string of the fields you want to sync to the user in Braze, following the [user attributes object](https://www.braze.com/docs/api/objects_filters/user_attributes_object) format.

**JSON example**

``` json
{"external_id":"s3-qa-0","payload":"{\"name\": \"GT896\", \"age\": 74, \"subscriber\": true, \"retention\": {\"previous_purchases\": 21, \"vip\": false}, \"last_visit\": \"2023-08-08T16:03:26.600803\"}"}
{"external_id":"s3-qa-1","payload":"{\"name\": \"HSCJC\", \"age\": 86, \"subscriber\": false, \"retention\": {\"previous_purchases\": 0, \"vip\": false}, \"last_visit\": \"2023-08-08T16:03:26.600824\"}"}
{"external_id":"s3-qa-2","payload":"{\"name\": \"YTMQZ\", \"age\": 43, \"subscriber\": false, \"retention\": {\"previous_purchases\": 23, \"vip\": true}, \"last_visit\": \"2023-08-08T16:03:26.600831\"}"}
```

**CSV example**

```plaintext
external_id,payload
s3-qa-load-0-d0daa196-cdf5-4a69-84ae-4797303aee75,"{""name"": ""SNXIM"", ""age"": 54, ""subscriber"": true, ""retention"": {""previous_purchases"": 19, ""vip"": true}, ""last_visit"": ""2023-08-08T16:03:26.598806""}"
s3-qa-load-1-d0daa196-cdf5-4a69-84ae-4797303aee75,"{""name"": ""0J747"", ""age"": 73, ""subscriber"": false, ""retention"": {""previous_purchases"": 22, ""vip"": false}, ""last_visit"": ""2023-08-08T16:03:26.598816""}"
```

**Important:**


Every line in your source file must contain valid JSON, or the file is skipped.






Custom events use the same user identifier columns as user attributes. The `PAYLOAD` column follows the [events object](https://www.braze.com/docs/api/objects_filters/event_object) format.

``` json
{"external_id":"s3-qa-0","payload":"{\"app_id\": \"YOUR_APP_ID\", \"name\": \"view-206\", \"time\": \"2024-04-02T14:34:08\", \"properties\": {\"bool_value\": false, \"preceding_event\": \"unsubscribe\", \"important_number\": 206}}"}
{"external_id":"s3-qa-1","payload":"{\"app_id\": \"YOUR_APP_ID\", \"name\": \"view-206\", \"time\": \"2024-04-02T14:34:08\", \"properties\": {\"bool_value\": false, \"preceding_event\": \"unsubscribe\", \"important_number\": 206}}"}
```

**Important:**


Every line in your source file must contain valid JSON, or the file is skipped.






Purchase events use the same user identifier columns as user attributes. The `PAYLOAD` column follows the [purchases object](https://www.braze.com/docs/api/objects_filters/purchase_object) format.

``` json
{"external_id":"s3-qa-0","payload":"{\"app_id\": \"YOUR_APP_ID\", \"product_id\": \"product-11\", \"currency\": \"BSD\", \"price\": 8.511527858335066, \"time\": \"2024-04-02T14:34:08\", \"quantity\": 19, \"properties\": {\"is_a_boolean\": true, \"important_number\": 40, \"preceding_event\": \"click\"}}"}
{"external_id":"s3-qa-1","payload":"{\"app_id\": \"YOUR_APP_ID\", \"product_id\": \"product-11\", \"currency\": \"BSD\", \"price\": 8.511527858335066, \"time\": \"2024-04-02T14:34:08\", \"quantity\": 19, \"properties\": {\"is_a_boolean\": true, \"important_number\": 40, \"preceding_event\": \"click\"}}"}
```

**Important:**


Every line in your source file must contain valid JSON, or the file is skipped.






Catalog files use different identifiers than user data files. Before you create a catalog sync, create the target catalog in Braze. For the full catalog workflow, see [Sync and delete catalog data](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/sync_catalogs_data).

| Column | Required | Description |
| --- | --- | --- |
| `ID` | Yes | The unique identifier for the catalog item. Used to create, update, or delete the item in Braze. |
| `PAYLOAD` | Yes | A JSON string of the catalog fields and values to sync. Must match the schema of your catalog in Braze. |
| `DELETED` | No | When `true`, the catalog item with the matching `ID` is removed from the catalog in Braze. Omit this column or set to `false` for create or update operations. |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="File storage catalog identifiers" }

**JSON example**

```jsonl
{"id":"85","payload":"{\"product_name\":\"Product 85\",\"price\":85.85}"}
{"id":"86","payload":"{\"product_name\":\"Product 86\",\"price\":86.86}"}
{"id":"1","payload":"{\"product_name\":\"Product 1\",\"price\":1.01}","deleted":true}
```

**CSV example with the `DELETED` column**

```plaintext
ID,PAYLOAD,DELETED
85,"{""product_name"": ""Product 85"", ""price"": 85.85}",false
86,"{""product_name"": ""Product 86"", ""price"": 86.86}",false
1,"{""product_name"": ""Product 1"", ""price"": 1.01}",true
```

**CSV example without the `DELETED` column**

```plaintext
ID,PAYLOAD
85,"{""product_name"": ""Product 85"", ""price"": 85.85}"
86,"{""product_name"": ""Product 86"", ""price"": 86.86}"
```




Before you create a data object sync, create the data object type and its fields in Braze. For the full workflow, see [Sync data objects](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/sync_data_objects).

Unlike data warehouse sources, file storage sources carry the data object fields in a `PAYLOAD` column rather than one column per field.

| Column | Required | Description |
| --- | --- | --- |
| `OBJECT_ID` | Yes | The identifier of the data object record. Used to create, update, or delete the record in Braze. |
| `PAYLOAD` | Yes | A JSON string of the fields and values to sync. Each key must match a field defined on the data object type in Braze, including its casing. |
| `DELETED` | No | When `true`, the record with the matching `OBJECT_ID` is deleted in Braze. Omit this column or set it to `false` for create or update operations. |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="File storage data object columns" }

**JSON example**

```jsonl
{"object_id":"acct-001","payload":"{\"name\":\"Acme Corp\",\"team_id\":42}"}
{"object_id":"acct-002","payload":"{\"name\":\"Initech\",\"team_id\":17}"}
{"object_id":"acct-003","payload":"{\"name\":\"Hooli\",\"team_id\":5}","deleted":true}
```

**CSV example**

```plaintext
OBJECT_ID,PAYLOAD,DELETED
acct-001,"{""name"": ""Acme Corp"", ""team_id"": 42}",false
acct-002,"{""name"": ""Initech"", ""team_id"": 17}",false
acct-003,"{""name"": ""Hooli"", ""team_id"": 5}",true
```




Use this sync to connect users to data object records, such as linking users to the accounts they belong to. Create the relationship in Braze before you sync it.

Each row needs `OBJECT_ID` plus at least one user identifier.

| Column | Required | Description |
| --- | --- | --- |
| `OBJECT_ID` | Yes | The identifier of the data object record the user is related to. |
| `EXTERNAL_ID` | Yes, at least one user identifier per row | Matches the `external_id` used in Braze. |
| `ALIAS_NAME` and `ALIAS_LABEL` | Yes, at least one user identifier per row | Both columns together identify the user by alias. |
| `EMAIL` | Yes, at least one user identifier per row | The user's email address. |
| `PHONE` | Yes, at least one user identifier per row | The user's phone number. |
| `PAYLOAD` | No | A JSON string of the fields and values on the relationship itself. |
| `DELETED` | No | When `true`, the relationship between the record and the user is removed. |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="File storage data object user relationship columns" }

**Important:**


`BRAZE_ID` is not supported for user relationship syncs, unlike user attribute syncs. Use one of the identifiers listed previously.



**JSON example**

```jsonl
{"object_id":"acct-001","external_id":"user-1","payload":"{\"role\":\"admin\"}"}
{"object_id":"acct-001","email":"someone@example.com","payload":"{\"role\":\"member\"}"}
{"object_id":"acct-002","external_id":"user-9","deleted":true}
```




Use this sync to connect data object records to each other, such as linking accounts to their parent accounts. Create the relationship in Braze before you sync it.

| Column | Required | Description |
| --- | --- | --- |
| `OBJECT_ID` | Yes | The record the relationship starts from. |
| `RELATED_OBJECT_ID` | Yes | The record the relationship points to. |
| `PAYLOAD` | No | A JSON string of the fields and values on the relationship itself. |
| `DELETED` | No | When `true`, the relationship between the two records is removed. |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="File storage data object relationship columns" }

**JSON example**

```jsonl
{"object_id":"acct-001","related_object_id":"acct-010","payload":"{\"tier\":\"parent\"}"}
{"object_id":"acct-001","related_object_id":"acct-011","payload":"{\"tier\":\"parent\"}"}
{"object_id":"acct-002","related_object_id":"acct-020","deleted":true}
```




Canvas triggers power zero-copy personalization. For the destination Canvas setup and considerations, see [Zero-copy personalization](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/zero_copy_sync).

| Field | Required | Description |
| --- | --- | --- |
| `EXTERNAL_ID` | Yes, one of `external_id` or `alias_name` and `alias_label` | This identifies the user you want to update. This should match the `external_id` value used in Braze. |
| `ALIAS_NAME` and `ALIAS_LABEL` | Yes, one of `external_id` or `alias_name` and `alias_label` | These two columns create a user alias object. `alias_name` should be a unique identifier, and `alias_label` specifies the type of alias. Users may have multiple aliases with different labels, but only one `alias_name` per `alias_label`. |
| `PROPERTIES` | Yes | JSON string of fields to make available as personalization properties in your Canvas. This should contain user-specific information. |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="File storage Canvas trigger fields" }

To get started, select the **Canvas Triggers** data type when creating a new sync.




To delete user profiles in Braze using files in your source bucket:

1. Create a new Cloud Data Ingestion sync, using the same setup as for other syncs.
2. When configuring the sync in Braze, set **Data Type** to **Delete Users**.
3. Upload files to your source bucket that contain only user identifier columns. Do not include a `PAYLOAD` column—the sync fails if payload is present, to avoid accidental deletions.

Each row in the file must identify exactly one user using one of:

| Identifier | Description |
| --- | --- |
| `EXTERNAL_ID` | Matches the `external_id` used in Braze. |
| `ALIAS_NAME` and `ALIAS_LABEL` | Both columns together identify the user by alias. |
| `BRAZE_ID` | Braze-generated user ID (existing users only). |
{: .reset-td-br-1 .reset-td-br-2 aria-label="File storage user deletion identifiers" }

**JSON example**

```jsonl
{"external_id":"user-to-delete-001"}
{"external_id":"user-to-delete-002"}
{"braze_id":"braze-id-from-profile"}
```

**CSV example**

```plaintext
external_id
user-to-delete-001
user-to-delete-002
```

When the sync runs, Braze processes new files in the bucket and deletes the corresponding user profiles.

**Important:**


Deleting users is permanent and cannot be undone. Include only users you intend to remove. For more details, see [Delete users with Cloud Data Ingestion](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/delete_users).







## Things to know {#things-to-know}

- CDI processes only files that are uploaded after the sync is created. Files uploaded during a connection test, or before the sync is created, aren't imported. To ingest them, re-upload them after creating the sync.
- The sync's folder is temporary until you create the sync. If you leave the sync setup before creating it, the folder is deleted.
- Each SFTP source has its own username and public key. Credentials can't be shared across sources.
- Source and sync names are used as folder names, must be unique within a workspace, and can't be changed after creation.
- SFTP syncs don't have a **Data definition** step. Braze reads files from the sync's subfolder, so there is no folder path or queue to configure.

- Files added to the source bucket or container should not exceed 512&nbsp;MB. This limit applies to Amazon S3, Google Cloud Storage, and Azure Blob Storage. Files larger than 512&nbsp;MB result in an error and are not synced to Braze. Azure Blob Storage itself allows much larger files, but CDI applies the same 512&nbsp;MB limit across all file storage sources.
- While there is no additional limit on the number of rows per file, Braze recommends using smaller files to improve how fast your syncs run. For example, a 500&nbsp;MB file would take considerably longer to ingest than five separate 100&nbsp;MB files.
- There's no additional limit on the number of files uploaded in a given time.
- Ordering isn't supported in or between files. Braze recommends batching updates periodically if you're monitoring for any expected race conditions.
- CDI only processes files that are added after the sync is created. You can use existing files to validate that Braze can access your bucket and detect files to ingest, but they are not synced to Braze. To have CDI process them, re-upload to the source bucket any existing files that you want synced.


## Related pages

- [Table setup](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/table_setup) for required columns and payload formatting
- [Best practices](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/best_practices) for sync scheduling and data point efficiency
- [Sync logs and observability](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/sync_logs) for monitoring sync runs
- [FAQ](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion/faqs) for common questions across all sources

