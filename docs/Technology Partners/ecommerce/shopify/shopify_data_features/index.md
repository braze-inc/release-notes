# Shopify data features

> This article provides an overview of Braze Shopify features, including what Shopify data is tracked and example payloads, historical backfill, and product syncs.

## Tracked Shopify events

The Shopify integration uses [eCommerce recommended events](https://www.braze.com/docs/user_guide/data/activation/events/recommended_events/ecommerce_events/) to capture key shopping behaviors. For implementation examples and marketing strategies using these events, refer to [eCommerce use cases](https://www.braze.com/docs/user_guide/messaging/canvas/ideas_and_strategies/ecommerce_use_cases/).

Shopify doesn't provide a webhook or web pixel event for wishlist changes, so the integration can't send `ecommerce.wishlist_updated` for you. If your store has a wishlist, you can log the event yourself with the Braze SDK. See [Custom data tracking setup](https://www.braze.com/docs/partners/ecommerce/shopify/shopify_standard_integration/#advanced-custom-data-tracking-setup).

To send Shopify subscription contract changes to Braze, use [Shopify subscription events with Shopify Flow](https://www.braze.com/docs/partners/ecommerce/shopify/shopify_flow_subscription_events/). The Shopify integration doesn't send [subscription events](https://www.braze.com/docs/user_guide/data/activation/events/recommended_events/subscription_events) on its own.












































```json
{
    "name": "ecommerce.product_searched",
    "properties": {
        "query": "running shoes",
        "results_count": 48,
        "products": [
            {
                "product_id": "8266836345064",
                "product_name": "Trail Runner",
                "variant_id": "44610569208040",
                "image_url": "www.image-url.com",
                "product_url": "mystorefront.myshopify.com/products/trail-runner",
                "price": 120,
                "metadata": {
                    "sku": "sku"
                }
            }
        ],
        "currency": "USD",
        "source": "mystorefront.myshopify.com"
    }
}
```



```json
{
    "name": "ecommerce.product_viewed",
    "properties": {
        "product_id": "12345",
        "product_name": "product",
        "variant_id": "123",
        "image_url": "www.image-url.com",
        "product_url": "mystorefront.myshopify.com/product",
        "price": 10,
        "currency": "USD",
        "source": "mystorefront.myshopify.com",
        "metadata": {
          "sku": "sku"
        },
        "type": [
          "price_drop",
          "back_in_stock"
        ]
    }
}
```



```json
{
    "name": "ecommerce.category_viewed",
    "properties": {
        "category_id": "288210518248",
        "category_name": "Running",
        "products": [
            {
                "product_id": "8266836345064",
                "product_name": "Trail Runner",
                "variant_id": "44610569208040",
                "image_url": "www.image-url.com",
                "product_url": "mystorefront.myshopify.com/products/trail-runner",
                "price": 120,
                "metadata": {
                    "sku": "sku"
                }
            }
        ],
        "currency": "USD",
        "source": "mystorefront.myshopify.com"
    }
}
```



```json
{
    "name": "ecommerce.cart_updated",
    "properties": {
        "cart_id": "Z2NwLXVzLWVhc3QxOjAxSjk3UFg4RlFZMjVTVkRHRlc1RlI3SlRY",
        "currency": "USD",
        "total_value": 2000000,
        "products": [
            {
                "product_id": "8266836345064",
                "product_name": "PANTS!!!",
                "variant_id": "44610569208040",
                "image_url": "https://cdn.shopify.com/s/files/1/0604/4211/6328/files/1200px-Trousers-colourisolated.jpg?v=1689256168",
                "product_url": "https://test-store.myshopify.com/products/pants?variant=44610569208040",
                "quantity": 2,
                "price": 1000000,
                "metadata": {
                    "sku": "007"
                }
            }
        ],
        "source": "https://test-store.myshopify.com",
        "metadata": {}
    }
}
```


```json
{
    "name": "ecommerce.checkout_started",
    "time": "2022-05-23T13:52:38-04:00",
    "properties": {
        "cart_id": "eeafa272cebfd4b22385bc4b645e762c",
        "total_value": 421.88,
        "subtotal_value": 396.88,
        "tax": 15.00,
        "shipping": 10.00,
        "currency": "USD",
        "products": [
            {
                "product_id": "632910392",
                "product_name": "IPod Nano - 8GB",
                "variant_id": "808950810",
                "quantity": 1,
                "price": 199,
                "metadata": {
                    "sku": "IPOD2008PINK"
                }
            }
        ],
        "source": "braze-mock-storefront.myshopify.com",
        "checkout_id": "123123123",
        "metadata": {
            "checkout_url": "https://checkout.local/548380009/checkouts/123123123/recover?key=example-secret-token"
        }
    }
}
```



```json
{
    "name": "ecommerce.order_placed",
    "time": "2022-05-23T13:52:38-04:00",
    "properties": {
        "order_id": "820982911946154508",
        "cart_id": "eeafa272cebfd4b22385bc4b645e762c",
        "total_value": 421.88,
        "subtotal_value": 396.88,
        "tax": 15.00,
        "shipping": 10.00,
        "currency": "USD",
        "total_discounts": 5,
        "discounts": [],
        "products": [
            {
                "product_id": "632910392",
                "product_name": "IPod Nano - 8GB",
                "variant_id": "808950810",
                "quantity": 1,
                "price": 199,
                "metadata": {
                    "sku": "IPOD2008PINK"
                }
            }
        ],
        "source": "braze-mock-storefront.myshopify.com",
        "metadata": {
            "order_status_url": "https://apple.myshopify.com/690933842/orders/123456abcd/authenticate?key=abcdefg",
            "order_number": "1234",
            "tags": [
                "heavy",
                "heavy2"
            ],
            "referring_site": "https://www.google.com",
            "payment_gateway_names": [
                "visa",
                "bogus"
            ]
        }
    }
}
```



```json
{
 "name": "shopify_fulfilled_order",
 "time": "2022-05-23T14:44:34-04:00",
 "properties": {
   "order_id": 4444668657855,
   "line_items": [
     {
       "quantity": 1,
       "product_id": 6143032066239,
       "sku": null,
       "title": "Dark Denim Top",
  "variant_id": 40094740549876,
       "variant_title": "Small Dark Denim Top",


       "vendor": "partners-demo",
       "name": "Dark Denim Top",
       "properties": [],
       "price": "60.00",
       "fulfillment_status": "fulfilled"
     }
   ],
   "shipping": [
     {
       "title": "Standard",
       "price": "0.00"
     }
   ],
   "total_price": "130.66",
   "confirmed": true,
   "total_discounts": "0.00",
   "discount_codes": [],
   "order_number": 1093,
   "order_status_url": "https://test-store.myshopify.com/",
   "cancelled_at": null,
   "tags": "",
   "closed_at": "2022-05-23T14:44:34-04:00",
   "fulfillment_status": "fulfilled",
   "fulfillments": [
     {
       "shipment_status": null,
       "status": "success",
       "tracking_company": "Other",
       "tracking_number": "456",
       "tracking_numbers": [
         "456"
       ],
       "tracking_url": "https://braze.com",
       "tracking_urls": [
         "https://braze.com"
       ],
       "line_items": [
         {
           "fulfillment_status": "fulfilled",
           "name": "Dark Denim Top",
           "price": "60.00",
           "product_id": 6143032066239,
           "quantity": 1,
           "requires_shipping": true,
           "sku": null,
           "title": "Dark Denim Top",
           "variant_id": 40094740549876,
           "variant_title": "Small Dark Denim Top",
           "vendor": "partners-demo"
         }
       ]
     }
   ]
 },
 "braze_id": "123abc123abc"
}
```


```json
{
 "name": "shopify_partially_fulfilled_order",
 "time": "2022-05-23T14:43:34-04:00",
 "properties": {
   "order_id": 4444668657855,
   "line_items": [
     {
       "quantity": 1,
       "product_id": 6143032066239,
       "sku": null,
       "title": "Dark Denim Top",
       "variant_id": 40094740549876,
       "variant_title": "",
       "vendor": "partners-demo",
       "name": "Dark Denim Top",
       "properties": [],
       "price": "60.00",
       "fulfillment_status": "fulfilled"
     }
   ],
   "shipping": [
     {
       "title": "Standard",
       "price": "0.00"
     }
   ],
   "total_price": "130.66",
   "confirmed": true,
   "total_discounts": "0.00",
   "discount_codes": [],
   "order_number": 1093,
   "order_status_url": "https://test-store.myshopify.com/",
   "cancelled_at": null,
   "tags": "",
   "closed_at": null,
   "fulfillment_status": "partial",
   "fulfillments": [
     {
       "shipment_status": null,
       "status": "success",
       "tracking_company": "Other",
       "tracking_number": "123",
       "tracking_numbers": [
         "123"
       ],
       "tracking_url": "https://braze.com",
       "tracking_urls": [
         "https://braze.com"
       ],
       "line_items": [
         {
           "fulfillment_status": "fulfilled",
           "name": "Dark Denim Top",
           "price": "60.00",
           "product_id": 6143032066239,
           "properties": [],
           "quantity": 1,
           "requires_shipping": true,
           "sku": null,
           "title": "Dark Denim Top",
           "variant_id": 40094740549876,
           "variant_title": "",
           "vendor": "partners-demo"
         }
       ]
     }
   ]
 },
 "braze_id": "abc123abc123"
}
```


```json
{
 "name": "shopify_paid_order",
 "time": "2022-05-23T13:52:38-04:00",
 "properties": {
   "order_id": 4444596371647,
   "line_items": [
     {
       "quantity": 1,
       "product_id": 6143033344191,
       "sku": null,
       "title": "LED High Tops",
       "variant_id": 40094740549876,
       "variant_title": null,
       "vendor": "partners-demo",
       "name": "LED High Tops",
       "properties": [],
       "price": "80.00",
       "fulfillment_status": null
     }
   ]
 }
}
```


```json
{
    "name": "ecommerce.order_cancelled",
    "time": "2022-05-23T13:52:38-04:00",
    "properties": {
        "order_id": "820982911946154508",
        "cancel_reason": "no longer necessary",
        "total_value": 421.88,
        "subtotal_value": 396.88,
        "tax": 15.00,
        "shipping": 10.00,
        "currency": "USD",
        "total_discounts": 5,
        "discounts": [],
        "products": [
            {
                "product_id": "632910392",
                "product_name": "IPod Nano - 8GB",
                "variant_id": "808950810",
                "quantity": 1,
                "price": 199,
                "metadata": {
                    "sku": "IPOD2008PINK"
                }
            }
        ],
        "source": "braze-mock-storefront.myshopify.com",
        "metadata": {
            "order_status_url": "https://apple.myshopify.com/690933842/orders/123456abcd/authenticate?key=abcdefg",
            "order_number": "1234",
            "tags": [
                "heavy",
                "heavy2"
            ]
        }
    }
}
```


```json
{
    "name": "ecommerce.order_refunded",
    "time": "2022-05-23T13:52:38-04:00",
    "properties": {
        "order_id": "820982911946154508",
        "total_value": 421.88,
        "currency": "USD",
        "products": [
            {
                "product_id": "632910392",
                "product_name": "IPod Nano - 8GB",
                "variant_id": "808950810",
                "quantity": 1,
                "price": 199,
                "metadata": {
                    "sku": "IPOD2008PINK"
                }
            }
        ],
        "source": "braze-mock-storefront.myshopify.com",
        "metadata": {
		"order_note": "item was broken"
        }
    }
} 
```


```json
{
	"name": "shopify_account_login",
	"properties": {
	"source": "braze-mock-storefront.myshopify.com"
  }
}
```





**Note:**


Braze relies on Shopify to provide required event properties (such as `cart_id` or `cart_token`) for eCommerce events. In rare cases, temporary issues with Shopify may cause these properties to be missed, which can cause affected events to be dropped.





**Event**: `ecommerce.product_searched`<br>
**Type**: Recommended event<br>
**Triggered**: When a customer submits a search on your storefront<br>
**Data source**: Braze SDKs<br>
**Use Case**: Search follow-up

Braze sends the first 20 products from the search results. A search with no results still sends the event, with `results_count` of `0` and an empty `products` array. Braze excludes products missing a name, ID, or price, but still counts them in `results_count`.


| Variable | Liquid templating |
| --- | --- |
| `query`            | `{{event_properties.${query}}}`                     |
| `results_count`    | `{{event_properties.${results_count}}}`             |
| `product_id`       | `{{event_properties.${products}[0].product_id}}`   |
| `product_name`     | `{{event_properties.${products}[0].product_name}}` |
| `variant_id`       | `{{event_properties.${products}[0].variant_id}}`   |
| `image_url`        | `{{event_properties.${products}[0].image_url}}`    |
| `product_url`      | `{{event_properties.${products}[0].product_url}}`  |
| `price`            | `{{event_properties.${products}[0].price}}`        |
| `sku`              | `{{event_properties.${products}[0].metadata.sku}}` |
| `currency`         | `{{event_properties.${currency}}}`                  |
| `source`           | `{{event_properties.${source}}}`                    |
{: .reset-br-td-1 .reset-br-td-2 aria-label="Tracked Shopify events" }


To personalize from the user's search history rather than one event, use the [`purchase_intent` Liquid tag](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/liquid/supported_personalization_tags/#purchase-intent-tag).



**Event**: `ecommerce.product_viewed`<br>
**Type**: Recommended event<br>
**Triggered**: When a customer views a product page<br>
**Data source**: Braze SDKs<br>
**Use Case**: Browse abandonment


| Variable | Liquid templating |
| --- | --- |
|------------------|-----------------------------------------------------|
| `product_id`       | `{{event_properties.${product_id}}}`                |
| `product_name `    | `{{event_properties.${product_name}}}`              |
| `variant_id`       | `{{event_properties.${variant_id}}}`                |
| `image_url `       | `{{event_properties.${image_url}}}`                 |
| `product_url`      | `<your-store.myshopify.com>{{event_properties.${product_url}}}` <br><br>Add your Shopify site domain before the URL. |
| `price`            | `{{event_properties.${price}}}`                     |
| `currency`         | `{{event_properties.${currency}}}`                  |
| `source`           | `{{event_properties.${source}}}`                    |
| `sku`              | `{{event_properties.${metadata}.sku}}`          |
| `type`             | `event_properties.${type}`          |
{: .reset-br-td-1 .reset-br-td-2 aria-label="Tracked Shopify events" }




**Event**: `ecommerce.category_viewed`<br>
**Type**: Recommended event<br>
**Triggered**: When a customer views a collection page<br>
**Data source**: Braze SDKs<br>
**Use Case**: Category recommendations

Braze sends the Shopify collection as the category and the first 20 products on the page: `category_id` is the collection's ID and `category_name` is its title, left out when the collection has none. Braze doesn't send `category_path`.


| Variable | Liquid templating |
| --- | --- |
| `category_id`      | `{{event_properties.${category_id}}}`               |
| `category_name`    | `{{event_properties.${category_name}}}`             |
| `product_id`       | `{{event_properties.${products}[0].product_id}}`   |
| `product_name`     | `{{event_properties.${products}[0].product_name}}` |
| `variant_id`       | `{{event_properties.${products}[0].variant_id}}`   |
| `image_url`        | `{{event_properties.${products}[0].image_url}}`    |
| `product_url`      | `{{event_properties.${products}[0].product_url}}`  |
| `price`            | `{{event_properties.${products}[0].price}}`        |
| `sku`              | `{{event_properties.${products}[0].metadata.sku}}` |
| `currency`         | `{{event_properties.${currency}}}`                  |
| `source`           | `{{event_properties.${source}}}`                    |
{: .reset-br-td-1 .reset-br-td-2 aria-label="Tracked Shopify events" }


To personalize from the user's recently viewed categories rather than one event, use the [`purchase_intent` Liquid tag](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/liquid/supported_personalization_tags/#purchase-intent-tag).



**Event**: `ecommerce.cart_updated`<br>
**Type**: Recommended event<br>
**Triggered**: When a customer adds, removes, or updates their shopping cart<br>
**Data source**: Braze SDKs<br>
**Use Case**: Cart abandonment

For Abandoned Cart Canvases, you first need to add the initial shopping cart Liquid tag to gain context of the shopping cart in your message. 


```liquid
{% shopping_cart {{context.${cart_id}}} %}
```


Then you can add the following shopping cart Liquid tags into your message.


| Variable         | Liquid templating                                   |
|------------------|-----------------------------------------------------|
| `cart_id`          | `{{ shopping_cart.cart_id }}`                       |
| `currency`         | `{{ shopping_cart.currency }}`                      |
| `total_value`      | `{{ shopping_cart.total_value }}`                   |
| `product_id`       | `{{ shopping_cart.products[0].product_id }}`       |
| `product_name`     | `{{ shopping_cart.products[0].product_name }}`     |
| `variant_id`       | `{{ shopping_cart.products[0].variant_id }}`       |
| `image_url`        | `{{ shopping_cart.products[0].image_url }}`        |
| `product_url`      | `{{ shopping_cart.products[0].product_url }}`      |
| `quantity`         | `{{ shopping_cart.products[0].quantity }}`         |
| `price`            | `{{ shopping_cart.products[0].price }}`            |
| `sku`              | `{{ shopping_cart.products[0].metadata.sku }}`  |
{: .reset-br-td-1 .reset-br-td-2 aria-label="Tracked Shopify events" }


**Tip:**


For more information on how to build out a Liquid `for` loop to dynamically add all products into your email, refer to [Abandoned Cart product personalization for emails](https://www.braze.com/docs/ecommerce_use_cases/#abandoned-cart). 





**Event**: `ecommerce.checkout_started`<br>
**Type**: Recommended event<br>
**Triggered**: When a user navigates to the checkout page<br>
**Data source**: Braze REST API<br>
**Use Case**: Checkout abandonment

**Important:**


If a customer uses Shop Pay as an accelerated checkout option, Shopify may bypass certain standard checkout events (such as the Shopify checkout started webhook). This means Braze may not receive the data needed to add the checkout token alias, which can impact checkout abandonment tracking and user profile reconciliation.



For Abandoned Checkout Canvases, you first need to use the following Liquid tag:


```liquid
{% shopping_cart {{context.${cart_id}}} :abort_if_not_abandoned false %}
{{context.${cart_id}}}
```


Then you can add the following Liquid tags into your message to reference the products within your cart at the point of checkout.


| Variable         | Liquid templating                                   |
|------------------|-----------------------------------------------------|
| `cart_id`          | `{{ shopping_cart.cart_id }}`                       |
| `currency`         | `{{ shopping_cart.currency }}`                      |
| `total_value`      | `{{ shopping_cart.total_value }}`                   |
| `product_id`       | `{{ shopping_cart.products[0].product_id }}`       |
| `product_name`     | `{{ shopping_cart.products[0].product_name }}`     |
| `variant_id`       | `{{ shopping_cart.products[0].variant_id }}`       |
| `image_url`        | `{{ shopping_cart.products[0].image_url }}`        |
| `product_url`      | `{{ shopping_cart.products[0].product_url }}`      |
| `quantity`         | `{{ shopping_cart.products[0].quantity }}`         |
| `price`            | `{{ shopping_cart.products[0].price }}`            |
| `sku`              | `{{ shopping_cart.products[0].metadata.sku }}`     |
{: .reset-br-td-1 .reset-br-td-2 aria-label="Tracked Shopify events" }


You can also personalize with event properties from the triggering `ecommerce.checkout_started` event, such as `source` and `checkout_url`. These properties aren't stored on the shopping cart, so they aren't available through the `{% shopping_cart %}` tag. In an abandoned checkout Canvas, reference them from Canvas context:


| Variable         | Liquid templating                          |
|------------------|--------------------------------------------|
| `source`         | `{{context.${source}}}`                    |
| `checkout_url`   | `{{context.${metadata}.checkout_url}}`     |
{: .reset-br-td-1 .reset-br-td-2 aria-label="Checkout started event properties" }


For example, in an abandoned checkout email:


```liquid
{% shopping_cart {{context.${cart_id}}} :abort_if_not_abandoned false %}
{% for item in shopping_cart.products %}
  {{ item.product_name }} / SKU: {{ item.metadata.sku }}
{% endfor %}
<a href="{{context.${metadata}.checkout_url}}">Return to checkout</a>
```




**Event**: `ecommerce.order_placed`<br>
**Type**: Recommended event<br>
**Triggered**: When a user successfully completes the checkout process and places an order<br>
**Data source**: Braze REST API<br>
**Use Case**: Order confirmation, post-purchase retargeting, upsells or cross-sells 

If another system already sends Order Placed events to Braze, you can turn this event off for a store with **Send Order Placed events from another source** in the Track Shopify data step. Braze then skips `ecommerce.order_placed` for that store's live and backfilled orders, while the other order events, `shopify_paid_order`, and the purchase attributes keep updating. For details, see [Standard data setup](https://www.braze.com/docs/partners/ecommerce/shopify/shopify_standard_integration/#send-order-placed-events-from-another-source).


| Variable                | Liquid templating                                   |
|-------------------------|-----------------------------------------------------|
| cart_id                 | `{{event_properties.${cart_id}}}`                   |
| currency                | `{{event_properties.${currency}}}`                  |
| discounts               | `{{event_properties.${discounts}}}`                 |
| order_id                | `{{event_properties.${order_id}}}`                  |
| product_id              | `{{event_properties.${products}[0].product_id}}`   |
| product_name            | `{{event_properties.${products}[0].product_name}}` |
| variant_id              | `{{event_properties.${products}[0].variant_id}}`   |
| quantity                | `{{event_properties.${products}[0].quantity}}`     |
| sku                     | `{{event_properties.${products}[0].metadata.sku}}` |
| total_discounts         | `{{event_properties.${total_discounts}}}`           |
| order_status_url        | `{{event_properties.${metadata}.order_status_url}}` |
| order_number            | `{{event_properties.${metadata}.order_number}}`     |
| tags                    | `{{event_properties.${metadata}.tags}}`             |
| referring_site          | `{{event_properties.${metadata}.referring_site}}`   |
| payment_gateway_names    | `{{event_properties.${metadata}.payment_gateway_names}}` |
{: .reset-br-td-1 .reset-br-td-2 aria-label="Tracked Shopify events" }


**Tip:**


Shopify’s checkout completed webhook doesn't contain product URLs or image URLs. As a result, you need to use Catalogs Liquid personalization as mentioned in [Abandoned Cart product personalization for emails](https://www.braze.com/docs/ecommerce_use_cases/#order-confirmation-and-feedback-survey). 





**Event**: `shopify_fulfilled_order`<br>
**Type**: [Custom Event](https://www.braze.com/docs/user_guide/data/activation/events/custom_events/)<br>
**Triggered**: When a user’s order is fulfilled and ready for shipping<br>
**Data source**: Braze REST API<br>
**Use Case**: (Transactional) Fulfillment update 


| Variable | Liquid templating |
| --- | --- |
| Order ID | `{{event_properties.${order_id}}}` |
| Total Price | `{{event_properties.${total_price}}}` |
| Total Discounts | `{{event_properties.${total_discounts}}}` |
| Confirmed Status | `{{event_properties.${confirmed}}}` |
| Order Status URL | `{{event_properties.${order_status_url}}}` |
| Order Number | `{{event_properties.${order_number}}}` |
| Cancelled Timestamp | `{{event_properties.${cancelled_at}}}` |
| Closed Timestamp | `{{event_properties.${closed_at}}}` |
| Item ID | `{{event_properties.${line_items}[0].product_id}}` |
| Item Quantity | `{{event_properties.${line_items}[0].quantity}}` |
| Item SKU | `{{event_properties.${line_items}[0].sku}}` |
| Item Title | `{{event_properties.${line_items}[0].title}}` |
| Item Vendor | `{{event_properties.${line_items}[0].vendor}}` |
| Item Name | `{{event_properties.${line_items}[0].name}}` |
| Item Properties | `{{event_properties.${line_items}[0].properties}}` |
| Item Price | `{{event_properties.${line_items}[0].price}}` |
| Shipping Title | `{{event_properties.${shipping}[0].title}}` |
| Shipping Price | `{{event_properties.${shipping}[0].price}}` |
| Fulfillment Status | `{{event_properties.${fulfillment_status}}}` |
| Fulfillment Shipment Status | `{{event_properties.${fulfillments}[0].shipment_status}}` |
| Status | `{{event_properties.${fulfillments}[0].status}}` |
| Fulfillment Tracking Company | `{{event_properties.${fulfillments}[0].Fulfillment tracking_company}}` |
| Fulfillment Tracking Number | `{{event_properties.${fulfillments}[0].Fulfillment tracking_number}}` |
| Fulfillment Tracking Numbers | `{{event_properties.${fulfillments}[0].Fulfillment tracking_numbers}}` |
| Fulfillment Tracking URL | `{{event_properties.${fulfillments}[0].Fulfillment tracking_url}}` |
| Fulfillment Tracking URLs | `{{event_properties.${fulfillments}[0].Fulfillment tracking_urls}}` |
| Fulfillment Status | `{{event_properties.${fulfillments}[0].line_items[0].fulfillment_status}}` |
| Fulfillment Name | `{{event_properties.${fulfillments}[0].line_items[0].name}}` |
| Fulfillment Price | `{{event_properties.${fulfillments}[0].line_items[0].price}}` |
| Fulfillment Product ID | `{{event_properties.${fulfillments}[0].line_items[0].product_id}}` |
| Fulfillment Quantity | `{{event_properties.${fulfillments}[0].line_items[0].quantity}}`|
| Fulfillment Shipping | `{{event_properties.${fulfillments}[0].line_items[0].requires_shipping}}` |
| Fulfillment SKU | `{{event_properties.${fulfillments}[0].line_items[0].sku}}` |
| Fulfillment Title | `{{event_properties.${fulfillments}[0].line_items[0].title}}` |
| Fulfillment Vendor | `{{event_properties.${fulfillments}[0].line_items[0].vendor}}` |
| Variant ID | `{{event_properties.${line_items}[0].variant_id}}` |
| Variant Title | `{{event_properties.${line_items}[0].variant_title}}` |
{: .reset-br-td-1 .reset-br-td-2 aria-label="Tracked Shopify events" }




**Event**: `shopify_partially_fulfilled_order`<br>
**Type**: [Custom Event](https://www.braze.com/docs/user_guide/data/activation/events/custom_events/)<br>
**Triggered**: When part of a user’s order is fulfilled and ready for shipping<br> 
**Data source**: Braze REST API<br>
**Use Case**: (Transactional) Fulfillment update 


| Variable | Liquid templating |
| --- | --- |
| Order ID | `{{event_properties.${order_id}}}` |
| Total Price | `{{event_properties.${total_price}}}` |
| Total Discounts | `{{event_properties.${total_discounts}}}` |
| Confirmed Status | `{{event_properties.${confirmed}}}` |
| Order Status URL | `{{event_properties.${order_status_url}}}` |
| Order Number | `{{event_properties.${order_number}}}` |
| Cancelled Timestamp | `{{event_properties.${cancelled_at}}}` |
| Closed Timestamp | `{{event_properties.${closed_at}}}` |
| Item ID | `{{event_properties.${line_items}[0].product_id}}` |
| Item Quantity | `{{event_properties.${line_items}[0].quantity}}` |
| Item SKU | `{{event_properties.${line_items}[0].sku}}` |
| Item Title | `{{event_properties.${line_items}[0].title}}` |
| Item Vendor | `{{event_properties.${line_items}[0].vendor}}` |
| Item Name | `{{event_properties.${line_items}[0].name}}` |
| Item Properties | `{{event_properties.${line_items}[0].properties}}` |
| Item Price | `{{event_properties.${line_items}[0].price}}` |
| Shipping Title | `{{event_properties.${shipping}[0].title}}` |
| Shipping Price | `{{event_properties.${shipping}[0].price}}` |
| Fulfillment Status | `{{event_properties.${fulfillment_status}}}` |
| Fulfillment Shipment Status | `{{event_properties.${fulfillments}[0].shipment_status}}` |
| Fulfillment Status | `{{event_properties.${fulfillments}[0].status}}` |
| Fulfillment Tracking Company | `{{event_properties.${fulfillments}[0].tracking_company}}` |
| Fulfillment Tracking Number | `{{event_properties.${fulfillments}[0].tracking_number}}` |
| Fulfillment Tracking Numbers | `{{event_properties.${fulfillments}[0].tracking_numbers}}` |
| Fulfillment Tracking URL | `{{event_properties.${fulfillments}[0].tracking_url}}` |
| Fulfillment Tracking URLs | `{{event_properties.${fulfillments}[0].tracking_urls}}` |
| Fulfillment Status | `{{event_properties.${fulfillments}[0].line_items[0].fulfillment_status}}` |
| Fulfillment Name | `{{event_properties.${fulfillments}[0].line_items[0].name}}` |
| Fulfillment Price | `{{event_properties.${fulfillments}[0].line_items[0].price}}` |
| Fulfillment Product ID | `{{event_properties.${fulfillments}[0].line_items[0].product_id}}` |
| Fulfillment Quantity | `{{event_properties.${fulfillments}[0].line_items[0].quantity}}`|
| Fulfillment Shipping | `{{event_properties.${fulfillments}[0].line_items[0].requires_shipping}}` |
| Fulfillment SKU | `{{event_properties.${fulfillments}[0].line_items[0].sku}}` |
| Fulfillment Title | `{{event_properties.${fulfillments}[0].line_items[0].title}}` |
| Fulfillment Vendor | `{{event_properties.${fulfillments}[0].line_items[0].vendor}}` |
| Variant ID | `{{event_properties.${line_items}[0].variant_id}}` |
| Variant Title | `{{event_properties.${line_items}[0].variant_title}}` |
{: .reset-br-td-1 .reset-br-td-2 aria-label="Tracked Shopify events" }




**Event**: `shopify_paid_order`<br>
**Type**: [Custom Event](https://www.braze.com/docs/user_guide/data/activation/events/custom_events/)<br>
**Triggered**: When a user’s order is marked as paid within Shopify<br>
**Data source**: Braze REST API<br>
**Use Case**: (Transactional) Payment confirmation


| Variable | Liquid templating |
| --- | --- |
| Order ID | `{{event_properties.${order_id}}}` |
| Confirmed Status | `{{event_properties.${confirmed}}}` |
| Order Status URL | `{{event_properties.${order_status_url}}}` |
| Order Number | `{{event_properties.${order_number}}}` |
| Cancelled Timestamp | `{{event_properties.${cancelled_at}}}` |
| Total Discounts | `{{event_properties.${total_discounts}}}` |
| Total Price | `{{event_properties.${total_price}}}` |
| Tags | `{{event_properties.${tags}}}` |
| Discount Codes | `{{event_properties.${discount_codes}}}` |
| Item ID | `{{event_properties.${line_items}[0].product_id}}` |
| Item Quantity | `{{event_properties.${line_items}[0].quantity}}` |
| Item SKU | `{{event_properties.${line_items}[0].sku}}` |
| Item Title | `{{event_properties.${line_items}[0].title}}` |
| Item Vendor | `{{event_properties.${line_items}[0].vendor}}` |
| Item Properties | `{{event_properties.${line_items}[0].properties}}` |
| Item Price | `{{event_properties.${line_items}[0].price}}` |
| Shipping Title | `{{event_properties.${shipping}[0].title}}` |
| Shipping Price | `{{event_properties.${shipping}[0].price}}` |
| Variant ID | `{{event_properties.${line_items}[0].variant_id}}` |
| Variant Title | `{{event_properties.${line_items}[0].variant_title}}` |
{: .reset-br-td-1 .reset-br-td-2 aria-label="Tracked Shopify events" }




**Event**: `ecommerce.order_cancelled`<br>
**Type**: Recommended event<br>
**Triggered**: When a user’s order is cancelled<br> 
**Data source**: Braze REST API<br>
**Use Case**: (Transactional) Order cancellation confirmation


| Variable | Liquid templating |
| --- | --- |
| Order ID | `{{event_properties.${order_id}}}` |
| Total Price | `{{event_properties.${total_price}}}` |
| Total Discounts | `{{event_properties.${total_discounts}}}` |
| Confirmed | `{{event_properties.${confirmed}}}` |
| Order Status URL | `{{event_properties.${order_status_url}}}` |
| Order Number | `{{event_properties.${order_number}}}` |
| Cancelled Timestamp | `{{event_properties.${cancelled_at}}}` |
| Tags | `{{event_properties.${tags}}}` |
| Discount Codes | `{{event_properties.${discount_codes}}}` |
| Fulfillment Status | `{{event_properties.${fulfillment_status}}}` |
| Fulfillments | `{{event_properties.${fulfillments}}}` |
| Item ID | `{{event_properties.${line_items}[0].product_id}}` |
| Item Quantity | `{{event_properties.${line_items}[0].quantity}}` |
| Item SKU | `{{event_properties.${line_items}[0].sku}}` |
| Item Title | `{{event_properties.${line_items}[0].title}}` |
| Item Vendor | `{{event_properties.${line_items}[0].vendor}}` |
| Item Name | `{{event_properties.${line_items}[0].name}}` |
| Item Properties | `{{event_properties.${line_items}[0].properties}}` |
| Fulfillment Status | `{{event_properties.${line_items}[0].fulfillment_status}}` |
| Shipping Title | `{{event_properties.${shipping}[0].title}}` |
| Shipping Price | `{{event_properties.${shipping}[0].price}}` |
| Variant ID | `{{event_properties.${line_items}[0].variant_id}}` |
| Variant Title | `{{event_properties.${line_items}[0].variant_title}}` |
{: .reset-br-td-1 .reset-br-td-2 aria-label="Tracked Shopify events" }



**Event**: `ecommerce.order_refunded`<br>
**Type**: Recommended event<br>
**Triggered**: When a user’s order is refunded<br>
**Data source**: Braze REST API<br>
**Use Case**: (Transactional) Refund confirmation


| Variable | Liquid templating |
| --- | --- |
| Order ID | `{{event_properties.${order_id}}}` |
| Order Note | `{event_properties.${note}}}` |
| Item ID | `{{event_properties.${line_items}[0].product_id}}` |
| Item Quantity | `{{event_properties.${line_items}[0].quantity}}` |
| Item SKU | `{{event_properties.${line_items}[0].sku}}` |
| Item Title | `{{event_properties.${line_items}[0].title}}` |
| Item Vendor | `{{event_properties.${line_items}[0].vendor}}` |
| Item Name | `{{event_properties.${line_items}[0].name}}` |
| Item Properties | `{{event_properties.${line_items}[0].properties}}` |
| Item Price | `{{event_properties.${line_items}[0].price}}` |
| Variant ID | `{{event_properties.${line_items}[0].variant_id}}` |
| Variant Title | `{{event_properties.${line_items}[0].variant_title}}` |
{: .reset-br-td-1 .reset-br-td-2 aria-label="Tracked Shopify events" }





**Event**: `shopify_account_login`<br>
**Type**: [Custom Event](https://www.braze.com/docs/user_guide/data/activation/events/custom_events/)<br>
**Triggered**: When a user logs into their account<br>
**Data source**: Braze REST API<br>
**Use Case**: Welcome series


| Variable | Liquid templating |
| --- | --- |
| `source` | {{event_properties.${source}}} |
{: .reset-br-td-1 .reset-br-td-2 aria-label="Tracked Shopify events" }


**Note:**


The Shopify integration currently doesn't support populating the Braze [purchase event](https://www.braze.com/docs/user_guide/data/activation/events/purchase_events). As a result, purchase filters, Liquid tags, action-based triggers, and analytics should use the `ecommerce.order_placed` event. 








## Supported Shopify custom attributes























```json
{
  "attributes": [
    {
      "shopify_tags": "VIP_customer",
      "shopify_total_spent": "60.00",
      "shopify_orders_count": "3",
      "shopify_last_order_id": "1234567",
      "shopify_zipcode": "10001",
      "shopify_province": "null"
    }
  ]
}
```




| Attribute name | Description | Data source |
| --- | --- | --- |
| `shopify_total_spent` | The total amount of money that the customer has spent across their order history. | Shopify's `customers/purchasing_summary` webhook |
| `shopify_orders_count` | The number of orders associated with this customer. Test and archived orders aren't counted. | Shopify's `customers/purchasing_summary` webhook |
| `shopify_last_order_id` | The ID of the customer's last order. | Shopify's `customers/purchasing_summary` webhook |
| `shopify_zipcode` | The customer's zipcode from their default address. | Shopify's `customers/create` and `customers/update` webhooks |
| `shopify_province` | The customer's province from their default address. | Shopify's `customers/create` and `customers/update` webhooks |
| `shopify_locale` | The customer's locale (for example, `en` or `fr-CA`), set from the browser language collected by the Braze web pixel until they place an order, then updated from the locale on their latest checkout. | Braze web pixel, Shopify `orders/*` webhooks, historical customer backfill |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="Supported Shopify custom attributes" }

**Note:**


Shopify no longer provides the name of a customer's last order, so Braze doesn't set a `shopify_last_order_name` attribute. Profiles that already have a value keep it, but it isn't updated.



### Liquid personalization

To add Liquid personalization for your Shopify custom attributes, select **+ Personalization**. Then select **Custom Attributes** as your personalization type.

![The "Add Personalization" section with the "Attribute" dropdown extended.](https://www.braze.com/docs/assets/img/shopify/add_personalization_2.png?46c5f72d613f05cd9cfd876aade5150a){: style="max-width:40%;"}

After selecting your custom attribute, input a default value and copy the Liquid snippet into your message.

![Pasting a Liquid snippet into a message.](https://www.braze.com/docs/assets/img/shopify/copy_liquid_snippet.png?e4639641f291bb60fdb700a1ebe18aec)



## Supported Shopify standard attributes



















- Email
- First Name
- Last Name
- Phone
- City
- Country

**Note:**


Braze only updates supported Shopify custom attributes and Braze standard attributes if there is a difference in data from the existing user profile. For example, if the inbound Shopify data contains a first name of Bob and Bob already exists as a first name on the Braze user profile, Braze doesn't trigger an update, and you aren't charged a data point.



### Empty values from Shopify

When Shopify sends an empty value for a user attribute, you can choose whether Braze keeps or clears the value already on the user profile. In your Shopify integration settings, under **Behavior in user profile when Shopify sends an empty value**, select one of the following:

| Option | When to use it |
| --- | --- |
| **Keep the existing value** | Best when other sources also update these user profiles, like phone numbers from your CRM. |
| **Clear the existing value** | Best when Shopify is your source of truth, so an empty value means the data was removed. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Empty value behavior options" }

The setting applies to the standard and Shopify custom attributes Braze syncs from customer profiles. Integrations default to **Keep the existing value**—for example, if phone numbers also come from your CRM and Shopify sends an empty phone number, the CRM number stays on the Braze user profile instead of being cleared.

**Note:**


If Shopify sends an empty [customer metafield](https://www.braze.com/docs/partners/ecommerce/shopify/shopify_data_features/#shopify-customer-metafields), Braze doesn't overwrite the value already on the profile.



## Shopify customer metafields

Shopify customer metafields hold your own data about a customer, such as a loyalty tier or a churn-risk score. With the [standard integration](https://www.braze.com/docs/partners/ecommerce/shopify/shopify_standard_integration/#sync-customer-metafields-as-user-attributes), you can sync up to 20 customer metafield definitions to Braze user profiles and use them to segment and personalize.

### How metafields land on the user profile

Braze adds one [nested custom attribute](https://www.braze.com/docs/user_guide/data/activation/attributes/nested_custom_attribute_support/) per connected store, named `shopify_metafields_<store>`, where `<store>` is the first part of your `<store>.myshopify.com` domain. Each selected metafield becomes a key inside that object, named `<namespace>_<key>`. For example, the definitions `custom.vip_tier` and `custom.loyalty_points` on the store `acme.myshopify.com` land on a profile as:

```json
{
  "shopify_metafields_acme": {
    "custom_vip_tier": "gold",
    "custom_loyalty_points": 120
  }
}
```

Each update deep merges into the object, so an update that carries one key never clears the others, and Braze never removes a key from the object. If a metafield is empty in Shopify, the profile keeps its last value, regardless of the [empty value setting](https://www.braze.com/docs/partners/ecommerce/shopify/shopify_data_features/#empty-values-from-shopify) for other attributes.

### Supported metafield types

Only definitions with the following types appear in the picker. Other types, such as references, files, JSON, money, and rating, aren't supported.

| Shopify type | Stored on the profile as |
| --- | --- |
| Single line text, Multi-line text, Color, URL, ID | String |
| Integer | Integer |
| Decimal | Number |
| True or false | Boolean |
| Date, Date and time | Time, so you can use date-based segment filters |
| List of single line text, dates, dates and times, colors, IDs, or URLs | Array of strings |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Supported customer metafield types" }

Braze leaves a value off the profile, and keeps writing the other keys, when:

- A string value, or an item in a list, is longer than 255 characters.
- A value can't be converted to the definition's type, for example text in an integer field.
- The attribute key (`<namespace>_<key>`) is longer than 255 characters or contains a character Braze can't store, such as `$` or `.`.

### When values sync

| Source | When |
| --- | --- |
| Shopify's `customers/create` and `customers/update` webhooks | Whenever a customer changes in Shopify, including a change to a selected metafield |
| Historical backfill | If you select metafields during setup, the initial customer backfill includes them |
| Existing customers | When you add metafields to a connected store, Braze syncs their values to the user profiles of customers updated since the start of your historical customer backfill window (or since the store was connected if backfill was off). The integration page shows **Syncing customer metafields to existing user profiles** while this runs, and the picker is unavailable until it finishes. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="When customer metafield values sync" }

You can check the sync state in the **Shopify user attributes** table on the integration page. It lists **Default attributes** and **Customer metafields** with a status (**Active**, or **Updating** while a sync runs) and the number of attributes in each. Select the view icon on a row to see the attribute names.

### Changing or removing metafields

- To change the selection, select **Edit settings** on the integration page and update the picker in the Track Shopify data step. Adding a metafield starts a sync for existing customers; removing one stops updates for that key.
- If you remove a metafield from the selection, or turn **Sync customer metafields as user attributes** off, user profiles keep the last value from Shopify and stop updating.
- If you delete a definition in Shopify, Braze removes it from your selection automatically. Values already on user profiles stay.

### Segmentation and personalization

Before you can filter on the metafields, [generate a schema](https://www.braze.com/docs/user_guide/data/activation/attributes/nested_custom_attribute_support/#regenerate-schema) for the attribute: go to **Data Settings** > **Custom Attributes**, find `shopify_metafields_<store>`, and select **Generate Schema**. Braze builds the schema from values already on user profiles, so do this after the first sync finishes, and regenerate it after you add metafields so the new keys appear.

To segment on a metafield, add the **Nested Custom Attributes** filter, select `shopify_metafields_<store>`, select the key as the property, then choose a comparator for its type. Date metafields use the **Time** and **Day of Year** comparators. To personalize a message, use the `custom_attribute` tag with dot notation. For the profile in the previous example, `{{custom_attribute.${shopify_metafields_acme}.custom_vip_tier}}` returns `gold`.

You can't use nested custom attributes as a filter in a Connected Audience API call, and **Preview as a Custom User** accepts mock data only as strings or arrays of strings. For the full list, see [Nested custom attributes considerations](https://www.braze.com/docs/user_guide/data/activation/attributes/nested_custom_attribute_support/#considerations).

## Shopify order metafields

Shopify order metafields hold your own data about an order, such as a gift note or fulfillment preference. With the [Shopify standard integration](https://www.braze.com/docs/partners/ecommerce/shopify/shopify_standard_integration/#add-order-metafields-to-order-events), you can add selected order metafields to order events. For how they appear on events, which events include them, supported types, and how to change your selection, see [Shopify order metafields](https://www.braze.com/docs/partners/ecommerce/shopify/shopify_data_features/order_metafields/).

## SDK data collection 

For more information on what data is collected by the Braze SDKs, see [SDK data collection](https://www.braze.com/docs/user_guide/data/unification/user_data/sdk_data_collection/). 

## Historical backfill

> Historical Shopify data is imported from before you connect Braze. During setup, you choose how far back to import order events and customer profiles. Each timeframe is counted back from the date you complete your integration.

Through the [Shopify standard integration setup](https://www.braze.com/docs/partners/ecommerce/shopify/shopify_standard_integration/) or [Shopify custom integration setup](https://www.braze.com/docs/partners/ecommerce/shopify/shopify_custom_integration/), you can turn on historical backfill to include past customers and orders in [segments](https://www.braze.com/docs/user_guide/audience/segments/), [campaigns](https://www.braze.com/docs/user_guide/messaging/campaigns), and [Canvases](https://www.braze.com/docs/user_guide/messaging/canvas). When you turn it on, select:

- An **orders** date range: **Past 90 days**, **Past year**, or **Past 2 years** (defaults to **Past 90 days**)
- A **customer profiles** date range: **Past year**, **Past 2 years**, or **All time** (defaults to **All time**)

Braze shows an estimated record count and processing time for each option before you finish setup. After the backfill completes, your selected windows appear as concrete dates on the Shopify partner page. These selections can't be changed after setup completes.

When Braze imports your Shopify customers, it assigns the `external_id` type that you chose in your configuration settings.

**Note:**


If you're an existing Braze customer with active campaigns or Canvases, review how imported customers and order events affect your segments and journeys before you enable historical backfill. Historical backfill doesn't retroactively update users who are already in active campaigns or Canvases.









### How Braze selects historical data

Braze uses these Shopify date fields when the initial load runs:

| Data | Available windows | Shopify date field |
| --- | --- | --- |
| Order events (order placed, order refunded, and order cancelled) | **Past 90 days**, **Past year**, or **Past 2 years** | Order created date |
| User profiles | **Past year**, **Past 2 years**, or **All time** | Customer updated date |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="Historical backfill date fields" }

If you migrate historical orders into Shopify and keep their original created dates, Braze imports only orders whose created dates fall within the order window you selected.

### Setting up Shopify historical backfill

1. Select **Turn on historical backfill** in the **Track Shopify data** step.
2. Choose a date range for orders and a date range for customer profiles. Review the estimated counts and processing time for your selections.
3. After you complete your integration setup, Braze begins the initial data sync. You can monitor progress on the **Shopify Data** tab of your integration settings.

![The Shopify Integration Settings page with a spinner showing that events are actively syncing.](https://www.braze.com/docs/assets/img/shopify/historical_data_backfill_syncing.png?71507a82e5a764cf08084c54aaf93d6e)

### Backfill sync rate and timing

Historical backfill is performed by Braze's Shopify integration—not the Braze SDK—and starts automatically when you complete integration setup.

After you enable historical backfill, Braze imports order events and customer profiles from Shopify in batches. Order events and customer profiles sync on separate timelines, so one may finish before the other. Large backfills are split into parallel date ranges so they can run at the same time.

Sync time depends on how much historical data is in your store and which windows you selected. Stores with high order volume or large customer bases may take longer to complete backfill. You can't change the backfill speed or request a faster sync.

### Synced data

For the initial data sync, Braze imports the order events and user profiles described in [How Braze selects historical data](#how-braze-selects-historical-data). When Braze imports your Shopify customers, it assigns the `external_id` type that you chose in your configuration settings. If you selected [customer metafields](#shopify-customer-metafields) during setup, the customer backfill writes those values too. If you selected [order metafields](https://www.braze.com/docs/partners/ecommerce/shopify/shopify_data_features/order_metafields/) during setup, backfilled orders include those values on the supported order events.

The following table summarizes the data included in that initial load.

| Braze recommended events | Shopify custom events | Braze standard attributes | Braze subscription statuses |
| --- | --- | --- | --- |
| {::nomarkdown}<ul><li>Order placed</li><li>Order cancelled</li><li>Order refunded</li></ul>{:/}  | {::nomarkdown}<ul><li>shopify_tags</li><li>shopify_total_spent</li><li>shopify_orders_count</li><li>shopify_last_order_id</li><li>shopify_zipcode</li><li>shopify_province</li><li>shopify_locale</li></ul>{:/} | {::nomarkdown}<ul><li>Email</li><li>First Name</li><li>Last Name</li><li>Phone</li><li>City</li><li>Country</li><li>Total Revenue</li><li>Total Refunds</li><li>Total Orders</li></ul>{:/} | {::nomarkdown}<ul><li>Email marketing subscriptions associated with this Shopify store</li><li>SMS marketing subscriptions associated with this Shopify store</li></ul>{:/} |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 aria-label="Synced data" }
