# Drag-and-drop product blocks 

> The drag-and-drop editor empowers you to quickly add and configure product blocks to your messages for seamless product showcases, without the need to create custom Liquid code. 

**Important:**


Drag-and-drop product blocks are in early access for email. Static product blocks are also available for Banners. Dynamic product blocks are available for email in Canvas only. Contact your Braze account manager if you're interested in participating in the early access.



## Requirements 

| Requirement | Description |
| --- | --- |
| eCommerce recommended events | [eCommerce recommended events](https://www.braze.com/docs/ecommerce_events) provide standardized data schemas for key behavioral events that occur before and after an order is placed. These events replace the legacy Braze purchase event and are becoming the standard for tracking commerce-related behavior. <br><br> eCommerce recommended events are required for dynamic product blocks. |
| eCommerce Canvas templates | The eCommerce recommended events support pre-built templates, including eCommerce Canvas templates designed for essential use cases such as abandoned browsing, abandoned carts, and order confirmations. <br><br>If you plan to implement any of these essential eCommerce use cases using the [eCommerce Canvas templates](https://www.braze.com/docs/ecommerce_use_cases), you must use or follow the provided Canvas template. |
| Braze catalog | You must create a Braze catalog that includes the following fields, which you use in your product block configuration:{::nomarkdown}<code><ul><li>product_title</li><li>product_url</li><li>variant_image_url</li></ul></code>{:/} |
| Catalog selection | For static product blocks, you must create a [catalog selection](https://www.braze.com/docs/user_guide/data/activation/catalogs/selections) to specify which products to include in your product block. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Requirements" }

## Types of drag-and-drop product blocks

| Product block | Purpose | Use cases | Availability |
| --- | --- | --- | --- |
| Dynamic | Personalize your messaging with a showcase of products based on customer interactions by using [eCommerce recommended events](https://www.braze.com/docs/ecommerce_events) and catalogs. Choose products from the Canvas trigger event or from the user's [**Recently Viewed Products**](https://www.braze.com/docs/user_guide/data/activation/events/recommended_events/ecommerce_events/#recently-viewed-products). | {::nomarkdown}<ul><li>Abandoned browse</li><li>Abandoned cart</li><li>Abandoned checkout</li><li>Order confirmations</li><li>Other Canvas journeys with recently viewed products</li></ul>{:/} | Available for email in Canvas only. |
| Static | Personalize products using data stored in a Braze catalog. You must use a [catalog selection](https://www.braze.com/docs/user_guide/data/activation/catalogs/selections) to specify which products to include. | Perfect for showcasing new product launches or category-specific offerings.| Available for email and Banners. |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 aria-label="Types of drag-and-drop product blocks" }

## Product block content configuration

Each block type has different content configurations. 

### Product fields

In the **Product Fields** section, select your product block type, then toggle on the fields you’d like to include for each product. Each field is pulled from different sources based on the type of product block you select.

#### Dynamic product block

##### Products from {#products-from}

In **Products from**, choose how the dynamic block selects products:

| Option | Description |
| --- | --- |
| **Trigger event** | Products come from the eCommerce event that triggered the Canvas, such as a product view, cart update, checkout, order, search, or category view. For `ecommerce.product_searched` and `ecommerce.category_viewed`, the block shows the first 24 products in the event's `products` array. |
| **Recently viewed** | Products come from the user's [**Recently Viewed Products**](https://www.braze.com/docs/user_guide/data/activation/events/recommended_events/ecommerce_events/#recently-viewed-products). This source works with any Canvas trigger, not only eCommerce events. |
| **Wishlist** | Products come from the user's [**Wishlist**](https://www.braze.com/docs/user_guide/data/activation/events/recommended_events/ecommerce_events/#wishlist). Works with any Canvas trigger, not only eCommerce events. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Dynamic product block Products from options" }

When **Products from** is **Recently viewed**:

- You must select a catalog. Title, image, URL, and price come from the matched catalog item, using the catalog's mapped fields when it has them. Products that aren't in the catalog are left out.
- Each variant is its own product. The title shows the variant, for example `Linen Shirt - Red`.
- You can leave out products that are currently in the cart. Purchased products are always left out.
- Quantity isn't shown for this source.
- **Preview as a User** doesn't show a user's recently viewed products. With a random or existing user, the block is empty. To check the layout, choose **Custom user** and set **Number of items to render**, which fills the block with sample items from the selected catalog. To see a user's actual recently viewed products, send a test.

When **Products from** is **Wishlist**:

- The block shows up to 25 products on the user's wishlist, most recently added first.
- You must select a catalog. Title, image, URL, and price come from the matched catalog item. Each product is matched by variant ID, then SKU, then product ID. When the product isn't in the catalog, or its catalog item is missing a field, the block uses the value sent with the wishlist event.
- Each variant is its own product. The title shows the variant, for example `Linen Shirt - Red`.
- Quantity isn't shown for this source.
- **Preview as a User** shows the selected user's wishlist. **Custom user** sample items don't fill a **Wishlist** block. To see products, preview as a user who has products on their wishlist, or send a test.

**Recently viewed** shows only products that are in the catalog. **Wishlist** falls back to the product details sent with the event when a product or field isn't in the catalog.

If the user has no products for the selected source, the block renders empty and the message still sends. To skip the message instead, add an HTML block before the product block with a check such as `{% purchase_intent %}{% if purchase_intent.recently_wishlisted_products.size == 0 %}{% abort_message('no wishlist products') %}{% endif %}` for **Wishlist**, or the matching check on `recently_viewed_products.products` for **Recently viewed**.

**Note:**


Dynamic product blocks, including **Recently viewed**, are available for email. Dynamic product blocks aren't available for Banners.



| Product field | Source |
| --- | --- | 
| Variant image | Catalogs | 
| Product title | Catalogs | 
| Button for product URL | Catalogs |
| Price | eCommerce recommended event property for **Trigger event**; catalog item for **Recently viewed** and **Wishlist** |
| Quantity | eCommerce recommended event property for **Trigger event** only |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Dynamic product block" }


![Product fields for a dynamic product block, which are divided into catalog data and event data](https://www.braze.com/docs/assets/img/product_blocks/dynamic_fields.png?cfbc61d1d35ead8d1103cf60b656c82c){: style="max-width:50%;"}

#### Static product block

| Product field | Source |
| --- | --- |
| Variant image | Catalogs |
| Product title | Catalogs |
| Button for product URL | Catalogs |
| Price | Catalogs |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Static product block" }

![Product fields for a static product block, which are all categorized as catalog data.](https://www.braze.com/docs/assets/img/product_blocks/static_fields.png?343ae18efe7098cb9352a9fc2b38297e){: style="max-width:50%;"}

### Layout options

Use layout options to customize how your products display within your product block.

| Option | Description |
| --- | --- |
| Product orientation | Choose how the image and product fields within the block are oriented. |
| Alignment | Adjust the alignment of the text fields and button within the block. |
| Max products per row | In email, display up to three products per row, up to 12 products total for static product blocks, and up to 24 products total for dynamic product blocks. In Banners, the number of products per row depends on the block width and the minimum card width, and you can show up to 12 products total. |
| Product spacing | Set the spacing between products. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Layout options" }

![Layout options for product orientation, alignment, max products per row, and product spacing.](https://www.braze.com/docs/assets/img/product_blocks/layout_options.png?2f6c3b26ddd0280eee7a5beca3713377){: style="max-width:50%;"}

### Global email style settings 

[Global email style settings](https://www.braze.com/docs/user_guide/channels/email/customize/email_global_style_settings) allow you to apply consistent styling to your emails within Braze. This means you can define specific styles—such as fonts, colors, and button designs—that automatically apply to all your emails.

#### How global email style settings work with product blocks

Existing styles for paragraphs and buttons automatically apply to the text and button elements within the product block. This means that your product block consistently uses any formatting you have set for paragraphs and buttons, maintaining a cohesive look throughout your email.

## Setting up product blocks

### Catalog setup 

**Important:**


If you’re using the Braze and Shopify integration for [product syncing](https://www.braze.com/docs/shopify_catalogs), you don’t need to take any additional steps to use drag-and-drop product blocks.

If you don’t have product variant information, you need to duplicate their top-level product information in both the product and the product variant fields within the event payloads and catalogs. This means you need to provide the same product details for both identifiers to maintain consistency for the product block to work properly.



To use drag-and-drop product blocks, you need to set up a Braze catalog that includes specific field values. You use these fields in your product block configuration. Make sure your catalog includes the following fields:

| Field | Description |
| --- | --- |
|`product_title` | The title of the product.|
|`product_url` | The URL where customers can view or purchase the product. |
|`variant_image_url` | The URL for the variant image. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Catalog setup" }

Get a jumpstart by working off this [sample Product Catalog](https://www.braze.com/docs/assets/download_file/ecommerce_product_catalog_sample.csv), which includes the required fields. 

![A sample CSV file with the required fields in addition to others.](https://www.braze.com/docs/assets/img/ecommerce/sample_product_catalog.png?a208a05e000590d1191fad17f989afd0)

#### Mapping to catalog fields

In the **Settings** tab of your catalog, you can select the **Product blocks** toggle to map to specific fields and information in your catalog. This allows you to select which fields to use as the product title, product URL, and image URL. Note that Shopify catalog fields are mapped by default and can't be changed.

**Note:**


If you aren't using Shopify, you can contact your account manager to turn on field mapping, which allows you to connect any catalog to product blocks and map its fields to the `product_title`, `product_url`, and `variant_image_url`.



## Creating product blocks

Follow these steps to create and test a dynamic or static product block in the drag-and-drop editor.

### Step 1: Create a campaign or Canvas step

#### Dynamic product block

**Note:**


Dynamic product blocks require [eCommerce recommended events](https://www.braze.com/docs/ecommerce_events) and can only be used within Canvas. For **Trigger event**, use a Canvas that receives the relevant eCommerce event, including `ecommerce.product_searched` and `ecommerce.category_viewed`. For **Recently viewed**, use any Canvas trigger after `ecommerce.product_viewed` events are flowing. For **Wishlist**, use any Canvas trigger after `ecommerce.wishlist_updated` events are flowing. For Braze Shopify users, these events are automatically included as part of the integration, except `ecommerce.wishlist_updated`. For non-Shopify users, you need to work with your developers to pass these events into Braze and ensure that the primary product identifier within the events is added as the catalog item ID.



Create a new Canvas. For common eCommerce journeys, you can start from a Braze template:
- Abandoned Browse
- Abandoned Cart
- Abandoned Checkout
- Order Confirmations

For detailed instructions on creating your eCommerce Canvases, refer to [eCommerce use cases](https://www.braze.com/docs/ecommerce_use_cases).

#### Static product block

Create a drag-and-drop email campaign, action-based Canvas, or template that has a drag-and-drop email Message step. You can also create a Banner campaign that uses the drag-and-drop editor.

### Step 2: Add a product block




Within the message step, create an email or modify the existing template using the drag-and-drop email composer.
Drag a product block into your email message.
Confirm the dynamic block type is selected.
In **Products from**, choose **Trigger event**, **Recently viewed**, or **Wishlist**.
Select the product catalog you want to use for personalization. For **Trigger event**, make sure it aligns with the products from the inbound events you are targeting. For **Recently viewed** and **Wishlist**, a catalog is required.




Drag a product block into your email or Banner. Then, select **Static content** as the **Block type**.

Select the catalog you want to use for your product block. You must select a catalog selection to specify which products display in your product block.

For Banners, the catalog dropdown lists only catalogs that have **Product blocks** turned on. Before you select a catalog, go to the catalog's **Settings** tab, turn on the **Product blocks** toggle, and map the product fields. For details, see [Mapping to catalog fields](#mapping-to-catalog-fields).




![The "Content" tab containing editor blocks, such as product blocks.](https://www.braze.com/docs/assets/img/product_blocks/product_block.png?635004b79ae94364fde3015266bccb70){: style="max-width:40%;"}

### Step 3: Configure product fields

Select which [product fields](#product-fields) should be shown in the product block.




Select **Apply settings** after each change to see updates in the editor.

You can also customize the text before your Liquid tags. For example, you can prepend a dollar sign ($) for an item's price or update the term for quantity to "amount" or another preferred label.

![Product block with a dollar side prepended to the item's price.](https://www.braze.com/docs/assets/img/product_blocks/liquid.png?fb02d64e230d7b3fc5bfe4fda3988964){: style="max-width:45%;"}




The editor updates as you make changes, so there is no **Apply settings** button. You can't edit Liquid or the price prefix in a Banner product block. The price prefix is always a dollar sign ($).

If a product is missing a value for any field you show, Braze skips that product.




### Step 4: Configure layout settings

Change the [layout options](#layout-options) to update how products display within your product block. In email, select **Apply settings** after each change. In Banners, the editor updates as you make changes.

### Step 5: Preview and test your message




1. In the **Preview & Test** section, preview the message as a custom user.
2. Specify how many items you want to render in the preview.
3. Confirm that the correct number of items appears and that your layout options are applied correctly. Note that the items that appear are randomly selected.

!["Preview as a User" tab with a dropdown section "Dynamic product block" that specifies to show 4 items.](https://www.braze.com/docs/assets/img/product_blocks/preview_as_a_user.png?db8952f8bb61d92ea6f20ec1114f7cf3){: style="max-width:40%;"}




A preview will generate within the drag-and-drop composer when you apply changes to your product block. 

![Email drag-and-drop composer showing a generate product block with different item tiles.](https://www.braze.com/docs/assets/img/product_blocks/static_block_preview.png?f92ab5f7ecdf75629ff6380788c988e6)

**Note:**


In Banners, the canvas doesn't preview products from a catalog selection whose filters contain Liquid. To see these products, use **Preview & Test**.






After you're done creating your message and confirming it looks like expected, you're ready to send!