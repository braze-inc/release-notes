# Double opt-in

> The double opt-in feature requires users to explicitly confirm their opt-in intent before they can receive SMS, MMS, or RCS messages. This focuses messaging on engaged users and supports compliance best practices.

When double opt-in is turned on, users are sent a message that asks for their explicit consent before they can be messaged by your campaigns or Canvases. 

While not an explicit requirement of the Telephone Consumer Protection Act of 1991 (TCPA), Braze recommends that you configure double opt-in to confirm users are aware and consenting to be a part of your SMS, MMS, or RCS program. For more information about compliance, view [Laws, regulations, and abuse prevention for SMS, MMS, and RCS](https://www.braze.com/docs/user_guide/channels/sms_mms_and_rcs/compliance_and_delivery/laws_and_regulations).

## Double opt-in workflows

Double opt-in empowers you to obtain explicit consent through inbound and outbound opt-in campaigns.

### Outbound

When a user provides their phone number, they are sent a message that asks for their consent.

![Screenshot of outbound SMS message with the brand texting, "Welcome to BRAND text updates! 1 msg a week for the latest offers. Reply Y to opt-in.", the users replying with "Y", and the brand responding with "Thanks! You're now opted-in to BRAND alerts. Here is a promo code SMS10 for 10% off your first purchase!"](https://www.braze.com/docs/assets/img/double_opt_in_outbound.png?848eef33afc870e6a61516bdcfc6b770){:style="max-width:40%;"}

### Inbound

When a user sends a message that contains an opt-in keyword, they are sent a message that asks for their consent.

![Screenshot of inbound SMS message where a user sends "JOIN" and receives the response "Reply Y to confirm you want to JOIN our SMS program. 3msg/week, text STOP at any time to STOP, then texts back "Y".](https://www.braze.com/docs/assets/img/double_opt_in_inbound.png?11133e822511941855f6b0e20741cc42){:style="max-width:40%;"}

## Enabling double opt-in

To turn on double opt-in, go to the **Global Keywords** table in the applicable subscription group, and select **Edit** in the **Opt-In Keyword Category**. Next, select your opt-in method (**Opt-In** or **Double Opt-In**). Selecting **Double Opt-In** expands the page to show additional [configurable fields](#configurable-fields).

![The Opt-In Method section has two opt-in methods to choose from: Opt-In and Double Opt-In.](https://www.braze.com/docs/assets/img/double_opt_in_method.png?55368e43691a4baab2f22d0167d33164){:style="max-width:50%;"}

### Configurable fields {#configurable-fields}

| Category   |    Fields    | Description   
| ----------- |----------- |---------------- 
| Opt-In Prompt | Keywords | These are the keywords that a user can text to indicate opt-in intent. `START` is a required keyword. This opt-in prompt is also sent to the user when their subscription status is updated by sources listed in the [Subscription sources](#subscription-sources) section.
| | Reply Message | This is the initial response a user receives after texting an opt-in keyword (for example, “Reply Y to confirm you want to receive messages from this number. Msg&Data Rates may apply.” )
| Double Opt-In Confirmation | Keywords | These are the keywords a user can reply with to confirm their opt-in intent. At least one keyword is required. These keywords should be specified in the **Opt-In Prompt Reply Message** field.
| | Reply Message | This is the confirmation response a user receives after they have explicitly confirmed their opt-in and are now messageable. The user’s subscription group status is set to `Subscribed`.
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="Configurable fields #configurable-fields" }

When a user receives an opt-in prompt, they have 30 days to confirm their opt-in intent. If a user wants to subscribe after the 30-day window, they need to text an opt-in keyword to start the double opt-in workflow again.

![The configurable fields have two sections, Opt-In Prompt and Double Opt-In Confirmation, each with the fields Keywords and Reply Message.](https://www.braze.com/docs/assets/img/double_opt_in_fields.png?c819d4de881153e697aa8f926754ae9f)

## Subscription group status

Only after the user completes the double opt-in workflow does their [subscription group status](https://www.braze.com/docs/sms_rcs_subscription_groups) update to `Subscribed`. If the user begins the workflow but doesn’t complete it, they remain `Unsubscribed` and cannot be sent messages from that subscription group.

Users can also be entered into the double opt-in workflow if they are [subscribed from other sources](https://www.braze.com/docs/user_guide/channels/sms_mms_and_rcs/message_setup/subscription_groups) (for example, REST API, SDK).

## Subscription sources {#subscription-sources}

Users can also enter the double opt-in workflow through subscription updates that occur outside of inbound messages. These sources include updates from the REST API, SDK, and preference center. When a user enters the double opt-in workflow through these sources, they receive the **Opt-In Prompt Reply Message**.

**Important:**


When users are entered into the double opt-in workflow through sources other than inbound messages, they receive at most one opt-in prompt reply message in a rolling 24-hour period, regardless of the number of times they are entered into this workflow.



Each subscription source has a different enrollment behavior, as described in the following table.

Source    | Double Opt-In Enrollment Behavior   
----------- | -----------
SDK | Users automatically enter the double opt-in workflow when subscribed through the Braze SDK.
REST API | Users can be entered into the workflow when the subscription status is set through `/subscription/status/set`, `/v2/subscription/status/set` or `/users/track` and the optional parameter `use_double_opt_in_logic` is passed as `true` (for example, [{"subscription_group_id" : "subscription_group_identifier", "subscription_state" : "subscribed", "use_double_opt_in_logic": true}]). If this parameter is omitted, users won't be entered into the double opt-in workflow. <br><br>When using `use_double_opt_in_logic` with the REST API, if no user profile is associated with the provided phone number, the subscription state isn't updated, and the user can't enter the double opt-in workflow.
Shopify | Users aren't entered into the double opt-in workflow when their subscription status is set by our Shopify integration.
User Import | Users aren't entered into the double opt-in workflow when their subscription status is set by User Import.
[Preference Center](https://www.braze.com/docs/user_guide/audience/subscription_preferences/preference_center) | Users automatically enter the double opt-in workflow when subscribed through a preference center.
User Update Step | Users can be entered into the double opt-in workflow when their subscription status is set through the User Update step and the optional parameter `use_double_opt_in_logic` is passed as `true`. If this parameter is omitted, users aren't entered into the double opt-in workflow.
{: .reset-td-br-1 .reset-td-br-2 aria-label="Subscription sources #subscription-sources" }

## Shared phone numbers {#what-happens-if-multiple-users-have-the-same-phone-number}

When multiple user profiles share one phone number, Braze still attributes each inbound SMS to a single profile for triggers and auto-responses. Attribution doesn't check campaign or Canvas audience eligibility. Braze fires the inbound trigger for the attributed profile only, so if that profile isn't eligible, other eligible profiles that share the number still don't receive the trigger.

Braze uses the following flow to choose the attributed profile:

1. Use the profile that most recently received SMS from this number in the last 7 days, if one exists.
2. Otherwise, use the profile that has a user alias of `phone` matching the phone number.
3. Otherwise, use an arbitrary matching profile. This choice may not be consistent across inbound messages from the same phone number.

If a conversational agent session is already open for one of the profiles that share the number, Braze attributes the inbound message to that profile instead.

If you receive a `START` or `STOP` keyword from the shared phone number, all user profiles that share that number are subscribed and enabled for SMS or unsubscribed. This also applies to API state changes and to double opt-in keyword replies. For example, if multiple profiles with different external IDs have the same phone number, a subscription group state change through the API updates all profiles with that phone number, even if only one external ID is specified.

Braze can also dedupe by phone number when sending SMS, so multiple eligible profiles that share a number don't each get a separate send for the same message.

**Important:**


If you stagger users into a Canvas and use different schedule times for each Canvas component, you can still send duplicate messages to the same email address or phone number.



To prevent unnecessarily large updates, Braze updates a maximum of 100 user profiles that share an identifier when a subscription update is made. If more than 100 user profiles share the same phone number, not all profiles are updated.

## Multi-language support
For inbound messages, double opt-in is supported for all languages defined in the subscription group. This means you can define your auto-responses in different languages and Braze sends the auto-response associated with a specific language when a matching keyword is received.

Users who enter the double opt-in workflow through subscription updates that occur outside of inbound messages (for example, SDK, REST API, Shopify) are only sent the English keywords.

