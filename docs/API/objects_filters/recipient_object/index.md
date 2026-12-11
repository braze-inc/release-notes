# Recipients object

> The recipients object allows you to request or write information in our endpoints.

Include one of `external_user_id`, `braze_id`, `email`, or `user_alias` in this object. If a recipient includes more than one, Braze uses the first match in that order.

The recipients object allows you to combine the [user alias object](https://www.braze.com/docs/api/objects_filters/user_alias_object), the [trigger properties object](https://www.braze.com/docs/api/objects_filters/trigger_properties_object), the [Canvas entry properties object](https://www.braze.com/docs/user_guide/messaging/canvas/canvas_components/context), and the [user attributes object](https://www.braze.com/docs/api/objects_filters/user_attributes_object).

## Object body

```json
[{
  "external_user_id": (optional, string) see External user ID,
  "braze_id": (optional, string) see Braze ID,
  "email": (optional, string) email address of user to receive message,
  "user_alias": (optional, User Alias Object) User alias of user to receive message,
  "prioritization": (optional, array) see Prioritization; required when using email,
  "trigger_properties": (optional, object) personalization key-value pairs for this user when sending a campaign or message; see Trigger Properties,
  "context": (optional, object) personalization key-value pairs for this user when triggering a Canvas; see Canvas context object,
  "send_to_existing_only": (optional, boolean) defaults to true; cannot be used with user aliases; if set to `false`, an `attributes` object must also be included,
  "attributes": (optional, object) fields in the attributes object create or update an attribute of that name with the given value on the specified user profile before the message is sent and existing values are overwritten
}]
```

When `send_to_existing_only` is `true`, Braze only sends the message to existing users. However, you cannot use this flag with user aliases.

When `send_to_existing_only` is `false`, you must include an `attributes` object on the same recipient. The flag does not replace `attributes`. Braze uses `attributes` for the pre-send profile create or update (for example adding `email` or phone fields for Email or SMS delivery, or updating subscription groups). Without that object, you do not get the intended combined behavior for net-new users on [`/campaigns/trigger/send`](https://www.braze.com/docs/api/endpoints/messaging/send_messages/post_send_triggered_campaigns) or [`/canvas/trigger/send`](https://www.braze.com/docs/api/endpoints/messaging/send_messages/post_send_triggered_canvases).

That profile must still meet the message's audience and channel eligibility rules before Braze sends.

`braze_id` finds an existing profile only and doesn't create one. `attributes` applies when the recipient is identified by `external_user_id`, `user_alias`, or `email`. Braze doesn't apply `attributes` when the recipient is identified by `braze_id`.

- [Braze ID](https://www.braze.com/docs/user_guide/data/unification/user_data/user_profile_lifecycle)
- [User aliases](https://www.braze.com/docs/user_guide/data/unification/user_data/user_profile_lifecycle#user-aliases)
- [External user ID](https://www.braze.com/docs/api/objects_filters/user_attributes_object#braze-user-profile-fields)
- [Prioritization](https://www.braze.com/docs/api/endpoints/user_data/post_user_identify#endpoint-reference)
- [User attributes object](https://www.braze.com/docs/api/objects_filters/user_attributes_object)

## Recipient object deduping

When making an API call with the recipient object, **if there exists a duplicated recipient targeting the same address (that is, email, push), Braze dedupes the user**, meaning Braze removes identical users, leaving one.

For example, if you use the same `external_user_id`, then the user receives only one message. Consider making multiple API calls if you need a workaround for this behavior.

When the same `external_user_id` appears multiple times in the recipients array, Braze sends only one message and uses 
the trigger properties from the last occurrence in the array. This behavior is deterministic and based on array order.

In the following example, `userid1` receives one message using `"name": "Beth Test 2"` because that entry appears last in the array.

```json
{"campaign_id":"#####","recipients":[
{"external_user_id":"userid1","trigger_properties":{"name":"Beth Test 1"}},
{"external_user_id":"userid1","trigger_properties":{"name":"Beth Test 2"}}
]}
```
