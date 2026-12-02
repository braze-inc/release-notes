# User Update 

> The User Update component allows you to update a user's attributes, events, and purchases in a JSON editor, so there's no need to include sensitive information like API keys.

## How this component works

![A User Update step named "Update loyalty" that updates an attribute "Is Premium Member" to "true".](https://www.braze.com/docs/assets/img_archive/canvas_user_update_step.png?4184773c819e8478476dd336a27ed030){: style="float:right;max-width:30%;margin-left:15px;"}

When using this component in your Canvas, updates don't count toward your `/users/track` requests per minute rate limit. Instead, these updates are batched so Braze can process them more efficiently than a Braze-to-Braze webhook. Note that this component doesn't log [data points](https://www.braze.com/docs/user_guide/data/infrastructure/data_points) when being used to update non-billable data points (such as subscription groups).

After users enter the User Update step and it completes processing, they advance to the next step. This means any subsequent messaging that relies on these user updates is up-to-date when the next step is run.

## Creating a user update

Drag and drop the component from the sidebar, or select the <i class="fas fa-plus-circle"></i> plus button at the bottom of the variant or step and select **User Update**. 

There are three options that allow you to update existing user profile information, add new information, or remove user profile information. All combined, the User Update steps in a workspace can update up to 200,000 user profiles per minute.

**Tip:**


You can also test the changes made with this component by searching for a user and applying the change to them. This updates the user's profile, so the test isn't a dry run.



### Custom attributes

In the UI editor, select an attribute name (existing or new) and choose an **Action**:

- **Update:** Enter the new value.
- **Remove:** Clear the attribute from the user profile (no value required). In the [advanced JSON editor](#advanced-json-editor), this is the same as setting the attribute to `null`.

You can add up to 10 attributes in one step. For events, purchases, nested fields, or other complex changes, use the [advanced JSON editor](#advanced-json-editor).

### Increasing and decreasing values

The User Update step can increase or decrease an attribute value. Select the attribute, select **Increment By** or **Decrement By**, and enter a number. 

In the [advanced JSON editor](#advanced-json-editor), use the `inc` operator. **Decrement By** sends a negative `inc` value, so to decrease an attribute in JSON, use a negative number.

```json
{
  "attributes": [
    {
      "class_count": { "inc": 1 }
    }
  ]
}
```

Increments follow these rules:

- The increment must be a number, and it applies to integer attributes.
- If the attribute doesn't exist on the user's profile, Braze creates it and sets it to the increment value.
- If the attribute already exists with a value that isn't an integer, such as a string, Braze ignores the increment.

#### Increment by an event property

To increment by a value from the user's entry data, use Liquid inside the `inc` operator. Liquid renders before Braze reads the JSON, so the rendered value must be a number without quotes. Use [math filters](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/liquid/filters#math-filters) to calculate the amount.


```json
{
  "attributes": [
    {
      "points_balance": { "inc": {{context.${quantity} | times: 10}} }
    }
  ]
}
```


If a context property type needs coercion before you use it in math, see [Why do I get a Liquid error when previewing certain data types in the dashboard?](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/liquid/faq#why-do-i-get-a-liquid-error-when-previewing-certain-data-types-in-the-dashboard)

#### Track weekly progress

By incrementing a custom attribute that tracks an event, you can track the number of classes that a user has taken in a week. Using this component, the class count can reset at the start of the week and begin tracking again. 

![User Update step that increments the attribute "class_count" by one.](https://www.braze.com/docs/assets/img_archive/canvas_user_update_increment.png?e0677bf0b26fce9c565e0b813095e70e){: style="max-width:90%;"}

### Updating an array of objects

An [array of objects](https://www.braze.com/docs/user_guide/data/activation/attributes/array_of_objects) is a data-rich custom attribute stored on a user's profile. You can use it to create a history of the user's interactions with your brand and to create segments based on a calculated field, such as purchase history or total lifetime value.

Using the **Advanced JSON Editor** option, you can insert JSON to add items to or remove items from this array of objects.

#### Use case: Updating a user's wishlist

Track a user's wishlist so you can segment or personalize based on their saved items.

1. Create a custom attribute that is an array of objects, for example `wishlist`. Each object can include fields such as `product_id`, `product_name`, and `added_at`.
2. In the User Update step, select **Advanced JSON Editor**. Then, in the **Compose** section, use the `$add` operation to append an item or the `$remove` operation to remove an item by value.

The following is an example of adding an item to the wishlist:


```json
{
  "attributes": [
    {
      "wishlist": {
        "$add": [
          {
            "product_id": "SKU-123",
            "product_name": "Wireless Headphones",
            "added_at": "{{'now' | date: '%Y-%m-%dT%H:%M:%S%z'}}"
          }
        ]
      }
    }
  ]
}
```


To remove items, use the `$remove` operation with an `$identifier_key` and an `$identifier_value` for each item. Braze removes every object in the array whose `$identifier_key` field matches the `$identifier_value`. Braze ignores any `$remove` entry that doesn't include both fields.


```json
{
  "attributes": [
    {
      "wishlist": {
        "$remove": [
          {
            "$identifier_key": "product_id",
            "$identifier_value": "SKU-123"
          }
        ]
      }
    }
  ]
}
```


For `$update` and more examples, see [Array of objects](https://www.braze.com/docs/user_guide/data/activation/attributes/array_of_objects).

#### Use case: Calculating the shopping cart total

Track when a user has items in their shopping cart, when they add new items or remove items, and what the total shopping cart value is. 

1. Create a custom array of objects called `shopping_cart`. The following example shows what this attribute may look like. Each item has a unique `product_id` that has additional data in its own nested array of objects, including `price`.


```javascript
{
  "attributes": [
    {
      "shopping_cart": [
       {
         "total_cart_value": number,
         "shipping": number,
         "items_in_cart": number,
         "product_id": array,
         "gift": boolean,
         "discount_code": "enum",
         "timestamp": {"$time" : "{{'now' | date: '%Y-%m-%dT%H:%M:%S%z'}}"}
       }
      ]
    }
  ]
}
```


{:start="2"}
2. Create a [custom event](https://www.braze.com/docs/user_guide/data/activation/events/custom_events) named `add_item_to_cart` that is logged when a user adds an item to the basket. 
3. Create a Canvas that targets users who perform this custom event. Now, when a user adds an item to their cart, this Canvas is triggered. You can then target messaging directly to that user, offering coupon codes when they've reached a certain spend, abandoned their cart for a certain amount of time, or anything else that aligns with your use case. 

The `shopping_cart` attribute carries the total of many custom events: the total cost of all the items, the total number of items in the cart, if the shopping cart contains a gift, and so on. This can look something like the following:


```javascript
{
  "attributes": [
    {
      "shopping_cart": [
       {
         "total_cart_value": 22.99,
         "shipping": 4.99,
         "items_in_cart": 2,
         "product_id": ["1001", "1002"],
         "gift": true,
         "discount_code": "flashsale1000",
         "timestamp": {"$time" : "{{'now' | date: '%Y-%m-%dT%H:%M:%S%z'}}"}
       }
      ]
    }
  ]
}
```


## Persist entry data as a custom attribute

Use a User Update step to copy Canvas entry data onto a custom attribute so you can segment or message on it after the user exits the Canvas. Entry data is available in Liquid for the duration of the Canvas only—User Update stores it on the profile.

For example, an abandoned-cart Canvas can set `most_recent_cart_item` from the item ID on the trigger event, then later campaigns can target that item again.

1. In the UI editor, select or create the attribute (for example `most_recent_cart_item`).
2. Set **Action** to **Update** and turn on **Use personalization**.
3. Insert the entry property from the personalization modal:
   - If your workspace shows **Context Variables**, use `{{context.${item_id}}}`.
   - If your workspace shows **Canvas Entry Properties**, use the legacy `{{canvas_entry_properties.${item_id}}}`.

For more on which namespace your workspace uses, see [Context and event properties](https://www.braze.com/docs/user_guide/messaging/canvas/create_a_canvas/context_and_event_properties).

### Personalization

To store trigger entry data as an attribute, turn on **Use personalization** and insert the property from the personalization modal. User Update also supports the following personalization features:

* [Connected Content](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/connected_content) 
* [Content Blocks](https://www.braze.com/docs/user_guide/messaging/design_and_edit/content_blocks)
* [Context and event properties](https://www.braze.com/docs/user_guide/messaging/canvas/create_a_canvas/context_and_event_properties) (or legacy [Canvas entry properties](https://www.braze.com/docs/user_guide/messaging/canvas/create_a_canvas/context_and_event_properties/canvas_persistent_entry_properties))
* Liquid logic (including [aborting messages](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/liquid/aborting_messages))
* Multiple attribute or event updates per object

**Warning:**


We recommend careful use of Connected Content Liquid personalization in User Update steps, as this step type has a rate limit of 200,000 requests per minute. This rate limit overrides the Canvas rate limit.



## Advanced JSON editor

Add an attribute, event, or purchase JSON object up to 65,536 characters to the JSON editor. A user's [global subscription](https://www.braze.com/docs/user_guide/channels/email/subscriptions#subscription-states) and [subscription group](https://www.braze.com/docs/user_guide/audience/subscription_preferences/subscription_groups) state can also be set.

![Add an attribute, event, or purchase JSON object up to 65,536 characters to the JSON editor. A user's global subscription and subscription group state can also be set.](https://www.braze.com/docs/assets/img_archive/canvas_user_update_composer.png?368874b2759a3171237b3acfaa0ab76f){: style="max-width:90%;"}

Using the JSON editor, you can also preview and test that the user profile is updated with your changes in the **Preview and test** tab. You can either select a random user or search for a specific user. Then, after sending a test to a user, view the user profile using the generated link.

![Using the JSON editor, you can also preview and test that the user profile is updated with your changes in the Preview and test tab. You can either select a random user or search for a specific user. Then, after sending a test to a user, view the user profile using the generated link.](https://www.braze.com/docs/assets/img_archive/canvas_user_update_test_preview.png?f5c5e9fc9fa0ab7cb066b9427b85c1b9){: style="max-width:90%;"}

### Considerations

You don't need to include sensitive data like your API key while using the JSON editor, as this is automatically provided by the platform. The following fields should not be included in the JSON editor:
* External user ID
* API key
* Braze cluster URL
* Fields related to push token imports

**Important:**


Canvas properties (such as the `canvas_id`, `canvas_name`, and `canvas_variant_name` Liquid tags) are not supported in User Update steps.



### Attribute update formats

The following table shows the JSON format for common attribute updates.

| Update | JSON | Behavior |
|---|---|---|
| Set a value | `"plan": "gold"` | Overwrites any existing value. |
| Remove a value | `"plan": null` | Removes the attribute from the user's profile. You can also clear standard fields, such as `phone` and `email`, this way. You can't remove `external_id` or `user_alias`. |
| Increment or decrement a number | `"class_count": {"inc": 1}` | Use a negative number to decrement. See [Increasing and decreasing values](#increasing-and-decreasing-values). |
| Add to or remove from an array | `"interests": {"add": ["tennis"]}`<br>`"interests": {"remove": ["tennis"]}` | Array values are unique. Adding a value that already exists moves it to the end of the array. |
| Add, update, or remove objects in an array of objects | `"wishlist": {"$add": [...]}`<br>`"wishlist": {"$update": [...]}`<br>`"wishlist": {"$remove": [...]}` | See [Updating an array of objects](#updating-an-array-of-objects) and [Array of objects](https://www.braze.com/docs/user_guide/data/activation/attributes/array_of_objects). |
| Update part of a nested object | Add `"_merge_objects": true` to the attribute update. | Braze merges your update into the existing object. Without it, Braze overwrites the whole object. See [Nested custom attributes](https://www.braze.com/docs/user_guide/data/activation/attributes/nested_custom_attribute_support#api-example). |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="Attribute update formats" }

For size limits on objects and arrays of objects, see [Nested custom attributes](https://www.braze.com/docs/user_guide/data/activation/attributes/nested_custom_attribute_support#considerations) and [Array of objects](https://www.braze.com/docs/user_guide/data/activation/attributes/array_of_objects).

### Escape Liquid values in JSON

Braze renders the Liquid in your JSON for each user, then reads the result as JSON. If a rendered value contains a double quote, a backslash, or a line break, the JSON becomes invalid. To keep the JSON valid, add the [`json_escape` filter](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/liquid/advanced_filters#json-escape-or-string-escape-filter) to any Liquid that outputs a string inside a JSON string.


```json
{
  "attributes": [
    {
      "last_support_message": "{{context.${message} | json_escape}}"
    }
  ]
}
```


Keep the following in mind:

- `json_escape` doesn't add quotes. Keep the quotes around the Liquid tag.
- `json_escape` returns values that aren't strings, such as numbers and booleans, unchanged.
- Liquid that renders as an empty value in a place where JSON requires a value, such as `{"inc": }`, also makes the JSON invalid. Use the `default` filter to set a fallback value.

If the rendered JSON is invalid, Braze doesn't update that user, counts them in **Users Not Updated**, and advances them to the next step. For more on this metric, see [Step metrics](#step-metrics).


### Log custom events

Using the JSON editor, you can also log custom events. Note that this requires a timestamp in ISO format, so assigning a time and date with Liquid at the beginning is needed. Consider this example that logs an event with a time.

```
{% assign timestamp = 'now' | date: "%Y-%m-%dT%H:%M:%SZ" %}
{
  "events": [
    {
      "name": "logged_user_event",
      "time": "{{timestamp}}"
    }
  ]
}
```

This next example links an event to a specific app using a custom event with optional properties and the `app_id`.

```
{% assign timestamp = 'now' | date: "%Y-%m-%dT%H:%M:%SZ" %}
{
  "events": [
    {
      "app_id": "insert_app_id",
      "name": "rented_movie",
      "time": "{{timestamp}}",
      "properties": {
        "release": {
          "studio": "FilmStudio",
          "year": "2022"
        },
        "cast": [
          {
            "name": "Actor1"
          },
          {
            "name": "Actor2"
          }
        ]
      }
    }
  ]
}
```

### Edit subscription state

Within the JSON editor, you can also edit a user's subscription state. For example, the following shows a user's subscription state updated to `opted_in`. 

```
{
  "attributes": [
    {
      "email_subscribe": "opted_in"
    }
  ]
}
```

### Update subscription groups 

You can also update subscription groups using this Canvas step. The following example shows how to update one or more subscription groups.

```
{
  "attributes": [
    {
      "subscription_groups": [
        {
          "subscription_group_id": "subscription_group_identifier_1",
          "subscription_state": "subscribed"
        },
        {
          "subscription_group_id": "subscription_group_identifier_2",
          "subscription_state": "subscribed"
        },
        {
          "subscription_group_id": "subscription_group_identifier_3",
          "subscription_state": "subscribed"
        }
      ]
    }
  ]
}
```


### Subscription change source

When a User Update step changes a user's email subscription state or subscription group membership, Braze records the source of the change as `Canvas User Update Step`. This is the `state_change_source` value on the [Global Subscription State Change](https://www.braze.com/docs/user_guide/data/distribution/braze_currents/event_glossary/message_engagement_events#global-subscription-state-change-events) and [Subscription Group State Change](https://www.braze.com/docs/user_guide/data/distribution/braze_currents/event_glossary/message_engagement_events#subscription-group-state-change-events) Currents events. Those event pages list every available source. For comparison, a [CSV import](https://www.braze.com/docs/user_guide/audience/manage_audience/import_users/csv_import#updating-subscription-group-status-optional) that updates subscription states records the source as `CSV Import`.

## Step metrics

The User Update step reports the following metrics for the step:

| Metric | Meaning |
|---|---|
| Users Updated | Users whose update Braze processed. |
| Users Not Updated | Users whose update Braze didn't apply. This includes users whose rendered JSON is invalid, whose update contains no valid attributes, events, or purchases, whose profile can't be found, whose Liquid aborts the update, or whose update Braze can't queue for processing. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="User Update step metrics" }

Users advance to the next step whether or not their update succeeds.
