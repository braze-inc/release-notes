# Handle unknown phone numbers

> You may find that after you get WhatsApp running with Braze, you receive messages from unknown users. The following steps describe how an unidentified user and number get processed. For users who message with a business-scoped user ID (BSUID) and no phone number, see [Unknown BSUID-only users](#unknown-bsuid-only-users).

## Opt-in/out and custom keyword workflow for unknown numbers

Braze first attempts to find a user with a matching number. If none is found, Braze automatically addresses an unknown number in one of two ways:

1. **If a trigger word with an [opt-in Canvas](https://www.braze.com/docs/user_guide/channels/whatsapp/message_processing/opt_ins_and_opt_outs) is set up:**
- Braze creates an anonymous profile
- Braze assigns a user alias to the profile with the following details:
  - An `alias_name` with the value being the user's provided phone number
  - An `alias_label` with the value `phone`
- Braze sets the phone attribute
- The user is subscribed to the corresponding subscription group based on the logic that is set up within the Canvas<br><br>
2. **If no opt-in Canvas is set up:**
- Braze creates an anonymous profile
- Braze assigns a user alias to the profile with the following details:
  - An `alias_name` with the value being the user's provided phone number
  - An `alias_label` with the value `phone`
- Braze sets the phone attribute
- The user's subscription status defaults to `unsubscribed` for all WhatsApp subscription groups<br><br>

## Unknown BSUID-only users {#unknown-bsuid-only-users}

Meta can send an inbound WhatsApp webhook with a BSUID and no phone number when a user has adopted a WhatsApp username and has no recent conversation history with your business. In that case, Braze handles the inbound sender as follows:

1. Braze looks up an existing profile by the `whats_app_bsuid` user alias.
2. If none is found, Braze creates a new anonymous profile and stores the BSUID as a user alias (`alias_label: "whats_app_bsuid"`).
3. Braze doesn't match the inbound sender by [`external_id`](https://www.braze.com/docs/user_guide/data/unification/user_data/user_profile_lifecycle#identified-user-profiles). An existing identified profile is used only if it already has that BSUID alias, or if Meta also includes a phone number that matches the profile.

If that anonymous profile later needs to join a known `external_id` profile, identify or merge the users with your usual identity tools. For matching rules and how to attach a BSUID to a known profile ahead of time, see [Identity mapping with external_id](https://www.braze.com/docs/user_guide/channels/whatsapp/message_features_and_optimization/bsuid#identity-mapping-with-external_id).

