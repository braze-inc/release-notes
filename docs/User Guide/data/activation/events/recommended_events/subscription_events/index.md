# Subscription events

> Use subscription recommended events to record when a recurring subscription is created, activated, charged, changed, or cancelled. Braze validates each event, keeps the current state of each subscription on the user profile, and makes that state available for segmentation and messaging.

## How subscription events work

Subscription events are [eCommerce recommended events](https://www.braze.com/docs/user_guide/data/activation/events/recommended_events#ecommerce-recommended-events) with predefined names and property schemas. You can send them through the [`/users/track` endpoint](https://www.braze.com/docs/api/endpoints/user_data/post_user_track), [Cloud Data Ingestion](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion), [CSV import](https://www.braze.com/docs/user_guide/audience/manage_audience/import_users/csv_import#build-your-csv), or the [Braze SDKs](https://www.braze.com/docs/developer_guide/analytics/logging_ecommerce_events#manual-logging-with-logcustomevent) with `logCustomEvent`.

Braze identifies each subscription by its `platform` and `subscription_id` together.

| Event | Dashboard name | Send it when |
| --- | --- | --- |
| `ecommerce.subscription_created` | **Subscription created** | A customer creates a subscription. |
| `ecommerce.subscription_activated` | **Subscription activated** | A previously inactive subscription becomes active again, such as when it's reactivated or resumed, a gift is redeemed, or a trial converts. |
| `ecommerce.subscription_charge_scheduled` | **Subscription charge scheduled** | The platform announces the next charge before it occurs. |
| `ecommerce.subscription_charged` | **Subscription charged** | A recurring charge succeeds. |
| `ecommerce.subscription_updated` | **Subscription updated** | A subscription's details change (such as frequency, products, or payment method), or a payment fails. |
| `ecommerce.subscription_cancelled` | **Subscription cancelled** | A subscription ends (the customer cancelled it, it expired after its last cycle, or it failed after its last payment retry). |
| `ecommerce.subscription_gifted` | **Subscription gifted** | A customer buys a gift subscription. |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="Subscription events" }

**Important:**


Subscription events don't count toward **Total Revenue**, **Total Orders**, or the **Place Order** trigger. To record a recurring charge as revenue, also send an `ecommerce.order_placed` event for it, and put that order's ID in the `order_id` property of `ecommerce.subscription_charged`.



### Subscription status

Every event carries a `status` that tells Braze what the subscription is doing.

| Status | On the profile |
| --- | --- |
| `active` | Counts as an active subscription and feeds the next charge date. |
| `pending`, `paused` | Kept with its status. Not counted as active and ignored for the next charge date. |
| `cancelled`, `expired`, `failed` | The subscription has ended. It stays on the profile for 30 days, then Braze removes it. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Subscription status" }

**Note:**


`ecommerce.subscription_gifted` is stored and can trigger messages like any other event, but it doesn't change the subscriptions on the sender's profile. The recipient's subscription arrives through its own events with its own `subscription_id`.



## Event schemas

The subscription events share most of their properties. Each tab lists the full schema for that event. Top-level properties that aren't in the schema fail validation, as do extra properties inside a product; put custom fields in `metadata`.

**Tip:**


The examples in the following tabs show the REST API payload for each event.






Send this event when a customer creates a subscription.

### Client-side implementation

Use `logCustomEvent`. For platform-specific implementation examples, see [Log eCommerce events through the Braze SDK](https://www.braze.com/docs/developer_guide/analytics/logging_ecommerce_events).

### Event properties

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| `subscription_id` | String | Yes | ID of the subscription on the subscription platform. |
| `platform` | String | Yes | Subscription platform that owns the subscription, such as `shopify_subscriptions`, `recharge`, or `stripe`. |
| `status` | String | Yes | `active`, or `pending` when the platform creates the subscription before it's activated. |
| `order_id` | String | No | ID of the `ecommerce.order_placed` order that created the subscription. |
| `plan_id` | String | No | ID of the subscription plan. |
| `plan_name` | String | No | Name of the subscription plan. |
| `products` | Array | No | Products in the subscription. See product properties sub-table. |
| `billing_interval` | String | No | Unit of the billing interval: `day`, `week`, `month`, or `year`. |
| `billing_interval_count` | Integer | No | Number of `billing_interval` units between charges. Must be at least `1`. |
| `next_charge_date` | String | No | ISO 8601 date-time of the next charge. |
| `started_at` | String | No | ISO 8601 date-time the subscription started. |
| `manage_url` | String | No | URL where the customer manages the subscription. |
| `total_value` | Float | No | Value of one subscription cycle. Must be at least `0`. |
| `currency` | String | No | Three-letter ISO 4217 code for `total_value` and the product prices. |
| `source` | String | Yes | Source the event originates from. |
| `metadata` | Object | No | Flexible key-value pairs. |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 aria-label="Event properties" }

### Product properties (`products[]`)

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| `product_id` | String | Yes | Unique product identifier. |
| `product_name` | String | Yes | Product display name. |
| `variant_id` | String | Yes | Variant identifier. |
| `image_url` | String | No | Product image URL. |
| `product_url` | String | No | URL to the product page. |
| `quantity` | Integer | Yes | Number of units. Must be at least `0`. |
| `price` | Float | Yes | Price of the product per subscription cycle. Must be at least `0`. |
| `metadata` | Object | No | Flexible key-value pairs. |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 aria-label="Product properties (products[])" }

### REST API example

```json
{
  "events": [
    {
      "external_id": "user_98765",
      "name": "ecommerce.subscription_created",
      "time": "2026-12-01T14:35:42Z",
      "properties": {
        "subscription_id": "sub_1042",
        "platform": "recharge",
        "status": "active",
        "order_id": "ord_77821",
        "plan_id": "plan_monthly_coffee",
        "plan_name": "Monthly coffee box",
        "products": [
          {
            "product_id": "SKU-COF-100",
            "product_name": "House blend coffee",
            "variant_id": "COF-250G",
            "quantity": 1,
            "price": 18.5
          }
        ],
        "billing_interval": "month",
        "billing_interval_count": 1,
        "next_charge_date": "2027-01-01T09:00:00Z",
        "started_at": "2026-12-01T14:35:42Z",
        "manage_url": "https://www.example.com/account/subscriptions/sub_1042",
        "total_value": 18.5,
        "currency": "USD",
        "source": "mystorefront.myshopify.com"
      }
    }
  ]
}
```




Send this event when a subscription that wasn't active becomes active again, for example when it's reactivated or resumed, a gift is redeemed, or a trial converts.

### Client-side implementation

Use `logCustomEvent`. For platform-specific implementation examples, see [Log eCommerce events through the Braze SDK](https://www.braze.com/docs/developer_guide/analytics/logging_ecommerce_events).

### Event properties

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| `subscription_id` | String | Yes | ID of the subscription on the subscription platform. |
| `platform` | String | Yes | Subscription platform that owns the subscription, such as `shopify_subscriptions`, `recharge`, or `stripe`. |
| `status` | String | Yes | Always `active`. |
| `activation_reason` | String | No | Why the subscription became active: `reactivated`, `resumed`, `gift_redeemed`, or `trial_converted`. |
| `plan_id` | String | No | ID of the subscription plan. |
| `plan_name` | String | No | Name of the subscription plan. |
| `products` | Array | No | Products in the subscription. See product properties sub-table. |
| `billing_interval` | String | No | Unit of the billing interval: `day`, `week`, `month`, or `year`. |
| `billing_interval_count` | Integer | No | Number of `billing_interval` units between charges. Must be at least `1`. |
| `next_charge_date` | String | No | ISO 8601 date-time of the next charge. |
| `started_at` | String | No | ISO 8601 date-time the subscription started. |
| `manage_url` | String | No | URL where the customer manages the subscription. |
| `total_value` | Float | No | Value of one subscription cycle. Must be at least `0`. |
| `currency` | String | No | Three-letter ISO 4217 code for `total_value` and the product prices. |
| `source` | String | Yes | Source the event originates from. |
| `metadata` | Object | No | Flexible key-value pairs. |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 aria-label="Event properties" }

### Product properties (`products[]`)

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| `product_id` | String | Yes | Unique product identifier. |
| `product_name` | String | Yes | Product display name. |
| `variant_id` | String | Yes | Variant identifier. |
| `image_url` | String | No | Product image URL. |
| `product_url` | String | No | URL to the product page. |
| `quantity` | Integer | Yes | Number of units. Must be at least `0`. |
| `price` | Float | Yes | Price of the product per subscription cycle. Must be at least `0`. |
| `metadata` | Object | No | Flexible key-value pairs. |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 aria-label="Product properties (products[])" }

### REST API example

```json
{
  "events": [
    {
      "external_id": "user_98765",
      "name": "ecommerce.subscription_activated",
      "time": "2027-02-10T11:20:00Z",
      "properties": {
        "subscription_id": "sub_1042",
        "platform": "recharge",
        "status": "active",
        "activation_reason": "reactivated",
        "plan_id": "plan_monthly_coffee",
        "plan_name": "Monthly coffee box",
        "products": [
          {
            "product_id": "SKU-COF-100",
            "product_name": "House blend coffee",
            "variant_id": "COF-250G",
            "quantity": 1,
            "price": 18.5
          }
        ],
        "billing_interval": "month",
        "billing_interval_count": 1,
        "next_charge_date": "2027-03-10T09:00:00Z",
        "started_at": "2026-12-01T14:35:42Z",
        "manage_url": "https://www.example.com/account/subscriptions/sub_1042",
        "total_value": 18.5,
        "currency": "USD",
        "source": "mystorefront.myshopify.com"
      }
    }
  ]
}
```




Send this event to announce the next charge ahead of time.

### Client-side implementation

Use `logCustomEvent`. For platform-specific implementation examples, see [Log eCommerce events through the Braze SDK](https://www.braze.com/docs/developer_guide/analytics/logging_ecommerce_events).

### Event properties

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| `subscription_id` | String | Yes | ID of the subscription on the subscription platform. |
| `platform` | String | Yes | Subscription platform that owns the subscription, such as `shopify_subscriptions`, `recharge`, or `stripe`. |
| `status` | String | Yes | `active`, `pending`, or `paused`. |
| `charge_scheduled_at` | String | Yes | ISO 8601 date-time the charge will run. |
| `charge_id` | String | No | ID of the charge on the subscription platform. |
| `plan_id` | String | No | ID of the subscription plan. |
| `plan_name` | String | No | Name of the subscription plan. |
| `products` | Array | No | Products in the subscription. See product properties sub-table. |
| `billing_interval` | String | No | Unit of the billing interval: `day`, `week`, `month`, or `year`. |
| `billing_interval_count` | Integer | No | Number of `billing_interval` units between charges. Must be at least `1`. |
| `next_charge_date` | String | No | ISO 8601 date-time of the next charge. |
| `started_at` | String | No | ISO 8601 date-time the subscription started. |
| `manage_url` | String | No | URL where the customer manages the subscription. |
| `total_value` | Float | No | Value of one subscription cycle. Must be at least `0`. |
| `currency` | String | No | Three-letter ISO 4217 code for `total_value` and the product prices. |
| `source` | String | Yes | Source the event originates from. |
| `metadata` | Object | No | Flexible key-value pairs. |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 aria-label="Event properties" }

### Product properties (`products[]`)

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| `product_id` | String | Yes | Unique product identifier. |
| `product_name` | String | Yes | Product display name. |
| `variant_id` | String | Yes | Variant identifier. |
| `image_url` | String | No | Product image URL. |
| `product_url` | String | No | URL to the product page. |
| `quantity` | Integer | Yes | Number of units. Must be at least `0`. |
| `price` | Float | Yes | Price of the product per subscription cycle. Must be at least `0`. |
| `metadata` | Object | No | Flexible key-value pairs. |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 aria-label="Product properties (products[])" }

### REST API example

```json
{
  "events": [
    {
      "external_id": "user_98765",
      "name": "ecommerce.subscription_charge_scheduled",
      "time": "2026-12-28T08:00:00Z",
      "properties": {
        "subscription_id": "sub_1042",
        "platform": "recharge",
        "status": "active",
        "charge_scheduled_at": "2027-01-01T09:00:00Z",
        "charge_id": "chg_5531",
        "plan_id": "plan_monthly_coffee",
        "plan_name": "Monthly coffee box",
        "products": [
          {
            "product_id": "SKU-COF-100",
            "product_name": "House blend coffee",
            "variant_id": "COF-250G",
            "quantity": 1,
            "price": 18.5
          }
        ],
        "billing_interval": "month",
        "billing_interval_count": 1,
        "next_charge_date": "2027-01-01T09:00:00Z",
        "started_at": "2026-12-01T14:35:42Z",
        "manage_url": "https://www.example.com/account/subscriptions/sub_1042",
        "total_value": 18.5,
        "currency": "USD",
        "source": "mystorefront.myshopify.com"
      }
    }
  ]
}
```




Send this event when a recurring charge succeeds.

### Client-side implementation

Use `logCustomEvent`. For platform-specific implementation examples, see [Log eCommerce events through the Braze SDK](https://www.braze.com/docs/developer_guide/analytics/logging_ecommerce_events).

### Event properties

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| `subscription_id` | String | Yes | ID of the subscription on the subscription platform. |
| `platform` | String | Yes | Subscription platform that owns the subscription, such as `shopify_subscriptions`, `recharge`, or `stripe`. |
| `status` | String | Yes | `active`, `pending`, or `paused`. |
| `order_id` | String | Yes | ID of the `ecommerce.order_placed` order the charge produced. |
| `charge_id` | String | No | ID of the charge on the subscription platform. |
| `charge_number` | Integer | No | Cycle count of this charge. Must be at least `1`. Braze keeps the highest value it has seen as the subscription's cycle count. |
| `plan_id` | String | No | ID of the subscription plan. |
| `plan_name` | String | No | Name of the subscription plan. |
| `products` | Array | No | Products in the subscription. See product properties sub-table. |
| `billing_interval` | String | No | Unit of the billing interval: `day`, `week`, `month`, or `year`. |
| `billing_interval_count` | Integer | No | Number of `billing_interval` units between charges. Must be at least `1`. |
| `next_charge_date` | String | No | ISO 8601 date-time of the next charge. |
| `started_at` | String | No | ISO 8601 date-time the subscription started. |
| `manage_url` | String | No | URL where the customer manages the subscription. |
| `total_value` | Float | No | Value of one subscription cycle. Must be at least `0`. |
| `currency` | String | No | Three-letter ISO 4217 code for `total_value` and the product prices. |
| `source` | String | Yes | Source the event originates from. |
| `metadata` | Object | No | Flexible key-value pairs. |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 aria-label="Event properties" }

### Product properties (`products[]`)

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| `product_id` | String | Yes | Unique product identifier. |
| `product_name` | String | Yes | Product display name. |
| `variant_id` | String | Yes | Variant identifier. |
| `image_url` | String | No | Product image URL. |
| `product_url` | String | No | URL to the product page. |
| `quantity` | Integer | Yes | Number of units. Must be at least `0`. |
| `price` | Float | Yes | Price of the product per subscription cycle. Must be at least `0`. |
| `metadata` | Object | No | Flexible key-value pairs. |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 aria-label="Product properties (products[])" }

### REST API example

```json
{
  "events": [
    {
      "external_id": "user_98765",
      "name": "ecommerce.subscription_charged",
      "time": "2027-01-01T09:00:12Z",
      "properties": {
        "subscription_id": "sub_1042",
        "platform": "recharge",
        "status": "active",
        "order_id": "ord_80412",
        "charge_id": "chg_5531",
        "charge_number": 2,
        "plan_id": "plan_monthly_coffee",
        "plan_name": "Monthly coffee box",
        "products": [
          {
            "product_id": "SKU-COF-100",
            "product_name": "House blend coffee",
            "variant_id": "COF-250G",
            "quantity": 1,
            "price": 18.5
          }
        ],
        "billing_interval": "month",
        "billing_interval_count": 1,
        "next_charge_date": "2027-02-01T09:00:00Z",
        "started_at": "2026-12-01T14:35:42Z",
        "manage_url": "https://www.example.com/account/subscriptions/sub_1042",
        "total_value": 18.5,
        "currency": "USD",
        "source": "mystorefront.myshopify.com"
      }
    }
  ]
}
```




Send this event when a subscription changes, for example its frequency, products, or payment method, or when a payment fails.

### Client-side implementation

Use `logCustomEvent`. For platform-specific implementation examples, see [Log eCommerce events through the Braze SDK](https://www.braze.com/docs/developer_guide/analytics/logging_ecommerce_events).

### Event properties

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| `subscription_id` | String | Yes | ID of the subscription on the subscription platform. |
| `platform` | String | Yes | Subscription platform that owns the subscription, such as `shopify_subscriptions`, `recharge`, or `stripe`. |
| `status` | String | Yes | Status after the change: `active`, `pending`, `paused`, `cancelled`, `expired`, or `failed`. |
| `change_type` | String | Yes | The kind of change: `frequency_changed`, `next_charge_date_changed`, `quantity_changed`, `product_swapped`, `skipped`, `unskipped`, `paused`, `payment_method_changed`, `payment_failed`, `address_changed`, or `other`. |
| `changes` | Object | No | Previous and new values, keyed by field. |
| `failure_reason` | String | No | Reason for a failed payment. |
| `plan_id` | String | No | ID of the subscription plan. |
| `plan_name` | String | No | Name of the subscription plan. |
| `products` | Array | No | Products in the subscription. See product properties sub-table. |
| `billing_interval` | String | No | Unit of the billing interval: `day`, `week`, `month`, or `year`. |
| `billing_interval_count` | Integer | No | Number of `billing_interval` units between charges. Must be at least `1`. |
| `next_charge_date` | String | No | ISO 8601 date-time of the next charge. |
| `started_at` | String | No | ISO 8601 date-time the subscription started. |
| `manage_url` | String | No | URL where the customer manages the subscription. |
| `total_value` | Float | No | Value of one subscription cycle. Must be at least `0`. |
| `currency` | String | No | Three-letter ISO 4217 code for `total_value` and the product prices. |
| `source` | String | Yes | Source the event originates from. |
| `metadata` | Object | No | Flexible key-value pairs. |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 aria-label="Event properties" }

### Product properties (`products[]`)

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| `product_id` | String | Yes | Unique product identifier. |
| `product_name` | String | Yes | Product display name. |
| `variant_id` | String | Yes | Variant identifier. |
| `image_url` | String | No | Product image URL. |
| `product_url` | String | No | URL to the product page. |
| `quantity` | Integer | Yes | Number of units. Must be at least `0`. |
| `price` | Float | Yes | Price of the product per subscription cycle. Must be at least `0`. |
| `metadata` | Object | No | Flexible key-value pairs. |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 aria-label="Product properties (products[])" }

### REST API example

```json
{
  "events": [
    {
      "external_id": "user_98765",
      "name": "ecommerce.subscription_updated",
      "time": "2027-01-15T16:05:00Z",
      "properties": {
        "subscription_id": "sub_1042",
        "platform": "recharge",
        "status": "active",
        "change_type": "frequency_changed",
        "changes": {
          "billing_interval_count": {
            "from": 1,
            "to": 2
          }
        },
        "plan_id": "plan_monthly_coffee",
        "plan_name": "Monthly coffee box",
        "products": [
          {
            "product_id": "SKU-COF-100",
            "product_name": "House blend coffee",
            "variant_id": "COF-250G",
            "quantity": 1,
            "price": 18.5
          }
        ],
        "billing_interval": "month",
        "billing_interval_count": 2,
        "next_charge_date": "2027-03-01T09:00:00Z",
        "started_at": "2026-12-01T14:35:42Z",
        "manage_url": "https://www.example.com/account/subscriptions/sub_1042",
        "total_value": 18.5,
        "currency": "USD",
        "source": "mystorefront.myshopify.com"
      }
    }
  ]
}
```




Send this event when a subscription ends because the customer cancelled, it expired after its last cycle, or it failed after its last payment retry.

### Client-side implementation

Use `logCustomEvent`. For platform-specific implementation examples, see [Log eCommerce events through the Braze SDK](https://www.braze.com/docs/developer_guide/analytics/logging_ecommerce_events).

### Event properties

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| `subscription_id` | String | Yes | ID of the subscription on the subscription platform. |
| `platform` | String | Yes | Subscription platform that owns the subscription, such as `shopify_subscriptions`, `recharge`, or `stripe`. |
| `status` | String | Yes | `cancelled`, `expired`, or `failed`. |
| `cancellation_type` | String | Yes | How the subscription ended: `cancelled`, `expired`, or `failed`. |
| `cancellation_reason` | String | No | The customer's or platform's reason for the cancellation. |
| `cancelled_at` | String | No | ISO 8601 date-time the subscription ended. |
| `plan_id` | String | No | ID of the subscription plan. |
| `plan_name` | String | No | Name of the subscription plan. |
| `products` | Array | No | Products in the subscription. See product properties sub-table. |
| `billing_interval` | String | No | Unit of the billing interval: `day`, `week`, `month`, or `year`. |
| `billing_interval_count` | Integer | No | Number of `billing_interval` units between charges. Must be at least `1`. |
| `next_charge_date` | String | No | ISO 8601 date-time of the next charge. |
| `started_at` | String | No | ISO 8601 date-time the subscription started. |
| `manage_url` | String | No | URL where the customer manages the subscription. |
| `total_value` | Float | No | Value of one subscription cycle. Must be at least `0`. |
| `currency` | String | No | Three-letter ISO 4217 code for `total_value` and the product prices. |
| `source` | String | Yes | Source the event originates from. |
| `metadata` | Object | No | Flexible key-value pairs. |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 aria-label="Event properties" }

### Product properties (`products[]`)

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| `product_id` | String | Yes | Unique product identifier. |
| `product_name` | String | Yes | Product display name. |
| `variant_id` | String | Yes | Variant identifier. |
| `image_url` | String | No | Product image URL. |
| `product_url` | String | No | URL to the product page. |
| `quantity` | Integer | Yes | Number of units. Must be at least `0`. |
| `price` | Float | Yes | Price of the product per subscription cycle. Must be at least `0`. |
| `metadata` | Object | No | Flexible key-value pairs. |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 aria-label="Product properties (products[])" }

### REST API example

```json
{
  "events": [
    {
      "external_id": "user_98765",
      "name": "ecommerce.subscription_cancelled",
      "time": "2027-02-03T10:44:00Z",
      "properties": {
        "subscription_id": "sub_1042",
        "platform": "recharge",
        "status": "cancelled",
        "cancellation_type": "cancelled",
        "cancellation_reason": "too_expensive",
        "cancelled_at": "2027-02-03T10:44:00Z",
        "plan_id": "plan_monthly_coffee",
        "plan_name": "Monthly coffee box",
        "products": [
          {
            "product_id": "SKU-COF-100",
            "product_name": "House blend coffee",
            "variant_id": "COF-250G",
            "quantity": 1,
            "price": 18.5
          }
        ],
        "started_at": "2026-12-01T14:35:42Z",
        "source": "mystorefront.myshopify.com"
      }
    }
  ]
}
```




Send this event on the sender's profile when a customer buys a gift subscription.

### Client-side implementation

Use `logCustomEvent`. For platform-specific implementation examples, see [Log eCommerce events through the Braze SDK](https://www.braze.com/docs/developer_guide/analytics/logging_ecommerce_events).

### Event properties

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| `subscription_id` | String | Yes | ID of the subscription on the subscription platform. |
| `platform` | String | Yes | Subscription platform that owns the subscription, such as `shopify_subscriptions`, `recharge`, or `stripe`. |
| `status` | String | Yes | Always `pending`, until the gift is redeemed. |
| `recipient_id` | String | No | External ID of the recipient, if known. |
| `gift_id` | String | No | ID of the gift on the subscription platform. |
| `redeemable_until` | String | No | ISO 8601 date-time the gift can be redeemed until. |
| `plan_id` | String | No | ID of the subscription plan. |
| `plan_name` | String | No | Name of the subscription plan. |
| `products` | Array | No | Products in the subscription. See product properties sub-table. |
| `billing_interval` | String | No | Unit of the billing interval: `day`, `week`, `month`, or `year`. |
| `billing_interval_count` | Integer | No | Number of `billing_interval` units between charges. Must be at least `1`. |
| `next_charge_date` | String | No | ISO 8601 date-time of the next charge. |
| `started_at` | String | No | ISO 8601 date-time the subscription started. |
| `manage_url` | String | No | URL where the customer manages the subscription. |
| `total_value` | Float | No | Value of one subscription cycle. Must be at least `0`. |
| `currency` | String | No | Three-letter ISO 4217 code for `total_value` and the product prices. |
| `source` | String | Yes | Source the event originates from. |
| `metadata` | Object | No | Flexible key-value pairs. |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 aria-label="Event properties" }

### Product properties (`products[]`)

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| `product_id` | String | Yes | Unique product identifier. |
| `product_name` | String | Yes | Product display name. |
| `variant_id` | String | Yes | Variant identifier. |
| `image_url` | String | No | Product image URL. |
| `product_url` | String | No | URL to the product page. |
| `quantity` | Integer | Yes | Number of units. Must be at least `0`. |
| `price` | Float | Yes | Price of the product per subscription cycle. Must be at least `0`. |
| `metadata` | Object | No | Flexible key-value pairs. |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 aria-label="Product properties (products[])" }

### REST API example

```json
{
  "events": [
    {
      "external_id": "user_98765",
      "name": "ecommerce.subscription_gifted",
      "time": "2026-12-05T18:12:00Z",
      "properties": {
        "subscription_id": "sub_2210",
        "platform": "recharge",
        "status": "pending",
        "recipient_id": "user_55120",
        "gift_id": "gift_330",
        "redeemable_until": "2027-06-05T00:00:00Z",
        "plan_id": "plan_monthly_coffee",
        "plan_name": "Monthly coffee box",
        "products": [
          {
            "product_id": "SKU-COF-100",
            "product_name": "House blend coffee",
            "variant_id": "COF-250G",
            "quantity": 1,
            "price": 18.5
          }
        ],
        "billing_interval": "month",
        "billing_interval_count": 1,
        "total_value": 18.5,
        "currency": "USD",
        "source": "mystorefront.myshopify.com"
      }
    }
  ]
}
```




## Requirements for sending subscription events

Subscription systems retry events and deliver them out of order. Braze handles both when your events follow these rules.

| Rule | Why |
| --- | --- |
| Set `time` to when the change happened, not when you send the event. | Braze applies events in time order. An older event never replaces newer information. |
| Send the full snapshot on every event: `plan_id`, `plan_name`, `products`, `billing_interval`, `billing_interval_count`, `next_charge_date`, `started_at`, `manage_url`, `total_value`, and `currency`. | An event updates only the fields it carries, and a `products` array replaces the stored products as a whole. An ended subscription keeps only a few fields, so an event that reactivates it must carry everything. |
| Send `next_charge_date` on every event that changes it. | Braze takes the next charge date only from `next_charge_date`. The `charge_scheduled_at` property doesn't move it. |
| Use the same `platform` and `subscription_id` values in every event for a subscription. | Braze identifies a subscription by these two values together. Braze ignores case and spaces in `platform`, but any other difference (for example `recharge` in one event and `recharge_v2` in the next, or a numeric ID in one and a global ID in the next) creates a second subscription on the profile instead of updating the first. |
| Set `status` to the subscription's real status. | Braze reads `status`, not the event name. An `ecommerce.subscription_updated` event with `"status": "cancelled"` ends the subscription. |
| Send `ecommerce.subscription_cancelled` for the old platform when a customer moves to a new one. | Otherwise the old subscription stays active on the profile. |
| Do not send `ecommerce.subscription_charge_scheduled` for a subscription that has ended. | A charge announcement with a newer time reactivates a cancelled subscription. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Requirements for sending subscription events" }

**Note:**


Braze creates a subscription from the first event it sees for it, so a missing `ecommerce.subscription_created` event is repaired by the next event. A later event with a status that hasn't ended reactivates an ended subscription; an event older than the cancellation is ignored.



**Important:**


The `ecommerce.` prefix is reserved for recommended events. If you already send your own custom events with any of the seven subscription event names and a different payload, Braze validates them against these schemas. Contact your Braze account team before you change your integration.



## Event validation

Braze validates subscription events against their schemas, as it does other [recommended events](https://www.braze.com/docs/user_guide/data/activation/events/recommended_events#event-validation-and-troubleshooting). An event that fails validation doesn't update the subscription on the profile. Braze reports failures for every workspace, and drops the invalid event in workspaces where dropping invalid recommended events is on.

A payload that contradicts its event fails validation. For example, `ecommerce.subscription_cancelled` with `"status": "active"` is invalid.

Check the response from `/users/track` for an `errors` array. SDK calls return before validation runs, so a successful SDK call doesn't mean the event was valid. To find failures from SDKs, use the [failure summary email](https://www.braze.com/docs/user_guide/data/activation/events/recommended_events#find-failures).

## Subscriptions on the user profile

Each valid event updates its subscription on the user profile. The **Subscriptions** panel on the **Commerce** tab lists each subscription that hasn't ended, with its status, next charge date, and last event. Ended subscriptions don't appear in the panel but stay on the profile for win-back messaging.

Braze stores the plan, products, billing interval, next charge date, start date, manage URL, value, currency, cycle count, and last event for each subscription. An ended subscription keeps only its IDs, status, plan, products, start date, and cancellation details.

### Limits

| Limit | Value |
| --- | --- |
| Subscriptions that haven't ended, per user | 10 |
| Ended subscriptions, per user | 10 |
| Products stored per subscription | 10 |
| How long an ended subscription stays on the profile | 30 days |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Subscription limits" }

When a user goes over a limit, Braze keeps the subscriptions with the most recent events and removes the oldest. When a subscription has more than 10 products, Braze stores the first 10.

### Merged profiles

When Braze merges two profiles, the merged profile keeps the newest state of each subscription from both. The limits in the preceding table apply to the merged result.

## Use subscription events in Braze

### Triggering

Start a campaign or Canvas when a subscription event happens, for example when a subscription is cancelled. The events appear in the eCommerce group wherever you pick an event.

To target by a property on the event, for example users who subscribed to a product, build a [Calculated Filter](https://www.braze.com/docs/user_guide/audience/segments/calculated_filters) on **Subscription created** where `products.product_id` is the product. Calculated Filters are in early access.

### Segmentation

| Filter | What it matches | Example |
| --- | --- | --- |
| **Active subscriptions** | The number of active subscriptions the user has. Paused, pending, and ended subscriptions aren't counted. | Users with more than 1 active subscription |
| **Next subscription charge date** | The soonest upcoming charge date across the user's active subscriptions. A user with no charge date never matches **in less than**. | Users whose next charge is in less than 3 days |
| **Last subscription cancelled at** | When the user's most recent subscription ended. The value stays after the subscription is reactivated. | Users who cancelled in the last 30 days |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="Subscription segment filters" }

Users are evaluated for these filters in real time, based on the subscriptions on their profile. To segment by product, use a [Calculated Filter](https://www.braze.com/docs/user_guide/audience/segments/calculated_filters) on the events.

### Liquid personalization

Use the `ecommerce_subscriptions` Liquid tag to personalize messages from the subscriptions on the profile, such as upcoming-charge reminders, plan-change confirmations, and win-back messages.


```liquid
{% ecommerce_subscriptions :limit 3 %}
```


The tag assigns the user's current and recently cancelled subscriptions, the number of active subscriptions, the next charge date, and when the last subscription ended. For the options, variables, and examples, see the [eCommerce subscriptions tag](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/liquid/supported_personalization_tags#ecommerce-subscriptions-tag).
