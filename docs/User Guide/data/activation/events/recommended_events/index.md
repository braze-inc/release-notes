# Recommended events

> Recommended events are built on a framework that sends standardized custom events with defined JSON schemas. When you send a recommended event, Braze validates it against its schema on ingestion and applies specialized processing, like automatic field calculations or cart management, that generic custom events don't receive. For certain industry event sets, Braze also supports special handling such as dedicated action-based triggers for campaigns and Canvases.

## eCommerce recommended events

[eCommerce recommended events](https://www.braze.com/docs/ecommerce_events) cover the steps in the purchase journey: `product_viewed`, `cart_updated`, `checkout_started`, `order_placed`, `order_cancelled`, and `order_refunded`. Purchase intent events cover activity before the cart: `product_searched`, `category_viewed`, and `wishlist_updated`. When you successfully send these events, Braze validates the data and makes it available to a growing set of platform features.

These features include Canvas templates for abandoned browse, abandoned cart, abandoned checkout, and order confirmation flows; eCommerce reporting; and calculated user profile fields for _Total Revenue_, _Total Orders_, and _Total Refunds_. You can also build segments using nested product property filtering through [Segment Extensions](https://www.braze.com/docs/user_guide/audience/segments/segment_extension), personalize abandoned cart messages with the `{% shopping_cart %}` Liquid tag, and feed BrazeAI<sup>TM</sup> capabilities like [Predictive Events](https://www.braze.com/docs/user_guide/brazeai/predictive_suite/predictive_events), [Predictive Churn](https://www.braze.com/docs/user_guide/brazeai/predictive_suite/predictive_churn), and [item recommendations](https://www.braze.com/docs/user_guide/brazeai/item_recommendations), along with other capabilities. 

Because these events follow a defined schema, each supported feature can read the structured data without custom property mapping or per-feature configuration on your end.

Seven more eCommerce recommended events cover the lifecycle of recurring subscriptions. For their schemas and how they update user profiles, see [Subscription events](https://www.braze.com/docs/user_guide/data/activation/events/recommended_events/subscription_events).







































### How eCommerce events work

eCommerce events are custom events with predefined names and property schemas. You send them using the [Braze SDK](https://www.braze.com/docs/developer_guide/analytics/logging_ecommerce_events), the [`/users/track` REST API endpoint](https://www.braze.com/docs/api/endpoints/user_data/post_user_track), [Cloud Data Ingestion (CDI)](https://www.braze.com/docs/user_guide/data/unification/cloud_ingestion), or [CSV import](https://www.braze.com/docs/user_guide/audience/manage_audience/import_users/csv_import#build-your-csv), and Braze validates each event against its schema on ingestion. When validation passes, Braze automatically applies post-processing specific to that event type, such as calculating revenue fields and managing cart state on user profiles.

eCommerce events work everywhere other custom events do: triggers and filters for performed custom events, custom events reporting, and more. However, their schema validation unlocks additional capabilities, including:

- "Places order" trigger actions in campaigns, Canvases, Action Paths steps, in-app message triggers, and Content Card removal
- Calculated eCommerce user profile fields (**Total Revenue**, **Total Orders**, **Total Refunds**)
- Cart state management for abandoned cart flows
- Richer data for BrazeAI<sup>TM</sup> features like Predictive Events, Predictive Churn, and item recommendations

You can also reference eCommerce events by name anywhere the platform supports custom events. For example, you can trigger an action-based campaign with `ecommerce.product_viewed` events, build a segment filtering on `ecommerce.checkout_started` events, or export `ecommerce.order_placed` events through Currents.

#### Where to send each event from

| Events | SDK method (if used) | Typical source |
| --- | --- | --- |
| `ecommerce.product_viewed`, `ecommerce.cart_updated`, `ecommerce.checkout_started`, `ecommerce.order_placed` | SDK eCommerce event APIs where available | Your app or site, as the user acts |
| `ecommerce.product_searched`, `ecommerce.category_viewed`, `ecommerce.wishlist_updated` | `logCustomEvent` | Your app or site, as the user acts |
| `ecommerce.order_cancelled`, `ecommerce.order_refunded` | `logCustomEvent` (no typed SDK API; prefer REST API) | Your server through the REST API, because they rely on server-side logic such as your refund flow |
| [Subscription events](https://www.braze.com/docs/user_guide/data/activation/events/recommended_events/subscription_events) (`ecommerce.subscription_*`) | `logCustomEvent` | Your subscription platform or server through the REST API |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="Where to send each eCommerce event from" }

For platform-specific implementation examples, see [Log eCommerce events through the Braze SDK](https://www.braze.com/docs/developer_guide/analytics/logging_ecommerce_events).

#### Event naming

Event names are exact, case-sensitive, and dot-delimited. Always use the canonical format. If an event name does not exactly match one of the canonical names, Braze treats it as a standard custom event and no eCommerce post-processing occurs.

You cannot customize or rename events. 

- **Correct:** `ecommerce.order_placed`
- **Incorrect:** `order.placed`, `eCommerce_order_placed`, `Order_Placed`

The `ecommerce.` prefix is reserved for recommended events. Do not use it for your own custom event names, because Braze validates any event with a recommended event name against that event's schema. If you already send an event with a recommended event name and a different payload, contact your Braze account team before you change your integration.

If you already send your own custom events for searches, category views, or wishlist changes, keep sending them while you add the purchase intent events. After the recommended events appear on a test user's profile, move your campaigns, Canvases, and segments to them.

#### Event schemas 

The eCommerce recommended events map to stages of the purchase journey. Fire each event at the moment the user completes the corresponding action.

**Tip:**


The examples in the following tabs show the REST API payload for each event. For client-side implementation examples, see [Log eCommerce events through the Braze SDK](https://www.braze.com/docs/developer_guide/analytics/logging_ecommerce_events).






Trigger when a user submits a search on your site or app. Send one event per submitted search, not one per keystroke.

When Braze receives this event, it updates the user's [recent searches](https://www.braze.com/docs/user_guide/data/activation/events/recommended_events/ecommerce_events/#recent-searches-and-category-views) on the user profile.

#### Client-side implementation

Use `logCustomEvent`. For platform-specific implementation examples, see [Log eCommerce events through the Braze SDK](https://www.braze.com/docs/developer_guide/analytics/logging_ecommerce_events).

#### Event properties

| Property         | Type    | Required | Description                                                                                      |
|------------------|---------|----------|--------------------------------------------------------------------------------------------------|
| `query`          | String  | Yes      | The search text the user submitted.                                                              |
| `results_count`  | Integer | No       | Number of results returned. Must be 0 or more.                                                   |
| `products`       | Array   | No       | Products shown in the results. See product properties sub-table. If empty or left out, no products are recorded for the search. |
| `currency`       | String  | No       | Three-letter ISO 4217 code for the product prices (for example, `USD`). |
| `source`         | String  | Yes      | Source the event originates from (for example, `web`, `ios`, or `android`). |
| `metadata`       | Object  | No       | Flexible key-value pairs.                                                                        |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 aria-label="Event properties" }

#### Product properties (`products[]`)

| Property       | Data type | Required | Description                                   |
|----------------|-----------|----------|-----------------------------------------------|
| `product_id`   | String    | Yes      | Unique product identifier.                    |
| `product_name` | String    | Yes      | Product display name.                         |
| `variant_id`   | String    | Yes      | Variant identifier.                           |
| `image_url`    | String    | No       | Product image URL.                            |
| `product_url`  | String    | No       | URL to the product page.                      |
| `quantity`     | Integer   | No       | Number of units. Must be 0 or more.           |
| `price`        | Float     | Yes      | Variant unit price. Must be 0 or more.        |
| `metadata`     | Object    | No       | Flexible key-value pairs. Send a SKU as `metadata.sku`. |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 aria-label="Product properties (products[])" }

#### REST API example

```json
{
  "events": [
    {
      "external_id": "user_98765",
      "name": "ecommerce.product_searched",
      "time": "2026-04-28T14:05:42Z",
      "properties": {
        "query": "running shoes",
        "results_count": 48,
        "products": [
          {
            "product_id": "SKU-RUN-4821",
            "product_name": "Ultraboost Running Shoe",
            "variant_id": "UB-BLK-11",
            "image_url": "https://cdn.example.com/shoes/ub-blk-11.jpg",
            "product_url": "https://www.example.com/products/ultraboost-running-shoe?variant=UB-BLK-11",
            "price": 189.99
          }
        ],
        "currency": "USD",
        "source": "web"
      }
    }
  ]
}
```




Trigger when a user views a product detail page. This event is compatible with Braze catalog [back-in-stock notifications](https://www.braze.com/docs/user_guide/data/activation/catalogs/catalog_triggers/back_in_stock_notifications) and [price drop notifications](https://www.braze.com/docs/user_guide/data/activation/catalogs/catalog_triggers/price_drop_notifications).

When Braze receives this event, it also stores the product variant on the user profile in [**Recently Viewed Products**](https://www.braze.com/docs/user_guide/data/activation/events/recommended_events/ecommerce_events/#recently-viewed-products) for messaging, if the workspace has at least one catalog.

#### Client-side implementation

Use SDK eCommerce event APIs where available. For platform-specific implementation examples, refer to [Log eCommerce events through the Braze SDK](https://www.braze.com/docs/developer_guide/analytics/logging_ecommerce_events).

#### Event properties

| Property name  | Data type         | Required | Description                                                                                                                                         |
| -------------- | ---------------- | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `product_id`   | String           | Yes      | Unique product identifier (for example, SKU or item ID).                                                                                                   |
| `product_name` | String           | Yes      | Product display name.                                                                                                                               |
| `variant_id`   | String           | Yes      | Product variant identifier (for example, `shirt_medium_blue`).                                                                                            |
| `image_url`    | String           | No       | Product image URL.                                                                                                                                  |
| `product_url`  | String           | No       | URL to the product page for more details.                                                                                                           |
| `price`        | Float            | Yes      | Variant unit price at the time of viewing.                                                                                                          |
| `currency`     | String           | Yes      | Three-letter ISO 4217 code (for example, `USD` or `EUR`).                                                                                               |
| `source`       | String           | Yes      | Source the event originates from (for example, `web`, `ios`, or `android`).                                                                               |
| `type`         | Array of strings | No       | Required to use Braze catalog trigger features for back-in-stock and price-drop alerts. Accepted values: `"price_drop"`, `"back_in_stock"`.     |
| `catalog_name` | String           | No       | The catalog that a back-in-stock or price-drop subscription created from this event belongs to. If omitted, the workspace's fallback catalog is used. Must be a top-level property; a `catalog_name` nested inside `metadata` is ignored. |
| `metadata`     | Object           | No       | Flexible key-value pairs (for example, `category` or `brand`).                                                                                   |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 aria-label="Event properties" }

#### REST API example

```json
{
  "events": [
    {
      "external_id": "user_98765",
      "name": "ecommerce.product_viewed",
      "time": "2026-04-28T14:22:11Z",
      "properties": {
        "product_id": "SKU-RUN-4821",
        "product_name": "Ultraboost Running Shoe",
        "variant_id": "UB-BLK-11",
        "image_url": "https://cdn.example.com/shoes/ub-blk-11.jpg",
        "product_url": "https://www.example.com/products/ultraboost-running-shoe?variant=UB-BLK-11",
        "price": 189.99,
        "currency": "USD",
        "source": "web",
        "type": ["price_drop", "back_in_stock"],
        "catalog_name": "running_shoes",
        "metadata": {
          "category": "Running Shoes",
          "brand": "Shoe Brand"
        }
      }
    }
  ]
}
```




Trigger when a user views a category or collection page.

When Braze receives this event, it updates the user's [recent category views](https://www.braze.com/docs/user_guide/data/activation/events/recommended_events/ecommerce_events/#recent-searches-and-category-views) on the user profile.

#### Client-side implementation

Use `logCustomEvent`. For platform-specific implementation examples, see [Log eCommerce events through the Braze SDK](https://www.braze.com/docs/developer_guide/analytics/logging_ecommerce_events).

#### Event properties

| Property         | Type    | Required | Description                                                                                      |
|------------------|---------|----------|--------------------------------------------------------------------------------------------------|
| `category_id`    | String  | Yes      | Unique category identifier.                                                                      |
| `category_name`  | String  | No       | Category display name.                                                                           |
| `category_path`  | String  | No       | The category's place in your hierarchy (for example, `Shoes > Running`).                         |
| `products`       | Array   | No       | Products shown on the category page. See product properties sub-table.                           |
| `currency`       | String  | No       | Three-letter ISO 4217 code for the product prices (for example, `USD`). |
| `source`         | String  | Yes      | Source the event originates from (for example, `web`, `ios`, or `android`). |
| `metadata`       | Object  | No       | Flexible key-value pairs.                                                                        |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 aria-label="Event properties" }

#### Product properties (`products[]`)

| Property       | Data type | Required | Description                                   |
|----------------|-----------|----------|-----------------------------------------------|
| `product_id`   | String    | Yes      | Unique product identifier.                    |
| `product_name` | String    | Yes      | Product display name.                         |
| `variant_id`   | String    | Yes      | Variant identifier.                           |
| `image_url`    | String    | No       | Product image URL.                            |
| `product_url`  | String    | No       | URL to the product page.                      |
| `quantity`     | Integer   | No       | Number of units. Must be 0 or more.           |
| `price`        | Float     | Yes      | Variant unit price. Must be 0 or more.        |
| `metadata`     | Object    | No       | Flexible key-value pairs. Send a SKU as `metadata.sku`. |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 aria-label="Product properties (products[])" }

#### REST API example

```json
{
  "events": [
    {
      "external_id": "user_98765",
      "name": "ecommerce.category_viewed",
      "time": "2026-04-28T14:12:03Z",
      "properties": {
        "category_id": "cat_running",
        "category_name": "Running",
        "category_path": "Shoes > Running",
        "source": "web"
      }
    }
  ]
}
```




Trigger when a user adds products to a wishlist or removes them. Send only the products that changed, with the `action` set to `add` or `remove`.

When Braze receives this event, it updates the [**Wishlist**](https://www.braze.com/docs/user_guide/data/activation/events/recommended_events/ecommerce_events/#wishlist) on the user profile.

#### Client-side implementation

Use `logCustomEvent`. For platform-specific implementation examples, see [Log eCommerce events through the Braze SDK](https://www.braze.com/docs/developer_guide/analytics/logging_ecommerce_events).

#### Event properties

| Property         | Type    | Required | Description                                                                                      |
|------------------|---------|----------|--------------------------------------------------------------------------------------------------|
| `action`         | String  | Yes      | `add` or `remove`.                                                                               |
| `products`       | Array   | Yes      | Products added or removed. Must include at least one product. See product properties sub-table.  |
| `wishlist_id`    | String  | No       | Wishlist identifier. Braze keeps one wishlist per user, so `wishlist_id` and `wishlist_name` are stored as labels only. |
| `wishlist_name`  | String  | No       | Wishlist display name.                                                                           |
| `currency`       | String  | No       | Three-letter ISO 4217 code for the product prices (for example, `USD`). |
| `source`         | String  | Yes      | Source the event originates from (for example, `web`, `ios`, or `android`). |
| `metadata`       | Object  | No       | Flexible key-value pairs.                                                                        |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 aria-label="Event properties" }

#### Product properties (`products[]`)

| Property       | Data type | Required | Description                                   |
|----------------|-----------|----------|-----------------------------------------------|
| `product_id`   | String    | Yes      | Unique product identifier.                    |
| `product_name` | String    | Yes      | Product display name.                         |
| `variant_id`   | String    | Yes      | Variant identifier.                           |
| `image_url`    | String    | No       | Product image URL.                            |
| `product_url`  | String    | No       | URL to the product page.                      |
| `quantity`     | Integer   | No       | Number of units. Must be 0 or more.           |
| `price`        | Float     | Yes      | Variant unit price. Must be 0 or more.        |
| `metadata`     | Object    | No       | Flexible key-value pairs. Send a SKU as `metadata.sku`. |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 aria-label="Product properties (products[])" }

#### REST API example

```json
{
  "events": [
    {
      "external_id": "user_98765",
      "name": "ecommerce.wishlist_updated",
      "time": "2026-04-28T14:22:11Z",
      "properties": {
        "action": "add",
        "wishlist_id": "wl_default",
        "wishlist_name": "Favorites",
        "products": [
          {
            "product_id": "SKU-RUN-4821",
            "product_name": "Ultraboost Running Shoe",
            "variant_id": "UB-BLK-11",
            "image_url": "https://cdn.example.com/shoes/ub-blk-11.jpg",
            "product_url": "https://www.example.com/products/ultraboost-running-shoe?variant=UB-BLK-11",
            "price": 189.99
          }
        ],
        "currency": "USD",
        "source": "web"
      }
    }
  ]
}
```




Trigger every time the contents of a user's cart change.

#### Client-side implementation

Use SDK eCommerce event APIs where available. For platform-specific implementation examples, refer to [Log eCommerce events through the Braze SDK](https://www.braze.com/docs/developer_guide/analytics/logging_ecommerce_events).

You can send this event in one of two ways:

- **Full cart replacement:** Omit `action` or set `action` to `replace`. Include the full set of line items in `products` with absolute quantities (total units per variant in the cart). You must include `total_value`.
- **Incremental cart updates:** Set `action` to `add` or `remove`. Include only the line items that changed. Each `quantity` is the number of units to add or remove, not the total quantity in the cart.
  - For `add`, Braze increases the line quantity or adds a new line. For `remove`, Braze decreases the line quantity and removes the line when the quantity reaches `0`.
  - For `add` and `remove`, `total_value` is optional and isn't stored on the cart; for a cart updated only with `add` or `remove`, the `{% shopping_cart %}` tag returns the sum of each product's `price` multiplied by its `quantity` instead.

**Warning:**


Use either incremental cart updates (`add` or `remove`) or full replacement (no `action` or `replace`) for a given cart. Mixing both approaches for the same `cart_id` is not recommended and may lead to an inconsistent cart state in Braze.



To trigger messaging from this event, use the **Perform Cart Updated Event** trigger in Canvas and campaigns. This trigger includes special handling to stop the cart from progressing through the shopping funnel.

The cart creates a carts mapping object on the user profile that powers the `{% shopping_cart %}` Liquid tag. The cart expires after 30 days without an update, and is removed when the user's next eCommerce event is processed. Braze keeps the 1,000 most recently updated carts per user profile. When a profile has more than 1,000 carts, the least recently updated carts are removed. If two user profiles merge, both carts are preserved, subject to the same limit.

**Important:**


Assign each shopper their own external ID, or send guest shoppers without one. If you reuse the same placeholder external ID (such as `none` or `NA`) across guest shoppers, all of those carts are stored on one user profile, and Braze removes the oldest carts once that profile passes the 1,000-cart limit.



#### Cart ID after checkout or order

After Braze receives `ecommerce.checkout_started` or `ecommerce.order_placed` for a `cart_id`, that cart is no longer treated as abandoned:

- Future `ecommerce.cart_updated` events with the same `cart_id` don't trigger **Perform Cart Updated Event**
- The `{% shopping_cart %}` tag aborts by default
- After `ecommerce.order_placed`, the cart's products are cleared and later cart updates for that `cart_id` are ignored until the cart expires

Generate a new `cart_id` when the shopper starts a new cart.

#### Event properties

| Property        | Data type | Required | Description                                                                                                                   |
|-----------------|-----------|----------|-------------------------------------------------------------------------------------------------------------------------------|
| `cart_id`       | String    | Yes      | Unique identifier for the cart. Shared across cart, checkout, and order events for the user's cart mapping. Don't reuse a `cart_id` after `ecommerce.checkout_started` or `ecommerce.order_placed`; see [Cart ID after checkout or order](#cart-id-after-checkout-or-order). |
| `action`        | String    | No       | `add` (increment quantity or add a line), `remove` (decrement quantity; line removed at `0`), or `replace` (full cart replacement, same as omitting `action`). |
| `total_value`   | Float     | Conditional | Required when `action` is omitted or `replace`, and stored as the cart total. Optional when `action` is `add` or `remove`.<br><br>When `action` is `add` or `remove`, the value isn't stored on the cart and doesn't clear a previously stored total. When a cart is updated only with `add` or `remove`, no `total_value` is stored and the `{% shopping_cart %}` tag sums each product's `price` multiplied by its `quantity`. |
| `subtotal_value`| Float     | No       | Subtotal value of the cart (post-discount, pre-tax/shipping). Not stored on the cart and not available through the `{% shopping_cart %}` Liquid tag. |
| `tax`           | Float     | No       | Total tax applied to the cart. Not stored on the cart and not available through the `{% shopping_cart %}` Liquid tag. |
| `shipping`      | Float     | No       | Total shipping cost for the cart. Not stored on the cart and not available through the `{% shopping_cart %}` Liquid tag. |
| `currency`      | String    | Yes      | Three-letter ISO 4217 code.                                                                                                   |
| `products`      | Array     | Yes      | Line items for this update. For full replacement (no `action` or `replace`), include the full cart with absolute quantities. For `add` or `remove`, include only changed lines; see product properties. |
| `source`        | String    | Yes      | Source the event originates from.                                                                                             |
| `metadata`      | Object    | No       | Flexible key-value pairs for additional event-level data.                                                                     |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 aria-label="Event properties" }

#### Product properties (`products[]`)

| Property        | Data type | Required | Description                                     |
|-----------------|-----------|----------|-------------------------------------------------|
| `product_id`    | String    | Yes      | Unique product identifier.                      |
| `product_name`  | String    | Yes      | Product display name.                           |
| `variant_id`    | String    | Yes      | Variant identifier.                             |
| `image_url`     | String    | No       | Product image URL.                              |
| `product_url`   | String    | No       | URL to the product page.                        |
| `quantity`      | Integer   | Yes      | For full replacement (no `action` or `replace`), units in the cart for this line. For `add` or `remove`, how many units to add or remove. |
| `price`         | Float     | Yes      | Variant unit price.                             |
| `metadata`      | Object    | No       | Flexible key-value pairs (for example, `color` or `size`).   |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 aria-label="Product properties (products[])" }






Trigger when the user initiates the checkout flow (for example, selects "Checkout" or lands on the checkout page).

#### Client-side implementation

Use SDK eCommerce event APIs where available. For platform-specific implementation examples, refer to [Log eCommerce events through the Braze SDK](https://www.braze.com/docs/developer_guide/analytics/logging_ecommerce_events).

#### Event properties

| Property       | Type    | Required | Description                                                                                                      |
|----------------|---------|----------|------------------------------------------------------------------------------------------------------------------|
| checkout_id    | String  | Yes      | Unique identifier for the checkout session.                                                                      |
| cart_id        | String  | No       | Cart identifier. Shared across cart, checkout, and order events for the user's cart mapping.                     |
| total_value    | Float   | Yes      | Total monetary value of the checkout.                                                                            |
| subtotal_value | Float   | No       | Subtotal value (post-discount, pre-tax/shipping).                                                                |
| tax            | Float   | No       | Total tax applied to the checkout.                                                                               |
| shipping       | Float   | No       | Total shipping cost.                                                                                             |
| currency       | String  | Yes      | Three-letter ISO 4217 code.                                                                                      |
| products       | Array   | Yes      | Items being checked out. See product properties sub-table.                                                       |
| source         | String  | Yes      | Source the event originates from.                                                                                |
| metadata       | Object  | No       | Flexible key-value pairs. Recognized sub-property: `checkout_url` (String)                                       |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 aria-label="Event properties" }

#### Product properties (`products[]`)

| Property       | Data type | Required | Description                                              |
|----------------|-----------|----------|----------------------------------------------------------|
| `product_id`   | String    | Yes      | Unique product identifier.                               |
| `product_name` | String    | Yes      | Product display name.                                    |
| `variant_id`   | String    | Yes      | Variant identifier.                                      |
| `image_url`    | String    | No       | Product image URL.                                       |
| `product_url`  | String    | No       | URL to the product page.                                 |
| `quantity`     | Integer   | Yes      | Number of units in the cart.                             |
| `price`        | Float     | Yes      | Variant unit price.                                      |
| `metadata`     | Object    | No       | Flexible key-value pairs (e.g., color, size).            |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 aria-label="Product properties (products[])" }

#### REST API example

```json
{
  "events": [
    {
      "external_id": "user_98765",
      "name": "ecommerce.checkout_started",
      "time": "2026-04-28T14:30:05Z",
      "properties": {
        "checkout_id": "chk_88291",
        "cart_id": "cart_abc123",
        "total_value": 234.96,
        "subtotal_value": 219.97,
        "tax": 9.0,
        "shipping": 5.99,
        "currency": "USD",
        "products": [
          {
            "product_id": "SKU-RUN-4821",
            "product_name": "Ultraboost Running Shoe",
            "variant_id": "UB-BLK-11",
            "image_url": "https://cdn.example.com/shoes/ub-blk-11.jpg",
            "product_url": "https://www.example.com/products/ultraboost-running-shoe?variant=UB-BLK-11",
            "quantity": 1,
            "price": 189.99,
            "metadata": {
              "color": "Core Black",
              "size": "11"
            }
          },
          {
            "product_id": "SKU-SOC-1102",
            "product_name": "Performance Running Socks",
            "variant_id": "SOC-WHT-L",
            "image_url": "https://cdn.example.com/socks/soc-wht-l.jpg",
            "product_url": "https://www.example.com/products/performance-running-socks?variant=SOC-WHT-L",
            "quantity": 2,
            "price": 14.99,
            "metadata": {
              "color": "White",
              "size": "L"
            }
          }
        ],
        "source": "web",
        "metadata": {
          "checkout_url": "https://www.example.com/checkout/chk_88291",
          "checkout_type": "express"
        }
      }
    }
  ]
}
```




Trigger when an order is successfully completed or payment is confirmed.

#### Client-side implementation

Use SDK eCommerce event APIs where available. For platform-specific implementation examples, refer to [Log eCommerce events through the Braze SDK](https://www.braze.com/docs/developer_guide/analytics/logging_ecommerce_events).

**Important:**


This event is the primary revenue driver. It increments `total_revenue` by the value in `total_value` and increments `total_orders` by 1 on the user profile.



#### Event properties

| Property        | Data type | Required | Description                                                                                   |
|-----------------|-----------|----------|-----------------------------------------------------------------------------------------------|
| `order_id`      | String    | Yes      | Unique identifier for the order.                                                              |
| `cart_id`       | String    | No       | Cart identifier. Shared across cart, checkout, and order events for the user's cart mapping.  |
| `total_value`   | Float     | Yes      | Total monetary value of the order.                                                            |
| `subtotal_value`| Float     | No       | Subtotal value (post-discount, pre-tax/shipping).                                             |
| `tax`           | Float     | No       | Total tax applied to the order.                                                               |
| `shipping`      | Float     | No       | Total shipping cost.                                                                          |
| `currency`      | String    | Yes      | Three-letter ISO 4217 code.                                                                   |
| `total_discounts`| Float    | No       | Total amount of discounts applied to the order.                                               |
| `discounts`     | Array     | No       | Detailed list of discounts applied.                                                           |
| `products`      | Array     | Yes      | Items in the order. See product properties sub-table.                                         |
| `source`        | String    | Yes      | Source the event originates from.                                                             |
| `metadata`      | Object    | No       | Flexible key-value pairs. Recognized sub-property: `order_status_url` (String)                |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 aria-label="Event properties" }

#### Product properties (`products[]`)

| Property        | Data type | Required | Description                                 |
|-----------------|-----------|----------|---------------------------------------------|
| `product_id`    | String    | Yes      | Unique product identifier.                  |
| `product_name`  | String    | Yes      | Product display name.                       |
| `variant_id`    | String    | Yes      | Variant identifier.                         |
| `image_url`     | String    | No       | Product image URL.                          |
| `product_url`   | String    | No       | URL to the product page.                    |
| `quantity`      | Integer   | Yes      | Number of units in the cart.                |
| `price`         | Float     | Yes      | Variant unit price.                         |
| `metadata`      | Object    | No       | Flexible key-value pairs (for example, `color` or `size`).|
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 aria-label="Product properties (products[])" }

#### REST API example

```json
{
  "events": [
    {
      "external_id": "user_98765",
      "name": "ecommerce.order_placed",
      "time": "2026-04-28T14:35:42Z",
      "properties": {
        "order_id": "ord_77821",
        "cart_id": "cart_abc123",
        "total_value": 224.96,
        "subtotal_value": 209.97,
        "tax": 9.0,
        "shipping": 5.99,
        "currency": "USD",
        "total_discounts": 10.0,
        "discounts": [
          {
            "code": "SPRING10",
            "amount": 10.0,
            "type": "percentage"
          }
        ],
        "products": [
          {
            "product_id": "SKU-RUN-4821",
            "product_name": "Ultraboost Running Shoe",
            "variant_id": "UB-BLK-11",
            "image_url": "https://cdn.example.com/shoes/ub-blk-11.jpg",
            "product_url": "https://www.example.com/products/ultraboost-running-shoe?variant=UB-BLK-11",
            "quantity": 1,
            "price": 189.99,
            "metadata": {
              "color": "Core Black",
              "size": "11"
            }
          },
          {
            "product_id": "SKU-SOC-1102",
            "product_name": "Performance Running Socks",
            "variant_id": "SOC-WHT-L",
            "image_url": "https://cdn.example.com/socks/soc-wht-l.jpg",
            "product_url": "https://www.example.com/products/performance-running-socks?variant=SOC-WHT-L",
            "quantity": 2,
            "price": 14.99,
            "metadata": {
              "color": "White",
              "size": "L"
            }
          }
        ],
        "source": "web",
        "metadata": {
          "order_status_url": "https://www.example.com/orders/ord_77821/status"
        }
      }
    }
  ]
}
```




Trigger when an order is cancelled.

#### Client-side implementation

Use `logCustomEvent`. For platform-specific implementation examples, refer to [Log eCommerce events through the Braze SDK](https://www.braze.com/docs/developer_guide/analytics/logging_ecommerce_events).

**Important:**


This event decrements `total_orders` by 1 on the user profile. It does not affect `total_revenue`; use `order_refunded` to adjust revenue.



#### Event properties

| Property         | Type    | Required | Description                                                                                      |
|------------------|---------|----------|--------------------------------------------------------------------------------------------------|
| `order_id`       | String  | Yes      | Unique identifier for the order.                                                                 |
| `total_value`    | Float   | Yes      | Total monetary value of the order being cancelled. Must be ≥ 0 — send the absolute amount; Braze handles the decrement. |
| `subtotal_value` | Float   | No       | Subtotal value (post-discount, pre-tax/shipping).                                                |
| `tax`            | Float   | No       | Total tax applied to the order.                                                                  |
| `shipping`       | Float   | No       | Total shipping cost.                                                                             |
| `currency`       | String  | Yes      | Three-letter ISO 4217 code.                                                                      |
| `total_discounts`| Float   | No       | Total amount of discounts applied to the order.                                                  |
| `discounts`      | Array   | No       | Detailed list of discounts applied.                                                              |
| `cancel_reason`  | String  | Yes      | Reason the order was cancelled.                                                                  |
| `products`       | Array   | Yes      | Items in the cancelled order. See product properties sub-table.                                  |
| `source`         | String  | Yes      | Source the event originates from.                                                                |
| `metadata`       | Object  | No       | Flexible key-value pairs. Recognized sub-property: `order_status_url` (String)                   |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 aria-label="Event properties" }

#### Product properties (`products[]`)

| Property       | Data type | Required | Description                                   |
|----------------|-----------|----------|-----------------------------------------------|
| `product_id`   | String    | Yes      | Unique product identifier.                    |
| `product_name` | String    | Yes      | Product display name.                         |
| `variant_id`   | String    | Yes      | Variant identifier.                           |
| `image_url`    | String    | No       | Product image URL.                            |
| `product_url`  | String    | No       | URL to the product page.                      |
| `quantity`     | Integer   | Yes      | Number of units in the cart.                  |
| `price`        | Float     | Yes      | Variant unit price.                           |
| `metadata`     | Object    | No       | Flexible key-value pairs (for example, `color` or `size`). |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 aria-label="Product properties (products[])" }

#### REST API example

```json
{
  "events": [
    {
      "external_id": "user_98765",
      "name": "ecommerce.order_cancelled",
      "time": "2026-04-28T16:10:00Z",
      "properties": {
        "order_id": "ord_77821",
        "total_value": 224.96,
        "subtotal_value": 209.97,
        "tax": 9.0,
        "shipping": 5.99,
        "currency": "USD",
        "total_discounts": 10.0,
        "cancel_reason": "customer_request",
        "products": [
          {
            "product_id": "SKU-RUN-4821",
            "product_name": "Ultraboost Running Shoe",
            "variant_id": "UB-BLK-11",
            "quantity": 1,
            "price": 189.99,
            "metadata": {
              "color": "Core Black",
              "size": "11"
            }
          },
          {
            "product_id": "SKU-SOC-1102",
            "product_name": "Performance Running Socks",
            "variant_id": "SOC-WHT-L",
            "quantity": 2,
            "price": 14.99,
            "metadata": {
              "color": "White",
              "size": "L"
            }
          }
        ],
        "source": "web",
        "metadata": {
          "order_status_url": "https://www.example.com/orders/ord_77821/status"
        }
      }
    }
  ]
}
```




Trigger when a full or partial refund is issued.

#### Client-side implementation

Use `logCustomEvent`. For platform-specific implementation examples, refer to [Log eCommerce events through the Braze SDK](https://www.braze.com/docs/developer_guide/analytics/logging_ecommerce_events).

**Important:**


This event decrements `total_revenue` by the value in `total_value` and increments `total_refunds` on the user profile. For partial refunds, set `total_value` to the refunded amount only, not the original order total.



#### Event properties

| Property          | Data type | Required | Description                                                                                          |
|-------------------|-----------|----------|------------------------------------------------------------------------------------------------------|
| `order_id`        | String    | Yes      | Unique identifier for the original order.                                                            |
| `total_value`     | Float     | Yes      | Total monetary value of the refund. Must be ≥ 0 — send the absolute amount; Braze handles the increment to total_refunds. |
| `currency`        | String    | Yes      | Three-letter ISO 4217 code.                                                                          |
| `total_discounts` | Float     | No       | Total amount of discounts originally applied.                                                        |
| `discounts`       | Array     | No       | Detailed list of discounts.                                                                          |
| `products`        | Array     | Yes      | Items being refunded. See product properties sub-table.                                              |
| `source`          | String    | Yes      | Source the event originates from.                                                                    |
| `metadata`        | Object    | No       | Flexible key-value pairs. Recognized sub-property: `order_status_url` (String).                      |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 aria-label="Event properties" }

#### Product properties (`products[]`)

| Property        | Data type | Required | Description                                           |
|-----------------|-----------|----------|-------------------------------------------------------|
| `product_id`    | String    | Yes      | Unique product identifier.                            |
| `product_name`  | String    | Yes      | Product display name.                                 |
| `variant_id`    | String    | Yes      | Variant identifier.                                   |
| `image_url`     | String    | No       | Product image URL.                                    |
| `product_url`   | String    | No       | URL to the product page.                              |
| `quantity`      | Integer   | Yes      | Number of units in the cart.                          |
| `price`         | Float     | Yes      | Variant unit price.                                   |
| `metadata`      | Object    | No       | Flexible key-value pairs (for example, `color` or `size`).         |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 aria-label="Product properties (products[])" }

#### REST API examples




```json
{
  "events": [
    {
      "external_id": "user_98765",
      "name": "ecommerce.order_refunded",
      "time": "2026-04-29T10:05:00Z",
      "properties": {
        "order_id": "ord_77821",
        "total_value": 189.99,
        "currency": "USD",
        "total_discounts": 0,
        "products": [
          {
            "product_id": "SKU-RUN-4821",
            "product_name": "Ultraboost Running Shoe",
            "variant_id": "UB-BLK-11",
            "quantity": 1,
            "price": 189.99,
            "metadata": {
              "color": "Core Black",
              "size": "11",
              "refund_reason": "size_mismatch"
            }
          }
        ],
        "source": "web",
        "metadata": {
          "order_status_url": "https://www.example.com/orders/ord_77821/status"
        }
      }
    }
  ]
}
```



```json
{
  "events": [
    {
      "external_id": "user_98765",
      "name": "ecommerce.order_refunded",
      "time": "2026-05-02T11:08:30Z",
      "properties": {
        "order_id": "ORD-20260428-7891",
        "total_value": 29.98,
        "currency": "USD",
        "products": [
          {
            "product_id": "SKU-SOC-1102",
            "product_name": "Performance Running Socks",
            "variant_id": "SOC-WHT-L",
            "image_url": "https://cdn.example.com/socks/soc-wht-l.jpg",
            "product_url": "https://www.example.com/products/performance-running-socks?variant=SOC-WHT-L",
            "quantity": 2,
            "price": 14.99,
            "metadata": {
              "color": "White",
              "size": "L"
            }
          }
        ],
        "source": "web",
        "metadata": {
          "refund_method": "store_credit",
          "initiated_by": "customer"
        }
      }
    }
  ]
}
```





### eCommerce event post-processing

When you send an eCommerce event, Braze validates it against the expected schema for that event name. 

The following table summarizes what Braze automatically does for each event when validation passes. For what happens when validation fails, see [Event validation and troubleshooting](#event-validation-and-troubleshooting).

| Event                        | What Braze does automatically                                                                                     |
|------------------------------|-------------------------------------------------------------------------------------------------------------------|
| `ecommerce.order_placed`     | Increments **Total Revenue** by `total_value` and **Total Orders** by 1 on the user profile.                     |
| `ecommerce.order_cancelled`  | Decrements **Total Orders** by 1.                                                                                 |
| `ecommerce.order_refunded`   | Decrements **Total Revenue** by `total_value` and increments **Total Refund Value**.                              |
| `ecommerce.cart_updated`     | Creates or updates the carts mapping object on the user profile (full cart payloads, or incremental cart updates with optional `action`: `add`, `remove`, or `replace`). The cart expires after 30 days without an update. Braze keeps the 1,000 most recently updated carts per user profile.|
| `ecommerce.product_viewed`   | Updates [**Recently Viewed Products**](https://www.braze.com/docs/user_guide/data/activation/events/recommended_events/ecommerce_events/#recently-viewed-products) on the user profile. Available for segmentation, triggering, messaging personalization, and BrazeAI<sup>TM</sup> features (like item recommendations).|
| `ecommerce.checkout_started` | No user profile changes. Available for segmentation and triggering (for example, abandoned checkout flows).        |
| `ecommerce.product_searched` | Updates the user's [recent searches](https://www.braze.com/docs/user_guide/data/activation/events/recommended_events/ecommerce_events/#recent-searches-and-category-views) on the user profile. |
| `ecommerce.category_viewed`  | Updates the user's [recent category views](https://www.braze.com/docs/user_guide/data/activation/events/recommended_events/ecommerce_events/#recent-searches-and-category-views) on the user profile. |
| `ecommerce.wishlist_updated` | Adds products to or removes products from the [**Wishlist**](https://www.braze.com/docs/user_guide/data/activation/events/recommended_events/ecommerce_events/#wishlist) on the user profile. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="eCommerce event post-processing" }

**Important:**


Non-USD currency values are automatically converted to USD using the exchange rate on the date the event is reported. If you already report in USD, hardcode `USD` as the currency to avoid unintended conversion.



## Implementation details

### Data points and billing

eCommerce events don't consume [data points](https://www.braze.com/docs/user_guide/data/infrastructure/data_points). You can log them without any impact to your data point usage.

### Event size limit

Event properties sent to `/users/track` are capped at 102,400 bytes (100 KB) per event. For triggered campaign and Canvas messages, the `trigger_properties` sent to [`/campaigns/trigger/send`](https://www.braze.com/docs/api/endpoints/messaging/send_messages/post_send_triggered_campaigns) and [`/canvas/trigger/send`](https://www.braze.com/docs/api/endpoints/messaging/send_messages/post_send_triggered_canvases) have a stricter default limit of 51,200 bytes (50 KB).

For a best practice, send only the product information you need for triggering, personalizing, or attributing the event. Store richer product details—such as descriptions, full variant lists, inventory, or alternate images—in Braze Catalogs. Reference these details by `product_id` or `variant_id` when sending messages. Use the `metadata` object selectively for order or product-specific context that messaging will use.

### Currency handling

Braze automatically converts non-USD currency values to USD using the exchange rate on the date the event is reported. This converted value is what appears in revenue metrics.

**Tip:**


If you only operate in USD, hardcode `"currency": "USD"` in every event to avoid unnecessary conversion.



### Source field

The source property is a required string that identifies where the event originated. For example, `shopify`, `in-store POS`, or `custom_api`. This helps you distinguish integration sources when analyzing data in Currents exports or debugging validation issues.

### Metadata flexibility

Both the event-level and product-level metadata objects accept arbitrary key-value pairs, so you can attach custom dimensions without modifying the core schema. Common examples include `order_status_url`, `gift_wrapped`, `loyalty_points_earned`, or `warehouse_id`. These properties are available in Liquid personalization, Currents exports, and segmentation through [Segment Extensions](https://www.braze.com/docs/user_guide/audience/segments/segment_extension).

**Important:**


Recommended events use a strict schema. As a result, adding custom properties at the top level of properties will fail validation. Put all custom properties inside the event-level `metadata` object or the product-level `metadata` object inside `products[]`. These remain available for Liquid, Currents, and segmentation just like top-level fields.



## Event validation and troubleshooting

When you send a recommended eCommerce event through `/users/track` or any Braze SDKs, Braze validates the payload against the event's JSON schema during the processing of the recommended event. Validation runs automatically on every event whose name exactly matches a recommended event (for example, `ecommerce.order_placed` or `ecommerce.cart_updated`).

### What we validate

For each event whose name matches an eCommerce recommended event, Braze checks:

| Check                     | Example                                                                                                                      |
|---------------------------|------------------------------------------------------------------------------------------------------------------------------|
| Event name                | Must be exact. For example, `ecommerce.cart_updated` is correct—not `ecommerce.Cart_Updated`, `cartupdated`, or `cart_updated`. |
| Required properties present | `order_placed` requires `order_id`, `total_value`, `currency`, `products`, and `source`.                                   |
| Correct data types        | `total_value` must be a number; `currency` must be a string; `products` must be an array.                                   |
| No extra top-level properties | Custom fields under properties cause failure. Use the `metadata` object instead.                                         |
| Value constraints         | Monetary fields must be ≥ `0`. `currency` must be a valid ISO 4217 string.                                                  |
| Per-product fields        | Each item in `products[]` must include `product_id`, `product_name`, `variant_id`, `quantity`, and `price`.                 |
{: .reset-td-br-1 .reset-td-br-2 aria-label="What we validate" }

### Why we validate

eCommerce events power features that depend on consistent, predictable data including revenue tracking, the `{% shopping_cart %}` Liquid tag, the abandoned cart trigger, and reporting. When payloads diverge from the schema, these features produce silent inaccuracies (wrong revenue totals, missing carts, broken triggers). Validation enforces the contract upfront so downstream features behave predictably.

### When validation passes

The event is processed as an eCommerce recommended event with all associated post-processing. See [eCommerce recommended events](#event-schemas) for the full list of behaviors triggered by each event type.

#### Verify a successful event

After sending an event, you can confirm it was accepted and processed correctly using any of the following:

- [Event User Log](https://www.braze.com/docs/user_guide/administer/global/workspace_settings/logs_and_alerts/event_user_log): Open the user's profile in the dashboard and review their activity. Recommended events appear with their full property payload, so you can confirm the event landed and the values match what you sent.  
- [Custom events report](https://www.braze.com/docs/user_guide/analytics/reports/custom_events_report): Go to **Analytics** > **Custom Events Report** to see aggregate counts of each recommended event over time. This is useful for confirming production traffic is flowing as expected when your integration is live.
- [Test users](https://www.braze.com/docs/user_guide/administer/global/user_management/internal_groups?utm_source=operator_user&utm_medium=dashboard#adding-test-users): Mark a user in your development workspace as a test user, then trigger events from your integration against that user. Test users are flagged in the dashboard, making it easy to isolate and inspect end-to-end behavior.

### When validation fails

The event is not processed as a recommended event. Specifically:

- **The event is dropped entirely.** Invalid recommended eCommerce events do not land on the user profile, do not appear in Currents, and are not available for segmentation.  
- Downstream recommended-event features do not run, including:  
  - Revenue tracking (revenue reporting, user calculated fields like `total_revenue`)  
  - Cart object updates on the user profile  
  - **Update Cart** or **Place Order** triggers in Canvas and campaigns

How errors are reported depends on the ingestion path:

- **REST API (`/users/track`):** Each invalid event is reported in the response's errors array. Every entry tells you which event failed (index) and why (type). The top-level message field still says "success" which just means your request reached Braze, not that every event was valid. Always check for an errors array in the response.  
- **Braze SDKs:** SDK calls return immediately and validation runs in the background, so errors aren't sent back to your app. To find out about eCommerce event validation failures, watch for the failure summary email (see [Find failures](#find-failures)).

#### Example API error response

The `/users/track` endpoint returns field-level errors indicating which properties failed and why. Note that the top-level `message` may return `"success"` because the event was accepted into the pipeline; the `errors` array tells you which fields failed schema validation. See the following example error response for an example.

```json
{
 "message": "success",
 "errors": [{ "index": 0, "input_array": "purchases", "type": "'currency' must be an ISO 4217 currency" }]
}
```

Failures are also classified internally and aggregated for the failure summary email:

| Failure type           | Meaning                                           | Example                                                        |
|------------------------|---------------------------------------------------|----------------------------------------------------------------|
| `missing_property`     | A required field is absent.                       | `order_placed` sent without `order_id`.                        |
| `extra_property`       | A field was added that the schema doesn't define. | A custom `gift_wrapped` field at the top of `properties` instead of inside `metadata`. |
| `unexpected_data_type` | A field is the wrong type.                        | `total_value: "29.99"` (string) instead of `29.99` (number).   |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="Example API error response" }

**Note:**


Event names that don't exactly match a recommended event (for example, `ecommerce.OrderPlaced`) skip validation entirely and are recorded as ordinary custom events. They appear in Currents and segmentation under the name you sent, but receive no recommended-event processing and no `errors` entry in the response.



#### Find failures

Braze emails your workspace admins a summary of recommended event validation failures so you can identify and fix integration issues without manually monitoring every event.

The summary email includes:

- **Total error count:** Error counts for the reporting period.  
- **Errors by event:** A breakdown of how many events failed for each recommended event type (for example, `ecommerce.cart_updated` and `ecommerce.order_placed`). Use this to identify which events in your integration need attention first.  
- **Errors by source:** A split between API and SDK, so you can pinpoint which integration is generating the failures.

If you're not receiving these emails or want to verify the recipient list, contact your Braze account team.

#### Diagnose and fix failures

When you receive a failure summary email:

1. **Identify the failing event and source.** The email separates failures by event name and integration source (`sdk` versus `rest_api`), so you can pinpoint which integration needs the fix. If you have multiple sources sending the same event (for example, your storefront SDK and a backend webhook both sending `cart_updated`), tackle them independently.  
2. **Compare your payload to the schema** in [Event schemas](#event-schemas). Most failures fall into one of three patterns:  
   - `missing_property`: A required field is absent. To solve this, add the required field.  
   - `extra_property`: A custom field is at the top level of `properties`. To solve this, move the custom field inside `metadata` (event-level) or `products[].metadata` (per product).  
   - `unexpected_data_type`: A value is the wrong type (for example, `total_value` sent as a string). To solve this, convert the value before sending.  
3. **Test the fixed payload in a development workspace** before rolling out to production. Send a known test event for a test user, then verify the expected recommended-event behavior on that user's profile (for example, the cart object updates, revenue increments, or the abandoned-cart trigger fires).  
4. **Monitor the next failure email** to confirm the failure count for that event, source, and type drops to zero.

For full property requirements per event, see [Event schemas](#event-schemas).   
