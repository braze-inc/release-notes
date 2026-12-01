# Troubleshoot item recommendations

> Use this page when an item recommendation fails to train. For model quality, see [Item recommendation analytics](https://www.braze.com/docs/user_guide/brazeai/item_recommendations/viewing_analytics).

When training fails, Braze emails the person who created the recommendation and shows a banner on the recommendation page. The banner tells you why training failed.

## Start here: Match your banner

| Banner | Go to |
| --- | --- |
| "Unable to create recommendation" | [Not enough event data](#not-enough-event-data) |
| "The recommendation was unable to train because the selection was deleted." | [Selection was deleted](#selection-was-deleted) |
| "The recommendation was unable to train because the selection is still processing." | [Selection is still processing](#selection-is-still-processing) |
| "The recommendation was unable to train because the selection contains liquid." | [Selection contains Liquid](#selection-contains-liquid) |
| "The Recommendation was unable to build due to an unexpected error" | [Unexpected error](#unexpected-error) |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Item recommendation training failures" }

## Not enough event data {#not-enough-event-data}

**Symptom:** The banner says "Unable to create recommendation" and that Braze couldn't find enough event data.

Braze did not find enough usable event data to create the recommendation. This usually means one of the following:

- The **Property Name** does not point to the field that holds the item ID. See [Property name requirements](https://www.braze.com/docs/user_guide/brazeai/item_recommendations/creating_recommendations/ai#requirements).
- The wrong catalog is selected, so the IDs in your events do not match any item in it.
- Too few of the selected events have been received for items in the catalog or selection.
- For a trending recommendation, no items had enough recent activity to count as trending.

To fix this, check the property name, the catalog, and the selection. Then, build the recommendation again.

## Selection was deleted {#selection-was-deleted}

**Symptom:** The banner says the selection was deleted.

The selection that filters this recommendation no longer exists. Choose another selection or remove the selection, then build again. Until you do, the recommendation is disabled and messages that use it are not sent.

## Selection is still processing {#selection-is-still-processing}

**Symptom:** The banner says the selection is still processing.

The selection was created or changed, and Braze has not finished processing it. Wait for the selection to finish, then build again. Until you do, the recommendation is disabled and messages that use it are not sent.

## Selection contains Liquid {#selection-contains-liquid}

**Symptom:** The banner says the selection contains Liquid.

A selection that uses Liquid in its filters can't be used to train a recommendation. Remove the Liquid from the selection or choose a different selection, then build again. Until you do, the recommendation is disabled and messages that use it are not sent.

## Unexpected error {#unexpected-error}

**Symptom:** The banner says the recommendation was unable to build due to an unexpected error.

Something went wrong inside Braze. First, check that the catalog this recommendation uses still exists. If it was deleted, select an existing catalog and build again. Otherwise, build again. If the error repeats, contact [Braze Support](https://www.braze.com/docs/user_guide/administer/personal/braze_support).

## What happens to an active recommendation {#what-happens-to-an-active-recommendation}

Recommendations retrain automatically. If a retrain fails because of the event data or an unexpected error, Braze keeps serving the results from the last successful training, and messages that use the recommendation continue to be sent as long as the catalog still exists. If the catalog was deleted, messages that use the recommendation are not sent. The banner shows why the retrain failed, so you can fix the configuration.

If a retrain fails because the selection was deleted, is still processing, or contains Liquid, Braze disables the recommendation. Messages that use it are not sent until you fix the selection and build again.

A recommendation that has never finished training has no results to serve.
