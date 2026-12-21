# How to use eCommerce Events

> eCommerce [recommended events](https://www.braze.com/docs/recommended_events) use a shared, order-level schema, which lets Braze build reliable features on top of your eCommerce data—including user profiles, segmentation, messaging, reporting, and AI-powered recommendations. The sections in this article cover how to use each capability in Braze.<br><br> See [Event schemas](https://www.braze.com/docs/user_guide/data/activation/events/recommended_events#event-schemas) for property requirements and data types, and [Event validation and troubleshooting](https://www.braze.com/docs/user_guide/data/activation/events/recommended_events#event-validation-and-troubleshooting) for what happens when an event fails validation.

Because eCommerce events follow a predictable schema, Braze can build reliable features on top of them, from revenue tracking and pre-built Canvas templates to AI-powered recommendations. The following sections give you a quick overview of each capability with links to the full documentation.

**Note:**


Braze eCommerce events and their segmentable event properties don't count toward [data points](https://www.braze.com/docs/user_guide/data/infrastructure/data_points).



<a id="transactions-tab" aria-hidden="true"></a>

## Commerce tab {#commerce-tab}

The **Commerce** tab on each user profile includes the following modules:

| Module | What it shows |
| --- | --- |
| [**Order Activity**](#order-activity) | Calculated revenue and order metrics |
| [**Active Cart**](#active-cart) | The latest cart from `ecommerce.cart_updated` events |
| [**Recently Viewed Products**](#recently-viewed-products) | Product variants from `ecommerce.product_viewed` events |
| [**Wishlist**](#wishlist) | Products from `ecommerce.wishlist_updated` events |
| [**Subscriptions**](#subscriptions) | Subscriptions that haven't ended, from subscription events |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Commerce tab modules" }

When an anonymous user is identified, the eCommerce data on their profile (recently viewed products, wishlist, subscriptions, and search and category history) carries over to the identified profile and combines with what is already there. Maintaining this data doesn't consume [data points](https://www.braze.com/docs/user_guide/data/infrastructure/data_points).

### Order Activity {#order-activity}

The **Order Activity** module surfaces three calculated metrics that update in real time as events are processed. The order-level model of these calculations cleanly separates product prices from total order value.

| Metric | Formula |
| ----- | ----- |
| Total Revenue | sum (`order_placed.total_value`) − sum (`order_refunded.total_value`) |
| Total Orders | count (distinct `order_placed`) − count (distinct `order_cancelled`) |
| Total Refund Value | sum (`order_refunded.total_value`) |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Order Activity metrics" }

### Active Cart {#active-cart}

The **Active Cart** module shows the latest cart on the user profile. That view is especially helpful while you test. You can use it to confirm cart contents, validate cart-based journeys, or verify that `ecommerce.cart_updated` events are updating the profile as you expect.

**Active Cart** includes the following:

- **Cart ID** — Identifier for the cart that last received an `ecommerce.cart_updated` event.
- **Last updated** — Timestamp of the most recent cart update.
- **Total cart value** — Total value of the line items in the current cart.
- **View products** — A link to open the list of products in the cart (up to 50 products).

### Recently Viewed Products {#recently-viewed-products}

When Braze receives an `ecommerce.product_viewed` event, that product is stored on the user profile in **Recently Viewed Products**. Braze keeps the list only for workspaces that have at least one [catalog](https://www.braze.com/docs/user_guide/data/activation/catalogs). Without a catalog, views aren't stored.

Each entry stores only the product ID, variant ID, SKU (when the event's `metadata.sku` has one), view times, view count, and whether the variant was purchased. Product names, images, URLs, and prices come from your catalog when the list is used in a message, so they always reflect your current catalog. On the user profile, **Recently Viewed Products** shows the product name and image from your catalogs, and shows only the IDs for products that aren't in any catalog.

Each product variant is its own entry. For example, the same product in two colors creates two entries. The list keeps the 10 most recently viewed variants. Entries older than 30 days aren't shown.

When an `ecommerce.order_placed` event includes a product that is on the list, Braze marks that entry as purchased.

Use the list for near-term messaging such as browse abandonment, cart reminders, order confirmations, and homepage banners. For segmentation and audience building on `ecommerce.product_viewed`, use [Calculated Attributes](https://www.braze.com/docs/user_guide/data/activation/attributes/calculated_attributes) or [Calculated Filters](https://www.braze.com/docs/user_guide/audience/segments/calculated_filters) instead—those recompute on a daily schedule. **Recently Viewed Products** updates as events arrive and is meant for messaging in the same session or soon after.

To personalize messages from the list, use the [`recently_viewed_products`](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/liquid/supported_personalization_tags/#recently-viewed-products-tag) Liquid tag or a [dynamic product block](https://www.braze.com/docs/user_guide/messaging/design_and_edit/product_blocks/#products-from) set to **Recently viewed**.

### Wishlist {#wishlist}

When Braze receives an `ecommerce.wishlist_updated` event, it adds or removes that event's products in the user profile's **Wishlist** section, based on the event's `action`. Braze keeps one wishlist per user, so products sent with different `wishlist_id` values share the same list.

Each product variant is its own entry, shown with its price and when it was added. The wishlist keeps up to 25 products; when a user adds more, the earliest-added product is removed. Entries don't expire, and placing an order doesn't remove a product. A product stays until Braze receives an `ecommerce.wishlist_updated` event with the `action` set to `remove`. Braze applies adds and removes in the order they happened, even when events arrive late.

Use the wishlist for wishlist reminders and gift guides. To personalize messages from it, use the [`purchase_intent`](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/liquid/supported_personalization_tags/#purchase-intent-tag) Liquid tag or a [dynamic product block](https://www.braze.com/docs/user_guide/messaging/design_and_edit/product_blocks/#products-from) set to **Wishlist**.

### Subscriptions {#subscriptions}

When Braze receives a valid subscription event, it updates that subscription in **Subscriptions** on the user profile. The module lists each subscription that hasn't ended, with its status, next charge date, and last event. Subscription charges don't count toward **Order Activity** unless you also send an `ecommerce.order_placed` event for each charge. For the events, fields, and limits, see [Subscription events](https://www.braze.com/docs/user_guide/data/activation/events/recommended_events/subscription_events).

To personalize messages from subscriptions, use the [`ecommerce_subscriptions`](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/liquid/supported_personalization_tags#ecommerce-subscriptions-tag) Liquid tag. To segment on them, use the **Active subscriptions**, **Next subscription charge date**, and **Last subscription cancelled at** filters.

## Search and category history {#recent-searches-and-category-views}

When Braze receives `ecommerce.product_searched` and `ecommerce.category_viewed` events, it stores the user's most recent search, their most recent category view, and up to 25 recently searched products and 25 recently viewed categories on the user profile. Braze keeps the first five products from each search. This history isn't shown in the dashboard.

Searched products and viewed categories older than 30 days are left out. If the same search or category view repeats within a few minutes, Braze records the event but doesn't update the history.

Use this history for search follow-ups and category recommendations. To personalize messages from it, use the [`purchase_intent`](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/liquid/supported_personalization_tags/#purchase-intent-tag) Liquid tag. To segment on it, use the **Last search term** and **Last viewed category** filters, which match the most recent search or category view regardless of its age.

## eCommerce orchestration

### Segmentation

Braze provides four ways to segment users based on eCommerce data:

- **eCommerce filters:** Use the **eCommerce** category in the segmenter, which contains filters powered by eCommerce recommended events (such as **Last Order Placed**, **Total Revenue**, **Last search term**, **Last viewed category**, and **Active subscriptions**). For a complete list of available filters, see [Segment filters](https://www.braze.com/docs/user_guide/audience/segments/segmentation_filters).
- **Custom event filters:** Because eCommerce events behave like custom events, all existing custom event filters work immediately. For example, you can filter by "Has performed custom event `ecommerce.order_placed` more than X times" or "First performed custom event `ecommerce.order_placed`".
- **Segment Extensions:** For segmenting off nested event properties including the nested products array or the metadata objects properties, use [Segment Extensions](https://www.braze.com/docs/user_guide/audience/segments/segment_extension) with nested event property filtering. This lets you build audiences like "users who purchased product SKU-123 in the last 90 days" or combine criteria across different properties of the same order.
- **Calculated Filters:** To target users by a product on their wishlist, build a [Calculated Filter](https://www.braze.com/docs/user_guide/audience/segments/calculated_filters) on **Wishlist updated** where the `action` is `add` and the product is `products.product_id`, such as users who added product X to their wishlist in the last 30 days. The filter also matches users who have since removed the product. To count searches or categories viewed, build [Calculated Attributes](https://www.braze.com/docs/user_guide/data/activation/attributes/calculated_attributes) on these events, such as **Count** on `ecommerce.product_searched` or **Distinct count** of `category_id` on `ecommerce.category_viewed`.





**Important:**


 is currently in early access. Contact your Braze account manager if you're interested in participating in the early access.





If you need to filter on custom properties that aren't part of the documented event schema, nest them under `metadata` when you log the event (for example, `metadata.color` instead of `color`). Custom top-level properties you send through the API or SDK aren't valid for extension property filters—even if those properties appear in your event data. Using a non-allowlisted top-level property prevents the extension from saving or unarchiving.

**Important:**


Segment Extensions for eCommerce recommended events are a paid feature and in early access. If you're interested in participating in the early access, contact your customer success manager. Confirm your plan includes access before recommending nested property segmentation to your team.



### Triggering

You can use performed custom event triggers with eCommerce events throughout Braze, just like with other custom events. For abandoned cart flows, use the **Update Cart** trigger to properly capture cart updates.

Additionally, Braze offers a dedicated **Place Order** trigger, which lets you start journeys or take actions when a user places an order. For more information, see [Action-based delivery](https://www.braze.com/docs/user_guide/messaging/campaigns/schedule_your_campaign/triggered_delivery).

Braze also offers dedicated triggers for the purchase intent events: **Search for product** fires when a user submits a search, **View category** fires when a user views a category page, and **Update wishlist** fires when a user adds or removes a wishlist product.

#### Property filters

**Place Order** and **Update Cart** triggers can also filter on the properties carried by the event, so a trigger fires only for the orders or carts you care about:

- **Basic properties** match a top-level property on the event, such as `total_value` or `currency`.
- **Nested properties** look inside the `products` array. Because each product carries its own properties, `products[].metadata.category` matches when any product in the order or cart satisfies the condition.

Nest custom product fields under `metadata` (for example, `products[].metadata.brand`). A product property that isn't part of the [event schema](https://www.braze.com/docs/user_guide/data/activation/events/recommended_events#event-schemas) fails validation, so a filter on it never matches.

For example, combining `total_value` is more than `1000` with `products[].metadata.category` equals `shoes` triggers only for high-value orders that contain footwear. Before property filters, you could trigger on an order being placed but not on what the order contained.

Property filters are available on the following surfaces:

- **Place Order:** Campaign and Canvas triggers, exception events, Canvas exit criteria, Action Paths steps, conversion events, and Content Card removal events. Basic and nested properties are supported. On in-app message triggers, **Place Order** supports only basic properties.
- **Update Cart:** Campaign and Canvas triggers, exception events, Canvas exit criteria, and Action Paths steps. Basic and nested properties are supported. On conversion events, Content Card removal events, and in-app message triggers, **Update Cart** is backed by the `ecommerce.cart_updated` custom event and supports basic properties only.

**Note:**


On a nested filter, `does not equal` matches when no item in the array matches. A cart filtered on `products[].metadata.category` does not equal `shoes` matches only once every pair of shoes has been removed from the cart, not when the cart also contains other categories.



In-app message triggers are evaluated on the device, so **Place Order** can't target a specific product or filter on nested properties there. The **Place order for specific product** option is disabled in the composer. To act on a specific product, use a campaign in another channel or a Canvas instead.

#### Scoping an order to a specific product

To trigger only when an order contains a specific product, add a nested property filter on the **Place Order** trigger. This isn't available on in-app message triggers.

| Goal | Nested property filter |
|---|---|
| Product name | `products[].product_name` equals *value* |
| Product ID | `products[].product_id` equals *value* |
| Product variant ID | `products[].variant_id` equals *value* |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Scoping an order to a specific product" }

##### Saved behaviors with product scope

If you configured a **Place Order** behavior before property filters were available, it may still use **Place order for specific product** with a **Product Identifier** (product name, `product_id`, or `variant_id`). Those saved behaviors keep working and continue to match exactly as before, so existing campaigns and Canvases are unaffected.

To switch a saved behavior to property filters, select **Place any order**. That replaces the product scope controls with property filters. Use the following table to recreate the same scope:

| Previous **Product Identifier** | Equivalent nested property filter |
|---|---|
| Product name | `products[].product_name` equals *value* |
| Product ID | `products[].product_id` equals *value* |
| Product variant ID | `products[].variant_id` equals *value* |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Migrating product scope to property filters" }

**Important:**


Moving a behavior to **Place any order** can't be undone. If you still need it, re-create the scope as a nested property filter.



![Place order trigger with property filters enabled and a basic property filter set to total_value more than 100.](https://www.braze.com/docs/assets/img/recommended_events/places_order_trigger.png?4d8e3ae937d4de108d54ef8014698240)

### Liquid personalization

eCommerce events support [Liquid personalization](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/liquid/using_liquid) the same way custom events do. Use these approaches to pull product data into your messages:

| Approach | What it does |
| --- | --- |
| Event properties | Reference event properties directly in messaging. To pull catalog fields such as images or live pricing, join your catalog with the event using `product_id` or `variant_id` as the linking identifier. |
| `{% shopping_cart %}` | Loops through a user's current cart contents for abandoned cart reminders, checkout nudges, or order confirmations. For more information, see the [shopping cart tag](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/liquid/supported_personalization_tags/#shopping-cart-tag). |
| `{% recently_viewed_products %}` | Loops through the user's [**Recently Viewed Products**](#recently-viewed-products) for browse abandonment and similar messaging. For more information, see the [recently viewed products tag](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/liquid/supported_personalization_tags/#recently-viewed-products-tag). |
| `{% purchase_intent %}` | Loops through the user's [**Wishlist**](#wishlist) and [recent searches and category views](#recent-searches-and-category-views) for wishlist reminders and search follow-ups. For more information, see the [purchase intent tag](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/liquid/supported_personalization_tags/#purchase-intent-tag). |
| `{% ecommerce_subscriptions %}` | Loops through the user's [**Subscriptions**](#subscriptions) for upcoming-charge reminders and win-back messages. For more information, see the [subscriptions tag](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/liquid/supported_personalization_tags#ecommerce-subscriptions-tag). |
{: .reset-td-br-1 .reset-td-br-2 aria-label="eCommerce Liquid personalization approaches" }

#### Related articles

<ul class="guide_tiles"><li><a href="/docs/ecommerce_use_cases"><div class="guide_tile guide_tile_has_description"><span class="guide_tile_text"><span class="guide_tile_title">eCommerce use cases</span><span class="guide_tile_description">Ready-to-use Liquid samples.</span></span></div></a></li><li><a href="/docs/user_guide/messaging/design_and_edit/product_blocks"><div class="guide_tile guide_tile_has_description"><span class="guide_tile_text"><span class="guide_tile_title">Drag-and-drop product blocks</span><span class="guide_tile_description">No-code product showcases. Early access.</span></span></div></a></li></ul>

### eCommerce Canvas templates

Braze provides ready-to-use Canvas templates pre-configured with eCommerce recommended events as entry, exit, and conversion criteria, so you can launch lifecycle flows without custom setup. Each template ships with drag-and-drop email designs and supports drag-and-drop product blocks (currently in early access). For detailed use cases and Liquid examples, see [eCommerce use cases](https://www.braze.com/docs/ecommerce_use_cases).

These templates cover the most common eCommerce lifecycle flows. Use them as a starting point, then customize the timing, channels, and creative for your audience.




Re-engages users who viewed a product but didn't add it to their cart.

Use this template when you want to bring browsers back to consider products they recently viewed but didn't act on.

| Setting | Value |
| --- | --- |
| Entry event | `ecommerce.product_viewed` |
| Exit events | `ecommerce.product_viewed`, `ecommerce.cart_updated`, `ecommerce.checkout_started`, Placed Order |
| Conversion event | Placed Order |
{: .reset-td-br-1 .reset-td-br-2 aria-label="eCommerce Canvas templates" }




Recovers users who added items to their cart but didn't begin checkout.

Use this template when you want to remind users about items in their cart and drive them back to complete checkout.

| Setting | Value |
| --- | --- |
| Entry event | `ecommerce.cart_updated` |
| Exit events | `ecommerce.cart_updated`, `ecommerce.checkout_started`, Placed Order |
| Conversion event | Placed Order |
{: .reset-td-br-1 .reset-td-br-2 aria-label="eCommerce Canvas templates" }

**Tip:**


The `ecommerce.cart_updated` event supports full cart replacement (each event can describe the entire cart) or incremental updates using the `add` and `remove` values for the optional `action` property. Pick one approach per cart and avoid mixing replacement and incremental cart updates for the same `cart_id`. The stored cart keeps the `currency` from the most recent cart event; a cart update in a different currency replaces the stored cart instead of mixing values from two currencies. Use the `{% shopping_cart %}` Liquid tag in your message to dynamically display the current cart contents at send time.






Recovers users who started checkout but didn't complete the purchase.

Use this template when you want to recover purchases at the highest-intent stage of the funnel.

| Setting | Value |
| --- | --- |
| Entry event | `ecommerce.checkout_started` |
| Exit event | Placed Order |
| Conversion event | Placed Order |
{: .reset-td-br-1 .reset-td-br-2 aria-label="eCommerce Canvas templates" }




Confirms a successful purchase and follows up with a feedback survey to drive review collection and post-purchase engagement.

Use this template when you want to streamline post-purchase communication and gather customer feedback in a single workflow.

| Setting | Value |
| --- | --- |
| Entry event | `ecommerce.order_placed` |
| Conversion event | Start Session |
{: .reset-td-br-1 .reset-td-br-2 aria-label="eCommerce Canvas templates" }




#### Customize templates

These templates are designed to be a starting point. Common customizations include:
  - **Customize the email:** Each template includes a pre-configured email built with the drag-and-drop editor which is fully editable to match your brand and content.
  - **Add channels:** Pair email with push, SMS, or in-app messages for cross-channel reinforcement.
  - **Add delays and decision splits:** Branch users by behavior (for example, high-value cart compared to low-value cart) or wait periods between messages.
  - **Swap creative:** Replace the included email template with your brand's visual style.
  - **Use product blocks:** Use drag-and-drop product blocks (in the early access program) to dynamically render abandoned cart contents or browsed products without writing custom Liquid.

For more advanced lifecycle strategies, including Liquid personalization examples, see [eCommerce use cases](https://www.braze.com/docs/ecommerce_use_cases).

## eCommerce reporting

eCommerce recommended events power the same revenue surfaces customers already use today. When your integration is sending eCommerce events, the following reports include eCommerce revenue automatically:

| Report                                      | What it shows                             |
|---------------------------------------------|-------------------------------------------|
| Revenue Report                              | Total revenue, average daily revenue, daily purchases, and revenue per user over time across all sources for your selected date range and apps.                                                                                     |
| [Revenue - Last Touch Attribution](https://www.braze.com/docs/user_guide/analytics/dashboards/dashboard_builder#revenue---last-touch-attribution) dashboard | Revenue attributed to the last campaign or Canvas a user interacted with before placing an order. Touch events include email clicks, push opens, Content Card clicks, in-app message clicks, and SMS or WhatsApp short link clicks. |
| Campaign and Canvas analytics                | Total revenue attributed to a specific campaign or Canvas within the primary conversion window.                                                                                   |
| Conversions report                          | Revenue tied to conversion events on campaigns and Canvases.<br><br> To count `ecommerce.order_placed` revenue, the campaign or Canvas must use the **Places Order** conversion event type. For more information, see [Conversion events](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/conversion_events).                                                                                    |
| Segment Insights                            | Revenue comparisons across segments in the segment insights dashboard.                                                               |
| Report Builder                              | Revenue metrics in custom reports built in Report Builder.                                                                                  |
| Dashboard Builder                           | Revenue metrics in custom dashboards built in Dashboard Builder.                                                                                  |
{: .reset-td-br-1 .reset-td-br-2 aria-label="eCommerce reporting" }

For non-user calculated fields (for example, campaign or Canvas revenue), revenue is calculated the same way across all reports: `price` multiplied by `quantity` per product in the order, summed across the products in each `order_placed` event.

**Note:**


Revenue calculations cap individual product quantities at 1,000 units per order. If a quantity field is missing for a product, it defaults to one unit. The original `ecommerce.order_placed` event retains the full quantity you sent—only the revenue calculation applies the cap.

If you're migrating from legacy purchase events to `ecommerce.order_placed`, coordinate with your Braze account team before making any integration changes. During the transition period, send both legacy purchase and `ecommerce.order_placed` events to confirm they're triggering correctly and to prepare your active campaigns, Canvases, and segments to migrate to the new event. Your account team can then help you plan the cutover to switch revenue reporting from legacy purchase events to `ecommerce.order_placed`.



### BrazeAI<sup>TM</sup>

[Predictive Events](https://www.braze.com/docs/user_guide/brazeai/predictive_suite/predictive_events), [Predictive Churn](https://www.braze.com/docs/user_guide/brazeai/predictive_suite/predictive_churn), and [item recommendations](https://www.braze.com/docs/user_guide/brazeai/item_recommendations) support eCommerce events as target events and signals, and have a dedicated "Order Placed" option. The standardized schema makes these models more reliable because the data is consistent across your user base.

### Export data

Braze offers several ways to export eCommerce event data for use in your data warehouse, BI tools, or downstream systems. eCommerce recommended events are exported through the same channels as your other event data.

| Export path                         | What's included                                                                                                                                                                                 |
|------------------------------------- |------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Currents](https://www.braze.com/docs/user_guide/data/distribution/braze_currents)                            | eCommerce events stream as custom events; search the `ecommerce.*` namespace to find them. Products from each order are available as purchases.                                                |
| [Snowflake Data Sharing](https://www.braze.com/docs/partners/data_and_analytics/data_warehouses/snowflake/data_sharing)               | eCommerce events are shared as custom events; search the `ecommerce.*` namespace to find them. Products from each order are available in the purchases table.                                   |
| [Export segment data to CSV](https://www.braze.com/docs/user_guide/data/distribution/export_braze_data/segment_data_to_csv)           | CSV export of segment members. To include eCommerce events, select them by name from the custom events dropdown.                                                                                |
| [Export user profile by Segment (API)](https://www.braze.com/docs/api/endpoints/export/user_data/post_users_segment#endpoint-reference) | User profile data for segment members, returned via API. eCommerce events are included as custom events.                                                                                        |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Export data" }
### How do I segment users by a specific product?

The segmenter allows you to filter by the number of times a user performed an eCommerce event. To filter by specific product properties (such as `product_id` or `product_name`), use [Segment Extensions](https://www.braze.com/docs/user_guide/audience/segments/segment_extension), which support nested event property filtering. For example, you can find all users who purchased product "SKU-123" in the last 90 days.
