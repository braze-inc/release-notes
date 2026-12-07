# Data Transformation use cases

> Consider the following possible use cases with Braze Data Transformation and a combination of webhooks from the example external platforms.

## Generating leads

You host a lead generation Typeform form on your website. When new users fill out this form, you can:
- Create new users in Braze.
- Add them to one of your Braze email lists.
- Sync some of their responses as custom attributes in Braze, as their answers are valuable first-party data that can power personalized messaging experiences for future use.

## Opening service tickets

When customers open customer service tickets on a platform like Zendesk, you can:
- Write a custom event in Braze when a Zendesk ticket is created.
- Write a custom event with event properties in Braze when a negative CSAT rating is provided to Zendesk.

## Integrating with Braze

Braze has an integration with [Iterate](https://www.braze.com/docs/partners/additional_channels_and_extensions/extensions/surveys/iterate), a customer insights and survey platform. With Data Transformation, you can save multiple survey responses under one nested custom attribute, instead of to the existing integration that saves multiple custom attributes.

## Identify users in transformation code

Each attribute, event, and purchase object in your `/users/track` return value needs one user identifier: `external_id`, `user_alias`, `braze_id`, `email`, or `phone`. Map that value from the incoming webhook with dot notation on `payload`.

| Identifier | When to use it |
| --- | --- |
| `external_id` | The webhook includes your Braze `external_id`, or a source field you treat as that ID (for example, a CRM contact ID you already sync to Braze). |
| `email` or `phone` | The source only sends an email address or phone number. See [email address or phone number as an identifier](https://www.braze.com/docs/api/endpoints/user_data/post_user_track#endpoint-reference). |
| `user_alias` | You identify users with a Braze user alias (`alias_name` and `alias_label`) instead of an `external_id`. |
| `braze_id` | You already know the Braze-assigned device-scoped ID for the profile. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="User identifiers for Data Transformation" }

### Pass an identifier with hidden or metadata fields

Many form and support tools let you attach values that aren't collected as answers, such as Typeform [Hidden Fields](https://www.typeform.com/help/a/hidden-fields-360052341032/). Put the Braze identifier in that field when you generate the form URL, then read it from the webhook in your transformation.

If the hidden field never reaches Braze, or the transformation logs show a successful `/users/track` call that doesn't update the expected profile:

1. Confirm the source platform is sending the field in the webhook body (check **Webhook details** or the **Logs** tab).
2. Confirm your code reads the same path (for example, `payload.form_response.hidden.user_id`, not a different key name such as `ref_id`).
3. Confirm the value matches an existing Braze identifier. A hidden `ref_id` only updates the right profile when your code maps that value to `external_id`, `email`, `phone`, `user_alias`, or `braze_id`, and the value already exists on that profile (unless `_update_existing_only` is `false` and you intend to create a user).

For a full Typeform Hidden Fields worked example, see [Typeform](https://www.braze.com/docs/partners/additional_channels_and_extensions/extensions/surveys/typeform#use-case-using-identifier-passed-in-hidden-fields).

```javascript
// Example: Typeform Hidden Field "user_id" mapped to Braze external_id
let brazecall = {
  "events": [{
    "external_id": payload.form_response.hidden.user_id,
    "name": payload.form_response.definition.title,
    "time": new Date().toISOString(),
    "properties": {
      "form_id": payload.form_response.form_id
    }
  }]
};

return brazecall;
```

## Update email subscription state

To set a user's email subscription state from a webhook, include the `email_subscribe` attribute on a `/users/track` attributes object. Accepted values are:

| Value | Meaning |
| --- | --- |
| `opted_in` | The user explicitly registered to receive email messages. |
| `subscribed` | The user is neither opted in nor opted out. |
| `unsubscribed` | The user explicitly opted out of email messages. |
{: .reset-td-br-1 .reset-td-br-2 aria-label="Accepted email_subscribe values" }

The same string values apply to `push_subscribe`. For subscription groups, use `subscription_groups` with `subscription_state` set to `subscribed` or `unsubscribed`. For field definitions, see the [user attributes object](https://www.braze.com/docs/api/objects_filters/user_attributes_object).

```javascript
// Map a boolean marketing opt-in from the source webhook to email_subscribe
let emailSubscribe;
if (payload.allow_email) {
  emailSubscribe = "opted_in";
} else {
  emailSubscribe = "unsubscribed";
}

let brazecall = {
  "attributes": [{
    "external_id": payload.user_id,
    "email": payload.email,
    "email_subscribe": emailSubscribe
  }]
};

return brazecall;
```

## Write custom events that can enter a Canvas

Data Transformation destinations are Braze API endpoints such as `/users/track` and `/catalogs`. A transformation doesn't select a Canvas as its destination. To start a Canvas from an external webhook:

1. Write a custom event (or update attributes that your Canvas audience uses) with `/users/track`.
2. Configure the Canvas to enter users when that custom event occurs, or when they match a segment based on the updated attributes.

After the event or attribute update lands on the profile, Canvas entry works the same as for any other `/users/track` write.

## Sync HubSpot contact attributes

If you use HubSpot as your CRM and Braze for messaging, you can use Data Transformation to convert HubSpot webhook payloads into Braze `/users/track` updates.

Send a test webhook first, then map the identifier and contact fields you see under **Webhook details**. Braze doesn't ship a built-in HubSpot Insert Template, so treat the paths in this example as placeholders to replace with your payload.

```javascript
let brazecall = {
  "attributes": [{
    // Replace these paths with fields from your HubSpot webhook
    "external_id": payload.external_id,
    "email": payload.email,
    "first_name": payload.first_name,
    "last_name": payload.last_name
  }]
};

return brazecall;
```

## Example transformation code

Consider this sample payload from Typeform, a survey platform, which sends whenever a survey response is received.

![Screenshot related to example transformation code.](https://www.braze.com/docs/assets/img/data_transformation/data_transformation2.png?6bb06c0aa893bd03c9227de15c977e66)

You can also start from the Typeform option under **Insert Template** in the transformation code editor. That template matches the dashboard library and pairs each question title with its answer as event properties. For partner setup steps and additional Typeform templates, see [Typeform](https://www.braze.com/docs/partners/additional_channels_and_extensions/extensions/surveys/typeform).




This example takes survey answers as attributes and writes an event to indicate that the survey was completed. It identifies the user with a hidden email field:

```javascript
return {
  "attributes": [
    {
      "email": payload.form_response.hidden.email_address,
      "_update_existing_only": true,
      "home_city": payload.form_response.answers[0].text,
      "home_weather_rating": payload.form_response.answers[1].number
    }
  ],
  "events": [
    {
      "email": payload.form_response.hidden.email_address,
      "_update_existing_only": true,
      "name": "weather_survey_completed",
      "time": new Date(),
      "properties": {
        "form_id": payload.form_response.form_id
      }
    }
  ]
};
```




Let's further build on the basic transformation example and introduce an `if` statement to categorize the user in one of the answers.

```javascript
let nps_category;
let nps_number = payload.form_response.answers[1].number;
if (nps_number < 7) {
  nps_category = "Detractor";
} else if (nps_number == 7 || nps_number == 8) {
  nps_category = "Passive";
} else if (nps_number > 8) {
  nps_category = "Promoter";
}

return {
  "attributes": [
    {
      "email": payload.form_response.hidden.email_address,
      "_update_existing_only": true,
      "home_city": payload.form_response.answers[0].text,
      "home_weather_NPS_category": nps_category
    }
  ],
  "events": [
    {
      "email": payload.form_response.hidden.email_address,
      "_update_existing_only": true,
      "name": "weather_survey_completed",
      "time": new Date(),
      "properties": {
        "form_id": payload.form_response.form_id
      }
    }
  ]
};
```




This example follows the Typeform Insert Template in the Braze dashboard. It finds an email answer in the Typeform payload, uses the form title as the custom event name, and stores question-and-answer pairs as event properties:

```javascript
// Based on https://www.typeform.com/developers/webhooks/example-payload/

const titles = payload.form_response.definition.fields.map(field => field.title);
const tfAnswers = payload.form_response.answers;

const extractValues = (tfAnswers) => {
  const extractedValues = [];

  tfAnswers.forEach((tfAnswer) => {
    let result = null;

    if (tfAnswer.type === 'choices') {
      if (tfAnswer.choices) {
        let labels = tfAnswer.choices.labels || [];
        if (tfAnswer.choices.other) {
          labels.push(tfAnswer.choices.other);
        }
        result = labels;
      }
    } else if (tfAnswer.type === 'choice' && Object.keys(tfAnswer.choice).length > 1) {
      result = tfAnswer.choice && tfAnswer.choice.other ?
        tfAnswer.choice.other.toString() :
        tfAnswer.choice.label.toString();
    } else if (tfAnswer.type === 'dropdown') {
      result = tfAnswer.text;
    } else {
      result = tfAnswer[tfAnswer.type];
    }

    extractedValues.push(result);
  });

  return extractedValues;
};

const values = extractValues(tfAnswers);

const results = titles.map((title, index) => {
  return {
    question: title,
    answer: values[index],
  };
});

let brazecall = {
  "events": [{
    "email": payload.form_response.answers.find(answer => answer.type === 'email').email,
    "name": payload.form_response.definition.title,
    "time": new Date().toISOString(),
    "properties": {
      "responses": results
    }
  }]
};

return brazecall;
```




## Debug with transformation logs

When a mapping doesn't update the profile you expect:

1. Go to **Data Settings** > **Data Transformation**, then select the **Logs** tab.
2. Open a recent log and compare the incoming request body, transformation output, and destination response.
3. Confirm the identifier path and value in the transformation output match a Braze profile.
4. Confirm attributes such as `email_subscribe` use an accepted string value.

For monitoring metrics and broader troubleshooting, see [Create a transformation](https://www.braze.com/docs/user_guide/data/unification/data_transformation/creating_a_transformation#step-5-monitor-your-transformation).
