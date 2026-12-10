# Context

> Context steps let you create and update one or more variables for a user as they move through a Canvas. For example, if you have a Canvas that manages seasonal discounts, you can use a context variable to store a different discount code each time a user enters the Canvas.

**Important:**


Canvas Context availability varies by workspace. If **Context** doesn't appear in the Canvas step menu and the personalization menu shows **Canvas Entry Properties** instead of **Context Variables**, use [`canvas_entry_properties`](https://www.braze.com/docs/user_guide/messaging/canvas/create_a_canvas/context_and_event_properties/canvas_persistent_entry_properties) for entry data. Contact your account manager if you need access to Canvas Context.



## How it works

![A Context step as the first step of a Canvas.](https://www.braze.com/docs/assets/img/context_step3.png?fa6617cfab3adb369b499fdc7aa9d553){: style="float:right;max-width:40%;margin-left:15px;"}

Context steps allow you to create and use temporary data during a user's journey through a specific Canvas. This data exists only within that Canvas journey and doesn't persist across different Canvases or outside the session.

Context variables exist only for that specific Canvas journey. They don't change the user's profile permanently and don't appear in other Canvases. This makes them ideal for temporary information that's relevant only to a specific campaign or workflow.

**Tip:**


For a full reference on context variables, including data types, usage, and best practices, see the [Context variables reference](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/sources/context_variables).



Within a Context step, you can define or update up to 10 context variables. These variables can be used to personalize delays, segment users dynamically, and enrich messaging throughout the Canvas. For example, you could create a context variable for a user's scheduled flight time, then use it to set personalized delays and send reminders.

You can set context variables in two ways:

- **At Canvas entry:** Properties from the custom event or API trigger are automatically populated as context variables.
- **In a Context step:** Define or update context variables manually by adding a Context step.

Each context variable requires a name, a data type, and a value (set using Liquid or the Add Personalization tool). When defined, you can reference context variables throughout the Canvas using Liquid, such as `{{context.${flight_time}}}`. In the **Context variable name** field, you can also enter the context variable name or select it from the dropdown in the step editor. For details, see [Context variables reference](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/sources/context_variables).

Each Canvas entry redefines context variables based on the latest entry data and Canvas setup, allowing users to have multiple active journeys with their own context. For example, if a customer has two upcoming flights, they'll have two separate journey states running simultaneously&#8212;each with its own flight-specific context variables like departure time and destination. This allows you to send personalized reminders about their 2 pm flight to New York while sending different updates about their 8 am flight to Los Angeles tomorrow, so that each message stays relevant to the specific booking.

### User processing and batching

Context steps process users in batches to optimize performance. When users enter a Context step, Braze processes them in batches of 1,000 users by default. These batches are processed in parallel, but within each batch, users are processed sequentially.

This means:

**Example**: If 3,500 users enter a Context step with Connected Content that takes 650ms per user:
- Braze creates 4 batches of users (1,000, 1,000, 1,000, and 500 users in this example).
- Each batch processes users sequentially, so a batch of 1,000 users takes approximately 10.8 minutes (650 seconds; 1,000 × 650ms).
- Batches complete at different times, so users trickle into the next step as their batch finishes.
- The first users may reach the next step several minutes before the last users, depending on batch size and Connected Content response times.

Without Connected Content, Context steps process much faster because there are no external API calls to wait for.

## Considerations

- You can define up to 10 context variables per Context step.
- Each variable requires a unique name (letters, numbers, underscores only, up to 100 characters).
- The total size of all variables in a step cannot exceed 50 KB.
- Variables passed in using API triggers share the same namespace as those created in Context steps; redefining a variable in a Context step overrides the API value.

For more details and advanced usage, see [Context variables reference](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/sources/context_variables).

## Creating a Context step

















### Step 1: Add a step

Add a step to your Canvas, then drag and drop the component from the sidebar, or select the <i class="fas fa-plus-circle"></i> plus button and select **Context**.

### Step 2: Define the variables

**Note:**


You can define up to 10 context variables for each Context step.



To define a context variable:

1. Give your context variable a **name**.
2. Select a [data type](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/sources/context_variables#data-types).
3. Write a Liquid expression manually or use **Add Personalization** to create a Liquid snippet from pre-existing attributes.
4. Select **Preview** to check the value of your context variable.
5. (Optional) To add additional variables, select **Add Context variable** and repeat steps 1-4.
6. When you're finished, select **Done**.

Now you can use your context variable anywhere you use Liquid, such as in Message and User Update steps, by selecting **Add Personalization**. In the **Context variable name** field, you can also enter the context variable name or select it from the dropdown in the step editor. For a full walkthrough, see [Context variables reference](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/sources/context_variables).

**Important:**


When referencing context variables, always use the format `{{context.${variable_name}}}`.



### Context variable filters

You can create filters using context variables in [Audience Paths](https://www.braze.com/docs/user_guide/messaging/canvas/canvas_components/audience_paths) and [Decision Split](https://www.braze.com/docs/user_guide/messaging/canvas/canvas_components/decision_split) steps.

To route users based on an [Agent step](https://www.braze.com/docs/user_guide/messaging/canvas/canvas_components/agent_step) response, add the Agent step before your Audience Paths or Decision Split step. The Agent step stores its output in Canvas context, which you can evaluate with context variable filters in those branching steps.

If the agent returns an object and you want to filter on a nested property, enter the path in the **Context variable name** field using dot notation instead of only the top-level variable name (for example, `intent_agent.persona` when `persona` is nested under `intent_agent`).

**Note:**


The **Context variable name** list includes variables from Context steps and Agent steps. For a Canvas entry property, type its name and select **Use "`ENTRY_PROPERTY_NAME`"**. Replace `ENTRY_PROPERTY_NAME` with the entry property name you typed. For a nested property, use dot notation, such as `order.total`.



For filter setup, comparison logic, and advanced examples, see [Context variables reference](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/sources/context_variables#context-variable-filters).







































## Content Blocks

Reference a context variable inside a Content Block with `{{context.${variable_name}}}`. Insert a Content Block in a Context step variable with `{{content_blocks.${block_name}}}`. See [Things to know](https://www.braze.com/docs/user_guide/messaging/design_and_edit/content_blocks#things-to-know) for more details on Content Blocks.

## Previewing user paths

We recommend testing and [previewing your user paths](https://www.braze.com/docs/user_guide/messaging/canvas/testing_canvases/preview_user_paths) to make sure your messages are sent to the right audience and context variables are evaluated to the expected outcomes.

**Note:**


If you're previewing your Canvas in the **Preview & Test Send** section of the editor, the timestamp in the test message preview **does not** standardize to UTC because this panel generates previews as strings. This means if a Canvas is set up to accept a `time` object, the message preview does not accurately preview what occurs when the Canvas is live. To test your Canvas most accurately, we recommend previewing user paths instead.



Be sure to observe any common scenarios that create invalid context variables. When previewing your user path, you can view the outcomes of personalized Delay steps using context variables, and any audience or decision step comparisons that match users to any context variables.

If the context variable is valid, you can reference the variable throughout your Canvas. However, if the context variable wasn’t created correctly, future steps in your Canvas won’t perform correctly either. For example, if you create a Context step to assign users an appointment time and set the appointment time's value to a past date, the reminder email in your Message step does not send.

## Converting Connected Content strings to JSON

When making a [Connected Content call](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/connected_content/making_an_api_call) in a Context step, JSON returned from the call is evaluated as a string data type for consistency and error prevention. If you want to convert this string into JSON, convert it by using `as_json_string`. For example:


```liquid
{% connected_content http://example.com :save product %}
{{ product | as_json_string }}
```


## Troubleshooting

### Invalid context variables

A context variable is considered invalid when:

- A Connected Content call fails without a retry when it doesn't include `:retry`, or when the response is a `404` or a redirect. The variable isn't updated. The user keeps any earlier value of that name.
- The Liquid expression at runtime returns a value that doesn't match the data type or is empty (null).
- The Liquid expression calls `{% abort_message() %}`.

For example, if the context variable data type is **Number** but the Liquid expression returns a string, it is invalid.

In these circumstances:
- The user advances to the next step.
- The Canvas step analytics counts this as _Not Updated_.

For other failures on a call that includes `:retry`, see [Retry behavior](#retry-behavior).

When troubleshooting, monitor the _Not Updated_ metric to check that your context variable is updating correctly. If the context variable is invalid, your users can continue in your Canvas past the Context step, but may not qualify for later steps.

Refer to [Data types](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/sources/context_variables#data-types) for the example setups for each data type.

A context variable can also be skipped on purpose with `abort_message`. See [Using `abort_message` in a context variable](#using-abort_message-in-a-context-variable).

### Using `abort_message` in a context variable

You can use the [`abort_message`](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/liquid/aborting_messages) Liquid tag in a context variable's value to skip that variable for some users. In a Context step, `abort_message` affects only the variable it's in. It doesn't stop the step, and it doesn't exit the user from the Canvas.

When a context variable's Liquid calls `abort_message` for a user:

- The variable isn't set for that user. If an earlier Context step already set this variable, the user keeps that earlier value.
- The other variables in the step are still evaluated and set.
- Later variables in the same step that reference this variable do not receive a new value from that variable.
- The user advances to the next step.
- The Canvas step analytics count the variable as _Not Updated_.

For example, this variable is set to `true` for users in France and skipped for everyone else:


```liquid
{% if ${country} == "France" %}
  true
{% else %}
  {% abort_message("Not in France") %}
{% endif %}
```


When you preview user paths, a skipped variable appears as "**variable_name** was not updated because the Liquid logic triggered an abort".

If later steps depend on this variable, plan for users who don't have it set. For example, you can route them with an Audience Paths step.

**Note:**


Context step aborts aren't recorded in the Message Activity Log, and the reason you pass to `abort_message` isn't shown.



### Delays in sending with Connected Content

All users in a batch are processed before any users advance. After batch processing completes, successful users move to the next step, while failed users are retried separately—successful users don't wait for retry attempts to succeed before advancing.

#### Retry behavior

Connected Content calls in a Canvas retry only when the call includes `:retry`.

- **Context and User Update steps:** Braze retries the Connected Content call at the step level (up to five times). If every retry fails, the user exits the Canvas.
- **Message steps:** Connected Content with `:retry` still uses the messaging pipeline. Recipients are delayed on the send queue while Braze retries the call up to five times. If every retry fails, the message is aborted and the user advances to the next step.

For Context and User Update steps, certain retryable step errors—such as a failed promo code fetch or an unexpected step error—can trigger additional step-level retries with exponential backoff (approximately 13 times) before Braze exits the user from the Canvas.

For more information about the `:retry` tag, see [Connected Content retries](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/connected_content/connected_content_retries).

The time it takes to process all users through a Context step depends on:

- The number of users entering the step
- Whether Connected Content is used (and its response time)
- The batch size (default 1,000 users per batch)

If your Connected Content endpoint has rate limits, consider that Context steps process users sequentially within each batch, which helps respect rate limits naturally. However, multiple batches are processed in parallel, so ensure your endpoint can handle concurrent requests from multiple batches.

## Time zone consistency

For workspaces with Canvas Context, all default timestamp event properties in action-based Canvases are in UTC. This behavior applies whether or not the Canvas uses a Context step.

Liquid filters, including `time_zone`, apply to `{{context.${variable_name}}}` the same way as other Liquid. For an example, see [Timestamps](https://www.braze.com/docs/user_guide/messaging/canvas/create_a_canvas/context_and_event_properties#timestamps).

**Important:**


In all circumstances, we strongly recommend using [Liquid time_zone filters](https://www.braze.com/docs/user_guide/messaging/canvas/create_a_canvas/context_and_event_properties#things-to-know) for timestamps to be represented in the desired time zone. You can reference this [frequently asked question](#faq-example) for an example.



## Frequently asked questions

### How does Canvas Context affect timestamps?

For workspaces with Canvas Context:

- All timestamps with a [datetime type](https://www.braze.com/docs/user_guide/data/activation/events/custom_events/custom_event_properties) from [trigger event properties](https://www.braze.com/docs/user_guide/messaging/canvas/create_a_canvas/context_and_event_properties) in action-based Canvases are in [UTC](https://en.wikipedia.org/wiki/Coordinated_Universal_Time).
- This change impacts all action-based Canvases, whether the specific Canvas is using a Context step or not.

#### What is the reason for this change?

This change is part of a broader effort to create a more predictable and consistent experience when editing Canvas steps and messages.

#### Are API-triggered or scheduled Canvases impacted by this change?

No.

#### Does this change impact Canvas entry properties?

Yes, this impacts `canvas_entry_properties` if the `canvas_entry_property` is being used in an action-based Canvas and the property type is `time`. In all circumstances, we recommend using Liquid `time_zone` filters for timestamps to be represented in the desired time zone.

Here's an example of how to do this:

| Liquid in Message step | Output | Is this the way to represent time zones correctly in Liquid? |
|---|---|---|
| ```{{canvas_entry_properties.${timestamp_property}}}``` | `2025-08-05T08:15:30:250-0800` | No |
| ```{{canvas_entry_properties.${timestamp_property} | date: "%Y-%m-%d %l:%M %p"}}``` | `2025-08-05 4:15pm` | No
| ```{{canvas_entry_properties.${timestamp_property} | time_zone: "America/Los_Angeles" | date: "%Y-%m-%d %l:%M %p"}}``` | `2025-08-05 8:15am` | Yes |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="Does this change impact Canvas entry properties?" }

#### What is a practical example of how the new timestamp behavior might affect my messages? {#faq-example}

Let’s say we have an action-based Canvas that has the following content in a Message step:


```
Your appointment is scheduled for {{canvas_entry_properties.${appointment_time} | date: "%Y-%m-%d %l:%M %p"}}, we'll see you then!
```


This results in the following message: 

```
Your appointment is scheduled for 2025-08-05 4:15 PM, we’ll see you then!
```

Because no time zone is specified using Liquid, the timestamp here is in UTC. 

To specify a time zone clearly, we can use Liquid `time_zone` filters like this: 


```
Your appointment is scheduled for {{canvas_entry_properties.${appointment_time} | time_zone: "America/Los_Angeles" | date: "%Y-%m-%d %l:%M %p"}}, we'll see you then!
```


This results in the following message: 

```
Your appointment is scheduled for 2025-08-05 8:15 AM, we'll see you then!
```

Because the America/Los Angeles time zone is specified using Liquid, the timestamp here is in PST.

The preferred time zone can also be sent in the event properties payload and used in Liquid logic:

```
{
  "appointment_time": "2025-08-05T08:15:30:250-0800"
  "user_timezone": "America/Los_Angeles"
}
```

### How do context variables differ from Canvas entry properties?

Canvas entry properties are included as Canvas context variables. This means you can send Canvas entry properties using the Braze API and reference them in other steps, similar to using a context variable with the Liquid snippet.

### Can variables reference each other in a singular Context step?

Yes. All variables in a Context step are evaluated in a sequence, meaning you could have the following context variables set up:

| Context variable | Value | Description |
|---|---|---|
|`favorite_cuisine`| `{{custom_attribute.${Favorite Cuisine}}}` | A user's favorite type of cuisine. |
|`promo_code`| `EATFRESH` | The available discount code for a user. |
|`personalized_message`|  `"Enjoy a discount of" {{context.${promo_code}}} "on delivery from your favorite" {{context.${favorite_cuisine}}} restaurants!"` | A personalized message that combines the previous variables. In a Message step, you could use the Liquid snippet `{{context.${personalized_message}}}` to reference the context variable to deliver a personalized message to each user. You could also use a Context step to save the [promo code](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/sources/promotion_codes/create#create) value and template it in other steps throughout a Canvas. |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="Can variables reference each other in a singular Context step?" }

This also applies across multiple Context steps. For example, imagine this sequence:

1. An initial Context step creates a variable called `JobInfo` with the value `job_title`.
2. A Message step references `{{context.${JobInfo}}}` and displays `job_title` to the user.
3. Later, a Context step updates the context variable, changing the value of `JobInfo` to `job_description`.
4. All subsequent steps that reference `JobInfo` now use the updated value `job_description`.

Context variables use their most recent value throughout the Canvas, with each update affecting all following steps that reference that variable.
