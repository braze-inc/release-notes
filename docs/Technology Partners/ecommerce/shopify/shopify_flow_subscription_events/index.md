# Shopify subscription events with Shopify Flow

> The Braze Shopify integration doesn't process Shopify subscription contracts. Instead, use Shopify Flow to send subscription contract changes to Braze as subscription events, so that each contract appears in the Subscriptions panel of each user profile and can be used in segmentation and messaging. For the event schemas, see [Subscription events](https://www.braze.com/docs/user_guide/data/activation/events/recommended_events/subscription_events).

## Prerequisites

| Requirement | Description |
| --- | --- |
| Braze Shopify integration | Your store must be connected to the Braze workspace through the [Shopify integration](https://www.braze.com/docs/partners/ecommerce/shopify/shopify_standard_integration/). The workflows identify customers through the `shopify_customer_id` alias that the integration maintains. |
| Subscription events | [Subscription events](https://www.braze.com/docs/user_guide/data/activation/events/recommended_events/subscription_events) must be available in your workspace. |
| Shopify Flow | [Shopify Flow](https://help.shopify.com/en/manual/shopify-flow) must be installed. The [Send HTTP request](https://help.shopify.com/en/manual/shopify-flow/reference/actions/send-http-request) action isn't available on Shopify's Basic plan. |
| A subscriptions app | Shopify Subscriptions or another app that creates Shopify subscription contracts. Flow's subscription triggers fire for every contract created through Shopify's subscription APIs, whichever app creates it. |
| Braze REST API key | A key with the `users.track` permission, and your workspace's [REST endpoint](https://www.braze.com/docs/api/basics/#endpoints). |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Prerequisites" }

## How customers are matched

Each event is sent with a [user alias](https://www.braze.com/docs/api/objects_filters/user_alias_object/) whose label is `shopify_customer_id` and whose name is the Shopify customer ID. The Shopify integration adds this alias to a customer's profile the first time it processes an order, a checkout, or a customer update for them, whatever external ID type you chose in the integration settings. Because the workflows use the alias instead of the external ID, the same workflows work for stores on the Shopify customer ID, on a hashed email, or on a custom external ID, with no changes.

If a subscription event arrives before the integration has processed the customer, Braze creates an alias-only profile for it. The integration merges that profile into the customer's identified profile when it processes their next order or update.

**Note:**


If your workspace has [multiple stores](https://www.braze.com/docs/partners/ecommerce/shopify/multiple_stores/) connected, replace `shopify_customer_id` in each workflow body with `shopify_customer_id_{{storename}}`. `storename` is your Shopify store subdomain.



## Set up subscription events

### Step 1: Create a REST API key

In Braze, go to **Settings** > **APIs and Identifiers** and create a [REST API key](https://www.braze.com/docs/api/basics/#creating-rest-api-keys) with the `users.track` permission. Note your workspace's REST endpoint, for example `https://rest.iad-01.braze.com`.

### Step 2: Store the key as a Flow secret

In your Shopify admin, go to **Apps** > **Flow** > **Settings** > **Secrets** and add a secret named `braze_rest_key` with your API key as the value. The workflows reference it as `{{ secrets.braze_rest_key }}`, so Flow never shows the key in the editor or in run logs.

### Step 3: Create the workflows

In Flow, create three workflows. Each one is a trigger and a **Send HTTP request** action.

| Workflow | Flow trigger | Braze event |
| --- | --- | --- |
| Braze - subscription created | Subscription contract created | `ecommerce.subscription_created` |
| Braze - subscription updated or cancelled | Subscription contract updated | `ecommerce.subscription_updated`, or `ecommerce.subscription_cancelled` when the contract's status is cancelled, expired, or failed |
| Braze - subscription charged | Subscription billing attempt success | `ecommerce.subscription_charged` |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="Workflows" }

### Step 4: Configure the request

In each **Send HTTP request** step, set the method to `POST` and the URL to `https://YOUR_REST_ENDPOINT/users/track`, with your REST endpoint as the host. Add two headers: `Content-Type` with the value `application/json`, and `Authorization` with the value `Bearer {{ secrets.braze_rest_key }}`. Then paste the body for that workflow from [Workflow reference](#workflow-reference).

### Step 5: Turn on the workflows

Turn on all three workflows. Flow's **Run test** only simulates a run and doesn't send the request, so verify the setup with a real subscription.

**Important:**


Turn on all three workflows together. If one workflow identifies the customer differently from the others, the same subscription can end up on two profiles.



### Step 6: Verify

1. Create a test subscription in your store.
2. In Flow, go to **Recent runs**, open the run for **Braze - subscription created**, and expand **Step data** for the **Send HTTP request** step. A successful request shows `"events_processed":1` and `"recommended_events_processed":1` in the output body.
3. In Braze, go to **Audience** > **Search Users** and search for `shopify_customer_id:<Shopify customer ID>`. Open the **Commerce** tab. The subscription appears in the **Subscriptions** panel within a few minutes.

## Event coverage

| Braze event | Sent by | Notes |
| --- | --- | --- |
| `ecommerce.subscription_created` | Subscription contract created | Status is `active` or `pending`. |
| `ecommerce.subscription_updated` | Subscription contract updated | Flow doesn't expose what changed, so `change_type` is `paused` when the contract is paused and `other` otherwise. Shopify also fires this trigger right after a contract is created, so a created event is followed by an updated event. |
| `ecommerce.subscription_cancelled` | Subscription contract updated | Sent instead of the updated event when the status is `cancelled`, `expired`, or `failed`; `cancellation_type` carries the same value. |
| `ecommerce.subscription_charged` | Subscription billing attempt success | `order_id` is the order Shopify creates for the charge; `total_value` is the order total. |
| `ecommerce.subscription_activated` | Not sent | Flow has no trigger for a resumed contract. A resumed contract arrives as an updated event with status `active`. |
| `ecommerce.subscription_charge_scheduled` | Not sent | Flow has no trigger for an upcoming charge. |
| `ecommerce.subscription_gifted` | Not sent | Shopify has no gifted subscription state. |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="Event coverage" }

Failed billing attempts can be sent as `ecommerce.subscription_updated` with `change_type` set to `payment_failed` by adding a fourth workflow on the **Subscription billing attempt failure** trigger with the charged workflow's body adjusted accordingly.

## Workflow reference

All three actions use the method `POST`, the URL `https://YOUR_REST_ENDPOINT/users/track`, and the headers `Content-Type: application/json` and `Authorization: Bearer {{ secrets.braze_rest_key }}`. The bodies use Flow's Liquid variables for the trigger. The `source` property is `shopify_flow` so that these events can be told apart from events sent by other integrations.

**Braze - subscription created**


Trigger: **Subscription contract created**

```liquid
{"events":[{"user_alias":{"alias_label":"shopify_customer_id","alias_name":"{{ customer.legacyResourceId }}"},"_update_existing_only":false,"name":"ecommerce.subscription_created","time":"{{ subscriptionContract.createdAt }}","properties":{"subscription_id":"{{ subscriptionContract.id | split: "/" | last }}","platform":"shopify","status":"{{ subscriptionContract.status | downcase }}","source":"shopify_flow","started_at":"{{ subscriptionContract.createdAt }}","next_charge_date":"{{ subscriptionContract.nextBillingDate }}","billing_interval":"{{ subscriptionContract.billingPolicy.interval | downcase }}","billing_interval_count":{{ subscriptionContract.billingPolicy.intervalCount }},"currency":"{{ subscriptionContract.currencyCode }}","products":[{% for line in subscriptionContract.lines %}{"product_id":"{{ line.productId | split: "/" | last }}","product_name":"{{ line.title }}","variant_id":"{{ line.variantId | split: "/" | last }}","quantity":{{ line.quantity }},"price":{{ line.currentPrice.amount }}}{% unless forloop.last %},{% endunless %}{% endfor %}]}}]}
```




**Braze - subscription updated or cancelled**


Trigger: **Subscription contract updated**

```liquid
{% if subscriptionContract.status == "CANCELLED" or subscriptionContract.status == "EXPIRED" or subscriptionContract.status == "FAILED" %}{"events":[{"user_alias":{"alias_label":"shopify_customer_id","alias_name":"{{ customer.legacyResourceId }}"},"_update_existing_only":false,"name":"ecommerce.subscription_cancelled","time":"{{ subscriptionContract.updatedAt }}","properties":{"subscription_id":"{{ subscriptionContract.id | split: "/" | last }}","platform":"shopify","status":"{{ subscriptionContract.status | downcase }}","cancellation_type":"{{ subscriptionContract.status | downcase }}","cancelled_at":"{{ subscriptionContract.updatedAt }}","source":"shopify_flow","currency":"{{ subscriptionContract.currencyCode }}","products":[{% for line in subscriptionContract.lines %}{"product_id":"{{ line.productId | split: "/" | last }}","product_name":"{{ line.title }}","variant_id":"{{ line.variantId | split: "/" | last }}","quantity":{{ line.quantity }},"price":{{ line.currentPrice.amount }}}{% unless forloop.last %},{% endunless %}{% endfor %}]}}]}{% else %}{"events":[{"user_alias":{"alias_label":"shopify_customer_id","alias_name":"{{ customer.legacyResourceId }}"},"_update_existing_only":false,"name":"ecommerce.subscription_updated","time":"{{ subscriptionContract.updatedAt }}","properties":{"subscription_id":"{{ subscriptionContract.id | split: "/" | last }}","platform":"shopify","status":"{{ subscriptionContract.status | downcase }}","change_type":"{% if subscriptionContract.status == "PAUSED" %}paused{% else %}other{% endif %}",{% if subscriptionContract.nextBillingDate %}"next_charge_date":"{{ subscriptionContract.nextBillingDate }}",{% endif %}"billing_interval":"{{ subscriptionContract.billingPolicy.interval | downcase }}","billing_interval_count":{{ subscriptionContract.billingPolicy.intervalCount }},"currency":"{{ subscriptionContract.currencyCode }}","source":"shopify_flow","products":[{% for line in subscriptionContract.lines %}{"product_id":"{{ line.productId | split: "/" | last }}","product_name":"{{ line.title }}","variant_id":"{{ line.variantId | split: "/" | last }}","quantity":{{ line.quantity }},"price":{{ line.currentPrice.amount }}}{% unless forloop.last %},{% endunless %}{% endfor %}]}}]}{% endif %}
```




**Braze - subscription charged**


Trigger: **Subscription billing attempt success**

```liquid
{"events":[{"user_alias":{"alias_label":"shopify_customer_id","alias_name":"{{ subscriptionContract.customer.legacyResourceId }}"},"_update_existing_only":false,"name":"ecommerce.subscription_charged","time":"{{ order.createdAt }}","properties":{"subscription_id":"{{ subscriptionContract.id | split: "/" | last }}","platform":"shopify","status":"{{ subscriptionContract.status | downcase }}","order_id":"{{ order.id | split: "/" | last }}","charge_id":"{{ subscriptionBillingAttempt.id | split: "/" | last }}","source":"shopify_flow",{% if subscriptionContract.nextBillingDate %}"next_charge_date":"{{ subscriptionContract.nextBillingDate }}",{% endif %}"billing_interval":"{{ subscriptionContract.billingPolicy.interval | downcase }}","billing_interval_count":{{ subscriptionContract.billingPolicy.intervalCount }},"currency":"{{ order.currencyCode }}","total_value":{{ order.totalPriceSet.shopMoney.amount }},"products":[{% for line in subscriptionContract.lines %}{"product_id":"{{ line.productId | split: "/" | last }}","product_name":"{{ line.title }}","variant_id":"{{ line.variantId | split: "/" | last }}","quantity":{{ line.quantity }},"price":{{ line.currentPrice.amount }}}{% unless forloop.last %},{% endunless %}{% endfor %}]}}]}
```




You can add optional properties from the [event schemas](https://www.braze.com/docs/user_guide/data/activation/events/recommended_events/subscription_events#event-schemas), such as `plan_name` or `manage_url`, from any variable the trigger exposes. Keep the body valid JSON: Braze rejects an event whose properties don't match the schema, and the run output shows the field that failed.

## Troubleshooting

| Symptom | Cause |
| --- | --- |
| Run output shows status 401 | The secret value isn't a valid API key, or the secret name in the header doesn't match. |
| Run output shows `"errors"` with a property name | The body doesn't match the event schema. Compare the property with [Subscription events](https://www.braze.com/docs/user_guide/data/activation/events/recommended_events/subscription_events). |
| Braze accepted the event but the profile has no subscription | Wait a few minutes, then search by alias (`shopify_customer_id:<customer ID>`). If the alias profile has no external ID, the integration hasn't processed this customer yet; the profiles merge on their next order or update. |
| The same subscription appears on two profiles | One workflow still sends `external_id`. Use the bodies in this article for all three workflows. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Troubleshooting" }
