# Exit criteria

> By adding exception events directly to your Canvas entry rules, you can remove users from the journey when they perform a specific action.
> Braze records the exit as soon as the event happens.
> How quickly a user fully leaves the Canvas depends on the step they're in, especially for Delay steps.
> For more information, see [How users exit](#how-users-exit).

## How users exit

When a user performs the exit event, Braze immediately marks them to exit the Canvas. After that, they don't advance to any later steps.

If they're in a Delay step, they remain in that step until the delay period ends. They don't proceed into any following steps when the delay finishes—they fully leave the Canvas instead. Depending on where you review Canvas data, you may see exit-related activity when the exit event occurs and again when the Delay step completes and the user fully exits the Canvas.

For example, if a user is in a Delay step for 30 days and they perform the exit event on the first day of the Delay step, they're marked to exit right away, but they don't fully leave the Canvas until the Delay step ends (29 days later).

Let's consider another example when using time-based exit criteria. A user enters a Delay step set to 24 hours on July 1 at 12 am. In this delay period, they perform the exit event "Last placed an order less than 1 hour ago" at 3 am. This user will be evaluated for the exit criteria on July 2 at 12 am, which is the conclusion of the Delay step's duration. Because 21 hours have passed since their order placement on July 1 at 3 am, they won't exit the Canvas because they didn't place an order within the one hour of exiting the Delay step on July 2. This impacts the "Total Exits by Exit Criteria" in your Canvas analytics, which are only updated after a user has fully exited the Canvas.

## Setting up exit criteria

In the **Target Audience** step of the Canvas builder, you can set up exit criteria to identify which users you want to exit your Canvas. 

The exit criteria includes an exception event, which is the specific action that can cause users to exit the Canvas.

### Selecting exception events {#exception-events}

When a user performs the exception event, Braze marks them to exit according to [How users exit](#how-users-exit). Exception events apply while a user is in the Canvas, including when they're waiting in a step such as a Delay step.

Let's say you have a Canvas set up to promote a new product. In this case, the order of the product would be the exception event. This way, after a user places the order, they won't receive more messages about a product they already purchased. Exception events keep your messaging relevant and personalized.

Additional exception events include:

- Placing an order
- Starting a session
- Performing a custom event
- Performing a conversion event
- Adding an email address
- Changing a custom attribute value
- Updating a subscription status
- Updating a subscription group status
- Interacting with a campaign
- Entering a location
- Triggering a geofence
- Sending an SMS inbound message
- Sending a WhatsApp inbound message
- Sending a LINE inbound message
- Performing a cart updated event

#### Scheduled steps

For Canvas steps that don't keep the user on a Delay step until a future time, the user typically leaves the Canvas as soon as the current step completes. That completion is often immediately after the exception event, because there is no remaining delay timer on that step. This differs from a Delay step, where the user stays until the delay ends even after they're marked to exit (see [How users exit](#how-users-exit)).
 
#### Triggered steps

If a Canvas step is triggered by an event, the last scheduled send enqueued from that trigger will be canceled, but the user will remain inside the Canvas for the duration of the window. That means the user can still be sent the step if they perform the trigger event again within the window. After the window passes, the user will then exit the Canvas.

### Using segments and filters

You can also add segments and filters in the exit criteria. This means users who match the segment and filter will exit the Canvas and won't receive any further messaging. 

For example, if the first step in a Canvas is a Delay step with a five-day delay, exit criteria are evaluated when that step completes. If a user meets the exit criteria while they're in the Delay step, they're marked to exit immediately, but they fully leave the Canvas at the end of the five days (and they don't advance to any steps after the Delay).

**Note:**


Array attributes aren’t currently supported as exit criteria on exception events.



### Having the same exit event and conversion event

When the exit event and conversion event are the same, both the conversion and exit events will be accounted for. For example, if a Canvas has a Delay step and a user performs the exit criteria while in that Delay step, the exit event will increment as soon as the user exits the Delay step. The conversion will also increment as soon as the event is logged on the user profile.

Conversions still count after a user exits the Canvas, until the conversion window measured from their entry ends. That window is the conversion deadline plus the Canvas maximum duration. Exits stop once the user exits. For more information, see [When does conversion tracking begin?](https://www.braze.com/docs/user_guide/messaging/messaging_fundamentals/conversion_events#when-does-conversion-tracking-begin).

The minimum conversion deadline is five minutes. To align exit tracking as closely as possible, set each conversion event deadline to five minutes.

Consider the following example of how these metrics are calculated:

1. Ten users go through the Canvas.
2. Three users perform the conversion event within five minutes. Exit events are three, and conversions are three.
3. Another five users exit the Canvas after five minutes, then perform the conversion event while the conversion window is still open. Exit events stay at three, and conversions increase to eight.
4. The last two users exit the Canvas after five minutes. They either don't perform the conversion event, or they perform it after the conversion window ends. They aren't counted in exit events or in conversions.

## Example

To target users who haven't placed an order at a backpack supply company yet, set up the exit criteria as follows:

1. Select **Place an Order** as the exception event.
2. Select **Add Trigger**. 
3. For **Segments**, select **Used in last day** so that when the Canvas launches, the audience excludes users who have made any purchases.
4. For **Filters**, select **Purchase behavior** > **Number of purchases** > **Purchased product**.
5. Set the filter group to `backpack-example exactly 1`. This means that users who have purchased the backpack product exit the Canvas.

### Comparing event properties to context variables

Exit criteria property filters can compare an event property to a [context variable](https://www.braze.com/docs/user_guide/messaging/design_and_edit/personalize/sources/context_variables). The available operators depend on the property's data type:

- Number properties support **more than** and **less than** comparisons against a context variable.
- Time properties support **after** and **before** comparisons against a context variable.

#### Number property example

Use this filter to exit when an `order_updated` event's `version` property is **more than** the context variable `version`.

The entry and exit event use these values:

- Context variable `version` is `3`
- Exit event `order_updated`, property `version`, is `4`

Set the filter so the property `version` is **more than** the context variable `version`. If a user is in the Canvas more than once, Braze checks each entry against the context from that entry. For example, if a user entered with `version` 3 and again with `version` 4, an `order_updated` event with `version` 4 exits only the first entry. In a Delay step, the user fully leaves the Canvas when the delay ends. For more information, see [How users exit](#how-users-exit).

#### Time property example

Use this filter when a cancellation occurs after the Canvas entry time. Set the filter so the property `cancelled_at` is **after** the context variable `entry_at`.

#### Considerations

- Braze converts the context value to the event property's data type before comparing. A numeric string can match a number property, and an ISO-8601 string can match a time property.
- To compare epoch timestamps with **more than** or **less than**, send the epoch as a number.
- Braze checks each Canvas entry against that entry's context. For **more than**, **less than**, **after**, and **before**, the filter doesn't match when the context value is missing or Braze can't convert it.

**Tip:**


To set up exit criteria that compare event properties against Canvas entry properties (for example, exiting only when a user purchases the specific item they abandoned), see [Matching exit criteria to entry events](https://www.braze.com/docs/user_guide/messaging/canvas/ideas_and_strategies/matching_entry_and_exit_criteria).


